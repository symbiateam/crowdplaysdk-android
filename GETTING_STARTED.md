# Getting started: your first recorded call on Android

This guide takes an Android app from nothing to a recorded call, step by step. It assumes you can open a project in Android Studio and run it on a phone.

| You need | Why |
|---|---|
| Android Studio and a project with `minSdk` 29 or higher | The SDK runs on Android 10 and newer |
| A real Android phone and a USB cable | Recording needs a real microphone and camera. An emulator can only check the setup |
| An app key (`liva_pk_...`) | Sign in at https://dashboard.crowdplay.ai and create your app |

The SDK is in beta and has been tested on one phone model so far (Galaxy A17, Android 16).

If a coding agent writes your app, give it [llms.txt](llms.txt) instead of this guide. It is the same integration, written as exact instructions.

## 1. Add the SDK with Gradle

In `settings.gradle.kts`, list four repositories. JitPack is needed because LiveKit's audio routing helper is published only there:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://jitpack.io")
        maven("https://raw.githubusercontent.com/symbiateam/crowdplaysdk-android/main/maven")
    }
}
```

In `app/build.gradle.kts`:

```kotlin
android {
    compileSdk = 34          // 34 or newer
    defaultConfig {
        minSdk = 29          // 29 or newer
    }
}

dependencies {
    implementation("ai.crowdplay:crowdplaysdk:0.1.0-beta.2")
}
```

That is the only dependency. It brings LiveKit Android 2.30.0 with it. Do not add LiveKit or WebRTC yourself.

During a call the SDK is the only owner of the microphone and the camera. Your app must not open the microphone itself during a call (`AudioRecord`, `MediaRecorder`, `SpeechRecognizer`): Android gives the microphone to one client at full quality, and a second one silences or degrades the recording. Do not write Camera2 or CameraX code either.

Your project needs Kotlin 2.0 or newer. The examples below also use `androidx.activity` and `androidx.lifecycle:lifecycle-runtime-ktx`, and the Compose example uses Jetpack Compose. A new Android Studio project already has them; the SDK does not bring them.

## 2. Permissions

You add nothing to your manifest for permissions. The SDK's manifest declares them and Gradle merges them into your app.

What you do write is the request at run time, before joining:

```kotlin
/** What to ask for before a call. Leave CAMERA out in an audioOnly app. */
fun callPermissions(): Array<String> = buildList {
    add(Manifest.permission.RECORD_AUDIO)
    add(Manifest.permission.CAMERA)
    if (Build.VERSION.SDK_INT >= 33) add(Manifest.permission.POST_NOTIFICATIONS)
}.toTypedArray()
```

- `RECORD_AUDIO` is required. Without it the join fails.
- `CAMERA` is for video apps. Without it the call and the recording are audio only. There is no error; `engine.videoUnavailableReason` says why there is no video.
- `POST_NOTIFICATIONS` (Android 13 and newer) is for the notification Android shows while a call is recorded. Without it the call still records; the notification is not visible.

One more thing the SDK's manifest does: it removes LiveKit's screen-capture service and the `FOREGROUND_SERVICE_MEDIA_PROJECTION` permission from your merged manifest. The SDK never shares the screen, and the Play Console asks about every foreground-service type an app declares. If your app uses LiveKit's screen sharing, declare both in your own manifest; [llms.txt](llms.txt) shows the entries.

## 3. Configure at launch

Create an `Application` class. It configures the SDK once, holds the one `CallEngine` of your app, and holds a coroutine scope that lives as long as the app:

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

Name it in `AndroidManifest.xml`:

```xml
<application android:name=".MyApp" ...>
```

Options you may want right away:

- `audioOnly = true` for a voice-only app. The camera is never opened and no camera permission is needed.
- `videoUploadsOnCellular = true` if video should upload on mobile data. By default video waits for Wi-Fi; audio uploads on any network.
- `notificationIconRes = R.drawable.your_icon` puts your own small icon on the notification that Android shows during a call. `notificationTitle`, `notificationText` and `notificationChannelName` set its words. Tapping the notification reopens your app.

`configure` throws if the server URL is not `https` or the key is empty, so put your real key in before you run.

About the scope: `join` and `leave` are suspend functions, and they run inside the engine. If the coroutine that called them is cancelled (a screen closed, a ViewModel cleared, a rotation), that coroutine gets the usual `CancellationException`, and the join or the leave still runs to its end. A call is never left half joined or half left. So any scope works. The examples use `callScope` because a scope that is already cancelled launches nothing, and a Leave button must work from any screen at any time. One consequence to remember: a join whose screen has gone still comes up, so let your screens observe `engine.phase` and offer Leave whenever the phase is `Connected`.

## 4. Consent

Every participant must agree before they are recorded, and the API enforces it: `join` takes a `ConsentRecord`.

The direct way is the SDK's own consent screen. Start it for a result:

```kotlin
private val consentLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
    val consent = CrowdPlayConsent.recordFrom(result.resultCode, result.data)   // null when the person backed out
    if (consent != null) app.callScope.launch { app.engine.join("Ada", "demo-room", consent) }
}

