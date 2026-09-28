_What is Windows writing in the background? The USN journal knows._

## Sintesi rapida
**Windows 64 bit only.** `monitor` analyzes the NTFS USN Journal to detect background changes. Audit mode only: it detects changes but does NOT archive them (yet).

## Uso poweruser
- `-n sec` polling interval in seconds (default: 10)

## Lo spiegone
The command is dispatched as `Q` to `monitor()`. In the 65.5f source that dispatch line is inside `#ifdef ZPAQFULL`, `#ifdef SFTP` and `#ifdef _WIN64`: a Win64 build without SFTP recognizes the command but does not run it.

## Esempi dal mondo reale
Monitor the entire C: drive
```
zpaqfranz monitor z:\1.zpaq c:\
```
Monitor a path every 100 seconds
```
zpaqfranz monitor z:\1.zpaq c:\zpaqfranz -n 100
```
