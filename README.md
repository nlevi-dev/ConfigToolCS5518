# CS5518 Config Tool

An unofficial register generator for CS5518 and CS5516 MIPI DSI-to-LVDS bridges. It produces register writes for use over MIPI LP or I²C.

This C++17 and Qt 5 port is based on the original Windows utility,
**CS5518/16 Generation Tool V0.1**. It provides an English interface
on Linux and Windows.

## Attribution and licensing

[ASL Xiamen Technology Co., Ltd.](https://www.asl-tek.com/en/article/21/21.html)
lists the CS5518 in its catalogue. The chip documentation also uses the
Capstone name. This project has no affiliation with ASL or Capstone.

[MIT-0](LICENSE) covers only Levente Zsolt Nagy’s original contributions.
It grants no right to redistribute or sublicense protected material from
the vendor utility. See [NOTICE](NOTICE) for attribution and copyright details.

Both builds use Qt 5 under [LGPLv3](LICENSES/LGPL-3.0.txt), which
incorporates [GPLv3](LICENSES/GPL-3.0.txt).
Linux uses shared Qt libraries. Windows links Qt statically. To relink
the Windows application with a modified Qt build, install it for
`x64-windows-static` and rebuild in a fresh directory.

## Features

- Configure **timing parameters**: resolution presets or manual entry (pixel clock, H/V active, blank, front porch, sync width, refresh rate)
- Configure **LVDS output**: port count (single/dual), colour depth (6/8-bit), data format (SPWG/OpenLDI), per-port line routing, P/N swap, power-down per channel
- Configure **advanced signal options**: VSYNC/HSYNC/data/clock polarity inversion, PORT 0/1 swap, DE-only mode
- Configure **MIPI input**: lane count (1–4), clock source (MIPI-derived / external / internal 27 MHz)
- Select **chip variant**: CS5518 (48-pin, dual-port) or CS5516 (40-pin, single-port)
- Select **output format**: MIPI LP command or I²C
- Enable **BIST test patterns**: Color Bar, Gray Bar, Mobile Bar

The UI also exposes MIPI lane routing, per-lane P/N swaps and odd/even pixel swap.
Version 1.0 does not apply those settings to the generated writes.
Check the sequence against your board requirements before using it.

## Building

### Prerequisites

- CMake ≥ 3.16
- Qt 5 (Widgets module)
- A C++17-capable compiler

### Linux

**Build dependencies**

```sh
sudo apt install cmake qtbase5-dev
```

**Runtime dependency**

```sh
sudo apt-get install libqt5widgets5
```

**Build**

```sh
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

### Windows

These commands assume vcpkg is installed at `C:\vcpkg`.

**Build dependencies**

```powershell
C:\vcpkg\vcpkg install "qt5[essentials]:x64-windows-static"
```

**Build**

```powershell
mkdir build
cd build
cmake .. -G "Visual Studio 18 2026" -A x64 -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static
cmake --build . --config Release
```

## Contact

For corrections or rights questions, [email the maintainer](mailto:nagyleventezsolt@gmail.com),
[contact me on LinkedIn](https://www.linkedin.com/in/nlevi-dev) or
[open an issue](https://github.com/nlevi-dev/ConfigToolCS5518/issues/new).
