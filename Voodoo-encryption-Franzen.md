# Franzen Encryption System

_Yes, the **Franz**-en-coder 😄_

---

## What Problem Does Franzen Solve?

When you encrypt a backup archive for cloud storage, you typically face three painful trade-offs:

1. **Speed vs. Security** — Traditional stream ciphers (like zpaq's built-in AES-CBC) force encryption into a single thread, capping throughput well below what modern NVMe drives can deliver.
2. **Integrity vs. Cost** — Verifying a multi-terabyte encrypted file usually means decrypting it entirely. That takes hours, burns CPU cycles, and requires disk space for the decrypted output.
3. **Encryption vs. rsync** — Most encrypted formats rewrite the file header on every update, forcing tools like `rsync` to retransmit the entire file even if only a few megabytes were added.

**Franzen** solves all three. It wraps any file — typically a `.zpaq` archive — in a layer of modern, block-based authenticated encryption that is:

- **Parallel** — every 64 KB block is cryptographically independent, so encryption and decryption scale linearly across all available CPU cores.
- **Rsync-friendly** — the file header is immutable; new data is strictly appended; `rsync --append` transfers only the delta.
- **Verifiable without decryption** — each block carries its own authentication tag, enabling multi-threaded integrity checks at NVMe speed without ever exposing plaintext.

Franzen is built on top of **[libsodium](https://doc.libsodium.org/)**, the industry-standard cryptography library, using **ChaCha20-Poly1305** for data encryption and **Argon2id** for password-based key derivation.

---

## Architecture

### Independent Block Processing

Standard AES-CBC chains blocks together: the output of Block _N−1_ is required to encrypt Block _N_. This creates a hard sequential dependency — encryption can only run on a single thread.

Franzen breaks this chain entirely. Every 64 KB data block is encrypted with its own random nonce and carries its own Poly1305 authentication tag. The blocks are mathematically independent:

```
Block 0:  [Nonce₀ (12 B)] [Ciphertext₀ (64 KB + 16 B tag)]
Block 1:  [Nonce₁ (12 B)] [Ciphertext₁ (64 KB + 16 B tag)]
  ...
Block N:  [Nonceₙ (12 B)] [Ciphertextₙ (≤ 64 KB + 16 B tag)]   ← last block, variable size
```

**Consequences:**

- **Multi-threading** — The `encode_parallela` function spawns _N_ worker threads. Thread 1 encrypts blocks 0–100 while Thread 2 encrypts blocks 101–200 simultaneously. On modern hardware, this saturates NVMe bandwidth.
- **Random-access decryption** — You can decrypt the last block of a 100 GB file without reading the preceding 99 GB.
- **Granular integrity** — A corrupted block is detected and reported individually; the remaining file is unaffected.

### Append-Only / Rsync-Friendly Design

Backup workflows often append incremental data to an existing archive. Tools like `rsync` rely on the beginning of a file remaining stable — if the header changes, `rsync` retransmits everything.

Franzen uses an **immutable header** strategy:

1. **Header** — Written once at creation. Contains the Argon2id salt and cost parameters. It is _never_ modified afterwards.
2. **Footer** — Mutable metadata (current file size, segment tracking, authentication tag) is stored at the _end_ of the file.
3. **Append behavior** — When new data is added:
   - The old footer is simply abandoned in place (it becomes inert padding).
   - New encrypted blocks are written after the old footer.
   - A new footer is written at the new end-of-file.
   - On the next read, Franzen builds a "Segment Cache" that maps these non-contiguous regions into a single logical byte stream.

**Result:** `rsync --append` sees that the header and all existing blocks are unchanged, and transfers only the newly appended bytes. For a 100 GB archive that grew by 500 MB, only ~500 MB is transferred.

### Segment Cache

Because multiple append operations leave orphaned footers scattered through the file, Franzen reconstructs the logical layout at open time:

```
Physical file layout after 3 appends:

[HEADER (144 B)]
[Segment 1 blocks ... ]  [Footer₁ (92 B)]      ← orphaned
[Segment 2 blocks ... ]  [Footer₂ (92 B)]      ← orphaned
[Segment 3 blocks ... ]  [Footer₃ (92 B)]      ← active (end-of-file)
```

The active footer (always the last one) stores the total logical size and a pointer to the start of the most recent segment. During `open()`, Franzen walks backwards through the footers to build a vector of `(logical_offset, physical_offset, block_count)` tuples. All subsequent `read_at_to()` calls use this cache for O(1) segment lookup.

---

## Use Cases

### Double Encryption & the "Zero-Knowledge" Provider Model

Franzen is designed to layer cleanly on top of ZPAQ's native AES-256 encryption, enabling a powerful two-key architecture:

| Layer | Cipher | Key Holder | Purpose |
|:------|:-------|:-----------|:--------|
| **Inner** (ZPAQ) | AES-256-CTR | Client only | Protects file contents, names, metadata |
| **Outer** (Franzen) | ChaCha20-Poly1305 | Client + Provider | Enables integrity checks, access control |

**Workflow:**

1. The client encrypts the ZPAQ archive with their private AES password.
2. The client wraps the AES-encrypted file in a Franzen container with a _second_ password.
3. The client shares _only_ the Franzen password with the backup provider.

**Why this matters:**

- **End-to-End Privacy** — The provider can open the Franzen layer to verify integrity, but cannot see file contents (they lack the inner AES key).
- **High-Speed Server-Side Verification** — The provider runs multi-threaded integrity checks on NVMe storage, verifying terabytes per hour, without ever exposing plaintext.
- **Defense in Depth** — Even if one cipher is someday broken, the other layer still protects the data.
- **GDPR / Compliance** — The provider demonstrably cannot access personal data, simplifying regulatory audits.

### Ransomware Resilience

Franzen's append-only architecture provides natural ransomware resilience:

- New data is always appended _after_ existing content. Previous segments are never overwritten.
- If ransomware corrupts an append operation (or a transfer is interrupted), the previous valid data remains mathematically intact — every earlier block still passes its Poly1305 authentication check.
- Recovery means rolling back to the previous valid footer. Data loss is limited to the most recent, compromised transaction.

### Rapid Integrity Verification

Because each block carries its own authentication tag, verifying a file does _not_ require decryption to disk:

1. Read each block's nonce and ciphertext.
2. Verify the Poly1305 tag.
3. Discard the plaintext (or never compute it at all — the tag check is sufficient).

This runs at full I/O bandwidth across all cores. On NVMe storage, multi-terabyte verification completes in minutes rather than hours.

---

## Standalone Usage

While Franzen is tightly integrated with zpaq archive operations (where encryption happens transparently during backup), it can also be used as a **standalone encryption tool** for any file — not just `.zpaq` archives. You can encrypt a database dump, a disk image, a VM snapshot, or any other file.

### Command Reference

| Operation | Command |
|:----------|:--------|
| Encrypt (auto-detect output) | `zpaqfranz franzen archive.zpaq -franzen mypassword` |
| Decrypt (auto-detect output) | `zpaqfranz franzen archive.zpaq.franzen -franzen mypassword` |
| Encrypt with explicit output | `zpaqfranz franzen archive.zpaq -franzen mypassword -to backup.franzen` |
| Decrypt with explicit output | `zpaqfranz franzen archive.zpaq.franzen -franzen mypassword -to restored.zpaq` |
| Multi-threaded encrypt | `zpaqfranz franzen archive.zpaq -franzen mypassword -ssd -t 8` |
| Test decryption (no output) | `zpaqfranz franzen test archive.zpaq.franzen -franzen mypassword` |
| Check password only | `zpaqfranz franzen ispasswordok archive.zpaq.franzen -franzen mypassword` |
| Dump file structure | `zpaqfranz franzen dump archive.zpaq.franzen -franzen mypassword` |

**Auto-detection:** when no `-to` is specified, Franzen infers the output filename automatically. Encrypting `file.zpaq` produces `file.zpaq.franzen`; decrypting `file.zpaq.franzen` produces `file.zpaq`.

**Multi-threading with `-ssd`:** by default, Franzen uses a single thread. Adding `-ssd` enables multi-threaded parallel encryption/decryption (as is standard across all zpaqfranz commands). Combine with `-t N` to control the thread count explicitly — e.g., `-ssd -t 8` for 8 threads. On NVMe storage this can increase throughput by an order of magnitude.

**Testing without output:** `franzen test` decrypts and verifies every block's authentication tag without writing any plaintext to disk. This is the fastest way to verify that a `.franzen` file is intact and the password is correct, with zero disk I/O on the output side.

**Password check:** `franzen ispasswordok` verifies only the key derivation and header authentication — it does _not_ read or verify any data blocks. This completes in milliseconds regardless of file size, useful for scripting and automation.

---

## Cryptographic Foundations

### ChaCha20-Poly1305 (AEAD)

Franzen uses the IETF variant of ChaCha20-Poly1305 (RFC 8439) via libsodium's `crypto_aead_chacha20poly1305_ietf_*` API.

| Component | Role | Property |
|:----------|:-----|:---------|
| **ChaCha20** | Stream cipher (encryption) | Immune to cache-timing attacks; fast without hardware acceleration (AES-NI); competitive _with_ AES-NI |
| **Poly1305** | Message Authentication Code | Generates a 16-byte tag per block; any bit-flip in ciphertext → tag verification fails → decryption refused |

Together they provide **AEAD** (Authenticated Encryption with Associated Data): confidentiality _and_ tamper detection in a single pass.

### Argon2id (Key Derivation)

The user's password is never used directly as an encryption key. Instead, Franzen derives the key using **Argon2id** (winner of the 2015 Password Hashing Competition):

| Property | Benefit |
|:---------|:--------|
| **Memory-hard** | Requires significant RAM per hash — makes ASIC/FPGA/GPU brute-force attacks prohibitively expensive |
| **Hybrid defense** ("id" variant) | Resists both side-channel attacks and time-memory trade-off attacks |
| **Configurable** | `opslimit` (CPU passes) and `memlimit` (RAM) are stored in the file header and can scale over time |

The Argon2id parameters (salt, opslimit, memlimit) are stored in the file header so that any compatible implementation can re-derive the key.

### Nonce Policy: Why Reuse Is Catastrophic and How Franzen Prevents It

If the same key and nonce are used to encrypt two different messages with a stream cipher, the keystreams are identical. An attacker who obtains both ciphertexts can XOR them to recover the XOR of the plaintexts — effectively breaking confidentiality.

Franzen enforces a strict **unique random nonce** policy:

| Scope | Nonce | Generation |
|:------|:------|:-----------|
| File header | 12 bytes | Random at creation |
| Each data block | 12 bytes | Random at write time |
| Each footer | 12 bytes | Random at write time |

This means encrypting the exact same file twice with the same password produces completely different output at the binary level. Because nonces are generated independently for each block, blocks can be written in any order (parallel threads) or rewritten (overwrite operations) without risk of nonce reuse.

---

## File Format Specification (V3)

### A. Header (Offset 0x00, 144 bytes)

The header is written once at file creation and is **never modified** afterwards.

| Offset | Size (bytes) | Field | Description |
|-------:|-------------:|:------|:------------|
| 0 | 8 | `magic` | `"FRANZEN\x1a"` — format identification |
| 8 | 16 | `header_auth_tag` | Poly1305 authentication tag for header fields |
| 24 | 16 | `salt` | Random salt for Argon2id key derivation |
| 40 | 16 | `key_check` | Encrypted null-message — used for fast password verification |
| 56 | 8 | `block_size` | Plaintext block size in bytes (default: 65536 = 64 KB) |
| 64 | 32 | `reserved_1` | Reserved for future use (zero-filled) |
| 96 | 8 | `opslimit` | Argon2id CPU cost parameter |
| 104 | 8 | `memlimit` | Argon2id memory cost parameter (bytes) |
| 112 | 20 | `reserved_2` | Reserved for future use (zero-filled) |
| 132 | 12 | `header_nonce` | Nonce used for header authentication |

**Total: 144 bytes.**

### B. Data Block (variable size, repeated)

Each block encrypts up to `block_size` bytes of plaintext. The final block of a segment may be smaller (no padding).

| Component | Size (bytes) | Description |
|:----------|-------------:|:------------|
| `nonce` | 12 | Unique random nonce for this block |
| `ciphertext` | _N_ + 16 | Encrypted plaintext (_N_ ≤ `block_size`) + 16-byte Poly1305 auth tag |

**Full block on disk:** 12 + 65536 + 16 = **65564 bytes** (28 bytes overhead per 64 KB).

**Overhead ratio:** 28 / 65536 = **0.043%** — negligible.

### C. Footer (84 bytes, at end of file)

The footer contains the mutable file state. It is rewritten on every close after modification.

| Offset¹ | Size (bytes) | Field | Description |
|--------:|-------------:|:------|:------------|
| +0 | 8 | `file_data_size` | Total logical plaintext size (across all segments) |
| +8 | 8 | `crc32` | Reserved (currently zero) |
| +16 | 8 | `prefix_crc32` | Reserved (currently zero) |
| +24 | 8 | `prefix_size` | Reserved (currently zero) |
| +32 | 8 | `segment_count` | Number of append operations (V3) |
| +40 | 8 | `segment_data_size` | Plaintext size of the most recent segment (V3) |
| +48 | 8 | `segment_start_offset` | Physical file offset where the most recent segment begins (V3) |
| +56 | 12 | `footer_nonce` | Nonce for footer authentication |
| +68 | 16 | `footer_auth_tag` | Poly1305 tag authenticating all footer fields |

**Total: 84 bytes.**

¹ Offsets are relative to the start of the footer structure, not the start of the file.

### Complete File Layout (Single Segment)

```
Offset 0x000                          ┌─────────────────────────────┐
                                      │  Header (144 bytes)         │
                                      │  magic, salt, key_check,    │
                                      │  block_size, argon2 params  │
Offset 0x090                          ├─────────────────────────────┤
                                      │  Block 0                    │
                                      │  [nonce 12B][cipher+tag]    │
                                      ├─────────────────────────────┤
                                      │  Block 1                    │
                                      │  [nonce 12B][cipher+tag]    │
                                      ├─────────────────────────────┤
                                      │       ... more blocks ...   │
                                      ├─────────────────────────────┤
                                      │  Block N (last, ≤ 64 KB)   │
                                      │  [nonce 12B][cipher+tag]    │
                                      ├─────────────────────────────┤
                                      │  Footer (84 bytes)          │
                                      │  file_data_size, segments,  │
                                      │  nonce, auth_tag            │
                                      └─────────────────────────────┘
```

### Multi-Segment File Layout (After Appends)

```
[Header 144B]
[Segment 1: blocks 0..K]  [Footer₁ 84B]    ← orphaned, left in place
[Segment 2: blocks 0..M]  [Footer₂ 84B]    ← orphaned
[Segment 3: blocks 0..P]  [Footer₃ 84B]    ← active footer (EOF)
```

The active footer (always the last 84 bytes of the file) stores the total `file_data_size` across all segments and the physical location of the most recent segment. The segment cache, built at open time, reconstructs the complete logical-to-physical mapping.

---

## Performance Benchmarks

### Test Environment

| Component | Specification |
|:----------|:-------------|
| **CPU** | AMD Ryzen 9 7950X3D (16 cores / 32 threads) |
| **Threads used** | 16 |
| **Storage** | NVMe Gen 5 (source and destination on separate NVMe drives) |
| **OS** | Windows (Volume Shadow Copy for live system imaging) |

### Test Scenario

Full system image backup of an encrypted Windows partition via VSS (Volume Shadow Copy), including NTFS metadata. The pipeline performs deduplication, LZMA compression, and encryption in a single pass:

```
Source partition:   252.55 GB  (235 GB formatted)
NTFS used space:   180.45 GB  (168 GB actual data)
After dedup:       145.41 GB  (19.4% deduplication ratio)
After compression:  86.48 GB  (40.5% compression ratio)
Total time:        11 min 56 sec
```

### Throughput by Encryption Mode

All benchmarks use the same source data, same compression settings, same thread count.

| Encryption Mode | Throughput | vs. Baseline | Notes |
|:----------------|----------:|:-------------|:------|
| **None** (plain zpaq) | 308.62 MB/s | — | Baseline: no encryption |
| **Franzen only** (ChaCha20-Poly1305) | 317.24 MB/s | ~103%* | Single encryption layer |
| **AES-256 only** (zpaq native) | 296.69 MB/s | ~96% | Single encryption layer |
| **AES + Franzen** (double encryption) | 240.22 MB/s | ~78% | Two independent cipher layers |

_*The slight speed increase of Franzen-only over the unencrypted baseline falls within measurement variance (OS caching, I/O scheduling, VSS overhead). It indicates that ChaCha20-Poly1305 overhead on modern CPUs is effectively invisible — masked entirely by disk I/O and compression latency._

### Analysis

**Single layer** — Activating either AES-256 or Franzen costs essentially nothing. Modern CPUs handle both ciphers so efficiently that the bottleneck remains the storage medium and the compression algorithm.

**Double layer** — The "Zero-Knowledge" double encryption mode drops throughput to ~240 MB/s, a ~22% decrease from baseline. For context, this throughput still processes a full 168 GB system backup in under 12 minutes while simultaneously performing deduplication, LZMA compression, and two layers of authenticated encryption.

**I/O bound, not CPU bound** — The dominant cost at double encryption is the doubled write I/O (both `.zpaq` and `.zpaq.franzen` are written in parallel). On systems with separate source and destination drives, throughput is limited by the destination NVMe's sustained write speed, not by cipher computation.

---

## Operational Details

### Current Development Behavior: Redundancy Mode

During the maturation phase of the Franzen format, the system enforces a redundancy policy:

- When encrypting `backup.zpaq`, the system generates `backup.zpaq.franzen` **and keeps** the original `backup.zpaq`.
- **Storage impact:** This temporarily doubles the space requirement (~100% redundancy).
- **Verification workflow:** Administrators can decrypt the `.franzen` file to a temporary location and perform a byte-for-byte comparison against the original `.zpaq`, guaranteeing absolute correctness of the encryption layer.
- **Future roadmap:** Redundancy will become optional once the format is deemed fully stable, allowing deletion of the source `.zpaq` after successful encryption.

### Threat Model

**Franzen protects against:**

| Threat | Mitigation |
|:-------|:-----------|
| Unauthorized access to data at rest | ChaCha20-Poly1305 encryption with Argon2id-derived key |
| Silent data corruption (bit-rot) | Per-block Poly1305 authentication tags detect any modification |
| Malicious tampering | Footer authentication prevents metadata manipulation |
| Brute-force password attacks | Argon2id's memory-hardness makes GPU/ASIC attacks prohibitively expensive |
| Nonce-reuse attacks | Unique random nonce per block, per footer, per header |
| Interrupted writes / partial corruption | Append-only architecture preserves all previous valid data |

**Franzen does _not_ protect against (but offers mitigations):**

#### Key extraction from running process memory

The derived encryption key must exist in RAM during encryption and decryption. An attacker with access to a memory dump (or a forensic tool on a running system) could potentially extract it.

**Mitigation:** zpaqfranz provides a `-memzero` switch that actively overwrites sensitive memory regions (keys, plaintext buffers, nonces) with zeros as soon as they are no longer needed. This is not a complete solution — the key must still be in memory while operations are in progress — but it significantly reduces the attack window and prevents keys from lingering in freed memory pages.

#### Compromised host OS

If the attacker controls the operating system, they can intercept keys, plaintext, or passwords at input time. No userspace encryption can defend against a compromised kernel.

**Mitigation (password hygiene):** On any system — not just zpaqfranz — avoid passing passwords as command-line arguments (e.g., `-key pippo`). On Linux and macOS, command-line arguments are visible to all users via `ps` and are typically saved in the shell history file (`~/.bash_history`, `~/.zsh_history`, etc.).

Best practices:

- **Enter passwords interactively** — when `-key` or `-franzen` is specified without a value, zpaqfranz prompts for the password on the console (no echo).
- **Disable shell history** for the session: `set +o history` (bash) or `setopt HIST_IGNORE_SPACE` (zsh, then prefix the command with a space).
- **Use environment variables** if scripting is required, and unset them immediately after.

This is not specific to zpaqfranz and does not protect against a kernel-level attacker, but it eliminates the most common credential leakage vector.

#### Weak passwords

Argon2id dramatically slows brute-force attacks, but it cannot compensate for a fundamentally weak password.

**Mitigation (password quality analysis):** The `zpaqfranz franzen dump` command includes a heuristic password strength evaluator that analyzes entropy, character diversity, and estimated brute-force time. Example output for a weak password:

```
Password Analysis
Length               :    5 characters
Lowercase            :    5
Uppercase            :    0
Digits               :    0
Special              :    0
Char types           :    1/4
Charset size         :   26
Entropy              : 1.37 bit/char
Security bits        : 23.5
Search space         : 10^7.1 combinations
Brute force time     : INSTANT @ 10^9 attempts/s
WARNING              : Low variance (>50% same char type)!
Score                :    0/100
Verdict              : WEAK - Choose a better password!
```

The scorer evaluates length, character class diversity (lowercase, uppercase, digits, special), per-character entropy, total security bits, and estimated brute-force time at 10⁹ attempts/second. Passwords below the minimum threshold (8 characters) are flagged immediately.

**Mitigation (keyfile for AES layer):** For the inner AES-256 encryption layer, zpaqfranz supports a `-keyfile` option that combines a file's content with the password to derive the encryption key. This provides two-factor key derivation: _something you know_ (password) + _something you have_ (keyfile).

Requirements for the keyfile:

| Constraint | Value |
|:-----------|:------|
| Minimum size | 4 KB |
| Maximum size | 50 MB |
| Minimum entropy | Checked automatically; low-entropy files are rejected |

zpaqfranz computes the file's Shannon entropy and rejects files that don't meet the threshold:

```
> zpaqfranz work keyfile myfile.bin
Entropy: 5.6684 bit/byte : Not suitable — entropy too low, choose a better one
```

Internally, the keyfile is hashed with WHIRLPOOL, encoded to Base58, and combined with the password before key derivation. A good keyfile is any high-entropy binary file: a JPEG photo, a `.zip` archive, an audio clip. Text files and files with repetitive content will be rejected.

> **Tip:** Keep a backup of your keyfile. If you lose it, the data is irrecoverable — even if you remember the password.

#### Traffic analysis

File size, access timestamps, and I/O patterns are visible to anyone with filesystem access. Franzen does not attempt to hide these metadata — it encrypts _content_, not _existence_.

---

## Dependencies & Runtime Configuration

### About Libsodium

**[Libsodium](https://doc.libsodium.org/)** is the de-facto standard for modern cryptography in software. It provides only secure-by-default primitives (Curve25519, ChaCha20, Poly1305, Argon2, BLAKE2) and is designed to be hard to misuse. Implementations are resistant to timing side-channel attacks. It is used in production by Google, Discord, and countless open-source projects.

By building on libsodium, Franzen inherits a battle-tested, expert-audited cryptographic foundation.

### Windows

`zpaqfranz` handles the `libsodium.dll` dependency through three mechanisms:

1. **Pre-existing DLL** — If `libsodium.dll` is in the executable's directory or the system PATH, it is loaded immediately.
2. **Automatic download** — If missing, `zpaqfranz.exe` downloads the correct version from the author's repository, verifies its hash against an internal whitelist, and loads it.
3. **Embedded (air-gapped systems)** — The `zpaqfranz-full.exe` variant contains `libsodium.dll` embedded as a resource. On first run, it extracts the DLL to the current directory automatically — no network access required.

### Linux, macOS, BSD

The standard dynamic-linking approach:

```bash
# Debian/Ubuntu
apt install libsodium23

# macOS
brew install libsodium

# Arch Linux
pacman -S libsodium
```

The library must be in the standard library path (`LD_LIBRARY_PATH`, `/usr/lib`, etc.) for `zpaqfranz` to locate it.

---

## Technical Reference

### Key Constants

| Constant | Value | Description |
|:---------|------:|:------------|
| `MAGIC_BYTES` | `"FRANZEN\x1a"` | 8-byte file identification |
| `block_size` (default) | 65536 | 64 KB plaintext per block |
| Nonce length | 12 | IETF ChaCha20-Poly1305 standard |
| Auth tag length | 16 | Poly1305 MAC |
| Header size | 144 | Immutable, written once |
| Footer size | 84 | Rewritten on every modification |
| Block overhead | 28 | 12 (nonce) + 16 (tag) per block |

### Disk Overhead Calculation

For a file of _S_ bytes with block size _B_ = 65536:

```
Number of blocks  = ⌈S / B⌉
Block overhead    = 28 × ⌈S / B⌉  bytes
Fixed overhead    = 144 (header) + 84 (footer) = 228 bytes
Total overhead    = 236 + 28 × ⌈S / B⌉

Example: 1 GB file (1,073,741,824 bytes)
  Blocks     = 16,384
  Overhead   = 228 + 28 × 16,384 = 458,980 bytes ≈ 448 KB
  Ratio      = 0.043%
```

### API Entry Points (C++ class `franzcri`)

| Method | Description |
|:-------|:------------|
| `open(filename, create_new)` | Open or create a Franzen file |
| `close()` | Flush, write footer (if modified), release handle |
| `write(buffer, size)` | Append plaintext data (encrypts to blocks) |
| `writeat(offset, buffer, size)` | Overwrite existing data at logical offset |
| `read_at_to(buffer, size, offset)` | Decrypt and read data at logical offset |
| `decrypt_to_buffer(buffer, size)` | Decrypt entire file into memory |
| `encode_parallela(in, out, threads)` | Multi-threaded encryption of an entire file |
| `decode_parallela(in, out, threads)` | Multi-threaded decryption of an entire file |
| `get_file_data_size()` | Returns total logical plaintext size |

### Diagnostic Tool: `franzen dump`

The `zpaqfranz franzen dump` command provides a complete inspection of a `.franzen` file's structure, including header fields, footer state, block map, and password quality analysis. This is invaluable for debugging, auditing, and verifying file integrity.

Example (truncated for brevity):

```
> zpaqfranz franzen dump z:\uno.zpaq.franzen -franzen pippo

FRANZEN FILE DUMP
=========================================================================
HEADER: MAGIC & AUTH
  magic            [8] : FRANZEN\x1A
  auth_tag        [16] : 5DABF472847B328E481301EA6DEC4E52
  salt            [16] : EBFE062C00F1749E0D11C60CB586B96A
  key_check_tag   [16] : EAA8228F536404C00AA39242743968F6

HEADER: METADATA
  block_size           : 65.536 bytes (64.00 KB)
  version              : 3

HEADER: KEY DERIVATION (Argon2)
  pwhash_opslimit      : 3
  pwhash_memlimit      : 268.435.456 bytes (256.00 MB)
  strength             : MODERATE (balanced)

FOOTER: VARIABLE DATA
  file_data_size       : 1.429.354.145 bytes (1.33 GB)

BLOCK STRUCTURE
  num_blocks           : 21.811
  num_full_blocks      : 21.810
  last_block_data_size : 13.985 bytes
  full_block_on_disk   : 65.564 bytes
  encryption_overhead  : 610.936 bytes (0.04%)

BLOCKS MAP (first 10 and last 5)
  Block#     File_Offset     Data_Offset     Data_Size  Disk_Size
       0             144               0        65.536     65.564
       1          65.708          65.536        65.536     65.564
       2         131.272         131.072        65.536     65.564
     ...
  21.810     1.429.950.984   1.429.340.160      13.985     14.013 *
  (* = partial/variable size block)
```

The block map shows exactly where each encrypted block sits on disk and which logical byte range it covers — useful for forensic analysis or manual recovery.