// later, when the person taps Join:
consentLauncher.launch(CrowdPlayConsent.intent(this))
```

If you build your own consent screen instead, it must show `CrowdPlayConsent.TEXT` exactly, beside a checkbox that starts unticked, with a link to `CrowdPlayConsent.TERMS_URL`. When the person ticks the box and continues, make the record at that moment. The date is required; it is the time the person agreed:

```kotlin
val consent = ConsentRecord(Date())
```

Never make a `ConsentRecord` without showing the text. It is stored with the recording as evidence that the person agreed.

## 5. Join and leave

`join(displayName, roomCode, consent)` connects the call, publishes the microphone and the camera, and starts recording. Recording starts by itself; there is no record button. Everyone who joins with the same room code through your app lands in the same call.

`join` does not throw when a call fails. Watch `engine.phase`: it goes from `Idle` to `Connecting` to `Connected`, or to `Failed(message)`.

Three rules about joining:

- **Join while the app is on screen and the phone is unlocked.** Android gives the microphone and the camera only to an app on screen. A call joined from the background or behind the lock screen would connect and record silence, so `join` refuses: the phase becomes `Failed` with a message that starts with "the app is not on screen". Once a call has started on screen, it keeps recording in the background and with the screen off.
- **Room codes.** The code is cleaned up first: spaces at the ends are dropped, and every run of characters other than the letters A to Z and a to z, digits, `.`, `_` and `-` becomes one `-`. After that it must hold at least one letter or digit and at most 64 characters. Otherwise the phase becomes `Failed` ("room code is required ..." or "room code is too long ...").
- **Names.** `displayName` is the person's name in the call and names their recording. Two people may use the same name: the one who joins second is recorded under the name plus four characters, so the recordings stay apart. Someone who leaves and joins the same call again from the same phone is recorded as `name2`, then `name3`. That only holds while both are in the call: if a different phone joins with the same name after the first has left, its recording replaces the first one's on the server. Make names unique per person.

### With Compose

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val app = application as MyApp
        setContent {
            MaterialTheme {
                val phase by app.engine.phase.collectAsState()
                if (phase is CallEngine.Phase.Connected) CallScreen(app) else JoinScreen(app, phase)
            }
        }
    }
}

@Composable
fun JoinScreen(app: MyApp, phase: CallEngine.Phase) {
    val context = LocalContext.current
    var name by rememberSaveable { mutableStateOf("") }
    var room by rememberSaveable { mutableStateOf("") }
    var microphoneDenied by rememberSaveable { mutableStateOf(false) }

    val consentLauncher = rememberLauncherForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
        val consent = CrowdPlayConsent.recordFrom(result.resultCode, result.data)
        if (consent != null) app.callScope.launch { app.engine.join(name, room, consent) }
    }
    val permissionLauncher = rememberLauncherForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { granted ->
        microphoneDenied = granted[Manifest.permission.RECORD_AUDIO] != true
        if (!microphoneDenied) consentLauncher.launch(CrowdPlayConsent.intent(context))
    }

    Column(Modifier.fillMaxSize().padding(24.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
        OutlinedTextField(value = name, onValueChange = { name = it }, label = { Text("Your name") })
        OutlinedTextField(value = room, onValueChange = { room = it }, label = { Text("Room code") })
        Button(
            enabled = name.isNotBlank() && room.isNotBlank() && phase !is CallEngine.Phase.Connecting,
            onClick = { permissionLauncher.launch(callPermissions()) },
        ) { Text(if (phase is CallEngine.Phase.Connecting) "Joining" else "Join") }
        if (microphoneDenied) Text("Calls need the microphone. Allow it in the phone's Settings.")
        if (phase is CallEngine.Phase.Failed) Text(phase.message)
    }
}

@Composable
fun CallScreen(app: MyApp) {
    val engine = app.engine
    val room by engine.room.collectAsState()
    val recording by engine.isRecording.collectAsState()
    val recordingError by engine.recordingStartError.collectAsState()
    val noVideo by engine.videoUnavailableReason.collectAsState()
    val muted by engine.isMicMuted.collectAsState()
    val cameraOn by engine.isCameraEnabled.collectAsState()

    // Keep the screen on for the whole call.
    val view = LocalView.current
    DisposableEffect(Unit) {
        view.keepScreenOn = true
        onDispose { view.keepScreenOn = false }
    }

    Column(Modifier.fillMaxSize().padding(16.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
        Text(if (recording) "REC" else "Not recording")
        recordingError?.let { message ->
            Text(message) // non-null: this person is NOT being recorded
            Button(onClick = { app.callScope.launch { engine.retryRecording() } }) { Text("Try recording again") }
        }
        noVideo?.let { Text(it) } // non-null: this call has no video, and why
        room?.let { RemoteTiles(it, Modifier.weight(1f)) }   // step 6
        Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
            Button(onClick = { engine.toggleMute() }) { Text(if (muted) "Unmute" else "Mute") }
            Button(onClick = { engine.toggleCamera() }) { Text(if (cameraOn) "Camera off" else "Camera on") }
            Button(onClick = { app.callScope.launch { engine.leave() } }) { Text("Leave") }
        }
    }
}
```

