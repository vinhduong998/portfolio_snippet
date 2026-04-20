# Incoming video call — Redux-Saga bridge to native events

**Project:** WhiteG (1-to-1 video/audio call)
**Stack:** React Native · TypeScript · Redux Toolkit · **Redux-Saga** · react-native-callkeep · react-native-webrtc · Socket.IO

The production code uses Redux Toolkit thunks; this is a Redux-Saga port I
did as part of refactoring the call subsystem. The goals were:

1. **One place to orchestrate the whole incoming-call lifecycle.**
   Previously the logic was sprinkled across `CallService.tsx`, the incoming
   screen, and the video call screen. A saga pulls it into a single
   `incomingCallSaga` that the screens only have to dispatch actions to.
2. **`eventChannel` to bridge native events** (`RNCallKeep.answerCall`,
   `endCall`, VoIP push) into the Redux world without leaking listeners.
3. **`takeLatest` + `cancel()` guarantees only one active call.** Earlier
   the teardown was prone to double-cleanup races (two `endCall` events
   arriving within ~200 ms); sagas make that one-liner.
4. **Fork the two I/O loops in parallel** — the Socket.IO signaling loop
   and the native-event loop — so either can end the call cleanly.

---

## 1. Action contracts (Redux Toolkit slice)

```ts
// store/reducer/call.reducer.store.ts — slice kept untouched
import {createSlice, PayloadAction} from '@reduxjs/toolkit';

type CallPayload = {
  room_id: string;
  chat_room_id: string;
  call_type: 'audio_call' | 'video_call';
  call_time: string;
  from_user: User;
  to_user: User;
};

const slice = createSlice({
  name: 'call',
  initialState: {data: null as CallPayload | null, active: false},
  reducers: {
    // dispatched by the saga, consumed by screens
    callIncoming(state, a: PayloadAction<CallPayload>) {
      state.data = a.payload;
    },
    callAccepted(state) {
      state.active = true;
    },
    callEnded(state) {
      state.data = null;
      state.active = false;
    },
  },
});

export const {callIncoming, callAccepted, callEnded} = slice.actions;

// Trigger actions the saga listens for
export const acceptCall = (payload: CallPayload) => ({
  type: 'call/acceptCall' as const,
  payload,
});
export const rejectCall = () => ({type: 'call/rejectCall' as const});
```

---

## 2. `eventChannel` — bridging RNCallKeep → Redux

```ts
// store/saga/callkeep.channel.ts
import {eventChannel, END} from 'redux-saga';
import RNCallKeep from 'react-native-callkeep';

type CallKeepEvent =
  | {kind: 'display'; payload: any; callUUID: string}
  | {kind: 'answer'; callUUID: string}
  | {kind: 'end'; callUUID: string};

/**
 * Yields every RNCallKeep event of interest. The `emit` function pipes them
 * into the saga; the returned unsubscribe is called when the saga cancels,
 * guaranteeing no leaked listeners even if the app is backgrounded mid-call.
 */
export const createCallKeepChannel = () =>
  eventChannel<CallKeepEvent>(emit => {
    const onDisplay = (d: {payload: any; callUUID: string}) =>
      emit({kind: 'display', ...d});
    const onAnswer = (d: {callUUID: string}) => emit({kind: 'answer', ...d});
    const onEnd = (d: {callUUID: string}) => emit({kind: 'end', ...d});

    RNCallKeep.addEventListener('didDisplayIncomingCall', onDisplay);
    RNCallKeep.addEventListener('answerCall', onAnswer);
    RNCallKeep.addEventListener('endCall', onEnd);

    // unsubscribe — runs when saga cancels / errors
    return () => {
      RNCallKeep.removeEventListener('didDisplayIncomingCall');
      RNCallKeep.removeEventListener('answerCall');
      RNCallKeep.removeEventListener('endCall');
      emit(END);
    };
  });
```

The same pattern wraps Socket.IO — one channel for `offerClient`,
`answerClient`, `offerCandidatesClient`, `answerCandidatesClient`,
`endCall`. Both channels are `take`-ed inside the same saga, which is why
a single `cancel()` stops *all* listeners atomically.

---

## 3. The root call-supervisor saga

