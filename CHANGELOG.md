## 0.1.0-beta.1 (2026-11-28)

The first release of the CrowdPlay SDK for Android.

What it contains

- Calls on LiveKit Android 2.30.0, which the SDK brings and re-exports: `CallEngine.join` and `leave`, mute and camera controls, and the LiveKit `Room` through `engine.room`.
- Local recording of each participant on their own phone while the call runs. Audio is uncompressed 48 kHz mono WAV in a 24-bit container, raw: the SDK opens the microphone once, records it, and feeds the same samples to the call, where echo cancelling, noise suppression and gain control are applied in software to the call only. Video is 1920x1080 at 30 fps, HEVC at about 14 Mbps (H.264 on a phone with no HEVC encoder).
- The SDK is the only owner of the microphone and the camera during a call. An app must not open the microphone itself during a call (`AudioRecord`, `MediaRecorder`, `SpeechRecognizer`): Android gives it to one client at full quality, and a second one silences or degrades the recording.
- `join`, `leave` and `retryRecording` run inside the engine. Cancelling the coroutine that called them does not stop them, so a call is never left half joined or half left. `leave()` during a join stops that join and the engine returns to `Idle`.
- `join` refuses, with `Phase.Failed`, when the app is not on screen (Android gives the microphone and the camera only to an app on screen), when the microphone permission is missing, and when the room code holds no letter or digit or is longer than 64 characters after cleaning.
- `engine.retryRecording()` tries to start the recording again when it did not start (`recordingStartError`) while the call is up. `engine.videoUnavailableReason` says why a video app's call has no video.
- Mute applies to the call and to the recording. A mute set before `join` holds, and mute changes are applied in order.
- Each recording's timing: every run of audio is placed on the line its own hardware timestamps agree on, not on its first timestamp alone (that one can sit 2 to 3 ms off on some phones). The first timestamp is kept in the manifest as `first_stamp_host_time_ns`.
- Uploads during and after the call, finished by a background job after the app is closed and after a restart of the phone (the SDK's manifest declares `RECEIVE_BOOT_COMPLETED` for that). With `uploadsEnabled = false` no background job runs at all. Failures that can pass are retried for as long as it takes, with a wait of at most 5 minutes between tries; `retryUploads()` tries at once. Video waits for Wi-Fi unless `videoUploadsOnCellular = true`. `UploadProgress` carries the `meetingId`. The server delivers time-aligned tracks.
- A foreground service with a notification, so recording continues while the app is in the background. The notification's title, text, icon and channel name are configuration fields (`notificationTitle`, `notificationText`, `notificationIconRes`, `notificationChannelName`), and tapping it reopens the app.
- Swiping the app away from the recents screen during a call ends the call properly: the recording is closed and uploads. A call that ended because the app was killed is recovered: everything up to its last 30 seconds uploads the next time the app starts or the background job runs. A recording with nothing to recover is still reported to the server, so the session completes with the other participants.
- Two participants with the same display name are recorded apart: the one who joins second gets a suffix of four characters. A leave and rejoin from the same phone is recorded as `name2`, `name3`.
- Mandatory consent: `join` requires a `ConsentRecord`, from the SDK's consent screen (`CrowdPlayConsent.recordFrom`) or from an own screen that shows `CrowdPlayConsent.TEXT` and makes `ConsentRecord(Date())` at the moment the person agrees. The date has no default.
- `CrowdPlay.doctor(context)`, a development check of the whole setup: `platform`, `configured`, `consent_terms`, `manifest`, `permissions`, `notifications` (Android 13 and newer), `disk`, `server` and `appKey`.
- Audio-only apps (`audioOnly = true`) and voice AI apps: `CrowdPlayAgentOptions`, captions (`latestCaption`, and `captions` for every caption), tools (`onAgentToolCall`, `latestAgentToolCall`, and `agentToolCalls` for every call), `CrowdPlayVoiceView`, and the agent audio tap, which stops by itself when the call ends.
- The SDK's manifest removes LiveKit's screen-capture service and the `FOREGROUND_SERVICE_MEDIA_PROJECTION` permission from the app's merged manifest, because the SDK never shares the screen. An app that uses LiveKit's screen sharing declares both again in its own manifest.

- The AAR ships compiled, without source, with its internal classes renamed and no debug names. The public API is unchanged by this. A stack trace through the SDK shows the renamed classes; send it with `CrowdPlay.VERSION` and we can read it back.

Requirements

- Android 10 (API 29) or newer, `compileSdk` 34 or newer, Kotlin 2.0 or newer.

Known limits

- Beta. Tested on one phone model so far: Galaxy A17, Android 16.
- The real audio bit depth depends on the phone's microphone hardware. Some phones deliver 16-bit audio inside the 24-bit file. The SDK measures the depth and writes it into every recording.
- The React Native package `crowdplaysdk` does not include Android yet.
- Front camera only, and no audio output picker: playback follows Android's media route.
- A call can be joined only while the app is on screen and the phone is unlocked.
- The app must keep the screen on during a call. A phone that locks keeps recording audio, but waking to a secured lock screen can cost a few seconds of video.
- One call at a time per process.
