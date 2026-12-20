# AstroMenace

This is  my first github repo, so please forgive my inevitable mistakes.

* [Build (Windows)](#build-windows)
* [Build (macOS, Linux, BSD)](#build-macos-linux-bsd)
* [Installation (Windows)](#installation)

---
# This is a quick and dirty fork of AstroMenace 1.4.3 made using ChatGPT "Luna". Don't expect the excellent team at Viewizard to support this code. I am not supporting it either. You have been warned.

That said, it works pretty well for me. :^)

If you have gotten this far you probably already know what a great game AstroMenace is. If you don't, check out the [AstroMenace website](https://viewizard.com/).

[AstroMenace on YouTube, a video is worth a thousand words.](https://www.youtube.com/watch?v=ysY9vKKisbo&index=1&list=PLrWi_GXhwHyznYT19oAQL4zNldlVXFlj2)

This fork is targeted at making the Windows version of AstroMenace run on screens with a resolution higher than 1920x1080, particlarly ultrawide displays. If you build this version and run it on a display that is wider than 16∶9 and turn on "Fullscreen" (Options/Advanced/Video & Audio) the program will detect the display resolution and create a viewport with the full display height which has the propotions 16:9. There will be black bars to the left and right, but otherwise it seems to run correctly.

The code is posted here with the hope it will be useful to someone. It is released under the same licences as the original:
- Creative Commons Attribution-ShareAlike 4.0 (CC BY-SA 4.0)
- GPL 3.0
- SIL OPEN FONT LICENSE 1.1

The text of these licences can be found in the "licences" directory.

## Build (Windows)

The repository includes CMake configure presets for Windows 32-bit and 64-bit Debug and Release builds. Use VS Code with the Microsoft CMake Tools extension to select a preset, configure the project, and build it.

### 1. Install the tools

- Install [Visual Studio Code](https://code.visualstudio.com/) and the [CMake Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools).
- Install [MSYS2](https://www.msys2.org/). The supplied 64-bit presets expect its default installation at `C:\msys64` and use the UCRT64 compiler. The 32-bit presets expect an i686 MinGW compiler under `C:\msys64\mingw32`.
- Open the **MSYS2 UCRT64** terminal and install the compiler, CMake, and Ninja:

```sh
pacman -S --needed mingw-w64-ucrt-x86_64-toolchain mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-ninja
```

If MSYS2 is installed elsewhere, update the compiler and `PATH` entries in `CMakePresets.json` to match.

The 32-bit presets also require the matching i686 compiler and Ninja on the configured paths. MSYS2 has been phasing out its 32-bit environments, so an existing compatible installation or another i686 MinGW distribution may be needed; see the [MSYS2 environment notes](https://www.msys2.org/docs/environments/). Update the `windows-32-*` compiler and `PATH` entries in `CMakePresets.json` if your toolchain is elsewhere.

### 2. Get the source and matching dependencies

Clone the repository, or use **File > Open Folder** in VS Code to open an existing checkout:

```sh
git clone https://github.com/breem42/hi-res-astromenace.git
```

Download the matching prebuilt dependency archive from the [AstroMenace Windows dependencies releases](https://github.com/viewizard/astromenace-windows-prebuilt-dependencies/releases/tag/v3), then extract its folder into the project root, beside `CMakeLists.txt`:

- 64-bit: `prebuilt_dep_mingw_64bit`
- 32-bit: `prebuilt_dep_mingw_32bit`

The compiler and dependency architectures must match. A 64-bit compiler cannot link the 32-bit libraries, or vice versa.

### 3. Configure and build in VS Code

1. In VS Code, choose **File > Open Folder** and select the directory containing `CMakeLists.txt`.
2. Open the Command Palette with **Ctrl+Shift+P** and run **CMake: Select Configure Preset**.
3. Select the preset matching your target architecture and build type:

   | Preset | Target |
   | --- | --- |
   | `windows-release` | 64-bit Release |
   | `windows-debug` | 64-bit Debug |
   | `windows-32-release` | 32-bit Release |
   | `windows-32-debug` | 32-bit Debug |

4. Run **CMake: Configure**, then **CMake: Build**. The CMake Tools status bar also provides configure and build controls.

The executable is written to the matching build directory, for example `build/windows-release/astromenace.exe` or `build/windows-32-release/astromenace.exe`. CMake places the required runtime DLLs and generated game data alongside the build output. The install destinations are the corresponding `bin/windows-*` directories if you choose to run the install target.

For more on preset integration, see the [CMake Tools presets guide](https://github.com/microsoft/vscode-cmake-tools/blob/main/docs/cmake-presets.md).

## Build (macOS, Linux, BSD)

I'm interested to know whether this code can build and work as well on Linux or MacOS as it does for me on Windows. According to ChatGPT it should. If it works for you let me know.

## Installation (Windows)

After building, find `astromenace.exe` in the selected build directory:

- 64-bit Release: `build/windows-release/`
- 64-bit Debug: `build/windows-debug/`
- 32-bit Release: `build/windows-32-release/`
- 32-bit Debug: `build/windows-32-debug/`

To try it with an existing AstroMenace installation:

1. Open the installation folder, commonly `C:\Program Files\AstroMenace`.
2. Rename the installed `astromenace.exe` to something like `astromenace.old.exe` so you can restore it if you want.
3. Copy the newly built `astromenace.exe` into the installation folder.

Windows may require administrator approval if the game is installed under `C:\Program Files`.

