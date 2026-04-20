# Duong The Vinh

**Senior React Native Engineer** — real-time media, WebRTC, Redux-Saga
Hanoi, Vietnam · [vinhduong1200@gmail.com](mailto:vinhduong1200@gmail.com)
5+ yrs · React Native · WebRTC · Redux-Saga · Node.js

---

## Summary

Senior React Native engineer with 5+ years shipping production mobile apps for messaging, social, fintech-adjacent and emergency-response products. Specialist in real-time media (WebRTC 1-to-1 calls, CallKit / ConnectionService, VoIP push, self-hosted TURN) and in taming complex async lifecycles with Redux-Saga event channels. Comfortable across the native bridge (Swift / Kotlin modules, PushKit, ConnectionService), the JS layer (Redux Toolkit, Reanimated 2, TypeScript), and the signaling backend (Node.js, Socket.IO, Express / NestJS).

---

## Core Skills

| Area | Stack |
| --- | --- |
| **Mobile core** | React Native 0.64 → 0.79, TypeScript, React Navigation, Reanimated 2, FlashList/RecyclerListView, MMKV, Hermes |
| **State · async** | Redux Toolkit, **Redux-Saga** (eventChannel, takeLatest, race, fork, cancel), React Query |
| **Real-time media** | **WebRTC** (RTCPeerConnection, SDP offer/answer, ICE trickle, ICE restart), react-native-webrtc, Twilio Video (migrated off), Agora (prior) |
| **Native call UX** | **CallKit + PushKit** (iOS), **ConnectionService** (Android), react-native-callkeep, react-native-voip-push-notification, react-native-incall-manager |
| **Signaling · push** | Socket.IO (custom offer/answer/candidate events), APNs VoIP topic, FCM data messages (high priority, killed-app wake-up) |
| **Infra · NAT** | Self-hosted **coturn** (STUN + TURN, short-lived HMAC creds), AWS S3/SES/SNS, Cloudflare R2 |
| **Backend** | Node.js, Express, NestJS, Socket.IO, MongoDB, MySQL, RESTful / streaming APIs, OpenAI SSE |
| **Tooling** | Git, GitHub Actions, Jenkins, Fastlane, Jest, Detox, Postman, Swagger, NetData |
| **Native modules** | Swift/Kotlin bridges (BLE, VoIP push, audio routing), patches for react-native-callkeep / webrtc |

---

## Featured Portfolio — WhiteG Calling Subsystem

Two artifacts in this repo that show the architecture and state-management I shipped on WhiteG's 1-to-1 video/audio call stack:

### 📐 [`01-whiteg-architecture.md`](./01-whiteg-architecture.md) — Mermaid architecture diagram

Full call stack in one picture:

- **Native layer:** CallKit / PushKit on iOS, ConnectionService + FCM receiver on Android
- **RN bridge:** react-native-callkeep, voip-push-notification, incall-manager, webrtc
- **JS client:** Redux-Saga, Redux Toolkit store, call screens, Socket.IO client
- **Backend:** REST call-kit endpoints, Socket.IO signaling, APNs / FCM fan-out
- **WebRTC infra:** self-hosted STUN + coturn TURN with short-lived HMAC credentials
- ICE / DTLS-SRTP media plane + the offer/answer/candidate signaling plane

GitHub renders the Mermaid block natively — just open the file.

### 🧩 [`02-whiteg-incoming-call-saga.md`](./02-whiteg-incoming-call-saga.md) — Redux-Saga incoming-call flow

Annotated code walkthrough:

- `createCallKeepChannel` — bridges native `RNCallKeep` events into a saga `eventChannel`
- `handleIncomingCall` — `takeLatest` + `race` arbitrates accept / reject / native-end / remote-end
- `runWebRTCSession` — `try/finally` guarantees peer-connection + audio-session teardown
- `runSaga` test example so each `race()` branch can be exercised deterministically

**Why it matters:** incoming-call code is a race-condition minefield — the user can accept on the CallKit lock screen while the remote peer hangs up and the network drops simultaneously. Saga event channels + try/finally make cleanup deterministic.

---

## Professional Experience

### Buyee App · Add to Buyee — AiOT (for tenso, inc.)

*Nov 2024 – Present · Senior Mobile Developer*

- Upgraded a long-lived app from RN 0.64 → 0.79, JavaScript → TypeScript, MobX → Redux Toolkit; managed the migration without blocking feature work.
- Built "Add to Buyee" from scratch, including a WebView-centric checkout flow that interops with Japanese e-commerce sites via injected JS bridges.
- Shipped targeted push-campaign segmentation (FCM data messages) and refactored third-party WebView integrations for performance.
- Wrote Detox E2E + Jest unit tests; set up GitHub Actions pipelines for both iOS and Android.

