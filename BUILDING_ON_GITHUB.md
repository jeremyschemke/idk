# Building the APK with only GitHub

You do not need Android Studio, the Android SDK, or any Java toolchain on your
machine. GitHub's Ubuntu runners have everything pre-installed.

There are two workflows in `.github/workflows/`:

- **`build-debug.yml`** — runs on every push and PR. Produces an unsigned
  debug APK as a workflow artifact. Installable with
  `adb install -r app-debug.apk`. Signed with Android's debug key, which is
  fine for sideloading to your own Quest.
- **`release.yml`** — runs on tags matching `v*` (e.g. `v1.0.0`). Produces a
  signed release APK and attaches it to a GitHub Release.

## The zero-config flow

1. Create a new repo on GitHub, name it whatever you want.
2. Upload the contents of `vr-adb-runner/` into it (drag-and-drop in the web
   UI works, or push from the command line).
3. On any push, the **Build debug APK** workflow runs. When it finishes:
   - **Actions tab → latest run → Artifacts → `vr-adb-runner-debug`**
   - Download, unzip, you have `app-debug.apk`.
4. `adb install -r app-debug.apk` to your Quest, done.

That's it. You never touched a local build tool.

## Cutting a signed Release (optional, do once)

The release workflow accepts a keystore via four repo secrets. You can
generate the keystore once with `keytool` on any machine that has a JDK —
including a one-shot GitHub Codespace if you want to stay in-browser:

```bash
keytool -genkeypair -v \
  -keystore release.keystore \
  -alias vr-adb-runner \
  -keyalg RSA -keysize 2048 -validity 10000
# Pick a strong store password AND a strong key password. You can use the same one twice.
```

Then base64-encode the keystore so it can live in a GitHub Secret:

```bash
base64 -w0 release.keystore > release.keystore.b64
# macOS: base64 -i release.keystore -o release.keystore.b64
```

In your repo: **Settings → Secrets and variables → Actions → New repository secret**
and add four secrets:

| Name                  | Value                                             |
| --------------------- | ------------------------------------------------- |
| `KEYSTORE_B64`        | Contents of `release.keystore.b64`                |
| `KEYSTORE_PASSWORD`   | The keystore (store) password you chose           |
| `KEY_ALIAS`           | `vr-adb-runner` (or whatever alias you used)      |
| `KEY_PASSWORD`        | The key password you chose                        |

Now tag and push:

```bash
git tag v1.0.0
git push origin v1.0.0
```

The **Release signed APK** workflow fires, builds a signed APK, and creates a
GitHub Release at `v1.0.0` with the APK attached. Download it from the
Releases page.

**If you skip the keystore setup**, tagging still works — the workflow falls
back to building the debug APK, attaches it to the Release, and prints a
warning. You get an installable APK either way.

## Triggering a build manually

Both workflows have `workflow_dispatch` enabled. Go to **Actions → the
workflow → Run workflow** to kick one off without pushing anything.

## How long builds take

First run on a fresh repo: ~4–6 minutes (dependency downloads dominate).
Subsequent runs with Gradle cache warm: ~90 seconds. The `setup-gradle` action
automatically caches `~/.gradle/caches` keyed on the lockfile contents.

## What about the Gradle wrapper?

This project intentionally does **not** ship a `gradlew`/`gradle-wrapper.jar`.
The CI uses `gradle/actions/setup-gradle@v4` which provides Gradle fresh. If
you also want to build locally outside Android Studio, run once in the
project root:

```bash
gradle wrapper --gradle-version 8.9
```

Android Studio will do this automatically the first time you open the project.