### With Views

The same screen without Compose, built in code so there is no layout file to keep in step:

```kotlin
class CallActivity : ComponentActivity() {
    private val app get() = application as MyApp
    private lateinit var status: TextView
    private lateinit var remoteVideo: SurfaceViewRenderer
    private var shownTrack: VideoTrack? = null

    private val consentLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { result ->
        val consent = CrowdPlayConsent.recordFrom(result.resultCode, result.data)
        if (consent != null) app.callScope.launch { app.engine.join("Ada", "demo-room", consent) }
    }
    private val permissionLauncher = registerForActivityResult(ActivityResultContracts.RequestMultiplePermissions()) { granted ->
        if (granted[Manifest.permission.RECORD_AUDIO] == true) consentLauncher.launch(CrowdPlayConsent.intent(this))
        else status.text = "Calls need the microphone. Allow it in the phone's Settings."
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        val engine = app.engine
        status = TextView(this)
        val join = Button(this).apply { text = "Join"; setOnClickListener { permissionLauncher.launch(callPermissions()) } }
        val mute = Button(this).apply { text = "Mute"; setOnClickListener { engine.toggleMute() } }
        val camera = Button(this).apply { text = "Camera"; setOnClickListener { engine.toggleCamera() } }
        val leave = Button(this).apply { text = "Leave"; setOnClickListener { app.callScope.launch { engine.leave() } } }
        remoteVideo = SurfaceViewRenderer(this)
        setContentView(LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            for (v in listOf(status, join, mute, camera, leave)) addView(v)
            addView(remoteVideo, LinearLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, 0, 1f))
        })

        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                launch {
                    combine(engine.phase, engine.isRecording, engine.recordingStartError) { phase, recording, error ->
                        when {
                            phase is CallEngine.Phase.Failed -> phase.message
                            error != null -> error
                            recording -> "REC"
                            else -> phase.toString()
                        }
                    }.collect { status.text = it }
                }
                launch { engine.room.collectLatest { room -> if (room != null) showRemoteVideo(room) } }   // step 6
            }
        }
    }
}
```

