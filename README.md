# Microsoft Visual C++ 6.0 SP4 (MSVC v6.0 / 12.00)

Visual C++ 6.0 Service Pack 4 (August 2000) tree WITH the compiler `Bin` —
the piece the archaic-msvc `msvc600_sp4` repo omits (headers/libs only).
This repo is the archaic tree plus `VC98/bin`, so it can compile out of
the box.

- Product: Microsoft Visual C++ 6.0 Service Pack 4 (2000)
- Compiler: `VC98/bin/CL.EXE` 12.00.8804 (the SP4+ driver — byte-identical
  to the SP5/SP6 driver; SP4 was the first SP to change the compiler)
- `VC98/bin/CL.EXE` sha256: `1bf99f206271ecdbd13da2829192ea2c02e2a44c740b8d72935d5d9cb753b156`

## Source & provenance

- `VC98/atl crt debug include lib mfc redist setup`: archaic-msvc
  `msvc600_sp4` (https://github.com/archaic-msvc/msvc600_sp4) — the
  SP4-updated product tree (headers/libs).
- `VC98/bin`: the decomp.me `msvc6.4` mirror
  (https://github.com/OmniBlade/decomp.me/releases/download/msvcwin9x/msvc6.4.tar.gz,
  sha256 `6d4ef930390ca7481ae5b63ea3bf00d62e0993cd95f1d6f42ba06bb30f993c57`) —
  verified **byte-identical** to the official Visual Studio 6.0 SP4 CD
  (archive.org item `microsoft-visual-studio-6-sp4-x05-78387-x05-78367d1-2000-microsoft-cd`,
  part numbers X05-78387 / X05-78367D1) for `cl.exe`, `c1.dll`,
  `c1xx.dll`, `link.exe`, `cvtres.exe` (sha256-verified), plus the full
  8804-era toolset and `MSPDB60.DLL` in-dir.

## Usage

```bat
VC98\bin\CL.EXE /c /Foout.obj src.c
```
