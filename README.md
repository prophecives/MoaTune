# MoaTune

A VST3 synth (instrument) for rage / underground leads, synths, pads, bells and bass.
21 presets. This download is source code: build it once to get the plugin.

## Get the plugin without installing any coding tools (GitHub builds it)

1. Unzip this folder.
2. Make a free account on github.com and create a new repository.
3. Upload everything inside the MoaTune folder, keeping the folder structure.
   The `.github` folder is hidden on some computers. If it did not upload, use
   "Add file > Create new file", name it `.github/workflows/build.yml`, and paste in
   that file's contents.
4. Open the **Actions** tab, choose **Build MoaTune**, press **Run workflow** if it
   has not started by itself, and wait for the green tick.
5. Open the finished run and download **MoaTune-Windows** or **MoaTune-macOS**.

## Install

- Windows: copy the whole `MoaTune.vst3` folder to `C:\Program Files\Common Files\VST3\`
- macOS: copy `MoaTune.vst3` to `/Library/Audio/Plug-Ins/VST3/`. If macOS blocks it, run
  `sudo xattr -dr com.apple.quarantine /Library/Audio/Plug-Ins/VST3/MoaTune.vst3`

## FL Studio

Options > Manage plugins > Find installed plugins, then add MoaTune from the
Channel rack (+). The delay follows your project tempo.

## Playing it

- Pick a sound in the list on the left, or use the arrows.
- Turn MONO on and play overlapping notes to slide (GLIDE sets the slide time).
  FL Studio's piano-roll slide notes are not supported by VST plugins.
- Double-click a knob to reset it.

## Building it yourself (CMake and Visual Studio or Xcode needed)

    cmake -B build -DCMAKE_BUILD_TYPE=Release
    cmake --build build --config Release

Built with JUCE 9.0.6, which has its own licence (AGPLv3 or commercial). Check it
before you distribute or sell the plugin.