In both versions the screen only observes the engine. The call lives in the engine: rotating the phone or leaving the screen does not end it. End it with `leave()` when the person taps Leave, and do not call `leave()` from `onStop` or `onDestroy`.

Two more things about leaving:

- `leave()` while a join is still in progress stops that join. The engine returns to `Idle`, not `Failed`.
- If the person swipes the app away from the recents screen during a call, the SDK leaves the call by itself: the recording is closed and uploads.

## 6. Show remote video

Video comes from LiveKit's API, which you reach through `engine.room`. Three things to know:

- `engine.room` holds a new `Room` for every call, and null between calls.
- A renderer must be initialised by the room (`room.initVideoRenderer(view)`) before a track is attached (`track.addRenderer(view)`), and removed and released afterwards.
- A remote person's track arrives a moment after the person does. Observe it; do not read it once.

### With Compose

```kotlin
/** One tile per remote person whose camera is on. The voice AI has no camera and gets no tile. */
@Composable
fun RemoteTiles(room: Room, modifier: Modifier = Modifier) {
    val participants by room::remoteParticipants.flow.collectAsState()
    Column(modifier) {
        for (person in participants.values.filter { !it.isVoiceAgent }) {
            key(person.identity) {
                val publications by person::videoTrackPublications.flow.collectAsState()
                val track = publications.firstOrNull { it.first.source == Track.Source.CAMERA }?.second as? VideoTrack
                if (track != null) VideoTile(room, track, Modifier.weight(1f).fillMaxWidth())
            }
        }
    }
}

/** Draws one LiveKit video track. The renderer is initialised by the room, attached to the track, and released with the tile. */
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

### With Views

Add these two functions to `CallActivity`. They show the first remote person in `remoteVideo`:

```kotlin
/** Runs while [room] is the current call. Ends, and cleans up, when the call ends or the screen stops. */
private suspend fun showRemoteVideo(room: Room) {
    room.initVideoRenderer(remoteVideo)
    try {
        room::remoteParticipants.flow.collectLatest { participants ->
            val person = participants.values.firstOrNull { !it.isVoiceAgent }
            if (person == null) {
                show(null)
            } else {
                person::videoTrackPublications.flow.collect { publications ->
                    show(publications.firstOrNull { it.first.source == Track.Source.CAMERA }?.second as? VideoTrack)
                }
            }
        }
    } finally {
        show(null)
        remoteVideo.release()
    }
}

