# CrowdPlay SDK for Android

The CrowdPlay SDK adds live video and voice calls to Android apps and records every participant on their own phone while the call runs.

**Status: beta (`0.1.0-beta.2`).** Tested on one phone model so far (Galaxy A17, Android 16). The React Native package `crowdplaysdk` on npm does not include Android yet.

## What the SDK handles

- Joining and leaving calls (LiveKit rooms)
- The microphone and the camera
- Mute and camera controls
- Consent before any recording begins
- Recording each participant locally, and the timing data that lets the server align everyone
- Uploads, retries and recovery after the app was closed or killed
- The voice AI participant, when your app has one

Once a person consents and joins a call, recording and delivery happen by themselves.

## What you build

Your app: its screens, its navigation, what people do in it, when and why a call happens, and the UI around the call. If you are building a tutoring app, you build the tutoring experience. The SDK provides the call and the recording underneath it.

Your integration is essentially: your app, then consent, then join. CrowdPlay handles the rest.

## Requirements

- Android 10 (API 29) or newer
- `compileSdk` 34 or newer
- Kotlin 2.0 or newer
- A real phone for recording (an emulator can check the setup only)
- An app key from the CrowdPlay dashboard: https://dashboard.crowdplay.ai

## Install

In `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io")   // LiveKit's audio routing helper is published only here
        maven("https://raw.githubusercontent.com/symbiateam/crowdplaysdk-android/main/maven")
    }
}
```

In your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("ai.crowdplay:crowdplaysdk:0.1.0-beta.2")
}
```

> **One dependency.** The SDK brings LiveKit Android 2.30.0 and re-exports it: you use LiveKit's `Room`, tracks and video renderers through `engine.room`. Never add or pin LiveKit or WebRTC yourself.

> **One owner of the microphone and the camera.** During a call the SDK is the only one. Your app must not open the microphone itself during a call (`AudioRecord`, `MediaRecorder`, `SpeechRecognizer`): Android gives the microphone to one client at full quality, and a second one silences or degrades the recording. Do not write Camera2 or CameraX code either.

## A minimal integration

**1. Configure at launch, and keep one engine for the app.**

```kotlin
class MyApp : Application() {
    /** One engine for the whole app. */
    val engine: CallEngine by lazy { CallEngine(this) }

    /** Lives as long as the app, so a join or a leave can be launched from any screen at any time. */
    val callScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)

    override fun onCreate() {
        super.onCreate()
        CrowdPlay.configure(
            this,
            CrowdPlayConfiguration(
                serverUrl = "https://dashboard.crowdplay.ai",
                appKey = "liva_pk_...", // your app key from the CrowdPlay dashboard
            ),
        )
    }
}
```

Name the class in your manifest (`<application android:name=".MyApp" ...>`). That is the only manifest change: the SDK's own manifest adds the permissions, the consent screen and its services.

**2. Ask for permissions, then consent, then join.** `join` needs a `ConsentRecord`, so an app cannot record without asking. In a `ComponentActivity`:

```kotlin
private val app get() = application as MyApp

// The SDK's consent screen. It returns a ConsentRecord, or null when the person backed out.
private val consentLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
    val consent = CrowdPlayConsent.recordFrom(result.resultCode, result.data)
    if (consent != null) app.callScope.launch { app.engine.join("Ada", "demo-room", consent) }
}

// Runtime permissions first: RECORD_AUDIO, CAMERA and, on Android 13 and newer, POST_NOTIFICATIONS.
private val permissionLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { granted ->
    if (granted[Manifest.permission.RECORD_AUDIO] == true) consentLauncher.launch(CrowdPlayConsent.intent(this))
    // else: tell the person that calls need the microphone
}
```

An app with its own consent screen makes the record itself, at the moment the person agrees: `ConsentRecord(Date())`. The date has no default.

**3. Build your call screen from the engine's state.** Each of these is a `StateFlow`:

```kotlin
engine.phase                 // Idle, Connecting, Connected, Failed(message)
engine.isRecording           // recording starts by itself at the end of join()
engine.recordingStartError   // non-null: this person is NOT being recorded; show it and offer retryRecording()
engine.videoUnavailableReason // non-null: this call has no video, and why
engine.storageWarning        // non-null: storage ran low, video stopped or the recording did
engine.uploads               // upload progress of each recording
engine.room                  // the LiveKit Room while a call is up, else null

