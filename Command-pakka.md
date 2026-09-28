_Output for third-party programs: zpaqlist-compatible, or catpaq._

## Quick summary
`pakka` creates a zpaqlist-compatible listing, for third-party extractors and GUIs. It is in every build (up to 65.5f the integrated help listed it only on Windows). With `-catpaqmode` it generates the output for [catpaq](catpaq).

## Power user usage
- `-all` all versions
- `-distinct` do not deduplicate the output
- `-until X` version X
- `-out thefile` write the output on thefile
- `-catpaqmode` catpaq output

## Lo spiegone
Dispatched as command `.` to `pakkalist()`. Not to be confused with the [PAKKA Windows 32 bit extractor](PAKKA-Windows-32-bit-extractor).

## Real-world examples
List to a file
```
zpaqfranz pakka h:\zarc\1.zpaq -out z:\default.txt
```
Without the de-duplicator; version 10
```
zpaqfranz pakka h:\zarc\1.zpaq -all -distinct -out z:\default.txt
zpaqfranz pakka h:\zarc\1.zpaq -until 10 -out z:\10.txt
```
For catpaq
```
zpaqfranz pakka h:\zarc\1.zpaq -catpaqmode
```