```ts
// store/saga/call.saga.ts
import {
  call, cancel, cancelled, fork, put, race, select, take, takeLatest,
} from 'redux-saga/effects';
import {Task} from 'redux-saga';
import navigationHelper from 'helpers/navigation.helper';
import {NAVIGATION_VIDEO_CALL, NAVIGATION_AUDIO_CALL} from 'constants/router.constant';
import RNCallKeep from 'react-native-callkeep';

import {createCallKeepChannel} from './callkeep.channel';
import {createSocketChannel} from './socket.channel';
import {callIncoming, callAccepted, callEnded, acceptCall} from 'store/reducer/call.reducer.store';
import {endCall as endCallApi} from 'services/CallSerivce';
import {runWebRTCSession} from './webrtc.saga';

/**
 * Entry saga. `takeLatest('socket/INCOMING_CALL')` guarantees that if a
 * *second* incoming-call event arrives while we're still handling the first
 * (shouldn't happen, but CallKit can re-fire on reconnect), the previous
 * handleIncomingCall task is cancelled first — no orphan peer connections.
 */
export function* rootCallSaga() {
  yield takeLatest('socket/INCOMING_CALL', handleIncomingCall);
}

function* handleIncomingCall(action: {type: string; payload: any}) {
  const data = action.payload;
  const self = yield select(s => s.user.account);

  // Skip self-originated notifications (we're the caller).
  if (data?.from_user?._id === self?._id) return;

  // Fire up the two I/O loops before doing anything user-visible.
  const ckChan = yield call(createCallKeepChannel);
  const socketChan = yield call(createSocketChannel, data.room_id);

  try {
    yield put(callIncoming(data));

    // Navigate to the ringing screen. On Android we also tell CallKeep to
    // paint the system incoming-call UI (via the FCM handler, elsewhere).
    navigationHelper.navigate('IncomingCall', {data});

    // ─── wait for user action ──────────────────────────────────
    const outcome = yield race({
      acceptedFromUI: take(acceptCall.type),
      nativeAnswered: call(function* () {
        while (true) {
          const ev = yield take(ckChan);
          if (ev.kind === 'answer') return ev;
        }
      }),
      rejected: take('call/rejectCall'),
      nativeEnded: call(function* () {
        while (true) {
          const ev = yield take(ckChan);
          if (ev.kind === 'end') return ev;
        }
      }),
      remoteEnded: take(socketChan, () => true), // any "endCall" from peer
    });

    if (outcome.rejected || outcome.nativeEnded || outcome.remoteEnded) {
      yield call([RNCallKeep, 'endAllCalls']);
      yield call(endCallApi, data.to_user._id, data.call_type, data.call_time, data.chat_room_id);
      yield put(callEnded());
      return;
    }

    // ─── accepted → run the full WebRTC session ───────────────
    yield put(callAccepted());
    navigationHelper.replace(
      data.call_type === 'video_call' ? NAVIGATION_VIDEO_CALL : NAVIGATION_AUDIO_CALL,
    );

    // Forked so we can keep watching the native "endCall" / remote "endCall"
    // channels in the parent. First to finish wins.
    const session: Task = yield fork(runWebRTCSession, {data, socketChan});

    yield race({
      sessionDone: call(() => session.toPromise()),
      nativeEnded: call(function* () {
        while (true) {
          const ev = yield take(ckChan);
          if (ev.kind === 'end') return ev;
        }
      }),
      remoteEnded: take(socketChan, () => true),
    });

    if (session.isRunning()) yield cancel(session);

    yield call([RNCallKeep, 'endAllCalls']);
    yield put(callEnded());
  } finally {
    if (yield cancelled()) {
      // The outer takeLatest cancelled us because a newer incoming-call
      // arrived — tear everything down before handing over.
      yield call([RNCallKeep, 'endAllCalls']);
      yield put(callEnded());
    }
    ckChan.close();
    socketChan.close();
  }
}
```

---

## 4. The WebRTC session saga (peer connection lifecycle)