engine.toggleMute()          // mutes the call and the recording
engine.toggleCamera()        // camera off for the call and the recording
app.callScope.launch { engine.retryRecording() }   // after recordingStartError: try to start the recording again
app.callScope.launch { engine.leave() }   // uploads continue by themselves
```

**4. Show the other participants' video** with LiveKit's API from `engine.room`. A renderer is initialised by the room, attached to the track, and released when its tile goes away:

```kotlin
@Composable
fun VideoTile(room: Room, track: VideoTrack, modifier: Modifier = Modifier) {
    key(room, track) {
        AndroidView(
            modifier = modifier,
            factory = { context ->
                TextureViewRenderer(context).also { renderer ->
                    room.initVideoRenderer(renderer)
                    track.addRenderer(renderer)
                }
            },
            onRelease = { renderer ->
                track.removeRenderer(renderer)
                renderer.release()
            },
        )
    }
}
```

[GETTING_STARTED.md](GETTING_STARTED.md) walks through a first integration step by step, with a complete Compose screen and the same thing with Views. [llms.txt](llms.txt) is the full reference, written for coding agents: give it to your coding agent and it can build the integration.

## What gets recorded

Each phone records **its own** microphone and camera locally while the call runs. The call itself is a separate, deliberately small stream; nothing of it is kept.

- **Audio:** uncompressed 48 kHz mono WAV in a 24-bit container. It is raw: the call's echo cancelling and noise suppression never touch the recording.
- **Video:** 1920x1080 at 30 fps, HEVC at about 14 Mbps (H.264 on a phone with no HEVC encoder).
- Files upload during and after the call, and the server delivers time-aligned tracks for the whole session.

About bit depth: the file is always a 24-bit WAV, but the real depth depends on the phone's microphone hardware. Some phones deliver 16-bit audio inside the 24-bit file; the Galaxy A17 is one. The SDK measures the depth and writes it into every recording.

## How the call's audio works

The SDK opens the microphone once, records it raw, and feeds the same samples to the call. Echo cancelling, noise suppression and gain control are applied in software, to the call only. This is why the SDK must be the only owner of the microphone during a call (see "Install").

Playback uses the media audio route: the loudspeaker, wired headphones or Bluetooth headphones. The phone's own microphone stays the input.

**Headphones are recommended.** On the loudspeaker the microphone also hears the other side, so the recording contains the other person's voice and is labelled `bleed`. `engine.headphonesConnected` tells you which it is.

## Things to know

- **One `CallEngine` per app**, kept in your `Application` class, so it outlives every screen. One call at a time per process.
- **`join`, `leave` and `retryRecording` cannot be cut short.** They are suspend functions that run inside the engine. Cancelling the coroutine that called them (a screen closed, a ViewModel cleared, a rotation) does not stop them: the caller gets the usual `CancellationException`, and the join or the leave still runs to its end. A call is never left half joined or half left. A join whose screen has gone still comes up, so watch `engine.phase` and call `leave()` when the person is done. `leave()` during a join stops that join, and the engine returns to `Idle`. `join` does not throw when a call fails; read `engine.phase`.
- **Join while the app is on screen and the phone is unlocked.** Android gives the microphone and the camera only to an app on screen, so a call joined from the background or behind the lock screen would record silence. `join` refuses instead: the phase becomes `Failed` with a message that starts with "the app is not on screen". Once a call has started on screen, it keeps recording in the background and with the screen off.
- **Ask for permissions before joining:** `RECORD_AUDIO`, `CAMERA` (unless `audioOnly = true`) and `POST_NOTIFICATIONS` on Android 13 and newer. Without the camera permission the call and the recording are audio only, and `engine.videoUnavailableReason` says so. Without the notification permission the call still records; the notification is not visible.
- **Keep the screen on during a call.** The SDK has no window of its own, so your app does it: `window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)` in the call screen's activity. If the screen times out and the phone locks, audio keeps recording, but the person cannot see the call, and when the phone wakes to a secured lock screen the system can take the front camera for a few seconds (4.7 seconds measured on a Galaxy A17). The video has a logged gap there, then continues.
- **Recording continues in the background.** During a call the SDK runs a foreground service (microphone, and camera unless audio only) with a notification. Tapping the notification reopens the app. Its title, text, icon and channel name are configuration fields.
- **Swiping the app away ends the call properly.** When the person removes the app from the recents screen during a call, the SDK leaves the call, closes the recording and uploads it.
- **Uploads finish by themselves.** They continue after `leave` and after the app is closed, and after a restart of the phone; a background job finishes them. A failure that can pass (no network, a server error) is retried for as long as it takes, with a wait that grows to at most 5 minutes; `engine.retryUploads()` tries at once. Video waits for Wi-Fi unless `videoUploadsOnCellular = true`. A call that ends because the app was killed still uploads everything up to its last 30 seconds, the next time the app starts or the background job runs.
- **The same name twice.** Someone who joins a call where another participant already has the same display name is recorded under the name plus four characters, so the two recordings stay apart. Someone who leaves and joins the same call again from the same phone is recorded as `name2`, `name3`. This needs both to be in the call at the same time: a different phone that joins with the same name after the first one has left replaces the first one's files on the server, so give each person their own display name.
- **Crash reports.** The SDK ships compiled, with its internal classes renamed, so a stack trace that passes through the SDK shows short names such as `ai.crowdplay.sdk.internal.d0`. Send us the trace and the SDK version (`CrowdPlay.VERSION`) and we can read it back.
- **Room codes.** A code is cleaned up before use and must then hold at least one letter or digit and at most 64 characters. Otherwise `join` ends in `Failed`.
- **Mute before joining holds.** `setMicMuted(true)` before `join` starts the call muted.
- **Storage.** At 14 Mbps an hour of video is about 6.3 GB on the phone, and an hour of audio about 0.5 GB. Files are deleted as each one is confirmed by the server. The SDK never fills the phone: when storage runs low it stops the video first, then the recording, and the call continues. `engine.storageWarning` says when that happens.
- **Play Store.** An app that uses a foreground service of type microphone or camera must declare that use in the Play Console. LiveKit's own manifest also declares a screen-capture service and the `FOREGROUND_SERVICE_MEDIA_PROJECTION` permission. The SDK never shares the screen, so its manifest removes both from your merged manifest. An app that uses LiveKit's screen sharing declares both again in its own manifest; [llms.txt](llms.txt) shows the entries.

## Voice AI

When your app has a voice agent configured on the dashboard, the server brings a live AI voice into the room when a user joins. Your app writes no AI code and holds no AI key. Voice AI apps should set `audioOnly = true`.

- `CrowdPlayVoiceView` is a ready-made visual (`Variant.ORB`, `Variant.BARS`, `Variant.HALO`) that follows who is speaking. Set `orb.engine = engine`.
- `engine.latestCaption` holds the newest caption. `engine.captions` is a `SharedFlow` that delivers every caption as it arrives.
- `CrowdPlayAgentOptions` (passed to `join`) changes the voice, the persona and the context for one call, and gives the AI tools that run in your app (`engine.onAgentToolCall`, `engine.agentToolCalls`, `engine.respondToAgentToolCall`).
- `engine.updateAgentContext(text)` tells the AI what has happened in the app.
- `engine.voiceActivity()` and `engine.startAgentAudioTap { frame -> }` drive your own visuals, lip sync or meters. The tap stops by itself when the call ends.

See [llms.txt](llms.txt) for the details and code.

## Verifying your integration

```kotlin
val checks = CrowdPlay.doctor(context)   // a suspend function
```

`doctor` checks that the SDK is configured, that the manifest and the permissions are in place (the notification permission too, on Android 13 and newer), free storage, that the server answers and that your app key is accepted. Every failing check says how to fix it. Run it on a real phone; it also ticks the health check on your dashboard. Then record a one-minute call and confirm that the session appears at https://dashboard.crowdplay.ai.

To check alignment yourself, put two phones side by side and clap two or three times at the start of a call and again at the end. The claps are a sound both recordings share, so they show whether the delivered tracks line up at the start and still line up at the end.

## Status and limits

- Beta. Tested on one phone model so far: Galaxy A17, Android 16.
- Choose the front or back camera before joining with `engine.setCameraFacing(...)` or `engine.switchCamera()`. During a call the camera cannot be changed: both return `false`. Render local or remote video tracks with `CrowdPlayVideoView`.
- The React Native package on npm does not include Android yet.
- There is no audio output picker. Playback follows Android's media route; read `engine.headphonesConnected`, `engine.crossTalkRisk`, `engine.currentOutputName`, and `engine.detectedOutputs`.
- A call can be joined only while the app is on screen.
- The real bit depth of the audio depends on the phone (see "What gets recorded").

## Links

- [GETTING_STARTED.md](GETTING_STARTED.md): a first integration, step by step
- [llms.txt](llms.txt): the complete integration guide and API reference, written for coding agents
- [CHANGELOG.md](CHANGELOG.md): what each version contains
- `sample/`: the SDK's own test app. It is driven over adb and has no call UI, but it shows `configure`, `join`, `leave` and the state flows in a few lines.
- Dashboard and app keys: https://dashboard.crowdplay.ai
