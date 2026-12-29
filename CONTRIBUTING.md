# Contributing

This project's original work is licensed under the [GNU General Public License, version 3 only](LICENSE) (`GPL-3.0-only`). It keeps distributed changes open and prevents closed-source repackaging of the patches.

Please accept the [Contributor License Agreement](CLA.md) so authorized recipients can also ship prebuilt patched APKs with the proprietary game. They must keep the source for the repository's changes public. You keep your copyright and grant no commercial relicensing right. You can accept by checking the box below, commenting on the PR or adding the commit trailer described in the CLA.

## Before opening a pull request

* Describe what you changed and how you tested it. For device-specific fixes, include your device and Android version.
* For every new or updated `.so`, include matching source, build files and reproducible instructions. Specify the NDK version, ABI, API level, commands, compiler and linker flags, and any changes to source settings.
* Don't commit proprietary *The Blockheads* APKs, assets or full decompiled source files, including as embedded files in patches.
* In the PR description, explain any substantial AI/LLM assistance. For third-party code, give the origin, license and required attribution. Check that you have permission to include it and make the required grants.

## Rebuilding the native libraries

All native libraries were built with Android NDK r30 (`30.0.16248370`). Each module's `jni/Android.mk` sets the source files and flags. `jni/Application.mk` targets `armeabi-v7a` and Android API 21.

Set `ANDROID_NDK_HOME` to the NDK directory. Run the following from the repository root, replacing `audio-fix` with the module you want. This builds in a temporary directory and leaves the checked-in files alone:

```sh
module=audio-fix
out=$(mktemp -d)
cp -R "$module/jni" "$out/"
"$ANDROID_NDK_HOME/ndk-build" -C "$out"
ls "$out/libs/armeabi-v7a/"
```

Build paths can affect debug information and ELF build IDs.

## Pull request checklist

```md
- [ ] I accept [CLA.md](https://github.com/JarlPenguin/blockheads-android-patches/blob/main/CLA.md) (`GPL-3.0-only` and the narrow additional permission for authorized prebuilt APKs).
- [ ] I included no proprietary game files or unauthorized third-party code.
- [ ] I included matching source and reproducible build instructions and flags for every `.so` I added or changed.
- [ ] I disclosed any substantial AI/LLM assistance and listed the origins, licenses and attributions of any third-party code in the PR description.
```
