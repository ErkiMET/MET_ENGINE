    # MET Engine
                
    Low-level software renderer and audio engine built from scratch in C++23 on the Win32 API (following the Handmade Hero approach).
                                                                                                                                       
    ![Gradient animation demo](demo/window.gif)
    
    ## What's implemented
    - **Software backbuffer & blitting:** Manual virtual memory allocation (`VirtualAlloc`/`VirtualFree`), direct 32-bit RGB pixel
    manipulation, and GDI `StretchDIBits` rendering.                                                                                   
    - **Real-time audio:** Dynamic loading of `dsound.dll` (`LoadLibraryA`/`GetProcAddress`) and 16-bit stereo PCM square-wave
    synthesis using a DirectSound circular ring buffer.                                                                                
    - **Win32 window & input:** Native message loop, keyboard input handling, and C++23 modules (`Win32DSound.ixx`).
    
    ## Build (Windows)
    Requires CMake 4.2+ and a C++23 module-capable compiler (MSVC / Clang).
         
    ```bash
    cmake -B build
    cmake --build build

![Gradient squared moving animation demo](demo/window.gif)
