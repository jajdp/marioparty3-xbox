# Dependencies

*(Español: [DEPENDENCIES.es.md](DEPENDENCIES.es.md))*

## What the scripts bring, and in which version

`preparar.ps1` brings the game and its libraries at those exact commits, and checks Zig by its SHA-256.

| | Version |
|---|---|
| [Mario Party 3: Recompiled](https://github.com/n64hub/mario-party-3-recomp), the game | v0.2.13, commit `5e6ea2d8`. GPL-3.0 |
| Its libraries, at the commits the game itself names | [RT64](https://github.com/rt64/rt64) `5473732a`, which brings [plume](https://github.com/renderbag/plume) `d890ac89` · [N64ModernRuntime](https://github.com/N64Recomp/N64ModernRuntime) `cdf5abbd`, which brings [N64Recomp](https://github.com/N64Recomp/N64Recomp) `81213c18` · [RecompFrontend](https://github.com/N64Recomp/RecompFrontend) `b2c5c18d` · [mario-party-engine](https://github.com/n64hub/mario-party-engine) `74c65210` |
| The changes those libraries need for the game, which it puts on them itself | [N64Recomp-browser](https://github.com/n64hub/N64Recomp-browser) `7e5d2243`. They are for its version for the browser, and the one for the PC has them too |
| The decompilation of the game, for the names of its functions | [marioparty3](https://github.com/mariopartyrd/marioparty3) `00e1059e` |
| SDL2 2.28.5, dxcompiler, FreeType and libuwp, already built for the console | From [worleydl/uwp-dep](https://github.com/worleydl/uwp-dep), branch `rt64`, commit `ac41fe92`. Each with its license, in its `lic` folder; `dxil.dll` is Microsoft's, on Microsoft's terms |
| [Zig](https://ziglang.org), for the clang inside it. It does not go in the package | 0.14.1, with clang 19.1.7. SHA-256 `554f5378228923ffd558eac35e21af020c73789d87afeabf4bfd16f2e6feed2c` |

**With another version of the game**, what may not fit is `patches/`. Nobody has tried it here. Its authors publish new ones very often, and this
recipe stays on v0.2.13.

## What you bring

| | |
|---|---|
| Your ROM | *Mario Party 3*, the US one, 32 MB. SHA-1 `6beb80ff822b96bcf85dcdb512e8b2b7969d8259` |
| Visual Studio 2022 | With **Desktop development with C++**, **C++ Clang Compiler for Windows** and **Universal Windows Platform tools**. The compiler, CMake and Ninja, the console's libraries, and `makeappx` and `signtool` come from there |
| Git | Any recent version |
| Python | 3.10 or newer. Nothing is installed into it |
| PowerShell | The **5.1** that comes with Windows. The commands have `-ExecutionPolicy Bypass` because a fresh Windows does not run scripts |
| An Xbox | Series X or Series S, in **Developer Mode**, with a profile signed in |