private fun show(track: VideoTrack?) {
    if (track === shownTrack) return
    shownTrack?.removeRenderer(remoteVideo)
    shownTrack = track
    track?.addRenderer(remoteVideo)
}
```

The imports that are easy to miss, for both versions:

```kotlin
import ai.crowdplay.sdk.isVoiceAgent
import io.livekit.android.renderer.SurfaceViewRenderer   // or TextureViewRenderer
import io.livekit.android.room.Room
import io.livekit.android.room.track.Track
import io.livekit.android.room.track.VideoTrack          // LiveKit's class, not the WebRTC one
import io.livekit.android.util.flow                      // for room::remoteParticipants.flow
```

You write `import io.livekit.android...` lines, but you never add LiveKit to Gradle. The classes come through the SDK.

## 7. Mute and camera

```kotlin
engine.toggleMute()                // or engine.setMicMuted(true)
engine.toggleCamera()              // or engine.setCameraEnabled(false)
```

- Mute applies to the call and to the recording. While muted, the recording holds exact silence.
- A mute set before `join` holds: the call starts muted. Mute changes are applied in the order you make them, and the last one wins.
- The mute state stays with the engine between calls. After a call that ended muted, the next call starts muted unless you call `setMicMuted(false)` first.
- Camera off applies to the call and to the recording. The video file pauses while the camera is off. `toggleCamera` and `setCameraEnabled` work only during a call with video, and every call starts with the camera on.
- Front or back camera: choose before `join` with `engine.setCameraFacing(CallEngine.CameraFacing.BACK)`; the front camera is the default. The choice is fixed from join to leave: during a call `setCameraFacing` and `switchCamera` return `false`.
- Show the current state from `engine.isMicMuted` and `engine.isCameraEnabled`.

Always use these functions. Muting through LiveKit directly would silence the call but not the recording.

## 8. Upload progress

Uploads need no code. Finished pieces upload during the call; the rest goes up after `leave()`, and a background job finishes the upload even if the app is closed or the phone was restarted. Video waits for Wi-Fi unless you set `videoUploadsOnCellular = true`.

A failure that can pass (no network, a server error) is retried for as long as it takes. The wait between tries grows to at most 5 minutes, and a returning network ends the wait.

If you want to show progress, `engine.uploads` is a list with one `UploadProgress` per recording:

```kotlin
@Composable
fun UploadLine(engine: CallEngine) {
    val uploads by engine.uploads.collectAsState()
    val pending = uploads.firstOrNull { !it.isLive && !it.isComplete } ?: return
    Column {
        LinearProgressIndicator(progress = { pending.fraction.toFloat() })
        Text(
            when {
                pending.filesFailed > 0 -> "Some files did not upload"
                pending.videoWaitingForWifi -> "Video is waiting for Wi-Fi"
                else -> "Finishing up: ${pending.filesUploaded} of ${pending.filesTotal} files"
            },
        )
        if (pending.filesFailed > 0) Button(onClick = { engine.retryUploads() }) { Text("Try again") }
    }
}
```

- `isLive` is true while the call that recording belongs to is still on.
- `isComplete` is true when everything is on the server. The entry stays in the list for about two minutes, then drops off.
- `filesFailed` counts files that got a final answer: the server refused them, or the file is missing on the phone. Retrying by itself would not change that, so they wait for `engine.retryUploads()` or the next launch of the app. A file that is only waiting for its next try is not counted here.
- `engine.retryUploads()` tries everything again at once, waiting files included.
- `meetingId` names the session the recording belongs to on the server.

Keep it to one quiet line. Your app is not about uploading.

## 9. Run the doctor

`CrowdPlay.doctor(context)` checks the whole setup without starting a call. Call it once during development and read the lines in Logcat:

```kotlin
lifecycleScope.launch {
    for (check in CrowdPlay.doctor(this@MainActivity)) {
        Log.i("CrowdPlayDoctor", "${if (check.passed) "PASS" else "FAIL"} ${check.id}: ${check.detail}")
    }
}
```

| Check | What it means |
|---|---|
| `platform` | Names the phone. On an emulator it says so: fine for checking the setup, but record on a real phone |
| `configured` | `CrowdPlay.configure` was called |
| `consent_terms` | The Terms of Use inside the SDK are the expected, unmodified document |
| `manifest` | Your merged manifest still declares what a call needs |
| `permissions` | Microphone (and camera, unless `audioOnly`) are granted. On a fresh install this fails until your app has asked, which is normal |
| `notifications` | Android 13 and newer only. The notification permission is granted. When this fails the call still records; the notification is not visible |
| `disk` | At least 8 GiB is free (`requiredFreeDiskBytes`). A call still starts when this fails |
| `server` | The CrowdPlay server answers |
| `appKey` | The server accepts your app key |

Every failing line says how to fix it. Running the doctor on a real phone also ticks the health check on your dashboard.

## 10. Test on a real phone

1. On the phone, turn on Developer options and USB debugging, plug it in, and accept "Allow USB debugging".
2. In Android Studio, pick the phone and press Run.
3. In the app, allow the microphone, the camera and notifications, and accept the consent screen.
4. Join with any room code and talk for about a minute. For a two-person test, install the app on a second phone and join with the same room code.
5. Tap Leave and keep the app open until uploading finishes.
6. Sign in at https://dashboard.crowdplay.ai. Your session appears there. That is the end-to-end proof.

To check alignment yourself, put two phones side by side and clap two or three times at the start of the call and again at the end. Both recordings then share a sound that shows whether the delivered tracks line up, at the start and still at the end.

### Getting good recordings

- **Wear headphones.** On the loudspeaker the other person's voice leaks into your microphone, and the recording is labelled `bleed`. Wired and Bluetooth headphones both work; the phone's own microphone stays the input.
- **Keep the screen on** during a call. The SDK has no window of its own, so your app does it (`FLAG_KEEP_SCREEN_ON`, or `keepScreenOn` in Compose as shown above). If the screen times out and the phone locks, audio keeps recording, but the person cannot see the call, and when the phone wakes to a secured lock screen the system can take the front camera for a few seconds (4.7 seconds measured on a Galaxy A17). The video has a logged gap there, then continues.
- **The background is fine once the call is up.** If the app goes to the background, the SDK's foreground service keeps the recording going. Only the join itself needs the app on screen.
- **Let uploads finish.** They continue after you close the app, but video waits for Wi-Fi.
- **Bit depth depends on the phone.** The audio file is a 24-bit WAV at 48 kHz, but some phones' microphones deliver 16-bit audio inside it. The SDK measures the real depth and writes it into every recording.

## Troubleshooting

**Permission denied.** The examples above do not join when the microphone is denied; they show "Calls need the microphone" instead. If your own code calls `join` without the permission, the phase becomes `Failed("microphone permission is not granted")`. If the person denied the permission twice, Android no longer shows the prompt: send them to the app's page in Settings. A denied camera permission does not fail the join; the call and the recording are audio only.

**"the app is not on screen".** `join` was called while the app was in the background or the phone was locked. Join from a screen the person is looking at.

**"room code is required" or "room code is too long".** After cleaning, the code holds no letter or digit, or more than 64 characters (step 5).

**Key rejected.** The phase becomes `Failed` with a message that starts with "Server returned 401", and the doctor's `appKey` check fails. Copy the key again from https://dashboard.crowdplay.ai and check that `serverUrl` is `https://dashboard.crowdplay.ai`.

