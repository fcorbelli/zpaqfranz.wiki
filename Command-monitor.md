_What is Windows writing in the background? The USN journal knows._

## Quick summary
**Windows 64 bit only.** `monitor` analyzes the NTFS USN Journal to detect background changes. Audit mode only: it detects changes but does NOT archive them (yet).

## Power user usage
- `-n sec` polling interval in seconds (default: 10)

## Lo spiegone
The command is dispatched as `Q` to `monitor()` (inside `#ifdef ZPAQFULL` and `#ifdef _WIN64`). Up to 65.5f the whole code was also inside `#ifdef SFTP`, so a Win64 build without SFTP recognized the command but did not run it; fixed in 65.5g. It is not in the builds made with `-DOPEN`, nor in the 32 bit Windows builds (the help no longer lists it there).

## Real-world examples
Monitor the entire C: drive
```
zpaqfranz monitor z:\1.zpaq c:\
```
Monitor a path every 100 seconds
```
zpaqfranz monitor z:\1.zpaq c:\zpaqfranz -n 100
```
