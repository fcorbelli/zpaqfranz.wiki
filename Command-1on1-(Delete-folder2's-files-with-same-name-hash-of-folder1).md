This is 1on1, as Julius Erving and Larry Bird Go One on One  
[My all-time favourite basketball game](https://www.youtube.com/watch?v=TEW--9yG6S0)

We want to deduplicate a folder against another one  
It is used to make a folder "lean", eliminating files that have been copy-pasted  

dry run =hash,=filename,multithread  
```
zpaqfranz 1on1 c:\dropbox -deleteinto z:\pippero2 -ssd
```

wet run 0 files too 
```
zpaqfranz 1on1 c:\dropbox -deleteinto z:\pippero2 -zero -kill
```
Real run, with XXH3, with *  
```
zpaqfranz 1on1 c:\dropbox -deleteinto z:\pippero2 -xxh3 -kill -forcezfs
```
Compare folders (-home)
```
zpaqfranz 1on1 c:\ f:\ -home -xxh3 -ssd
```

### Same or nested folders are refused (65.5)
If the source and -deleteinto are the same folder, or one is inside the other, the same physical files would be on both sides, each one a "duplicate of itself": 1on1 now stops before scanning (exit code 2). Relative and absolute paths are resolved first (on *nix symlinks too; on Windows junctions/symlinks are not resolved).