**Recording did not start.** The call is up (`Connected`) but `engine.isRecording` is false and `engine.recordingStartError` says why. This person is not being recorded, so show the message and offer a button that calls `engine.retryRecording()`. It tries to start the recording again while the call stays up; afterwards read `isRecording` and `recordingStartError` again. If the message says "Not recording: only ... free", the phone is out of storage and a retry will not help until space is free.

**Storage warning.** `engine.storageWarning` is set when the phone runs low. Below about 2 GB free the SDK stops recording video and keeps the audio; below about 500 MB it stops the recording. The call itself continues. Ask the person to free up space. At 14 Mbps an hour of video is about 6.3 GB until it has uploaded.

**No video.** Read `engine.videoUnavailableReason` first: it is set when the camera permission was not granted, or when the phone could not set up the camera or a video encoder. Then check, in this order: `audioOnly` is not set; the other person's camera is on; your renderer was initialised with `room.initVideoRenderer` for the current room (every call has a new `Room`); `engine.storageWarning` is null.

**Gradle cannot find `com.github.davidliu:audioswitch`.** JitPack is missing from your repositories (step 1).

**Manifest merger fails on `minSdkVersion`.** Your `minSdk` is below 29.

**Duplicate classes that mention `io.livekit` or `livekit.org.webrtc`.** Your app added LiveKit or WebRTC itself. Remove it; the SDK brings the right version.

**"another call is already running in this app".** Your app has made a second `CallEngine`. Keep one, in the `Application` class.

For anything else, run the doctor and read every line. For recording or upload questions it cannot answer, contact CrowdPlay with your room code.
