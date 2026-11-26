# VR ADB Runner

A Quest-targeted Android app for running shell commands — including Oculus
debug `setprop` sequences like your headlock walk-back script — directly from
the headset, without a tethered PC.

## Why this exists (and the one thing you need to know)

On a stock, unrooted Quest, a regular APK runs under its own UID. `setprop
debug.oculus.headlock` requires the `shell` UID (or root). So three modes are
built in:

| Mode | Shell UID? | Needs | What works |
| --- | --- | --- | --- |
| **Local (app UID)** | No | Nothing | `getprop`, `dumpsys`, `ls`, reads |
| **Local + su** | Yes | Rooted device | Everything |
| **TCP ADB** | **Yes** | Wireless debugging paired once | Everything, no root |

**Use TCP ADB mode.** It's the one that makes your headlock script actually
move the view. The app contains a minimal ADB client (RSA keygen, auth
handshake, `shell:` stream) that talks to the headset's own `adbd` on
`127.0.0.1:<port>`.

## Build

**Easiest path — GitHub-only, no local tools:** push this repo to GitHub, the
`Build debug APK` workflow fires on every push, and the APK is downloadable
from the run's Artifacts. Full walkthrough in
[`BUILDING_ON_GITHUB.md`](BUILDING_ON_GITHUB.md).

**Locally**, requires Android Studio (Hedgehog or newer) or standalone
command-line Android build tools:

```bash
cd vr-adb-runner
gradle wrapper --gradle-version 8.9   # one-time
./gradlew :app:assembleDebug
# APK lands at: app/build/outputs/apk/debug/app-debug.apk
```

Install to a Quest:

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The app appears in your Quest library under **Unknown Sources**.

## Using TCP ADB mode on Quest

1. On the Quest: **Settings → System → Developer → Wireless debugging → On**.
2. Tap **Pair device with pairing code**. Note the IP:PORT and pairing port.
3. From any PC on the same network, pair once:
   ```bash
   adb pair <quest-ip>:<pair-port>
   # enter the 6-digit code shown on the Quest
   ```
   You only need to do this once per keypair — but the app has its *own*
   keypair, so you also need to authorize this app. Easiest: the first time
   the app tries to connect, the Quest pops an **Allow USB debugging** dialog
   with the app's key fingerprint. Tap **Always allow** and **OK**.
4. In the app: **Settings → Mode → TCP ADB**. Host `127.0.0.1` (the Quest is
   talking to itself), port = the connect port shown in Wireless debugging.
5. Hit **Run**.

(If the Allow dialog never appears, open **Settings** in the app, copy the
public key shown, and feed it to `adb` from a PC — it goes into
`/data/misc/adb/adb_keys` on the headset.)

## Your headlock script

The built-in preset **"Headlock walk-back (0.5 → 4.5)"** is your original
script, with two real-world fixes:

- Replaced `bc` (not on Quest) with `awk` for the float math.
- The for-loop uses explicit values rather than `seq` (same reason).

Behaviour is identical: `debug.oculus.headlock` on, step `.translation.z`
from -0.5 to -4.5 in 0.5 increments at 100ms intervals, reset, off.

## Project layout

```
vr-adb-runner/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/vradb/runner/
│       │   ├── AdbClient.kt        # minimal ADB protocol client
│       │   ├── AdbKeyPair.kt       # persistent RSA key + adbkey.pub encoding
│       │   ├── LocalShellRunner.kt # Runtime.exec path
│       │   ├── MainActivity.kt
│       │   ├── Preset.kt           # built-in + user presets
│       │   └── PresetStore.kt
│       └── res/…
├── build.gradle.kts
├── gradle.properties
├── settings.gradle.kts
└── gradle/wrapper/gradle-wrapper.properties
```

## Why no `gradlew` or wrapper jar

Android Studio will generate those on first open (or run `gradle wrapper
--gradle-version 8.9` in the project root). Keeping the shipped tree
jar-free avoids a committed binary.
