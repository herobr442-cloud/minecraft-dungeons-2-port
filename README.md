# MCD2APK2

Source changes for Mecheal340 Ports' Android port of Minecraft Dungeons II, targeting the Switch build 1.2.2.0 (title ID `0100A7C01B792000`).

- [Android port patch](patches/android-port.patch) adds mobile controls, render scaling and quality settings, Vulkan driver selection, and first-run file preparation. It also carries host and shader translator fixes used by the port.
- [Game profile](profile/0100A7C01B792000/) defines the supported build, control layout, graphics settings, and standalone package defaults. It includes the touch-control sprites and both finished atlases used in the APK.

This repository contains source changes, configuration and touch-control artwork. A complete build also requires the upstream project, a local game dump, and the build outputs generated from it. APKs, game data archives, compiled shaders, firmware and keys are kept outside this repository.

## Build the Android host

Clone and patch [nx2android](https://github.com/shirai91/nx2android) & [nx2arm] (https://github.com/zFitness/nx2arm) at the pinned commit. Run the following from the parent directory of this repository.

```sh
git clone https://github.com/shirai91/nx2android.git
cd nx2android
git checkout --detach e5a4703aec9af80a82c21669a8c01a3652ceb2bc
git apply --check ../MCD2Droid/patches/android-port.patch
git apply ../MCD2Droid/patches/android-port.patch

git clone https://github.com/zFitness/nx2arm.git
cd nx2android
git checkout --detach e5a4703aec9af80a82c21669a8c01a3652ceb2bc
git apply --check ../MCD2APK2/patches/android-port.patch
git apply ../MCD2Droid/patches/android-port.patch

export DM_GAMES_DIR="$(cd ../MCD2Droid/profile && pwd)"
export DM_GAMES_FIRST=1
python nxnative/dm/android/build.py --game 0100A7C01B792000 \
  --ndk /path/to/android-ndk --lib --out ./out/mcd2-host
```

On PowerShell, use `$env:DM_GAMES_DIR = (Resolve-Path ../MCD2Droid/profile).Path` and `$env:DM_GAMES_FIRST = '1'`. The host build was tested with Android NDK r29.

## Prepare a local package

Use the upstream [porting tools](https://github.com/shirai91/nx2android/tree/e5a4703aec9af80a82c21669a8c01a3652ceb2bc/porter) with your local dump to prepare the rewritten modules, RomFS and Vulkan shader bundle. Regenerate shader metadata and caches from that dump.

The [ready-to-use control pack](profile/0100A7C01B792000/overlay_pack/) includes the gameplay and menu atlases. To regenerate them from the [source sprites](profile/0100A7C01B792000/control_art/), install Pillow and run this from the repository root:

```sh
python profile/0100A7C01B792000/build_mobile_controls.py
```

The generator writes `overlay.tsv` and `overlay_pack/{phone.png,tablet.png,theme.tsv}` next to the profile. The upstream porter picks up that pack. For manual packaging with `mkapk.py`, pass each output from `overlay_pack` as `--asset overlay/<filename>=<path>`.

For the Android settings and preparation screen, compile the Java sources from `nxnative/dm/android/java` against the Android SDK, then run D8 to produce `classes.dex`. Build a base APK with `mkapk.py`, using `--lib dmhost --activity org.nx2a.PortActivity --dex /path/to/classes.dex`. To enable custom Vulkan drivers, use the AdrenoTools support libraries from the upstream build and supply a compatible driver.

The patch adds `nxnative/dm/android/apk/standalone.py`. Its `prepare` subcommand compresses your local game data and shader bundle. Its `apk` subcommand combines those files with the base APK and signs the result using your own signing key. See each subcommand's `--help` for its inputs. The profile's `standalone.env.example` provides the original runtime defaults. The exact published APK depends on local inputs and packaging assets.

## Credits

Android port by Hack337 Ports, with AI-assisted implementation and testing. Based on nx2android/nxnative and the Ryujinx shader translator. Their license notices are in [licenses](licenses/).

Thanks to the Minecraft Dungeons 1.4 Android port team & Hack337 for the mobile touch-control and joystick artwork.
