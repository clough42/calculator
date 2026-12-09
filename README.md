# Calculator

A physical 4-function calculator built on a Raspberry Pi Pico (PlatformIO,
Arduino framework, earlephilhower core).

## Keypad layout

4 columns x 5 rows (20 keys):

| Col1 | Col2 | Col3 | Col4 |
|------|------|------|------|
| MRC  | M+   | M-   | C    |
| 7    | 8    | 9    | ÷    |
| 4    | 5    | 6    | ×    |
| 1    | 2    | 3    | −    |
| 0    | .    | =    | +    |

- **MRC**: tap-tap toggle. First press recalls the memory value onto the
  display. An immediate second press (no other key pressed in between) clears
  the memory to 0. Any other key press resets the toggle back to "recall" for
  the next MRC press.
- **M+ / M-**: adds/subtracts the current display value to/from memory.
- **C**: full reset (current entry, pending operation, error state). Does
  **not** clear memory.
- No CE, sign-change (+/-), or percent (%) keys in this version.

## CalculatorCore API

`CalculatorCore` (see [src/CalculatorCore.h](src/CalculatorCore.h)) is a
self-contained, hardware-independent calculator engine. `main.cpp` creates one
instance at startup and interacts with it through two methods only:

- `void handleKey(KeyInput key)` — call once per key press.
- `DisplayState getDisplay() const` — returns what should currently be shown.

Behavior notes:
- Display digit count is configurable at construction (`CalculatorCore(uint8_t
  numDigits = 8)`).
- The application configures ten digits to match the TM1638 display.
- Internal arithmetic uses `double`.
- Operators chain like a standard calculator (`2 + 3 + 4 =` computes `2+3=5`
  immediately, then `5+4=9`).
- Repeated `=` presses repeat the last operator/operand against the current
  value.
- During entry, the decimal point and typed fractional zeros remain visible;
  calculated results normalize trailing fractional zeros.
- Typing more digits than the configured width allows is silently ignored.
- Divide-by-zero or results too large to display set an error state; all keys
  except `C` are ignored until cleared.

## TM1638 Display

`Tm1638Display` drives the custom 10-digit, 8-segment matrix using SPI0:

- STB: GP17
- CLK: GP18
- DIO: GP19

The pure display mapper transposes digit glyphs into the eight GRID scan rows
and ten SEG output columns. Negative values use the center segment in the blank
position immediately before the number; when all ten digit positions are in
use, the rightmost `h` channel drives the separate minus segment instead. A
decimal point is not rendered on the rightmost digit. Brightness defaults to
level 7 and can be changed from 0 to 7.

Hold **C** and tap the arithmetic **+** or **−** key to change brightness one
level at a time; `b0` through `b7` remains on the display until **C** is
released, when the calculator display is restored. Brightness resets to its
default after power cycling. Hold **C** and tap **=** to sweep each of the 80
LED positions in reverse order, at 20 ms per position, first turning each on and leaving it lit until
the full display is illuminated, then turning each off in the same order. The
external leftmost minus sign is last in both passes. The sequence repeats until
**C** is released, then the calculator display is restored. Releasing
**C** stops the sweep immediately. Pressing and releasing **C** alone clears
the calculator on release.

## Portability

`CalculatorCore.h`/`.cpp` intentionally avoid any Arduino/hardware
dependencies and use only a conservative, portable C++ subset (no STL
containers, no exceptions, no dynamic allocation) so the same code compiles
and runs both on the Pico and natively on a development workstation.

## Dependencies

The unit tests run in a **native C++ environment** on the development
workstation — no Pico or hardware required. To build and run them you need:

1. **PlatformIO** — the `pio` CLI (`pip install platformio`) or the PlatformIO
   IDE extension for VS Code. PlatformIO fetches the Unity test framework
   automatically, so nothing extra is needed for testing.
2. **A host C/C++ compiler** — the `native` environment compiles with your
   system toolchain, so GCC or Clang must be on your `PATH` (PlatformIO drives
   `g++`/`clang++`, not MSVC). The code uses C++11-era features, so **C++11 or
   newer** is required; modern toolchains default higher.

The firmware build (`pio run`) needs no manual toolchain setup — PlatformIO
downloads the Pico platform, the earlephilhower Arduino core, and the ARM GCC
toolchain on first build.

### Example: a native test environment on Windows

The steps below are one example for Windows, using MSYS2. They are not the only
option — any setup that puts a GCC or Clang on your `PATH` reaches the same
goal. MSYS2 installs to its default location, `C:\msys64`, and uses the UCRT64
environment:

1. Install MSYS2 from https://www.msys2.org/, accepting the default install path.
2. In the *MSYS2 UCRT64* terminal, update packages and install GCC:

   ```
   pacman -Syu
   pacman -S --noconfirm mingw-w64-ucrt-x86_64-gcc
   ```

3. Add the toolchain to your `PATH` so `g++` is reachable from any shell:

   ```powershell
   [Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ';C:\msys64\ucrt64\bin', 'User')
   ```

4. Restart your terminal and VS Code, then confirm the compiler is found:

   ```
   g++ --version
   ```

Add only `C:\msys64\ucrt64\bin` to your `PATH` — not the MSYS2 root, whose `bin`
holds Unix-style tools that can shadow Windows ones.

To avoid the MSYS2 installer entirely, a standalone MinGW-w64 build also works:
download one (e.g. from https://winlibs.com/), extract it to `C:\mingw64`, add
`C:\mingw64\bin` to your `PATH`, and verify with `g++ --version`.

With a compiler on your `PATH`, the suite runs with `pio test -e native` (see
the next section).

## Testing

Calculator, shortcut-state, and display-mapping unit tests run natively on the
workstation (no Pico required):

```
pio test -e native
```

The `pico` environment remains the default build target for the actual
hardware:

```
pio run
```
