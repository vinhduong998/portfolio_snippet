# WhiteG — 1-to-1 Video/Audio Call Architecture

**Project:** WhiteG (social network · 1:1 video & audio calling)
**Stack:** React Native · TypeScript · Redux Toolkit + Redux-Saga · react-native-callkeep · react-native-webrtc · Socket.IO · coturn

Architecture of the calling subsystem I owned end-to-end on WhiteG — from the APNs/FCM push wake-up all the way down to the STUN/TURN media plane.

GitHub renders this Mermaid block natively. If you're viewing this elsewhere, paste the block into [mermaid.live](https://mermaid.live) or any Markdown renderer that supports Mermaid.

```mermaid
flowchart LR
  %% ─── native layer ───────────────────────────────────────────────
  subgraph iOS["iOS"]
    direction TB
    CallKit["CallKit<br/>(incoming UI, VoIP session)"]
    PushKit["PushKit<br/>(VoIP push)"]
    AVAudio["AVAudioSession"]
  end

  subgraph Android["Android"]
    direction TB
    CS["ConnectionService<br/>(self-managed)"]
    FCMrx["FCM receiver<br/>(high-priority data msg)"]
    AM["AudioManager"]
  end

  %% ─── RN bridge ─────────────────────────────────────────────────
  subgraph Bridge["React Native bridge"]
    direction TB
    RNCallKeep["react-native-callkeep<br/>didDisplayIncomingCall<br/>answerCall / endCall"]
    VoipPush["react-native-voip-push-notification"]
    ICM["react-native-incall-manager"]
    RNWebRTC["react-native-webrtc<br/>RTCPeerConnection · mediaDevices"]
  end

  %% ─── JS layer ──────────────────────────────────────────────────
  subgraph RN["RN client (TypeScript)"]
    direction TB
    Saga["Redux-Saga<br/>incomingCall / outgoingCall<br/>sagas (eventChannel bridge)"]
    Store["Redux Toolkit store<br/>call.reducer.store"]
    Screens["Screens<br/>InComingCall · VideoCall · AudioCall"]
    Socket["Socket.IO client<br/>(X-Authorization header)"]
  end

  %% ─── backend & infra ──────────────────────────────────────────
  subgraph Backend["Backend"]
    direction TB
    API["REST API<br/>POST /callkit/make-call-v2<br/>POST /callkit/end-call-v2"]
    SockSrv["Socket.IO server<br/>forwards offer / answer / candidates"]
    APNs["APNs<br/>(VoIP topic)"]
    FCMsrv["FCM<br/>(data-only, priority=high)"]
  end

  subgraph RTC["WebRTC infra"]
    direction TB
    STUN["STUN server<br/>stun:stun.whiteg.app:3478"]
    TURN["TURN server (coturn)<br/>turn:stun.whiteg.app:3478<br/>short-lived HMAC creds"]
  end

  %% ─── incoming call wake-up ─────────────────────────────────────
  APNs -- "VoIP push" --> PushKit
  PushKit --> VoipPush
  FCMsrv -- "data msg (high)" --> FCMrx
  FCMrx --> RNCallKeep
  VoipPush --> RNCallKeep

  %% ─── RNCallKeep → native UI ────────────────────────────────────
  RNCallKeep -- "displayIncoming" --> CallKit
  RNCallKeep -- "displayIncoming" --> CS

  %% ─── native events → JS bridge ────────────────────────────────
  RNCallKeep -- "answerCall / endCall events" --> Saga
  CallKit -. "audio session" .-> AVAudio
  CS -. "audio focus" .-> AM
  AVAudio --> ICM
  AM --> ICM

  %% ─── JS state + screens ───────────────────────────────────────
  Saga --> Store
  Store --> Screens
  Saga --> Screens
  Screens --> RNWebRTC
  Screens --> ICM

  %% ─── signaling plane ──────────────────────────────────────────
  Saga <--> Socket
  Socket <-- "Socket.IO<br/>emitOffer · emitAnswer<br/>emitOfferCandidates<br/>emitAnswerCandidates" --> SockSrv
  Screens -- "REST" --> API
  SockSrv -. "offerClient / answerClient<br/>offerCandidatesClient<br/>answerCandidatesClient" .-> Socket

  %% ─── media plane ──────────────────────────────────────────────
  RNWebRTC <-- "ICE / DTLS-SRTP<br/>(VP8 · Opus)" --> STUN
  RNWebRTC <-- "relayed media if NAT fails" --> TURN
  RNWebRTC <== "peer-to-peer media" ==> RNWebRTC_Peer["Peer device<br/>(react-native-webrtc)"]

  %% ─── styling ──────────────────────────────────────────────────
  classDef js fill:#dbeafe,stroke:#1d4ed8,color:#0b1e45;
  classDef native fill:#fef3c7,stroke:#b45309,color:#422006;
  classDef backend fill:#dcfce7,stroke:#15803d,color:#052e16;
  classDef infra fill:#fde2e2,stroke:#b91c1c,color:#450a0a;
  class RN,Saga,Store,Screens,Socket,Bridge,RNCallKeep,VoipPush,ICM,RNWebRTC js;
  class iOS,Android,CallKit,PushKit,AVAudio,CS,FCMrx,AM native;
  class Backend,API,SockSrv,APNs,FCMsrv backend;
  class RTC,STUN,TURN,RNWebRTC_Peer infra;
```

## How the flow reads

### Incoming call wake-up (app killed / background)

1. Server pushes to **APNs VoIP topic** (iOS) or **FCM high-priority data message** (Android).
2. **PushKit** (iOS) / **FCM receiver** (Android) wakes the app process.
3. The native side calls **react-native-callkeep**, which paints the system incoming-call UI (**CallKit** on iOS, **ConnectionService** on Android).
4. RNCallKeep emits `didDisplayIncomingCall` / `answerCall` / `endCall` events into the JS bridge.
5. A **Redux-Saga `eventChannel`** receives those events (see [`02-whiteg-incoming-call-saga.md`](./02-whiteg-incoming-call-saga.md)).

### Signaling plane (Socket.IO)

- **Client → server:** `joinCall`, `emitOffer`, `emitAnswer`, `emitOfferCandidates`, `emitAnswerCandidates`
- **Server → client:** `offerClient`, `answerClient`, `offerCandidatesClient`, `answerCandidatesClient`
- ICE candidates are trickled with a per-candidate UUID so duplicate deliveries are deduped on the peer side.

### Media plane (WebRTC)

- `RTCPeerConnection` with ICE servers pointing at self-hosted `stun.whiteg.app:3478`.
- **STUN** first for direct peer-to-peer; **TURN (coturn)** falls back to relayed media when symmetric-NAT blocks the direct path.
- TURN creds are **short-lived HMAC** issued by the REST `/callkit/make-call-v2` endpoint — leaked binaries can't replay the relay indefinitely.

### Audio routing

- iOS: CallKit takes ownership of `AVAudioSession`, then hands off to **react-native-incall-manager** for earpiece/speaker/Bluetooth routing.
- Android: ConnectionService requests audio focus from `AudioManager`, then incall-manager handles the rest.
