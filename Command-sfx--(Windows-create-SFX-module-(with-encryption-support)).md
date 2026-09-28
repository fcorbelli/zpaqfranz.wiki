_A .exe that extracts itself. Encrypted, if you want._

## Sintesi rapida
`sfx` writes an SFX module (a Windows .exe that extracts the archive), with encryption support.

## Uso poweruser
- (no switch) write the SFX along the .zpaq
- `-sfx X.exe` convert a .zpaq (max 2GB) to a Windows .exe
- `-to X` extract the .zpaq from a .exe into X
- The integrated help shows this command only in the Windows builds; not in the builds made with `-DOPEN`.
- An SFX can also be made while adding: `a ... -sfx`, `-sfxto`, `-sfxforce`, `-sfxnot`, `-sfxonly`, `-sfxuntil`, see [a](Command-a-add-(Add-or-append-files-to-archive)).

## Lo spiegone
Dispatched as command `y` to `sfx()` (inside `#ifdef ZPAQFULL`).

## Esempi dal mondo reale
Create z:\1.exe
```
zpaqfranz sfx z:\1.zpaq
```
Convert 1.zpaq to 2.exe
```
zpaqfranz sfx z:\1.zpaq -sfx z:\2.exe
```
Extract the sfx module
```
zpaqfranz sfx z:\64bit.exe
```
Extract the zpaq (if any) from an exe
```
zpaqfranz sfx z:\1.exe -to z:\1.zpaq -space -force
```