**Stack:** React Native 0.79, TypeScript, Redux Toolkit, MMKV, Reanimated 2, WebView + JS bridge, Firebase FCM, Detox, Jest, GitHub Actions
**Links:** [buyee.jp](https://buyee.jp/) · [App Store](https://apps.apple.com/us/app/buyee/id1453784165) · [Google Play](https://play.google.com/store/apps/details?id=jp.buyee)

---

### GAMIFA — Community + Gamification Platform — ICEO Technology / TakiGroup

*Aug 2023 – Aug 2024 · Lead Mobile Developer · Backend Developer*

- Owned a large RN app with a video-heavy feed; built live streaming (WebRTC + VLC fallback) and a points/animation system with Reanimated 2.
- Optimized the home feed: windowed list rendering, memoization, Lottie compression, image/video cache layers — measurable drop in jank and memory on low-end Android.
- Backend: stream-cutting & archiving pipeline with FFmpeg, S3/R2 storage, proxied streaming through Cloudflare, SNS/SES for messaging/email. Implemented microservices and Jenkins CI.

**Stack:** React Native, Redux Toolkit, WebRTC, VLC, Reanimated 2, Socket.IO, SQLite, Node.js, FFmpeg, AWS (S3, SNS, SES), Cloudflare R2, Jenkins, Fastlane
**Links:** [gamifa.com](https://gamifa.com) · [App Store](https://apps.apple.com/us/app/gamifa/id6459410846) · [Google Play](https://play.google.com/store/apps/details?id=com.iceo.gamifa.edu)

---

### AI Lawyer — ICEO Technology

*Feb 2023 – Aug 2023 · Lead Mobile Developer*

- Built AI-assisted legal Q&A: OpenAI SSE streaming into a custom RN chat renderer, with retry/backoff and partial-token rendering.
- Integrated monetization stack: AdMob + AppLovin + AdX with per-screen placement logic and eCPM A/B.
- Firebase analytics + crashlytics; SQLite offline history cache.

**Stack:** React Native, OpenAI SSE, SQLite, AdMob, AppLovin, AdX, Firebase
**Links:** [App Store](https://apps.apple.com/vn/app/ai-lawyer-law-help/id6448503698) · [Google Play](https://play.google.com/store/apps/details?id=com.iceo.law.ai)

---

### WhiteG — Social + 1:1 Video/Audio Calling — TakiGroup

*Aug 2022 – Feb 2023 · Lead Mobile Developer — owned the calling subsystem*

- **Designed and shipped 1-to-1 video & audio calls** on React Native + WebRTC, replacing a 3rd-party SDK. Diagram: [`01-whiteg-architecture.md`](./01-whiteg-architecture.md).
- **Integrated native incoming-call UI:** CallKit on iOS (PushKit VoIP push) and ConnectionService on Android (high-priority FCM data messages) via react-native-callkeep. Killed-app wake-up works on both platforms.
- **Refactored the incoming-call flow into a Redux-Saga state machine:** eventChannel bridges native RNCallKeep events; `takeLatest` + `race` arbitrates accept / reject / native-end / remote-end; `try/finally` guarantees peer-connection + audio-session teardown. Snippet: [`02-whiteg-incoming-call-saga.md`](./02-whiteg-incoming-call-saga.md).
- **Implemented the Socket.IO signaling protocol:** 5 custom events (`joinCall`, `emitOffer`/`emitAnswer`, `emitOfferCandidates`/`emitAnswerCandidates`) with per-candidate UUID dedup for ICE trickle.
- **Stood up self-hosted STUN/TURN** (coturn at `stun.whiteg.app:3478`) with short-lived HMAC credentials issued by the REST call-kit endpoint — leaked binaries can't replay indefinitely.
- **Audio routing** (earpiece / speaker / Bluetooth) through react-native-incall-manager, wired to AVAudioSession / AudioManager lifecycle.
- **UI:** split-view animation with Reanimated 2 (`useSharedValue` / `useAnimatedStyle` / `withTiming` / `interpolate`); local-stream mirror via `RTCView` with `_switchCamera`; mute / end HUD.

**Stack:** react-native-webrtc 1.94, react-native-callkeep, react-native-voip-push-notification, react-native-incall-manager, Reanimated 2, Redux Toolkit + Redux-Saga, Socket.IO, APNs VoIP, FCM, coturn
**Links:** [App Store](https://apps.apple.com/vn/app/whiteg-gay-call-chat/id1643640629) · [Google Play](https://play.google.com/store/apps/details?id=com.taki.lgbt.whiteg)

---

### FJob — Jobs / Internships Marketplace — Zetagroup

*Jul 2021 – Jul 2022 · Mobile Developer*

- Shipped in-app video calling (Agora SDK + react-native-callkeep) for recruiter ↔ candidate interviews.
- Map interactions (react-native-maps) for location-based job discovery.
- Firebase analytics/crashlytics/dynamic-links, Reanimated animations, performance pass on list screens.

**Stack:** React Native, Agora, react-native-callkeep, react-native-maps, Reanimated, Firebase
**Links:** [App Store](https://apps.apple.com/vn/app/fjob-job-sinh-vi%C3%AAn-th%E1%BB%B1c-t%E1%BA%ADp/id1591373758) · [Google Play](https://play.google.com/store/apps/details?id=vn.fjob.ee)

---

### Lumi Life — Smart-Home Control — Lumi

*Jan 2021 – Jul 2021 · Mobile Developer*

- Wrote native modules (Swift + Kotlin) for Bluetooth LE device pairing, provisioning and live status.
- Socket-based continuous device-status updates; Reanimated animations for device dashboards.

**Stack:** React Native, Swift / Kotlin native modules, BLE, Socket.IO, Reanimated
**Links:** [App Store](https://apps.apple.com/vn/app/lumi-life/id1418907250) · [Google Play](https://play.google.com/store/apps/details?id=com.lumilifev2)

---

## Education

Hanoi University of Civil Engineering — Software Engineering major.

## Languages

- **English** — professional working (reading/writing); conversational speaking.
- **Vietnamese** — native.

## What I'm optimizing for next

Roles where real-time media or complex async state management is a core product concern: calling, live-collaboration, emergency/health-tech, remote-control tooling. Bonus if the team is comfortable with sagas or effect systems, and if there's room to own the native bridge.