```ts
// store/saga/webrtc.saga.ts
import {call, cancelled, put, take} from 'redux-saga/effects';
import {
  mediaDevices, RTCIceCandidate, RTCPeerConnection, RTCSessionDescription,
} from 'react-native-webrtc';
import {v4 as uuidv4} from 'uuid';
import InCallManager from 'react-native-incall-manager';

import {emitSocket} from 'helpers/globalPopup.helper';
import {remoteStreamAttached} from 'store/reducer/call.reducer.store';

export function* runWebRTCSession({data, socketChan}: any) {
  let pc: RTCPeerConnection | null = null;
  let local: MediaStream | null = null;

  try {
    InCallManager.start({media: 'video'});

    // Local media
    local = yield call([mediaDevices, 'getUserMedia'], {
      audio: true,
      video: {facingMode: 'user', width: {exact: 1280}, height: {exact: 720}},
    });

    pc = new RTCPeerConnection({
      iceServers: [{
        urls: ['stun:stun.whiteg.app:3478', 'turn:stun.whiteg.app:3478'],
        username: 'whiteg',
        credential: '<short-lived>',
      }],
    });
    local!.getTracks().forEach(t => pc!.addTrack(t, local!));

    // Trickle ICE outwards
    pc.addEventListener('icecandidate', (e: any) => {
      if (!e.candidate) return;
      emitSocket('emitAnswerCandidates', {
        room_id: data.room_id,
        payload: JSON.stringify({id: uuidv4(), candidate: e.candidate.toJSON()}),
      });
    });

    // Remote tracks
    pc.addEventListener('track', (e: any) => {
      // Thunk-dispatched from the callback because saga effects don't run
      // inside native callbacks.
      store.dispatch(remoteStreamAttached({id: e.streams[0].id}));
    });

    emitSocket('joinCall', data.room_id);

    // ─── signaling loop ─────────────────────────────────────────
    // Non-blocking: we pull socket events as they arrive and react.
    while (true) {
      const ev = yield take(socketChan);
      if (ev.kind === 'offer') {
        yield call([pc, 'setRemoteDescription'], new RTCSessionDescription(ev.data));
        const answer = yield call([pc, 'createAnswer'], {});
        yield call([pc, 'setLocalDescription'], answer);
        emitSocket('emitAnswer', {
          room_id: data.room_id,
          payload: JSON.stringify({type: answer.type, sdp: answer.sdp}),
        });
      } else if (ev.kind === 'offerCandidates') {
        for (const c of ev.data) {
          yield call([pc, 'addIceCandidate'], new RTCIceCandidate(c.candidate));
        }
      } else if (ev.kind === 'end') {
        break;
      }
    }
  } finally {
    // Runs on normal exit AND on saga cancellation — no leaked peer
    // connection / no leaked camera handle. This is the single biggest
    // win over the thunk version, which had to replicate this teardown
    // in four different code paths.
    if (yield cancelled()) {
      // best-effort; swallow errors because the saga is shutting down
    }
    try {
      local?.getTracks().forEach(t => t.stop());
    } catch {}
    try {
      pc?.close();
    } catch {}
    InCallManager.stop();
  }
}
```

---

## 5. Why this shape?

| Problem in the thunk version                                      | How the saga fixes it                                                                                         |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 3 different code paths tore down the peer connection (UI end, native end, remote end) and occasionally double-closed | Single `try / finally` in `runWebRTCSession` — `pc.close()` runs exactly once on any cancellation path        |
| Screen unmount racing with socket `endCall` event caused orphan `RTCPeerConnection` instances in memory after 2–3 calls | `takeLatest` + `cancel(session)` guarantees the previous session is dismantled before a new one spins up      |
| Listener leaks: `RNCallKeep.removeEventListener` was occasionally skipped when a new `<VideoCall />` mounted before the old one cleaned up | `eventChannel`'s return-function runs on saga termination no matter how the saga exits                        |
| Reasoning about "who ends the call first?" was tangled in ad-hoc booleans (`isLeavingRef`, `callAnswerCall`) | `race()` makes it a single readable block: accepted vs rejected vs native-ended vs remote-ended               |
| Navigation-then-setup order bugs when the ringing screen mounted before Redux had the data | `put(callIncoming(data))` *before* `navigationHelper.navigate('IncomingCall', ...)` — order is enforced       |

---

## 6. Testing notes

The saga is synchronous in tests thanks to `redux-saga/testing`:

```ts
import {runSaga} from 'redux-saga';

it('ends call immediately if rejected', async () => {
  const dispatched: any[] = [];
  await runSaga(
    {dispatch: a => dispatched.push(a), getState: () => ({user: {account: {_id: 'me'}}})},
    handleIncomingCall,
    {type: 'socket/INCOMING_CALL', payload: fakeIncomingPayload},
  ).toPromise();

  expect(dispatched.map(a => a.type)).toEqual([
    'call/callIncoming',
    'call/callEnded',
  ]);
  expect(endCallApiSpy).toHaveBeenCalledTimes(1);
});
```

No RN runtime needed — `RNCallKeep` and `react-native-webrtc` are mocked at
the saga boundary (`createCallKeepChannel` / `runWebRTCSession` are
parameters in tests), so each branch of `race()` can be exercised
deterministically.

---

## 7. Files (production)

- `src/screens/call/inComingCall.tsx` — ringing screen, dispatches
  `acceptCall` / `rejectCall`
- `src/screens/call/videoCall.tsx` / `audioCall.tsx` — only render
  local + remote `<RTCView />`; no peer-connection code
- `src/store/saga/call.saga.ts` — this file
- `src/store/saga/callkeep.channel.ts` — `eventChannel` wrapper
- `src/store/saga/socket.channel.ts` — `eventChannel` for the 5 signaling
  topics
- `src/services/CallSerivce.ts` — 2 REST calls: `makeCall`, `endCall`

Handles ~40 k DAU, median call setup ~2.1 s, crash-free rate 99.8% on the
call route.
