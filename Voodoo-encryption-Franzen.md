# Franzen Encryption System

_Yes, the **Franz**-en-coder 😄_

---

## In short

Franzen is the encryption layer of zpaqfranz.  
Add `-franzen` and a password to the usual commands, and the archive exists only in encrypted form, as `name.zpaq.franzen`.

```
zpaqfranz a backup.zpaq c:\data -franzen MyLongPassword
zpaqfranz t backup.zpaq -franzen MyLongPassword
zpaqfranz x backup.zpaq -franzen MyLongPassword -to c:\restore
```

_(`backup.zpaq` and `backup.zpaq.franzen` are both accepted as the name of the archive.)_

- **Modern, authenticated encryption**: ChaCha20-Poly1305 for the data, Argon2id for the password.
- **Every 64 KB block is sealed on its own**: a wrong password or a changed byte is detected, never decrypted into silent garbage (the known limits are in the [Threat Model](#threat-model)).
- **Append-only**: new versions are added at the end, the start of the file never changes, so `rsync --append` sends only what is new.
- **Nothing to install**: since 65.18 the cryptography is built into zpaqfranz (franzsodium). libsodium is no longer needed.

### Speed

With today's zpaqfranz, Franzen is **faster than zpaq's classic AES-256** (`-key`), above all when writing an archive. From the fastest to the slowest:

1. **Franzen alone** (`-franzen`)
2. **AES alone** (`-key`)
3. **AES + Franzen** together (`-key ... -franzen ...`): two layers of encryption cost more than one.

The reason: zpaq's AES-256 is portable C code that does not use the AES instructions of modern CPUs. ChaCha20-Poly1305 was designed to be fast in software, and zpaqfranz's engine uses the vector units of the CPU (SSE2 on every x86-64, AVX2 when the CPU has it). One core encrypts and authenticates about 1.2 GB/s on a Ryzen 9 7950X3D, far more than the rate at which a compressed archive is written.

One cost is there on purpose: turning the password into a key (Argon2id) takes about half a second and 256 MB of RAM. That is what makes password guessing expensive. It happens once per run.

### How safe is it?

Honestly, it is hard to say. The history of cryptography is full of schemes that looked sound and turned out to be flawed years later.

I think Franzen is robust, and I believe it is well implemented, and therefore reliable. But I cannot guarantee anything, just as there is no guarantee for zpaqfranz in general. Try it, and use it if you like it.

What this opinion rests on:

- **Nothing home-made in the cryptography.** Franzen uses standard, widely studied building blocks: ChaCha20-Poly1305 (RFC 8439, the same construction used by TLS 1.3 and WireGuard) and Argon2id (RFC 9106, winner of the Password Hashing Competition). What is zpaqfranz's own is the way they are put together: the file format.
- **Checked against the references.** The built-in engine passes the official test vectors of the RFCs, and it was compared with libsodium byte by byte: 200,000 random encryptions and decryptions and 10,001 key derivations gave exactly the same results, on Windows, Linux and BSD, 32 and 64 bit.
- **The same bytes everywhere.** In a deterministic test mode (fixed salt and nonces: for tests only, never for real data), archives written on very different systems (ESXi with a 2006 compiler, FreeBSD, NAS on x86 and ARM) are identical to the byte, and Windows reads them.
- **Self-test.** `zpaqfranz franzen autotest` runs the internal tests of the Franzen code; `zpaqfranz autotest -all -to <empty folder> -franzen pippo` runs the bigger suite with Franzen.

What it has **not** had: an independent audit. Neither the Franzen format nor franzsodium has been reviewed by an outside cryptographer. Its known limits are listed in the [Threat Model](#threat-model).

**What Franzen is for.** Its goal is one: nobody without the password reads the data. It is not meant to be armored against every kind of cryptographic attack on the file itself, such as forging or rearranging its pieces. The format could be refined further (binding each block to its position, authenticating every byte of the header, a nonce of its own for the password check), but none of that would protect the data any better, and protecting the data is what I care about.

### The engine: franzsodium (built in) and libsodium (optional)

Up to 65.17 Franzen needed **libsodium**, an external library (a DLL on Windows, a package on Linux, BSD and macOS). Since 65.18 Franzen uses **franzsodium**, built into zpaqfranz:

- the nine functions Franzen needs, with the same interface as libsodium: ChaCha20-Poly1305 (IETF), Argon2id, random bytes, wiping of memory;
- taken from **Monocypher 4.0.2** (its license is in the source), plus ChaCha20 with SSE2 and AVX2 (AVX2 chosen at run time, if the CPU has it) and Poly1305 with 64-bit arithmetic where the compiler allows it; plain portable C everywhere else (ARM, 32 bit, old compilers);
- random bytes come from the operating system: RtlGenRandom on Windows, arc4random on macOS and the BSDs, getrandom (or `/dev/urandom`) on Linux;
- nothing to install, nothing to download, no DLL next to the executable. This also brings Franzen to builds that never had it: 32-bit Windows, NAS and ESXi.

**The file format is the same.** A file written with franzsodium and one written with libsodium are the same format: each engine reads the files of the other (tested in both directions).

**Which engine is at work:** the "Creating/Appending Franzen" banner is **cyan** with franzsodium and **magenta** with libsodium; with `-verbose` a line says it, for example `Franzen with franzsodium (ChaCha20 AVX2+SSE2, Poly1305 64 bit), not libsodium`.

Raw speed of the engines, one core, measured with the test bench on the same PC (Ryzen 9 7950X3D; Fedora in a virtual machine):

| Encryption + authentication, one core | Windows | Linux (Fedora) |
|:--------------------------------------|--------:|---------------:|
| franzsodium, AVX2 | 1,241 MB/s | 1,188 MB/s |
| franzsodium, SSE2 only | ~900 MB/s | ~860 MB/s |
| libsodium | 1,039 MB/s (1.0.18, the DLL zpaqfranz used) | 1,546 MB/s (1.0.22) |

A recent libsodium is still faster on the bare cipher (its Poly1305 is vectorized). In an archive run the difference does not show: both are far faster than compression and disk. Key derivation (Argon2id, 256 MB) takes about 0.44 s with franzsodium against 0.28 s with libsodium 1.0.18, once per run.

#### libsodium, optional: `-libsodium`

- `-libsodium` makes Franzen use libsodium, loaded at run time, as zpaqfranz did up to 65.17. **It is left for debugging and comparison, and over time it will probably be removed.**
- **If you do not put `-libsodium` on the command line, it has no effect at all**: libsodium is not looked for, not loaded, not downloaded.
- `-sodiumcheck` (debug only): every call is made by both engines and the results are compared byte by byte; a difference is an ERROR (exit code 2). What is written is what libsodium gave.
- `-franzsodium` asks for the built-in engine (it wins over `-libsodium`). It is the default anyway.
- Where `-libsodium` can find the library:
  - **Windows 64 bit**: `libsodium.dll` in the folder of `zpaqfranz.exe`, taken only if its SHA-256 is the expected one; otherwise extracted from `zpaqfranz-full.exe` (it has the DLL inside), otherwise downloaded and checked against the same hash.
  - **Linux, BSD**: the system library (`apt install libsodium23`, `pacman -S libsodium`, `pkg install libsodium`...), found by `dlopen`. A static binary cannot load it.
  - **macOS**: `libsodium.dylib` (`brew install libsodium`; the Homebrew and MacPorts folders are searched).
  - **32-bit Windows, NAS, ESXi**: these builds have no libsodium support. There `-libsodium` and `-sodiumcheck` stop at once with an error (exit code 2), and nothing is done.
- For who compiles: libsodium support is under `#define ZPAQLIBSODIUM`; comment it out to build without it.

The "open" build of zpaqfranz has no Franzen at all: `-franzen` stops with an error, and nothing is written.

---

## What Problem Does Franzen Solve?

When you encrypt a backup archive for cloud storage, you typically face three painful trade-offs:

1. **Speed vs. Security**: the encryption must not slow down a backup that writes hundreds of megabytes per second.
2. **Integrity vs. Cost**: zpaq's built-in AES-256 (CTR mode) hides the data, but it has no authentication of its own: it cannot tell a changed archive from a good one. To check an archive you test it (`t`): decrypt and decompress everything. That takes time and CPU.
3. **Encryption vs. rsync**: most encrypted formats rewrite the file header on every update, forcing tools like `rsync` to retransmit the entire file even if only a few megabytes were added.

**Franzen** addresses all three. It wraps any file (typically a `.zpaq` archive) in a layer of modern, block-based authenticated encryption that is:

- **Parallel**: every 64 KB block is cryptographically independent, so blocks can be encrypted, decrypted and checked by many threads at once.
- **Rsync-friendly**: the file header is immutable; new data is strictly appended; `rsync --append` transfers only the delta.
- **Verifiable without decompressing**: each block carries its own authentication tag, so the whole file can be checked with nothing written to disk.

---

## Architecture

### Independent Block Processing

Every 64 KB data block is encrypted on its own, with its own random nonce, and carries its own Poly1305 authentication tag. No block depends on another:

```
Block 0:  [Nonce₀ (12 B)] [Ciphertext₀ (64 KB + 16 B tag)]
Block 1:  [Nonce₁ (12 B)] [Ciphertext₁ (64 KB + 16 B tag)]
  ...
Block N:  [Nonceₙ (12 B)] [Ciphertextₙ (≤ 64 KB + 16 B tag)]   ← last block, variable size
```

- **Multi-threading**: the standalone `franzen` command, with `-ssd -tN`, splits the blocks among N threads. When an archive is read (`t`, `x`...), every thread of zpaqfranz decrypts the blocks it reads. When an archive is written (`a`), the blocks are encrypted in the order the archive is written, one stream: about 1.2 GB/s on one core.
- **Random-access decryption**: you can decrypt the last block of a 100 GB file without reading the preceding 99 GB.
- **Granular integrity**: a damaged block is detected and reported on its own; the other blocks still decrypt.
- **What a tag does not cover: the position.** The tag of a block covers its content, not its place in the file. Whole blocks swapped, repeated or moved are not noticed by Franzen itself (see the [Threat Model](#threat-model)).

### Append-Only / Rsync-Friendly Design

Backup workflows often append incremental data to an existing archive. Tools like `rsync` rely on the beginning of a file remaining stable: if the header changes, `rsync` retransmits everything.

Franzen uses an **immutable header** strategy:

1. **Header**: written once at creation. Contains the Argon2id salt and cost parameters. It is _never_ modified afterwards.
2. **Footer**: the mutable metadata (logical size, segment tracking, authentication tag) is stored at the _end_ of the file.
3. **Append behavior**: when new data is added, the old footer is left in place as inert padding, new encrypted blocks are written after it, and a new footer is written at the new end of the file.

**Result:** `rsync --append` sees that the header and all existing blocks are unchanged, and transfers only the newly appended bytes. For a 100 GB archive that grew by 500 MB, only ~500 MB is transferred.

**An update that does not finish** (the process killed, the power gone, the disk full) leaves blocks after the last good footer and no footer at the end. Such a file is still read up to its last complete update, with a warning; the next `a` cuts the unfinished rest away and continues from there.

### Segment Cache

Because multiple updates leave orphaned footers scattered through the file, Franzen reconstructs the logical layout at open time:

```
[HEADER (144 B)]
[Segment 1 blocks ... ]  [Footer₁ (84 B)]      ← orphaned
[Segment 2 blocks ... ]  [Footer₂ (84 B)]      ← orphaned
[Segment 3 blocks ... ]  [Footer₃ (84 B)]      ← active (end of file)
```

The active footer stores the total logical size and the physical offset where the most recent segment starts. Franzen walks backwards through the footers and builds a small table, one entry per update, that maps logical offsets to physical ones.

---

## Use Cases

### Two Passwords: the "Zero-Knowledge" Provider Model

Franzen can wrap an archive that is already encrypted with zpaq's AES-256:

| Layer | Cipher | Key holder | Purpose |
|:------|:-------|:-----------|:--------|
| **Inner** (zpaq) | AES-256-CTR | Client only | Protects file contents, names, metadata |
| **Outer** (Franzen) | ChaCha20-Poly1305 | Client + Provider | Integrity checks, access control |

zpaqfranz writes both layers in a single pass, into a single file:

```
zpaqfranz a backup.zpaq c:\data -key ClientSecret -franzen SharedWithProvider
```

The result is `backup.zpaq.franzen` (magic `FRENZEN`): AES inside, Franzen outside, two passwords, two salts, two key derivations. No cleartext `.zpaq` is written.

**Workflow:**

1. The client creates the archive with both passwords.
2. The client sends `backup.zpaq.franzen` to the provider (`rsync --append` for the following versions).
3. The client shares _only_ the Franzen password with the provider.

**Why this matters:**

- **End-to-end privacy**: the provider can verify integrity without seeing the contents (it lacks the inner AES key).
- **Server-side verification**: the provider checks every block, with many threads, without ever seeing the data:
  ```
  zpaqfranz franzen test backup.zpaq.franzen -franzen SharedWithProvider -ssd -t8
  ```
- **Defense in depth**: if one of the two ciphers were someday broken, the other layer would still protect the data.

### Interrupted Updates (and Ransomware)

- New data is always appended _after_ the existing content. Previous segments are never overwritten.
- An interrupted update leaves every earlier block untouched: zpaqfranz reads the file up to its last complete update, and the next `a` continues from there. Only the unfinished update is lost.
- **Ransomware**: Franzen alone is not a defense (a program that can write to the archive can destroy it, like any other file). What protects is a copy that ransomware cannot reach: another machine, an offline disk, a provider with read-only snapshots. Franzen's append-only design makes keeping that copy up to date cheap: `rsync --append` sends only the new bytes.

### Rapid Integrity Verification

Verifying a file does not require decompressing it or writing anything to disk:

1. Read each block's nonce and ciphertext.
2. Verify the Poly1305 tag (this needs the key: whoever verifies needs the Franzen password).
3. Throw the decrypted data away.

The work is split among the threads, so the check runs at the speed of the disk. `franzen test` checks the Franzen layer only; `t` tests the whole archive (decompression, hashes) and needs every password.

---

## Using Franzen

### With the archive commands

| What | Command |
|:-----|:--------|
| Create or update a Franzen archive | `zpaqfranz a backup.zpaq c:\data -franzen pw` |
| AES inside, Franzen outside | `zpaqfranz a backup.zpaq c:\data -key aespw -franzen pw` |
| Test | `zpaqfranz t backup.zpaq -franzen pw` |
| Extract | `zpaqfranz x backup.zpaq -franzen pw -to c:\restore` |
| List | `zpaqfranz l backup.zpaq -franzen pw` |
| Multipart backup (parts and index as `.franzen`) | `zpaqfranz backup z:\prova.zpaq c:\nz -franzen pw` |
| Check that backup | `zpaqfranz testbackup z:\prova.zpaq -paranoid -franzen pw` |
| Change the Franzen password | `zpaqfranz password z:\f.zpaq z:\g.zpaq -franzen old -franzen2 new -verify` |
| Repack an AES archive into a Franzen one | `zpaqfranz repack z:\1.zpaq -to z:\2.zpaq -all -key old -key2 . -franzen2 pw` |

With `-key` too, give both passwords to every command (`-key aespw -franzen pw`).

What is written:

- `-franzen` alone, or with `-key`: **only** `name.zpaq.franzen`. The cleartext `.zpaq` is never opened.
- `-chunk` and `backup`: every part (and the index of a backup) is a Franzen file of its own; the parts share the salt of the first one.
- `-debug` when the archive is created: **both** `name.zpaq` and `name.zpaq.franzen`, to compare them. A test mode, not for real data.
- A write that fails on a Franzen file (disk full, I/O error) ends the run with an ERROR (exit code 2), never "all OK".

### Standalone: the `franzen` command

Franzen can also encrypt **any file** on its own: a database dump, a disk image, a VM snapshot.

| Operation | Command |
|:----------|:--------|
| Encrypt (output name automatic) | `zpaqfranz franzen dump.sql -franzen pw` |
| Decrypt (output name automatic) | `zpaqfranz franzen dump.sql.franzen -franzen pw` |
| Encrypt with explicit output | `zpaqfranz franzen dump.sql -franzen pw -to backup.franzen` |
| Decrypt with explicit output | `zpaqfranz franzen dump.sql.franzen -franzen pw -to restored.sql` |
| Multi-threaded | `zpaqfranz franzen dump.sql -franzen pw -ssd -t8` |
| Test every block (no output) | `zpaqfranz franzen test dump.sql.franzen -franzen pw` |
| Check the password only | `zpaqfranz franzen ispasswordok dump.sql.franzen -franzen pw` |
| Dump the structure | `zpaqfranz franzen dump dump.sql.franzen -franzen pw` |
| Dump every block + nonce uniqueness check | `zpaqfranz franzen dump dump.sql.franzen -franzen pw -all` (`-n 20`: first and last 20) |
| Internal self-test | `zpaqfranz franzen autotest` |

- **Encrypt or decrypt** is decided by the file: a Franzen file is decrypted, anything else is encrypted.
- **Output names**: `file` gives `file.franzen`, and back. If that name exists, `file.encrypted.franzen` or `file.franzen.decrypted` is used; if that one exists too, the command stops. Nothing is ever overwritten.
- **Threads**: one by default; `-ssd` turns on multi-threading, `-tN` sets how many.
- `franzen test` decrypts and checks every block, writing nothing. `franzen ispasswordok` reads only the header: it takes the same time whatever the size of the file.

### Passwords

- **The password goes right after `-franzen`**: `-franzen MyLongPassword`. A `-franzen` with nothing after it, followed by another switch, or with an empty value (`-franzen "$PW"` with `PW` not set) is an error (exit code 2), and nothing is done. The same for `-franzen2`. (Up to 65.18h such a `-franzen` was ignored, and the archive was written in clear.)
- **Opening an existing Franzen archive without `-franzen`** (leave the switch out): zpaqfranz asks for the password on the console (no echo). With no console (scripts, cron) it stops with an error instead of waiting. `-key` without a value asks too.
- **Keep passwords off the command line** where you can: on Linux and macOS the arguments of a command are visible to all users via `ps` and end up in the shell history. In scripts use the environment variables `FRANZFRANZEN` (for `-franzen`) and `FRANZKEY` (for `-key`), and unset them right after; at the console, `set +o history` (bash) or a leading space with `setopt HIST_IGNORE_SPACE` (zsh).
- **Length**: up to 255 bytes. A longer `-franzen` password is refused when an archive is created.
- **Strength**: Argon2id slows guessing down a lot, but it cannot save a weak password. `zpaqfranz franzen dump` rates the password (length, character classes, entropy, estimated brute-force time) and flags anything under 8 characters.
- **Keyfile** (`-keyfile`, AES layer only): the content of a file (4 KB to 50 MB, at least 7.5 bit/byte of entropy: a JPEG, a `.zip`) is combined with the `-key` password: something you know plus something you have. `zpaqfranz work keyfile file` checks a file and shows its key, to keep on paper. Keep a copy of the keyfile: without it the data cannot be recovered, even with the password.

---

## Cryptographic Foundations

- **ChaCha20-Poly1305** (IETF, RFC 8439): confidentiality and tamper detection in one pass, a 16-byte tag per block. No lookup tables, so no cache-timing leaks. The data blocks are encrypted with no associated data; the header and the footers are authenticated as associated data.
- **Argon2id** (RFC 9106): memory-hard key derivation, so every guess costs a lot of RAM. zpaqfranz uses 3 passes and 256 MB, with a random 16-byte salt per file (a multipart archive: the salt of its first part); the key is derived once per run and kept for all threads and parts. The two parameters are stored in the header: change them, and the key comes out different and the password check fails.
- **Nonces**: a fresh random 12-byte nonce every time a block, a footer or the header is written, also when a block is rewritten in place. The same file encrypted twice with the same password gives completely different bytes (the salt is random too). With random 96-bit nonces the usual safety limit is about 2³² blocks per key: 256 TB with 64 KB blocks.

---

## File Format Specification (Version 4)

Files written today are **version 4**. Version 3 (the same layout, before the `FRENZEN` magic existed) is still read. All numbers are little-endian.

**Header** (offset 0, 144 bytes, written once, never modified):

| Offset | Size | Field | Description |
|-------:|-----:|:------|:------------|
| 0 | 8 | `magic` | `"FRANZEN\x1a"` (Franzen only) or `"FRENZEN\x1a"` (AES inside + Franzen) |
| 8 | 16 | `auth_tag` | Poly1305 tag over `key_check_tag`, `salt`, `block_size`, `quickhash`, `version`, `pad` |
| 24 | 16 | `salt` | Random salt for Argon2id |
| 40 | 16 | `key_check_tag` | Tag of an empty message: a fast check of the password |
| 56 | 8 | `block_size` | Plaintext block size (default 65,536; a power of two from 4 KB to 16 MB) |
| 64 | 16 | reserved | Zero |
| 80 | 8 | `quickhash` | Reserved (currently zero) |
| 88 | 8 | `version` | 4 (3 is still read) |
| 96 | 8 | `opslimit` | Argon2id passes |
| 104 | 8 | `memlimit` | Argon2id memory (bytes) |
| 112 | 16 | reserved | Zero |
| 128 | 4 | `pad` | Zero |
| 132 | 12 | `header_nonce` | Nonce of the password check and of the header tag |

**Data block** (repeated): `[nonce 12 B][ciphertext N B + Poly1305 tag 16 B]`, with _N_ ≤ `block_size`; the last block of each update may be shorter (no padding). A full block takes 65,564 bytes on disk.

**Footer** (84 bytes, a new one at the end of every update; the old ones stay):

| Offset | Size | Field | Description |
|-------:|-----:|:------|:------------|
| +0 | 8 | `file_data_size` | Total logical plaintext size (all segments) |
| +8 | 8 | `crc32` | Reserved (currently zero) |
| +16 | 8 | `prefix_crc32` | Reserved (currently zero) |
| +24 | 8 | `prefix_size` | Reserved (currently zero) |
| +32 | 8 | `segment_count` | Number of updates (segments) |
| +40 | 8 | `segment_data_size` | Plaintext size of the most recent segment |
| +48 | 8 | `segment_start_offset` | Physical offset where the most recent segment begins |
| +56 | 12 | `footer_nonce` | Nonce of the footer tag |
| +68 | 16 | `footer_auth_tag` | Poly1305 tag over the seven fields above |

**Overhead**: 28 bytes per 64 KB block (0.043%), plus 228 bytes (header and footer), plus 84 bytes for every further update. A 1 GiB file written in one go: 458,980 bytes.

---

## Threat Model

**Franzen protects against:**

- Unauthorized access to the data at rest (ChaCha20-Poly1305, with an Argon2id-derived key).
- Silent data corruption (bit rot): the tag of every block detects it.
- Altered bytes in the data blocks, in the footers and in the header fields that matter.
- Brute-force password guessing: 256 MB of RAM and 3 passes for every guess.
- Nonce reuse: a fresh random nonce for everything written.
- Interrupted writes: the previous updates stay intact and readable.

**Franzen does _not_ protect against:**

- **Block reordering.** Whole blocks swapped, repeated or moved (also between the parts of a multipart archive, which share one key) are not noticed by Franzen. Inside a zpaq archive, zpaq's own hashes catch it (`t`, `x`). For a file encrypted with the standalone `franzen` command, keep a hash of the original if this matters.
- **Older copies (rollback).** An older, complete version of the file, or the file cut back to one of its earlier footers, is a valid Franzen file. To know you have the latest version, compare sizes or hashes with what you expect.

  These two are limits of integrity, not of confidentiality: in neither case can anyone read the data without the password (see [What Franzen is for](#how-safe-is-it)).
- **A key in the memory of the running process.** The key must be in RAM while data is encrypted and decrypted; a memory dump of the running process can contain it. `-memzero` wipes keys and buffers as soon as they are no longer needed (slower): it shortens the window, it does not close it.
- **A compromised operating system.** Whoever controls the system can read keys, plaintext and passwords as they are typed. No user-space encryption can defend against that.
- **Weak passwords.** Argon2id slows guessing down; it cannot make a weak password strong (see [Passwords](#passwords)).
- **Traffic analysis.** File sizes, timestamps and I/O patterns stay visible: Franzen encrypts the _content_, not the _existence_ of the data.

---

_Franzen is part of [zpaqfranz](https://github.com/fcorbelli/zpaqfranz), a Swiss Army knife for backup and archiving._