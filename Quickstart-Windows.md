There are three versions of the zpaqfranz binary already compiled by me

### 1) zpaqfranz.exe

This is the 64 bit "normal" version
```
zpaqfranz v58.9e-JIT-GUI-L,HW BLAKE3,SHA1/2,SFX64 v55.1,(2023-08-23)
```
In this example  
- release 58.9e
- JIT _with Just In Time compiling of PAQL opcodes to amd64 machine code_
- GUI _with -gui, the console GUI, enabled_
- L _Little Endian CPU_
- HW BLAKE3 _with hardware accelerated Blake3 hasher_
- SHA1/2 _with hardware SHA1/SHA256 acceleration, if detected_  
- SFX64 _with Windows-64 bit SFX module, version 55.1_


### 2) zpaqfranz32.exe

This is the 32 bit version. Use max 2GB of RAM, and max 2 threads
```
zpaqfranz v58.10a-JIT-GUI-LSFX32 v55.1,(2023-08-25)
```
In this example  
- release 58.10a
- JIT _with Just In Time compiling of PAQL opcodes to amd64 machine code_
- GUI _with -gui, the console GUI, enabled_
- L _Little Endian CPU_
- SFX32 _with Windows-32 bit SFX module, version 55.1_

### 3) zpaqfranzhw.exe

This is a special 64 bit with HW acceleration, to be enabled by "hand" with the -hw switch
```
zpaqfranz v58.9e-JIT-GUI-L,HW BLAKE3,SHA1,SFX64 v55.1,(2023-08-23)
```
In this example  
- release 58.9e
- JIT _with Just In Time compiling of PAQL opcodes to amd64 machine code_
- GUI _with -gui, the console GUI, enabled_
- L _Little Endian CPU_
- HW BLAKE3 _with hardware accelerated Blake3 hasher_
- SHA1 _with hardware SHA1 acceleration, to be enabled with -hw_  
- SFX64 _with Windows-64 bit SFX module, version 55.1_

### What's the difference for zpaqfranz.exe and zpaqfranzhw.exe ?
_zpaqfranz.exe autodetect and HW accelerate SHA1 and SHA256, if any. zpaqfranzhw HW accelerate SHA1 if -hw switch is used, via a different asm code. zpaqfranzhw is (a bit) faster than zpaqfranz.exe, when used (for example) on AMD Ryzen. The difference is modest. As you can guess I use… a Ryzen machine for development :-) _
