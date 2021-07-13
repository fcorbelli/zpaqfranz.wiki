**Command: x extract**  
Extract files (including the contents of directories), or extract the whole archive contents if files is omitted. The file names, last-modified date, and permissions or attributes are restored as saved in the archive. If there are multiple versions of a file stored, then only the latest version is extracted (by default). If a stored file has been marked as deleted, then it is not extracted. Existing files are skipped without being overwritten. (Use **-force** to overwrite).

As files are extracted, the fragment SHA-1 hashes are computed and compared with the stored hashes. The program reports an error in case of mismatches. Blocks are only decompressed up to the last used fragment. If the archive is damaged, then zpaqfranz will extract as much as possible from the undamaged blocks.

As files are extracted, the program reports ? if the file is skipped because it already exists, or = if decompression is skipped with -force because the contents were compared and found to be identical. The date and attributes are still extracted in this case.

## Switches



## -all [N]
Extract all saved versions and not just the latest, including versions where the file is marked as deleted. Each version is shown in a separate numbered directory beginning with 0001/. Absolute paths are first converted to relative paths. In Windows, the : on the drive letter is removed. For example, foo and /foo are shown as 0001/foo. C:/foo and C:foo are shown as 0001/C/foo.
The date shown on the root directory of each version is the date of the update. The root directory listing also shows the number of updates and deletions in that version and the compressed size.
When a file is deleted, it is shown with the dates and attributes blank with size 0.
N selects the number of digits in the directory name. The default is 4.

## -f
## -force
With extract, overwrite existing output files. If the contents differ (tested by comparing SHA-1 hashes), then the file is decompressed and extracted. If the dates or attributes/permissions differ, then they are set to match those stored in the archive.

## -key password
This option is required for all commands operating on an encrypted archive. 

## -not [file]...
Do not extractfiles that match any file by name. file may contain wildcards * and ? that match any string or character respectively, including /. A match to a directory also matches all of its contents. In Windows, matches are not case sensitive, and \ matches /. In Unix/Linux, arguments with wildcards must be quoted to protect them from the shell.

## -only file...
Do not extract any files unless they match at least one argument. The rules for matching wildcards are the same as -not. The default is * which matches everything.
If a file matches an argument to both -only and -not, then -not takes precedence.

## -repack new_archive [new_password]
With extract, store the extracted files in new_archive instead of writing them individually to disk. 
So you can, for example, quickly extract all *.xls files into a new .zpaq, without extracting and repacking.
If new_password is specified, then the output is encrypted with this password. Otherwise the output is not encrypted, even if the input is.
It is an error if new_archive exists unless -force is used to allow it to be overwritten. 

Repacking is implemented by copying those D blocks (compressed file contents) which are referenced by at least one selected file. This can result in a larger archive than a new one because unreferenced fragments in the same block are also copied.

The repacked archive block dates range from the first to last update of the input archive. Using add -until with a date between these two dates will result in the date being adjust to 1 second after the last update.

With -all, the input archive is simply copied without modification except to decrypt and encrypt. Thus, the input may be any file, not just an archive. files and the options -to, -not, -only, -until, -noattributes, and -method are not valid with -repack -all.


# -sN  -summary N   -summary
Brief output (deprecated in zpaqfranz)

# -test
With extract, do not write to disk, but perform all other operations normally. extract will decompress, compute the SHA-1 hashes of the output, report if it differs from the stored value, but not compare, create or update any files. With -index, test for errors but do not create an index file.

# -tN -threads N
_Please note the SPACE -tN and -threads N_
Extract at most N blocks in parallel. The default is 0, which uses the number of processor cores, except not more than 2 when when zpaqfranz is compiled to 32-bit code. Selecting fewer threads will reduce memory usage but run slower. Selecting more threads than cores does not help.

# -to name...
_Maybe the MOST IMPORTANT switch for extract_
With extract, rename internal files to external names. When files is empty, prefix the extracted files with the first name in names, inserting / if needed and removing : from drive letters.
Extracting without -to will write in the same place of original files (beware full / partial paths).
Example:
   zpaqfranz a z:\1.zpaq c:\nz\
If you
   zpaqfranz x z:\1.zpaq 
the files will be writtein into c:\nz\ (because of full-path)

If want to extract to, ex, y:\\restored\c\nz
   zpaqfranz x z:\1.zpaq -to y:\restored\

To restore into k:\\extracted\copy2\nz
   zpaqfranz x z:\1.zpaq  c:\nz\ -to k:\extracted\copy2\nz\

_Please note the matching \ at the end_





For example:

    zpaqfranz x archive file dir -to newfile newdir
extracts file as newfile and dir as newdir.

    zpaq x archive -to tmp
will extract foo or /foo as tmp/foo and extract C:/foo or C:foo as tmp/C/foo.

The -only and -not options apply prior to renaming.

# -until date | [-]version
Ignore any part of the archive updated after date or after version updates or -versions from the end if negative. Additionally, add will truncate the archive at this point before appending the next update. When a date is specified, the update will be timestamped with date rather than the current date.

A date is specified as a 4 digit year (1900 to 2999), 2 digit month (01 to 12), 2 digit day (01 to 31), optional 2 digit hour (00 to 23, default 23), optional 2 digit minute (00 to 59, default 59), and optional 2 digit seconds (00 to 59, default 59). Dates and times are always universal time zone (UT), not local time. Numbers up to 9999999 are interpreted as version numbers rather than dates. Dates may contain spaces and punctuation characters for readability but are ignored. For example:

    zpaq list backup -until 3
shows the archive as it existed after the first 3 updates.

    zpaq add backup files -until 2014/04/30 11:30
truncates any data added after April 30, 2014 at 11:30:59 universal time, then appends the update as if this were the current time. (It does not matter if any files are dated in the future).

    zpaq add backup files -until 0
deletes backup.zpaq and creates a new archive.

add -until is an error on multi-part archives or with an index. A multi-part archive can be rolled back by deleting the highest numbered parts.

Truncating and appending an encrypted archive with add -until (even -until 0) does not change the salt or keystream. Thus, it is possible for an attacker with the old and new versions to obtain the XOR of the trailing plaintexts without a password.