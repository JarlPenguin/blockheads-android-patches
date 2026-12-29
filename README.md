# Patch The Blockheads APK for modern Android devices

<a href="https://madebyhuman.iamjarl.com"><img src="https://madebyhuman.iamjarl.com/badges/co-created-black.svg" alt="Co-created with AI" width="180"></a>

These patches were designed mostly with the help of LLMs for v1.7.5 and were tested on the following devices:

* Motorola Moto G5S Plus running Android 8.1 (32-bit, stock)
* Samsung Galaxy S23+ running Android 16 (32+64-bit, stock)
* Samsung Galaxy Tab S9 running Android 16 (32+64-bit, stock)
* Xiaomi Poco X3 NFC running Android 16 (32+64-bit, custom ROM)

Keep in mind that The Blockheads is a 32-bit app. Some newer Android devices (such as Pixel 7 and newer, Galaxy S24 and newer, among others) no longer support 32-bit apps at all. On those devices, you may need either an Android emulator/virtual machine capable of running 32-bit apps (one known option is [VPhoneOS](https://play.google.com/store/apps/details?id=com.yoyo.snake.rush)) or a custom ROM that restores 32-bit app support. Use third-party ROMs and emulators at your own risk.

## List of patches and what they do

### `adaptive-icon.patch`
* Adds support for adaptive icons

### `audio-fix.patch`
* Fixes music not resuming after backgrounding
* Fixes main menu music not looping
* Fixes music never starting when the game is launched while another app is playing audio

### `audio-record-keep-saves.patch`
* Allows the game's audio to be captured when screen recording
* Allows players to retain game data when uninstalling the game

### `background-freeze-fix.patch`
* Fixes freezes when suspending and resuming the game, opening WebView pages and the photo picker

### `bump-target-sdk.patch`
* Removes warning about the game being built for an older version of Android

### `display-fix.patch`
* Fixes UI scaling on tablets, which now use the iPad layout
* Splash screen is now selected dynamically based on the device's type, resolution and orientation
* Allows the game to natively launch in landscape mode
* Fixes crashes when rotating on some devices
* Fixes a brief rotation to right-landscape at startup when auto-rotation is enabled
* Fixes tilt controls when auto-rotation is disabled
* Fixes tilt controls when the device is lying flat at launch
* Fixes multi-window mode breaking the UI
* Fixes various scenarios breaking the orientation of the game's native dialog boxes

### `join-link-fix.patch`
* Fixes join links (`blockheads://` and `theblockheads.net/join.php`) not working

### `lan-host-fix.patch`
* Enables LAN hosting on Android
* Enables searching for and joining hosted LAN worlds

If LAN hosting or discovery stops working, fully close and reopen the game.

### `mail-invite-fix.patch`
* Fixes join links being cut off when shared by e-mail
* Fixes a typo in the resulting e-mail body

### `permissions-fix.patch`
* Fixes the storage permission request never being shown on Android 7.1 and later

### `privacy-popup-cleanup.patch`
* Prevents the "Privacy Setting Changed" dialog from appearing where uncalled for

### `sfx-exit-fix.patch`
* Fixes rain, wind, jetpack, cricket, bird, and other sound effects continuing over the main menu after leaving a world

### `sign-fix.patch`
* Allows lowercase text on signs
* Centers text in the sign editor
* Adjusts sign editor padding and line wrapping behavior to match iOS

### `webview-rescue.patch`
* Prevents the game from crashing when the WebView crashes

### `welcome-fix.patch`
* Fixes newlines and non-ASCII characters being deleted from welcome messages

### `world-selection-fix.patch`
* Fixes the main menu resetting to the most recently played world whenever the game is suspended and resumed

---

## How to apply the patches

### Keeping your existing worlds

**If you're installing the game from scratch, skip this section.**

**Uninstalling the game deletes your worlds.** The patched APK is signed with a different key than the Play Store/Noodlecake builds, so it can't be installed over an existing installation. You'll need to uninstall the old version first, which also removes its save data.

The easiest way to keep your worlds is to back them up and patch the backup directly on your Android device. This requires [Shizuku](https://shizuku.rikka.app) and [Termux](https://termux.dev). If you've ever set a backup password under Developer options, unset it temporarily.

1. Install Termux from [GitHub](https://github.com/termux/termux-app/releases/latest) or [F-Droid](https://f-droid.org/en/packages/com.termux), not the Play Store. The Play Store version may not work in this case.

2. Open Termux once and let it finish installing its bootstrap packages.

3. Exit Termux and install Shizuku.

4. Follow [Shizuku's setup guide](https://shizuku.rikka.app/guide/setup).

5. In Shizuku, open **Use Shizuku in terminal apps** → **Export files**. From the folder picker, open the hamburger menu, choose **Termux**, and tap **Use this folder**. This exports `rish` and `rish_shizuku.dex` into Termux's home directory.

6. Open Termux and run:
   ```sh
   sh rish -c "echo"
   ```
   Grant access when Shizuku prompts you, then install the required packages:
   ```sh
   pkg install curl openjdk-25 python coreutils
   ```

7. Give Termux access to shared storage so the backup is saved somewhere accessible from a file manager:
   ```sh
   termux-setup-storage
   ```

8. Download and run the backup script:
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/JarlPenguin/blockheads-android-patches/main/patch-backup-shizuku.sh
   bash patch-backup-shizuku.sh
   ```

   Follow the instructions printed by the script. It will create a backup of your existing worlds and patch it so it can be restored onto the patched version of the game.

   **Install the patched APK before restoring the backup.** The script will print the exact `bu restore` command to use. Restoring before the patched APK is installed won't work.

#### Using a computer instead

If you'd rather make the backup from a computer, there is also a PC method using ADB. On Linux or WSL (make sure to [properly set up ADB on it](https://stackoverflow.com/questions/60166965/adb-device-list-empty-using-wsl2)), you can use the repository's `patch-backup.sh` script instead of the Shizuku/Termux method above. Restore with `adb restore` after installing the patched APK - the script prints the exact command when it finishes.

### Prebuilt APK

Prebuilt patched APKs are available [here](https://github.com/JarlPenguin/blockheads-android-patches/releases).

After installing, follow the [post-install step](#after-installing).

### All-in-one script

**Requirements:** Linux (x86-64, WSL is recommended for Windows users), Java 8 or newer, `git`, and `curl`. Everything else is downloaded into a temporary directory and removed afterwards.

1. Grab the 1.7.5 APK from [APKMirror](https://www.apkmirror.com/apk/noodlecake-studios-inc/the-blockheads/the-blockheads-1-7-5-release/the-blockheads-1-7-5-android-apk-download/) or any other reputable source. Other versions are untested and the patches aren't guaranteed to apply cleanly against them.

2. Clone the repository and run the script:
   ```sh
   git clone https://github.com/JarlPenguin/blockheads-android-patches --depth 1 && cd blockheads-android-patches
   ./patch-apk.sh <path/to/1.7.5.apk>
   ```

   The signed APK is written to `signed-patched-bh.apk` next to the script.

3. Uninstall the existing copy and install the patched build. You can do this either by copying the APK over to your device and installing it there or by using ADB (don't forget to pair and connect if you're doing this wirelessly!):
   ```sh
   adb uninstall com.noodlecake.blockheads # skip if you don't have it installed
   adb install signed-patched-bh.apk
   ```

   After installing, follow the [post-install step](#after-installing).

### Patch the APK manually

**Requirements:** Linux (x86-64, WSL is recommended for Windows users), [apktool](https://apktool.org) 2.9+, Java (8 or newer), `git`, and `zipalign` + `apksigner` from Android SDK build-tools 30.0.0 or newer.

1. Grab the 1.7.5 APK from [APKMirror](https://www.apkmirror.com/apk/noodlecake-studios-inc/the-blockheads/the-blockheads-1-7-5-release/the-blockheads-1-7-5-android-apk-download/) or any other reputable source. Other versions are untested and the patches aren't guaranteed to apply cleanly against them.

2. Decompile the APK:
   ```sh
   apktool d <path/to/1.7.5.apk> -o blockheads
   ```

3. Download the patches you need and apply them from inside the decompiled tree:
   ```sh
   cd blockheads
   git apply <path/to/all-in-one.patch>
   ```

   Use `all-in-one.patch` unless you have a reason not to. Most of the individual patches touch `smali/com/apportable/activity/BackgroundLibraryLoader$1.smali`, so applying more than one of them in sequence will conflict - the second patch sees context lines the first one already changed and `git apply` refuses it.

   If you do want a subset, expect to resolve conflicts by hand:
   ```sh
   git apply --check <path/to/patch>              # dry run, reports conflicts
   git apply --3way --reject <path/to/patch>      # apply what fits
   ```

   `--3way` leaves conflict markers where it can't merge, `--reject` writes failed hunks to `.rej` files next to their targets. Resolve both before rebuilding, otherwise leftovers will fail step 5.

   `git apply` works fine outside a git repository. If `all-in-one.patch` fails, check you're on 1.7.5 and starting from a freshly decompiled tree.

4. Download the native libraries you need and copy them into `lib/armeabi-v7a/`. Most patches ship libraries, and `all-in-one.patch` needs all of them:
   ```sh
   cp <path/to/patches>/*/libs/armeabi-v7a/* lib/armeabi-v7a/
   ```

   If you applied a subset in step 3, download and copy only from the patch directories you actually used:
   ```sh
   cp <path/to/patches>/<patch-name>/libs/armeabi-v7a/* lib/armeabi-v7a/
   ```

   Skipping this step will most likely produce an APK that builds and installs fine but crashes on launch.

5. Rebuild:
   ```sh
   cd .. && apktool b blockheads -o unaligned-bh.apk
   ```

6. Align the APK. This must be done before signing - `apksigner` will not align for you, and Android rejects a signed-then-aligned APK:
   ```sh
   zipalign -p -f 4 unaligned-bh.apk patched-bh.apk
   ```

7. Get a signing key. Either use your own, or clone the AOSP test keys - a sparse checkout avoids pulling the entire `platform/build` repository:
   ```sh
   git clone --filter=blob:none --sparse --depth 1 -b main \
     https://android.googlesource.com/platform/build
   git -C build sparse-checkout set target/product/security
   ```
   The AOSP test key is public, so anyone can build an update that installs over yours. If you aren't comfortable with that, generate your own keys and use them - that is not covered in this guide, however.

8. Sign and verify:
   ```sh
   apksigner sign \
     --key build/target/product/security/testkey.pk8 \
     --cert build/target/product/security/testkey.x509.pem \
     --out signed-patched-bh.apk \
     patched-bh.apk
   apksigner verify --print-certs signed-patched-bh.apk
   ```

9. Uninstall the existing copy and install the patched build. You can do this either by copying the APK over to your device and installing it there or by using ADB (don't forget to pair and connect if you're doing this wirelessly!):
   ```sh
   adb uninstall com.noodlecake.blockheads # skip if you don't have it installed
   adb install signed-patched-bh.apk
   ```

   After installing, follow the [post-install step](#after-installing).

### After installing

Open **Settings** → **Apps** → **The Blockheads** → **Battery** and set background battery usage to **Unrestricted**. The exact menu names vary by device.

This allows the game loop to continue running in the background in certain cases, such as when using the photo picker. The game loop is responsible for keeping the player connected to a server.

Enjoy!

---

## Disclaimer

Because applying these patches requires recompiling and signing the APK with a custom key, Google Play Games login will no longer work.

---

## Technical details

<details>
<summary><code>adaptive-icon.patch</code></summary>

* Adds a copy of `res/drawable/icon.png` with transparent padding, located at `res/drawable/icon_adaptive.png`.
* Adds `res/drawable-anydpi-v26/icon.xml` to enable adaptive icon support.
</details>

<details>
<summary><code>audio-fix.patch</code></summary>

Includes a native library (`libaudiofix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude and Codex:**
> `-[MJSoundManager restartMusicAfterActiveEvent:]` - the music restart call made by `-[GameView didBecomeActive]` - is an empty stub. The game has an audio-session interruption recovery path: `reinitialize` registers for `AVAudioSessionInterruptionNotification`, `handleInterruption:` forwards interruption-end notifications to `interuptionEnded`, and that method calls `attemptToReinitializeAudio`, which retries `reinitialize` if necessary. However, the Android investigation found that `-[AndroidAudioManager audioFocusChange:]` never fires and its delegate is nil, so the expected recovery events do not reach the game. Normal background teardown destroys the music player, leaving nothing to restart playback.
>
> A separate ordering defect affects server-connected clients. Java's audio suspension completes before `-[GameView didEnterBackground]` runs the client disconnect and full world-exit logic. That exit requests menu music and creates a new player after the suspension sweep has finished. The measured sequence ran on the same thread and required neither a fade nor a pending position restore: the newly created menu player simply started playing while the app was backgrounded.

* Fills in the empty `restartMusicAfterActiveEvent:` with a call to the game's own `playMP3IfSafe:withTimeOffset:`, using the retained track path and the position captured at teardown. Routing through the game's own loader keeps the new `AVAudioPlayer` under `MJSoundManager` ownership, so the in-game music volume slider continues to affect it.
* Captures playback position in `-[AVAudioPlayer stop]`, observed approximately 1 ms before `dealloc` on the same player during suspend. This captures the position while playback is still readable: `currentTime` returns the cached seek target when `_platform_isPlaying:` is false. The playback-state check also avoids issuing a restore for a track that has already ended naturally.
* Excludes teardown during a track replacement from position restoration, using `MJSoundManager.fadingOut` and a depth counter around `loadMP3IfSafe:withTimeOffset:`. A game-initiated load also discards a pending position snapshot, since the game has selected what should play next.
* Clears `MJSoundManager.mp3Player` when the managed player reaches the hooked `dealloc`, before chaining to the original implementation. The game's `stopMP3Playback` and loader already clear that ivar during their own cleanup, but player destruction through another path can otherwise leave it dangling. Clearing it protects later accesses from methods such as `setMusicVolume`, `isPlayingMP3`, `currentMP3time`, and `setLoopMP3s:`.
* Tracks background state through `-[GameView didEnterBackground]` and `-[GameView didBecomeActive]`. While backgrounded, game-initiated `playMP3IfSafe:withTimeOffset:` and `loadMP3IfSafe:withTimeOffset:` calls retain the latest requested path and offset without invoking the original methods. Each deferred request supersedes the previous request and discards any stale position snapshot.
* On resume, `restartMusicAfterActiveEvent:` replays the deferred request through the game's own playback method before considering ordinary position restoration. This makes menu music take precedence after a disconnect-triggered world exit. A newer foreground request supersedes the deferred one. Retained-request ownership is protected by a mutex, and replay uses the existing restore-depth guard. The addition introduces no explicit stop or fade cancellation and requires no additional smali changes.
* Replaces `-[MJSoundManager safeToPlayMP3s]` with unconditional true. The original method allows music only when `otherAudioWasPaying` is zero; `reinitialize` samples that flag from `isOtherAudioPlaying`. With interruption recovery not reaching the game on Android, launching while another app plays audio can leave music blocked. The normal non-recording session category is `Ambient`, and the user's music volume setting remains effective.
* Treats any nonzero loop count as infinite in Java's `AudioPlayer.setNumberOfLoops`, which previously mapped only `-1` to `setLooping(true)`. The game's loader and `setLoopMP3s:` request `999` for looping tracks and `0` otherwise, so the original mapping made looping tracks play once. The replacement maps those requests to the looping behavior available through `MediaPlayer.setLooping(boolean)`.

**Known limitations:** see [issue #1](https://github.com/JarlPenguin/blockheads-android-patches/issues/1).
</details>

<details>
<summary><code>audio-record-keep-saves.patch</code></summary>

* Sets `allowAudioPlaybackCapture` and `hasFragileUserData` to true.
</details>

<details>
<summary><code>background-freeze-fix.patch</code></summary>

Includes a native library (`libpaintmixfix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude:**
> Apportable runs the Objective-C main runloop on a dedicated `MainThread` and creates its views there, so that thread's Looper is the one `ViewRootImpl` posts to. On pause, `MainThread` blocks in `GLSurfaceView.readySurface()` waiting on `mLock` for a surface change only the UI thread can deliver, while the UI thread blocks in `Activity.performStop()` → `WindowManagerGlobal.setStoppedState()` → `Handler.runWithScissors()` waiting for `MainThread`'s Looper to dispatch. Neither can proceed and Android raises an ANR after 5 seconds.
>
> The same transition causes a second, unrelated failure. Tearing down the EGL surface unbinds the context (`eglMakeCurrent` with `EGL_NO_SURFACE`), and the game constructs `PaintMixUI` in response to the picked image, so `-[PaintMixUI setWorkbench:blockhead:craftableItemObject:]` runs `loadResources` and `updateMix` while `eglGetCurrentContext()` is `EGL_NO_CONTEXT`. `glGenTextures` silently yields 0, and neither `CPTexture2D` initialiser checks it, so the panel keeps texture objects with dead GL names for the rest of the session. The context recovers on its own about half a second later, but nothing rebuilds the textures. `itemsTexture` is unaffected because `Items.png` is a cache hit from world load.

* Bounds the `mLock` wait in `readySurface()` to 16 ms, breaking the lock cycle; the tick action re-runs on the next tick.
* Guards the `onSurfaceChanged` dispatch in `readySurface()` on non-zero dimensions. When the EGL surface is created with no size change pending, the size branch is skipped but `z` keeps its initialiser, so the renderer is handed `onSurfaceChanged(gl, 0, 0)` - a zero viewport it does not recover from until the next real size event.
* Bounds the waits in `surfaceCreated()` and `surfaceDestroyed()` to 250 ms, preserving the surface handshake while capping UI-thread exposure.
* Removes the `SDK_INT >= 19` `MainThread.getThread().interrupt()` call in `VerdeActivity.onPause()`. `MessageQueue.next()` retries on `EINTR` and never checks the Java interrupt flag, so it never woke `MainThread` and only left the flag set for later blocking calls to trip over.
* Removes the re-interrupt handlers in the `InterruptedException` catch blocks of `surfaceCreated()` / `surfaceDestroyed()`.
* `libpaintmixfix.so` swizzles `-[PaintMixUI render:translation:pinchScale:]` to repair any texture with a GL name of 0 once a context is current: file-backed textures are reloaded via `-[CPTexture2D updateForChangeToTexturePack]`, and the two painting textures, which have no `basePath`, are rebuilt via `-[PaintMixUI updateMix]`. `-[PaintMixUI setWorkbench:blockhead:craftableItemObject:]` is also swizzled to clear the repair latch when a new photo is picked, so a second pick in the same session is covered.

_Note: The texture repair happens after the fact rather than preventing creation in a contextless window; avoiding that would require changes beyond swizzling. The in-world easel (`Workbench.paintingTexture`) uses the same construction pattern but did not reproduce in testing and is left alone._
</details>

<details>
<summary><code>bump-target-sdk.patch</code></summary>

* Bumps target SDK of the game to 28.
* Sets `usesCleartextTraffic` to true.
</details>

<details>
<summary><code>display-fix.patch</code></summary>

Includes two native libraries (`libdpifix.so`, `librotationfix.so`) that swizzle Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude and Codex:**
> **Screen profile.** Three defects stack. `-[UIDevice userInterfaceIdiom]` resolves through a `dispatch_once` block to `getenv("TABLET")`, which nothing in the APK ever sets - so every device reports `UIUserInterfaceIdiomPhone`, and that accessor gates UIKit's whole `~ipad` resource resolver, leaving the shipped iPad nib and launch images unreachable. `-[UIScreen preferredMode]` requests `emulatedMode:12`, which computes `scale = VerdePluginNativeWidth() / 600.0` - a constant unrelated to density. That mode survives ~120 ms before `main` calls `setCurrentMode:` with `emulatedMode:11`, which snaps the device to a fixed iOS profile by aspect ratio and pixel thresholds; both classes can be the live instance, hence both are overridden. Since `bounds` is `currentMode.size / scale` and `PIXEL_SCALE` caches `UIScreen.scale` in `-[EAGLView initWithCoder:]`, one bad mode poisons layout, framebuffer sizing and touch mapping together - a 2560×1600 tablet landed on a 414×736 @3.0 iPhone 6 Plus profile. Correcting geometry alone isn't enough: `MainMenuUI` and the `render:translation:pinchScale:` family branch on a literal `415.0`-point width, so a large phone crosses the line and gets tablet layout.
>
> **Orientation.** Apportable's dialog hierarchy belongs to a dedicated `MainThread`, while Android delivers activity config changes on `main`, so rotation reaches `ViewRootImpl.checkThread` and throws `CalledFromWrongThreadException` - device-independent in mechanism, but only observed on One UI. Separately, `-[EvolutionViewController shouldAutorotate]` returns `NO` under Android's rotation lock, gating `-[UIDevice _setOrientation:changed:]` - the engine's normal route to `_platform_setOrientation:`, through which post-launch writes of the global behind `statusBarOrientation` pass. `-[World acceleration:]` reads that global every sample, swaps X and Y for portrait orientations 1 and 2 before calibration, then applies orientation-dependent signs: the vertical component is inverted for 2 and 4, and the horizontal component for 1 and 4. An absent or stale orientation therefore selects the wrong tilt frame. The value can't simply be replaced globally: the layout path reads it too, and changing it reconfigures the render surface for a window that never rotated. Third, `OrientationEventListener` reports `ORIENTATION_UNKNOWN` when the device is flat and `SplashScreen$1` filters it, so a flat launch never corrects the engine's hardcoded startup `_setOrientation:4` and never pins the activity - the window follows the device while the game doesn't.
>
> **Sensor coordinate frame.** Three separate natural-orientation classifiers confuse window shape with hardware orientation. `MotionManager` chooses its accelerometer axis mapping from `Configuration.orientation` and display rotation; `SplashScreen` independently uses the same rule for its sensor-angle adjustment. In `libBridgeKit.so`, `Java_com_apportable_ui_Device_nativeOnOrientationChanged` initializes another copy on the first sensor callback whose angle is not `-1`, then retains it for the process lifetime. In multi-window, the configuration describes the pane, so either mismatch - portrait device with landscape window, or landscape device with portrait window - can invert the classification. In `MotionManager`, this swaps the sensor axes even when `World` receives the correct orientation. In BridgeKit, it selects the wrong 90-degree adjustment, producing a persistent quarter-turn offset that survives fullscreen entry and enabling auto-rotation. Entering a world and enabling tilt can expose the initialization timing, but neither operation is inherently required to create the bad cache.
>
> **Multi-window.** `_applyMode` pushes `currentMode.size` to `SurfaceHolder.setFixedSize`, so SurfaceFlinger stretches a fixed buffer over the pane rather than relaying out. Nothing tells the engine the window changed - `AndroidConfigurationChanged`, `nativeOnSurfaceChanged` and `GLSurfaceRenderer.surfaceChanged` all cross JNI carrying no dimensions. The transpose in `_applyMode` keys on `-[UIDevice orientation]`, which describes the device, not the pane. The separate global behind `statusBarOrientation`, which `BlockAlertView` uses when constructing the game's dialogs, also assumes an interface aligned with the display. A pane can change between portrait and landscape without any display rotation, leaving both geometry and dialogs on the wrong axis. The engine also saves `_platform_getOrientation` on `WillResignActive` and replays it through `_platform_setOrientation:` on `WillEnterForeground`, bypassing `_setOrientation:changed:`. Entering a split or freeform window can change the pane's axis during that lifecycle transition, so the replay restores a stale value. Leaving multi-window requires the display orientation to be restored after the fullscreen dimensions are applied, through a path that rotation lock cannot veto.
>
> **One UI specifics.** On three transitions - dragging the divider to exit a split, entering freeform from recents, and rotating while backgrounded - the window is displayed while the activity remains stopped: `onConfigurationChanged` arrives with no `onStart`, no traversal runs, and the hierarchy keeps pre-transition bounds indefinitely. Layout nudges do not supply the missing activity start transition, which is why `requestLayout`, `setAttributes`, system-UI toggles, `SurfaceView` visibility toggles and `moveTaskToFront` all fail; only a genuine stop/start recovers it. Separately, there are two Android windows: the GL `SurfaceView` is attached to `VerdeActivity.rootOfAllEvil` under the activity's `BASE_APPLICATION` window, while Apportable's Java window hierarchy lives in a transparent `Window$WindowDialog`, held in `Window.sKeyWindowDialog` and owned by `MainThread`. Swapping panes can leave the dialog requesting the old height while the activity decor retains its measured size, producing a 94 px black strip with touches offset to match. Refreshing the dialog's own window attributes recovers it even though the GL surface belongs to the activity.
>
> **Freeform repositioning.** On a Galaxy S23+ running Android 16, consecutive position-only freeform moves caused seconds of lag and delayed window-control actions. The activity and GL-view screen coordinates followed each move, but the dialog decor stayed at an earlier position; window and buffer dimensions were unchanged. WindowManager caught the dialog in `DRAW_PENDING` with `mSyncState=1` (waiting for drawing), while the activity's sync state was `2` (ready). A stalled dialog draw/synchronization path is the best-supported explanation: posting an invalidation to that decor restored prompt movement and window-control actions. During the failure, a partial shade pull could make an already-requested Minimize action finally execute; reopening could leave Android's `SnapshotStartingWindow` displayed while the base window had `NO_SURFACE` and the app's stopped flag remained set despite ActivityManager reporting `RESUMED`. Fixing the redraw delay eliminated this reproduction.

**Screen profile**

* Overrides `-[UIScreenMode scale]` and `size`, and the same pair on `UINativeScreenMode`, which declares its own. Both are plain ivar reads, so the parent implementation remains a valid fallback. `bounds`, `PIXEL_SCALE`, `EAGLView.framebufferWidth`/`Height` and `World.tapViewport` all derive from these two and stay consistent.
* Scale is `shortEdgePixels / shortEdgeDp`, both from `Display.getRealMetrics()` and exported via `LibraryLoader.setenv`. The display, not the window, is the reference, so launching into a split doesn't skew the session. This maps the screen's Android density into the engine's point coordinate system rather than selecting a fixed iOS device profile: a Tab S9 resolves to 753×1205 points.
* Reports size portrait-canonically. iOS fixes `UIScreen` to portrait and rotates the window above it; reporting live orientation produced a doubly-rotated, clipped landscape layout.
* Caps phones at 414 points so a device that would cross the internal `415.0` threshold binds to the largest phone layout the game can render. Smaller phones are untouched.
* Computes geometry lazily on first accessor call - `VerdePluginNativeWidth`/`Height` return zero until the GL surface exists. Latches on first success; the scale is never recomputed, since a mid-session change would desync touch mapping from rendering.
* Sets `TABLET` from `shortEdgeDp >= 600`, before `LibraryLoader.init()` and therefore before the `dispatch_once` reads it.
* Replaces `SplashScreen.getSplashScreen`, a short-circuit chain that tested `Default-568h@2x.png` first and so never reached any other candidate. Selection is now by idiom, scale and orientation, aspect-first within each column. Landscape borrows the iPad art on every device: iOS shipped no landscape iPhone launch image, so there's no upstream behaviour to match.
* Factors the letterbox draw into `applyLetterbox` and re-runs it from `reselect()`, hooked to `onConfigurationChanged`, so a rotation during the splash doesn't keep the launch-orientation image. No-op when the pick is unchanged, and wrapped so failure leaves the existing splash.

**Orientation**

* Catches `CalledFromWrongThreadException` on a nested `Looper.loop()`, keyed to the exact class, `checkThread` as frame 0, and an `ActivityThread.handleActivityConfigurationChanged*` frame, rate-limited to 8 per 2000 ms. `checkThread` is the first statement in `requestLayout`, so the intercepted layout request has not yet mutated the hierarchy.
* Substitutes the display-derived orientation for the engine's hardcoded startup `_setOrientation:4` at `-[UIDevice _setOrientation:changed:]` - upstream of the platform orientation update, Java rotation request and `_applyMode`. One-shot, so later rotation requests pass through untouched. Multi-window layout follows the measured pane.
* Limits `SplashScreen$1` to one orientation dispatch while the splash is up.
* Substitutes the display's orientation for `statusBarOrientation`, but only inside `-[World acceleration:]`, scoped by a thread-local depth counter. Fires when the real value is absent or disagrees on axis; agreement leaves it alone, preserving the engine's handedness. Layout and dialog callers continue to read the actual interface orientation.
* Derives display orientation from `Display.getRotation()` cross-checked against `getRealMetrics()`, latching natural orientation on the first consistent reading. `Configuration.orientation` is not used for that hardware classification: it describes the window in multi-window.
* Corrects `MotionManager.isLandscapeDevice` after the stock constructor classification, using `(widthPixels > heightPixels) XOR (rotation & 1)` from real display metrics and the display's quarter-turn rotation index. This selects the correct accelerometer mapping independently of pane shape and auto-rotation state. Both `World.motionUpdatePingAccelerometer` and `World.motionUpdatePingDeviceMotion` obtain their vectors through `CMMotionManager` and forward them to `acceleration:` without another axis remap, so the legacy `com.apportable.Accelerometer` path does not need modification for these controls.
* Adds `Device.naturalLandscape(Context)`, using the same real-display calculation. `Device` stores the result before creating its orientation listener, and `SplashScreen.show()` uses it to replace its own window-derived flag before the splash listener runs.
* Routes `Device` sensor events through `nativeOnOrientationChangedFixed`, implemented in `librotationfix.so`, instead of BridgeKit's incorrectly cached classifier when the hardware flag is known. The callback subtracts 90 degrees only for naturally landscape hardware, preserves BridgeKit's original angle bands and boundary ties, and keeps `-1` as unknown orientation. It sends the same `-[UIDevice _setOrientation:]` selector, preserving the event queue, supported-orientation checks, controller vetoes, notifications and cache updates. The exact method encoding is checked before dispatch; an unavailable native callback or rejected call site falls back to the original BridgeKit callback.
* Re-drives layout once usable window geometry exists. The engine builds its UI while the window is still 0x0 and `keyWindow` is nil, so containers sized off `UIScreen.bounds` get portrait-canonical frames - on a landscape launch the game's own dialogs render anchored bottom-left with a partial dim overlay. `relayout()` runs ~250 ms later but only fixes the `UIWindow` and root view. The kick normally calls the original `_platform_setOrientation:` implementation directly: `_setOrientation:changed:` can be vetoed under rotation lock and early-outs when the requested value matches `UIDevice._orientation`. The direct call skips both; the ivar is written explicitly to keep `UIDevice.orientation` consistent. Deferred until `relayout()` succeeds, with a retry dispatched from the settle check.
* Removes `screenOrientation="portrait"` from `VerdeActivity`; adds `screenOrientation="behind"` and `screenSize` to `BlockheadsWebView`. `behind` inherits the game's current orientation rather than the device's rotation lock. `screenSize` is defensive - the activity declares `orientation` but not `screenSize` in `configChanges`, which at `targetSdk` 27 should mean rotation recreates it, and observably doesn't.

**Multi-window**

* Adds `WindowState`, a shared Java pump owning display orientation, rotation-lock state, multi-window state and the rotation-to-`UIInterfaceOrientation` mapping. Both libraries consume it, with guarded native calls. The geometry hooks operate independently; the direct layout kick resolves `rotationfixKickLayout` and `rotationfixSetWindowOrientation` from `librotationfix.so`.
* Pushes window pixels on every layout pass, then re-pins via `_applyMode` and sets the `UIWindow` frame explicitly. `setCurrentMode:` is not used: `UIScreenMode` has no `isEqual:`, so its guard is pointer identity. The frame takes the window-shaped rect, since nothing here performs UIKit's window rotation.
* Measures from the raw decor view in fullscreen and subtracts `getInsets(systemBars())` only in multi-window. The window's `0x1706` flags lay the decor out as if the bars were hidden, so the fullscreen subtraction was always redundant - and it fired spuriously when the IME transition changed the reported nav-bar inset, shifting the UI scale by 23 points.
* Overrides `-[UIDevice orientation]` to answer from the pane's shape in multi-window and the display otherwise. Deriving from the window in fullscreen oscillates.
* Keeps the pane interface orientation separate from the display orientation used for tilt. The layout kick follows the pane's axis in multi-window, retaining display handedness when the axes agree and otherwise choosing canonical portrait or landscape. Fullscreen follows the display.
* Re-arms the layout kick when the pane changes axis even if the display rotation is unchanged, when the display orientation changes in multi-window, and on both entry to and exit from multi-window. A mode transition waits for the next valid window-size pin before dispatch, including when that pin reports unchanged dimensions.
* Uses atomic requested and completed kick generations to preserve layout requests received during a platform rotation. That rotation can pump queued engine work and receive another window pin before returning; completion acknowledges only the generation captured at dispatch. Outstanding requests are drained after the platform call returns, with a reentrancy guard set before any UIKit send, so platform rotations remain serial.
* Publishes the pane orientation to `librotationfix.so` before the direct kick. The `_platform_setOrientation:` hook clamps both sensor sends and foreground replay to that axis in multi-window when the incoming orientation is unknown or disagrees on axis. Same-axis handedness is preserved. The pane hint is cleared on every multi-window mode transition.
* Scopes foreground replay detection with a thread-local depth counter around `-[UIApplication _lifecycleEvent:]`, whose only `_platform_setOrientation:` send is the restore, so no notification names are matched. Before the pane hint is available, the replay uses display-based axis correction; once pane geometry is known, the pane is authoritative.
* Suppresses the activity pin in multi-window and restores display-oriented layout on leaving it, after the fullscreen dimensions are applied on thread 1. Resynchronization uses the direct platform kick rather than sending a wrapper rotation before the size update, avoiding rotation-lock vetoes and rotation against stale geometry. The chain reaches `_applyMode`, which doesn't return when called from Android's UI thread.
* Registers `addOnLayoutChangeListener` alongside `OnGlobalLayoutListener`. The latter keeps display orientation and rotation-lock state current, neither of which depends on bounds.
* Detects the stopped-while-visible state via a flag set in `onStop`, and recovers by launching `Trampoline`, an empty activity with its own task affinity that finishes in `onCreate`. `onStart` arrives ahead of the trampoline's own `onCreate`, so the transition isn't visible. Wrapped, since losing it to an exception would take the settle check's re-measure with it.
* Re-sends `sKeyWindowDialog`'s window its own `LayoutParams` when `WindowMetrics.getBounds().height()` changes while the decor's measured size does not - the signature of a pane swap. `requestLayout()` on that window blanks it; the params re-send is what makes WindowManager re-issue the height. Insets are unusable as the trigger: they read zero on both sides of the swap.
* Tracks the activity decor's absolute X/Y with `getLocationOnScreen()` in `WindowState.check()` and calls `postInvalidate()` on `sKeyWindowDialog`'s decor after a move with unchanged measured window dimensions. Measurement runs on Android's UI thread; the invalidation is dispatched through the dialog's own view root on Apportable's `MainThread`, prompting the fresh draw needed to complete its pending window synchronization. The position cache is seeded on the first sample or a size change and reset outside multi-window, while stopped, or without usable dimensions; duplicate layout callbacks do not repeatedly invalidate an unchanged position. Position recovery is implemented in `WindowState.smali` using lifecycle state and requires no JNI dispatch.
* Extends `Lifecycle.expectGainFocus`'s rescue to fire in multi-window. Entering a split stops and restarts the activity, throttling the `CADisplayLink` and invalidating its timer, while `...DidBecomeActive` never posts because `sWindowHasFocus` stays false with the other pane focused.

**Known limitations:** in split-screen the in-game tilt-control orientation lock does not hold with auto-rotation enabled - Android does not honour a fixed orientation in multi-window, so the pin the engine's veto relies on cannot be kept; the tilt frame re-bases correctly and the controls stay usable. The real-display natural-orientation corrections require API 17 and valid, non-square metrics; unavailable or ambiguous readings retain the original classification or callback, so those fallback paths do not guarantee the hardware-axis correction. The pane-swap fix requires `getCurrentWindowMetrics` and is inert below API 30; whether the underlying One UI behaviour occurs on those releases is untested (see https://github.com/JarlPenguin/blockheads-android-patches/issues/6).
</details>

<details>
<summary><code>join-link-fix.patch</code></summary>

Includes a native library (`libjoinlinkfix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude:**
> Two independent faults. The manifest declared `android:scheme="theblockheads.net/join"`, which is not a valid scheme - schemes cannot contain `.` or `/` - so `blockheads://` links matched nothing, while web links fell through to a catch-all claiming every `http` URL on `theblockheads.net` and `blockheads.noodlecake.com`. Past that, `Java_..._nativeHandleUri` does not deliver anything: it calls `VerdeHandleURI`, which only stashes a retained copy of the `NSURL` in a native global. The handoff to the app delegate lives in a separate routine, latched by a one-shot flag, first run from inside `-[UIApplication run]`. At that point `UIApplication` has no delegate, so both `application:handleOpenURL:` and `application:openURL:sourceApplication:annotation:` are skipped - but the routine still executes `[stashedURL release]; stashedURL = nil;` unconditionally. The launch URL is destroyed and the latch closes. A resign-active event resets the latch and a become-active event re-runs the handoff, which is why the Join Server screen previously appeared only after the user triggered a focus change, such as pulling down and releasing the notification shade. Nothing else - surface changes, geometry callbacks, lifecycle transitions - had any effect, because nothing else touches that flag.

* Rewrites the broken intent filters. The invalid-scheme filter was also duplicated verbatim, and the catch-all it fell through to contained a stray malformed literal (`&quot;\10`) sitting loose inside the element. All of it is replaced with a proper `blockheads` scheme filter and `http`/`https` filters scoped to the `/join.php` path.
* Replaces `VerdeHandleURI` - an exported pointer-to-function variable, so no swizzle is required - with a handler that keeps its own retained copy of the URL. The engine's global is deliberately left nil, so its latched handoff becomes inert and cannot deliver the same URL a second time.
* Swizzles `-[GameView delayedOpenURLIfNeeded]`, which `-[GameView render:]` calls unconditionally as its first statement on every frame, so `self` is always the live `GameView`. The captured URL is pushed in through `-[GameView handleOpenURL:]`, setting `urlToOpenOnceLoaded`, and the original implementation consumes it on that same call. This bypasses the latch entirely rather than working around it, and uses only exported symbols - no hardcoded offsets - so it survives a rebuild of `libApplication.so`.
* Waits for `GameView.mainMenuUI` to exist before delivering, which lands on the second frame and leaves one frame of visible main menu. Delivering on the first is possible, since `delayedOpenURLIfNeeded` constructs a `MainMenuUI` itself when the ivar is nil, but it skips the `populateGameSaves` call that `render:` makes just before building the menu, and `render:` then sees a non-nil `mainMenuUI` and never populates - leaving an empty saved-worlds list. Calling `populateGameSaves` early to compensate fills the list but leaves the menu in a state that navigates away from the Join Server screen back to the world list. The one-frame delay is the cost of letting the game initialise in the order it was written to.
* Repairs a vanilla Apportable lifecycle bug in `Lifecycle.startNativeApplication`, which set `sNativeApplicationInBackground` directly instead of routing through `testInBackground()`. As a result `contextDidBecomeValid`, `applicationWillEnterForeground` and `applicationDidBecomeActive` were **never** delivered to the Objective-C app on a cold launch. Independent of deep links; surfaced while tracing this one.
* Also fixes links fired while the game is already in the foreground, and supports repeated links without a restart.

_Note: the game no longer registers as a handler for general `theblockheads.net` / `blockheads.noodlecake.com` URLs - only `/join.php` links. The old catch-all behaviour was almost certainly unintentional._
</details>

<details>
<summary><code>lan-host-fix.patch</code></summary>

Includes a native library (`liblanhostfix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Codex:**
> The Android binary retains the game's LAN hosting, discovery, selection and ENet connection paths, but several pieces of the surrounding Apportable integration are missing or incorrect. Initial domain enumeration does not request the bundled mDNS daemon's startup, Foundation's browser callback receiver lacks the CFString/domain-delivery branch, and CFNetwork stores the DNS-SD service port without converting it from network byte order. Bionic hostname resolution also fails for the discovered `.local` names. Hosting introduces separate lifecycle problems: temporary Android activities reach the server-cleanup branch, and retained-host updates can reach GameView from the wrong thread. The patch repairs these boundaries while continuing to use the game's existing server, service registration, world selection and transport.

* Restores `HOST MULTIPLAYER...` in `LoadWorldUI` and `LOCAL NETWORK...` in `JoinWorldUI` using their existing retained button ivars, `CPCache` textures and native actions. Hosting proceeds through the original nickname, picture, PvP and Host Now controls. Layout adjustments retain Android's button dimensions and account for resize events and the optional migration button.
* Requests CFNetwork's existing `_CreateMDNSDaemonIfNeeded` routine before `-[BHNetClientMatch startSearchForServers]` performs domain enumeration. The bundled DNS-SD client connects to the daemon through TCP `127.0.0.1:5354`; without this ordering, enumeration can exhaust its connection retries before any service browse starts. The daemon's native dispatch-once routine still owns thread creation and lifetime.
* Repairs Foundation's missing domain callback delivery through its `CFNetServiceBrowserCreate` import and `_dispatchCallBack:flags:error:` path. Actual enumerated domains reach the game's existing delegate on the main queue; no `local.` domain is inserted manually. Queued delivery retains the browser, delegate and domain, copies the error structure, preserves removal and more-coming flags, and drops stale events when the delegate has changed. Service callbacks retain their original handling.
* Corrects the service port only while the original resolve callback constructs its discovered-host entry. The patch decodes the IPv4 sockaddr supplied by DNS-SD and accepts either an already-correct port or its exact byte swap-for example, the observed getter value 12091 versus the advertised port 15151. A scoped `NSNetService port` hook supplies the host-order value without rewriting CFNetwork's stored field or the selected hostname.
* Caches copied DNS-SD hostname, IPv4 address and port values per searching match. During the original connection method, a `gethostbyname2` import hook first calls Bionic, then supplies a thread-local IPv4 `hostent` only when that lookup fails and the request matches the selected endpoint. Successful native lookups remain intact. The game still chooses the world and creates the ENet peer; cached discovery entries are discarded after connection startup.
* Resolves saved `.local` entries without requiring a new LAN browse. If Bionic fails and no selected discovery address is available, the resolver queries the bundled daemon for an A record through `DNSServiceQueryRecord`, waits within a three-second monotonic deadline, processes the response and deallocates the query. Saved hostname metadata remains unchanged, so reconnects can follow an address change instead of persisting an old IP.
* Uses Android's customizable device name as the daemon's base hostname, with a model fallback. JNI normalization applies NFKD, removes combining marks, normalizes separators and uses IDN ASCII conversion where needed; the final label must satisfy the 63-byte DNS label limit. Import hooks restrict `gethostname` substitution to the mDNS daemon thread. Native `.local` construction, probing, collision suffixes and service-target updates remain active. Android persists the base name; negotiated conflict suffixes remain in memory.
* Suppresses automatic, noneditable LAN-host welcome display only during the matching `World` initializer. Manual welcome screens, editing and client display retain their original behavior. For an active retained host, off-main `GameView update:accurateDT:` calls are delivered through Foundation's native main-thread scheduling, with stale world/server checks before execution.
* Extends the game's existing temporary-UI protection to LAN hosting. Welcome, chat, movie, Chartboost, IAP and picker predicates determine whether the owning GameView server reference is parked during the original background handler and restored afterward. The rest of that handler still runs, ordinary suspension retains native cleanup, and a replaced world or server is not overwritten. Picker protection follows the native one-shot reset behavior.
* Repairs the LAN world-selection dialog using existing images, fonts and controls. Button fonts are applied to `_titleView`, the UILabel that Android's `UIButton setTitle:forState:` actually updates; the separate public `titleLabel` field is nil. The panel uses the same four 2-point cap insets as `BlockAlertView`, the table background uses table-local bounds, and row labels receive the accepted 15-point horizontal inset without accumulating margins during reuse.
</details>

<details>
<summary><code>mail-invite-fix.patch</code></summary>

Includes a native library (`libmailinvitefix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Codex:**
> The invite link itself is intact: **Copy** puts the full `join.php?ip=...&port=...` URL on the clipboard. In both `-[ShareUI alertView:didDismissWithButtonIndex:]` and `-[LoadWorldUI alertView:didDismissWithButtonIndex:]`, button index 2 reads that URL from the dialog text field. Each callback percent-escapes the dialog title for the email subject, then inserts the unescaped URL as the final `%@` in `mailto:?to=&subject=%@&body=...%@` and passes the result through `+[NSURL URLWithString:]` to `-[UIApplication openURL:]`. Logcat confirms an `ACTION_VIEW` launch with `mailto:` data; the Java mail methods inspected use `ACTION_SEND` and are not this path.
>
> The body’s fixed prose already contains `%20` and `%0D%0A` escapes, but the inserted invite URL contains raw `=` and `&`. Parsing those characters as mailto query delimiters explains why the composed message ends at `http://theblockheads.net/join.php?ip`: the first `=` begins another value, and subsequent `&` pairs are treated as separate fields.

* Swizzles `+[NSURL URLWithString:]` and recognizes only this invite-mail format. Its body template ends with the URL, so the hook can identify the entire URL suffix without guessing which `&` belongs to the link. It percent-encodes that suffix as UTF-8, including any existing `%` escapes, so one mailto decode yields the original clickable URL. Other URLs and the **Copy** path are passed through unchanged.
* Inserts `%20to` into the fixed body text, changing “from your mobile device join my world” to “from your mobile device to join my world.” The subject and the rest of the encoded prose are left intact.
</details>

<details>
<summary><code>permissions-fix.patch</code></summary>

Includes smali changes.

> **Notes from Claude:**
> `VerdeActivity.onCreate(Bundle)` guards `ActivityCompat.requestPermissions(..., WRITE_EXTERNAL_STORAGE, ...)` behind `ContextCompat.checkSelfPermission(...) == GRANTED || (!Build.VERSION.RELEASE.startsWith("6") && !Build.VERSION.RELEASE.startsWith("7.0"))`. The second disjunct was written to work around a specific device complaint circa the runtime-permissions rollout and hardcodes the two OS releases current at the time - it was never a check for "does this OS require a runtime request," which is what the condition needed to express. Every release outside `6.x`/exactly `7.0` satisfies the disjunct and takes the `startGame` branch without ever calling `requestPermissions`, so the permission stays in its install-time `not granted` state (confirmed via `dumpsys package`: `granted=false` with no `USER_SET`/`USER_FIXED` flag, i.e. never presented, not denied) and every write under `WRITE_EXTERNAL_STORAGE` fails silently. This includes Android 7.1 - one point release outside the intended window - through the current SDK 27 target and beyond.
>
> The request cannot simply be restored in place, because vanilla `onCreate` is not safe to run a permission dialog against. Three separate mechanisms fire when the dialog appears during startup, all of them latent in vanilla and unobservable only because the request path is effectively dead there. `onPause` contains `if (mLibraryLoader.isLoaded() && SplashScreen.isShown()) System.exit(0)` - a deliberate bail-out on the assumption that the boot sequence cannot survive a resume from a mid-startup background, which the dialog trips within ~10 ms of launching. Deferring `startGame` until the user answers holds `onCreate` open for an unbounded interval while Java-side callbacks that were registered earlier in `onCreate` keep firing, and any of them that crosses into native hits a `native` method whose library has not loaded yet (`UnsatisfiedLinkError`); the vanilla-narrow window between callback registration and library load becomes as long as the user takes to tap. And starting the game underneath the dialog to avoid that deferral means the run loop reaches its first draw with no current EGL context, where Apportable's `checkGLExtension` calls `glGetString` and dereferences the null return (`SIGSEGV` in `libGLESv1_CM.so`). The permission request must therefore be moved out of startup entirely, to a point where the game already tolerates being paused.
>
> `SplashScreen.hide` is that point. It is called from exactly one site, the `Lifecycle$1` runnable posted by `Lifecycle.onActivityWindowFocusChanged`, and it nulls `sSplashLayout` synchronously with no animation - `isShown()` is a plain null test on the same field, so the `onPause` exit guard is already false by the time the next instruction runs. `hide` also disables the `ApportableOrientationEventListener` on its way out, and by then libraries are loaded and the surface is live, so all three failure modes are closed by construction rather than by timing.

* Removes the `Build.VERSION.RELEASE` string-prefix branch and the entire permission block from `onCreate`, leaving `startGame` unconditional at its vanilla position. Boot is byte-for-byte vanilla behaviour again; nothing in startup waits on or is skipped by the permission state.
* Adds `maybeRequestStoragePermission()` to `VerdeActivity`, holding a one-shot `mPermissionRequestAttempted` flag, the `checkSelfPermission` test, and the `requestPermissions` call with vanilla's request code (`133747173`). The array-size register is set locally (`const/4 v2, 0x1`) rather than inherited: in vanilla it comes from earlier in `onCreate` and happened to be valid only on the narrow set of devices that ever reached the request path, arriving as `-1` elsewhere and throwing `NegativeArraySizeException` at the `new-array`.
* Calls that method from `Lifecycle$1.run()` immediately after `SplashScreen.hide`, re-fetching the activity (the original `v0` is overwritten by `primaryContainer()`) and null-checking it against teardown. The dialog now appears once the splash is down and the game is idle - a state whose pause/resume path the game already handles, unlike any point during boot.
* Strips the `startGame` calls from both branches of `onRequestPermissionsResult`. Vanilla relies on them to resume a boot it deferred; with boot never deferred they would start the game a second time. The log lines and the deny-path toast are left intact.

_Note: The deny-path `Toast` message is long enough to clip at the two-line limit Android has enforced on `Toast` since API 26._
</details>

<details>
<summary><code>privacy-popup-cleanup.patch</code></summary>

Includes a native library (`libprivacypopupfix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude:**
> `-[GameView alertView:clickedButtonAtIndex:]` guards its `gdprStatus` write with `if (alertView == self→gdprPrompt)`, but the guard's closing brace falls before the alert construction, so `[[UIAlertView alloc] initWithTitle:@"Privacy Setting Changed" ...]` and `show` run unconditionally on every invocation. `UIAlertView` calls both `alertView:clickedButtonAtIndex:` and `alertView:didDismissWithButtonIndex:` on dismissal, and `GameView` is the delegate for roughly fifteen other alerts - disconnect, join-world, searching, tutorial, death confirmation, Game Center, server rejection - all of which are serviced by `didDismissWithButtonIndex:` and all of which fall through the mis-scoped guard in `clickedButtonAtIndex:`. The sibling handler disambiguates senders correctly for every alert it owns, comparing against a dedicated per-alert ivar and nilling it afterwards, so the GDPR addition breaks a convention the rest of the class follows. `-[EvolutionAppDelegate alertView:clickedButtonAtIndex:]` handles the first-launch consent prompt, writes the same `gdprStatus` key and calls `startThirdPartySDKs:`; it constructs no alert and needs no change.

* Swizzles `-[GameView alertView:clickedButtonAtIndex:]` to compare the incoming `alertView` against the `gdprPrompt` ivar and return early on a mismatch, restoring the guard the original code scopes too narrowly. Matching dismissals are forwarded to the original implementation unchanged, so both `gdprStatus` values and the restart notice behave exactly as intended on the real path.
* Nils `gdprPrompt` after a matched dismissal. `showGDPRAlert` assigns an autoreleased alert and never clears the ivar, so it dangles once the alert deallocates and a later `UIAlertView` allocated at the same address would compare equal and re-trigger the popup. Every branch of `alertView:didDismissWithButtonIndex:` already does this; the GDPR path does not.
</details>

<details>
<summary><code>sfx-exit-fix.patch</code></summary>

Includes a native library (`libsfxexitfix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Codex:** Sound effects use OpenAL sources cached by `MJSoundManager`; they are separate from the Java `MediaPlayer` used for music. `-[GameView actuallyDoExitWorldRightNowReallyNow]` releases the world but does not stop those sources. In the traced exit, an `NSURLConnection` retained `World` as its delegate, leaving it alive after the menu appeared. That delayed `Weather.dealloc` and its rain and wind pause calls. Other effects, including cricket sounds, have no equivalent teardown there. The connection explains the measured delayed deallocation; the underlying exit bug is that active sound sources are left playing when the world closes.

* Hooks `-[GameView actuallyDoExitWorldRightNowReallyNow]` and runs cleanup after the original method, covering the normal leave-world route and other routes that call it.
* Stops cached `MJSound` sources in `loadedSounds` and calls `stopAll` on multisounds in `loadedMultiSounds` and `externalMultiSounds`. It also stops a multisound’s separate `loopingSound` before releasing that reference. These calls use the game’s own sound methods.
* Sets `setPaused:1` on the four cached Weather sounds after stopping them. A new world can then activate them through its existing `setPaused:0` path; stopping them alone had left rain and snow ambience silent after rejoining.
</details>

<details>
<summary><code>sign-fix.patch</code></summary>

Includes a native library (`libsignfix.so`) that swizzles Apportable’s Objective-C runtime at startup and smali changes.

> **Notes from Codex:**
> `-[UIManager displaySignUIForSign:]` constructs a `BlockTextPromptAlertView` containing a `UITextView`, not a `UITextField`. Its `-text` getter wraps the view’s contents with `[BitmapFont embossedFont]`, applies a three-line limit, then calls `uppercaseString`. `-textViewDidChange:` writes that result back with `setText:` and moves the cursor to the end. This explains why lowercase input is accepted briefly before becoming uppercase and why editing a previously lowercase sign capitalizes it. Saving also calls the same getter. The focused Android editor reported `inputType=0xa0001`, with no capitalization flag.

* Marks the prompt created by `displaySignUIForSign:` with an Objective-C associated object. The sign-only replacement for `BlockTextPromptAlertView -text` keeps its bitmap-font wrapping, three-line limit, excess-character removal, and callback, but omits `uppercaseString`. Confirmation still passes the resulting text to the game’s sign setter.
* Skips the `setText:` round trip in `-textViewDidChange:` when the normalized result already equals the view’s text. When wrapping or the line limit changes it, the original text replacement and cursor movement still occur. Ordinary lowercase keystrokes therefore no longer restart IME composition.
* Changes the sign getter’s wrap width from 120 to 130 bitmap-font units. The wrapper tests `width` with a strict `<` comparison. On-device probes measured `l` at 4 units and `a` at 10: 32 `l`s and `a` followed by 29 `l`s fit at 130, while one additional `l` wraps. These match the observed iOS limits. The original width wrapped 32 `l`s too early; a 138-unit probe allowed text that exceeded the Android editor’s visible line.
* Adjusts the Java editor while the sign prompt is constructed, before existing text appears. Apportable’s `TextView` embeds an Android `EditText`; the measured 360 px editor initially had 26 px of padding on each side. A native JNI query scopes the smali change to sign creation. The smali applies side padding scaled from 12 px at a 360 px frame and preserves the top and bottom padding. Applying it at setup also fixes an existing sign’s layout immediately upon opening.
* Centers the editor text and adjusts font measurement. Although the native prompt requests centered alignment, Java initializes the inner `EditText` with left/top gravity (`0x33`); sign-only smali changes it to center-horizontal/top (`0x31`). It also enables linear and subpixel text. 32 `l`s and `lol my name is..` have equal nominal advances, but Android initially measured them at 320 and 331 px. With linear text, 32 `l`s measured 334 px and fit in the adjusted 336 px text area.
</details>

<details>
<summary><code>webview-rescue.patch</code></summary>

Includes smali changes.

* Adds `onRenderProcessGone` callbacks to `BlockheadsWebView$BlockheadsWebViewClient` and `MoreGamesFragment$MoreGamesWebViewClient`.
</details>

<details>
<summary><code>welcome-fix.patch</code></summary>

Includes a native library (`libwelcomefix.so`) that swizzles Apportable's Objective-C runtime at startup and smali changes.

> **Notes from Claude:**
> There is no sanitizer anywhere on the send path. `nativeSetWelcomeMessage` takes the `EditText` contents through `GetStringUTFChars` (modified UTF-8, newline-transparent) into `+[NSString stringWithUTF8String:]`, and `-[World setNewWelcomeMessage:]` forwards to `-[BHClient sendNewWelcomeMessageToServer:]`, which packs a dictionary into a binary property list (`dataWithPropertyList:format:` with format 100) and gzips it. None of those stages touch the string, and reading the stored value back with server-side tools confirms a message saved from Android arrives with its newlines intact. The corruption is entirely on the display side: `-[GameView viewServerWelcomeMessage:customRules:allowEdit:]` composes an HTML page from `GameResources/instructions/server.html`, converting `"\n"` to `"<br/>"` (gated on the message containing no `"<"`) and then splitting the result on the inverse of an inline printable-ASCII 32..126 character set and rejoining with `@""` - which deletes every surviving newline along with all non-ASCII. `BlockheadsWebView.onCreate` then seeds the `EditText` from that composed page with `content.substring(26, length - 7)`, so the editor is populated with the *rendered* message rather than the stored one. Pressing DONE transmits whatever the editor holds, which is how `<br/>` literals reach the server and how newlines are destroyed there permanently. The bug is a round-trip degradation through the editor, not a transmission filter; iOS is unaffected because its editor is never seeded from rendered HTML.

* Suppresses the `"\n"` → `"<br/>"` conversion inside the compose window by hooking `-[NSString stringByReplacingOccurrencesOfString:withString:]` and returning the receiver when the arguments match those two constants. The game's `NSConstantString` literals are not pointer-identical to runtime-built strings, so the match is by `isEqualToString:`. Returning the receiver makes both sides of the game's own `rangeOfString:@"<"` gate behave identically, which moves the gate decision to the Java layer where it can be applied to the message alone.
* Suppresses the printable-ASCII filter by hooking `-[NSString componentsSeparatedByCharactersInSet:]` and returning `[NSArray arrayWithObject:self]` when the set is the inverted 32..126 one. The game sends `componentsJoinedByString:@""` to the result immediately, so a single-element array reconstructs the receiver unchanged. The set is identified by three probes - it must contain `'\n'` and must not contain `'A'` or `' '` - rather than by identity, since it is rebuilt inline on every call.
* Gates both hooks on a thread-local depth counter set by a wrapper on `viewServerWelcomeMessage:customRules:allowEdit:`. The runtime reports a single shared `Method` for `NSString`, `__NSCFString` and `__NSCFConstantString`, so `method_setImplementation` on `NSString` patches every string in the process; the counter confines the substitution to the composing thread inside the compose call, and the argument checks confine it further within that window.
* Seeds the `EditText` from the verbatim message in `onCreate` and converts a separate copy for the `WebView`, replacing the original block that did both from the same string. The `substring(26, length - 7)` bounds are unchanged and still correct, because the native fix leaves the `<div id="messageContent">` wrapper intact; what changes is that the extracted text is now the stored message rather than its rendering. The original seeding block is removed rather than left in place, since it would otherwise re-seed the editor from the converted copy and undo the fix.
* Applies the same wrapping in the DONE handler, whose second assignment to `content` previously rebuilt the `<div>` by hand without conversion. The raw editor text still reaches `nativeSetWelcomeMessage` unchanged - that is the send path and was never at fault - so only the post-save re-render is affected. The handler never re-seeds the `EditText`, so a second save transmits the same bytes as the first.
* Keeps the game's own `"<"` gate on the conversion, applied in `wmWrapForDisplay` to the message alone. A message containing any tag is treated as hand-authored HTML where newlines are insignificant whitespace and `<br>` is the author's responsibility; without the gate, a message written with explicit `<br>` tags and newlines for source readability renders double-spaced on Android and single-spaced everywhere else. Rendering therefore matches vanilla; what the patch changes is what gets stored.
* Restores non-ASCII to welcome messages as a consequence of removing the filter. Every character outside 32..126 was previously deleted from any Android-viewed message, so accented text could not survive a view, let alone an edit. Non-BMP characters (emoji) still appear as `\UD83D`-style escapes, but that is the server escaping them before any client sees them, and is identical on iOS.
</details>

<details>
<summary><code>world-selection-fix.patch</code></summary>

Includes a native library (`libworldselectionfix.so`) that swizzles Apportable's Objective-C runtime at startup.

> **Notes from Claude:**
> The resume path into game code is a linear chain with no branches: `Java_com_apportable_Lifecycle_applicationDidBecomeActive` schedules a global block on the main run loop, which posts `VerdeLifecycleApplicationDidBecomeActive`; `-[UIApplication _lifecycleEvent:]` is the sole observer and forwards to `-[EvolutionAppDelegate applicationDidBecomeActive:]`, which calls `[[self viewController] didBecomeActive]` on `GameView`. Nothing in the game observes either that notification or `UIApplicationDidBecomeActiveNotification` - every registration for the latter belongs to Apportable's own `CADisplayLink`, `UIAccelerometer`, and `GKLocalPlayer` code - so the delegate chain is the only entry. `-[GameView didBecomeActive]` then calls `-[MainMenuUI selectMostRecentlyPlayedWorld]` behind `totalGamePlayTimePassed >= 1.0 && mainMenuUI != nil`. The first term is a persisted lifetime counter loaded from `NSUserDefaults` in `-[GameView init]`, so for any returning player the only effective condition is that the menu object exists - true on every foreground transition. Whether iOS 1.7.5 shows the same reset is unverified; `applicationDidBecomeActive:` fires on every resume there too and the guard contains no platform check, so this is plausibly an original bug rather than an Apportable artifact.

* Suppresses `-[MainMenuUI selectMostRecentlyPlayedWorld]` outright. Despite the name it selects nothing: it writes `currentWorldIndex = -2`, `currentMainMenuSelection = 1`, `scrollTargetIndex = -3`, `activePreviewTextureIndex = -1`, and a `currentScroll` derived only from whether `gameSaves` is empty - byte for byte the same values `-[MainMenuUI initWithDelegate:windowInfo:cache:cloudInterface:]` already writes at construction. It is a reset-to-initial-state routine whose name reflects only that the default scroll position happens to land on the most recent world given the list ordering. Cold start therefore loses nothing, and `-[GameView didBecomeActive]` is its only sender in the binary.
* Guards nothing on `currentWorldIndex`, deliberately. The ivar is not stored state: `-[MainMenuUI render:projectionMatrix:]` recomputes it from `currentScroll` every frame, clamps it to `[-2, count-1]`, and drives `currentMainMenuSelection` from it, where `-1` and `-2` are the virtual Join and Create World slots below index 0. `-2` is thus both "freshly constructed" and "Create World is selected", so an index-based guard cannot tell a cold start from a resume on that screen - an earlier revision of this patch broke exactly there. The durable state is `currentScroll`; protecting it lets the next frame re-derive the same index and selection.
</details>

---

## License

The original patches, scripts, native library source code and documentation in this repository are licensed under the [GNU General Public License, version 3 only](LICENSE) (`GPL-3.0-only`). As mentioned above, much of this work was LLM-assisted. To the extent copyright applies to that work, it's available under the same license.

For each `<module>/libs/armeabi-v7a/lib<name>.so`, the Corresponding Source is in `<module>/jni/`: `<name>.c`, `Android.mk` and `Application.mk`. See [CONTRIBUTING.md](CONTRIBUTING.md#rebuilding-the-native-libraries) for the NDK version and build instructions.

If you'd like to contribute, see [CONTRIBUTING.md](CONTRIBUTING.md) and the [Contributor License Agreement](CLA.md). The CLA allows authorized prebuilt APKs without asking you to transfer your copyright or grant commercial relicensing rights.

### Third-Party Rights

This is an independent community project, unaffiliated with Majic Jungle, Noodlecake Studios or Apportable. `GPL-3.0-only` covers only this repository's original material. It grants no rights to *The Blockheads* APK, game assets, Noodlecake components or Apportable runtime libraries.
