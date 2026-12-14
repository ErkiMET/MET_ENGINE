# MET Engine

Simple software renderer and audio engine built from scratch in C++23 on the Win32 API.

![Gradient animation demo](demo/window.gif)

## Features
- **Software renderer:** Manual backbuffer memory allocation (`VirtualAlloc`), direct 32-bit pixel manipulation, and GDI blitting.
- **Real-time audio:** 16-bit stereo PCM audio synthesis using a DirectSound ring buffer.
- **Win32 & C++23:** Native window/message loop, keyboard input, and C++23 modules (`Win32DSound.ixx`).

## Build (Windows)
Requires CMake 4.2+ and a C++23 module-capable compiler (MSVC / Clang).

```bash
cmake -B build
cmake --build build
```
If you ever decide to run this I recommend lowering your volume.
