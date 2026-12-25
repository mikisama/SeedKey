# Seed & Key DLL Template

A CMake template for building Seed & Key DLLs compatible with Vector CANoe.

> **Architecture rule:** The DLL architecture (32-bit or 64-bit) **must match** the host application using it.

## Prerequisites

- **Compiler (choose one):**
  - **Standalone MSVC:** Extract [Delphier/MSVC v14.51.36231](https://github.com/Delphier/MSVC/releases/tag/v14.51.36231).
  - **MinGW-w64:** e.g., [skeeto/w64devkit](https://github.com/skeeto/w64devkit).
- **CMake** and **Ninja** in your `PATH`.

## Build

Use separate build folders (`build-x86`, `build-x64`) to avoid CMake cache conflicts.

### MSVC (x86 / x64)

In `cmd.exe`:

```bash
# 32-bit
PATH_TO\setup_x86.bat
cmake -GNinja -B build-x86
cmake --build build-x86

# 64-bit
PATH_TO\setup_x64.bat
cmake -GNinja -B build-x64
cmake --build build-x64
```

Replace `PATH_TO` with the folder containing your MSVC setup scripts.

### MinGW-w64

Run from your MinGW environment with a compiler matching the target bitness:

```bash
cmake -G "MinGW Makefiles" -B build-mingw
cmake --build build-mingw
```
