# T3ER Patch for Taxi 3: Extreme Rush

Unofficial patch for **Taxi 3: Extreme Rush** (Team6 Game Studios, 2005) that fix problem with multiplayer on newer versions of Windows.
It is a single `d3d9.dll` proxy placed next to `Extreme Rush.exe`. **No original game files are modified**.

### NOTE
The patch was developed for the **Polish version** of the game (`1.0`) and was also tested on that version. 
There is **no guarantee** that it will work on other versions of the game.

Playing over the internet is **not** covered: the game's master server (`team6-games.com`)
no longer provides the lobby service. LAN or a virtual LAN (Radmin VPN, ZeroTier, ...) works.

### Fixed

- **LAN: "create server" button did nothing.**
  - Flow: the LAN create-server handler (`0x4128D0`) calls the host start routine
    (`0x51E7B0`, port `0x617E` = 24958, empty host string) which creates a UDP
    broadcast socket and a TCP listening socket through the helper at `0x51E600`.
  - Cause: the helper converts the host string with `inet_addr()` and aborts when
    the result is `INADDR_NONE`. For the empty host string used by the server this
    is an error on current Windows, so both sockets failed, `0x51E7B0` returned 0 and
    the handler silently cleaned up and returned (no message, no log).
  - Fix: at `0x51E630` the 9-byte sequence
    `cmp ebx,-1 / je fail` (`83 FB FF 0F 84 B9 00 00 00`) is replaced in memory with
    `cmp ebx,-1 / jne +2 / xor ebx,ebx / nop / nop` (`83 FB FF 75 02 33 DB 90 90`),
    i.e. `INADDR_NONE` is treated as `INADDR_ANY` (0.0.0.0).

## Installation

1. Download the latest release from **[Releases](../../releases)**.
2. Use the **original, unmodified** `Extreme Rush.exe`.
3. Copy `d3d9.dll` into the game folder (next to `Extreme Rush.exe`).
4. Start the game. To uninstall, delete `d3d9.dll`

## Building

Source is a single freestanding C file (`src/d3d9_proxy.c`, no CRT, no import libs).

- **mingw-w64** (untested by the author, should work):
  `i686-w64-mingw32-gcc -O2 -ffreestanding -nostdlib -shared -s -Wl,--entry,_DllMain -o d3d9.dll src/d3d9_proxy.c d3d9.def`
- **GNU binutils on Linux, no mingw**: `sh build.sh` (gcc `-m32`, ld, objcopy,
  readelf, python3). `tools/mkdll.py` packs the linked image into a PE32 DLL.
  The result is in `build/d3d9.dll`. The binary in `release/` was built this way.
- Parser test (needs any PE DLL with known exports): `sh tests/run_tests.sh unicows.dll`

## Credits

- Patch: **Grzelciu**
- Multiplayer testing: **Ace480**, thanks for testing the multiplayer over Radmin VPN!

Not affiliated with Team6 Game Studios or the owners of *Taxi 3: Extreme Rush*/Engine Six.
This repository contains no game code or assets: only addresses and short byte sequences
for patching a copy of the game you legally own. Provided as is, without warranty.
Antivirus software may flag any DLL that patches another process's memory; the source
is here so you can review and build it yourself.

