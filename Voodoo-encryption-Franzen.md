# Franzen Encryption System
_Yes, the Franz-en-coder 😄 _

# Summary
**Franzen** is a high-performance, block-based C++ encryption class designed for modern storage requirements.

Unlike traditional stream encryptions that treat a file as a single monolithic chain (like standard zpaq's AES), Franzen treats a file as a collection of independent, authenticated blocks.

Powered by **libsodium**, it prioritizes:
* **Parallelism:** Utilizes multi-threading to saturate NVMe SSD bandwidth.
* **Rsync-Friendliness:** Appends data without modifying the file header, allowing efficient differential backups.
* **Resilience:** authenticated encryption (AEAD) ensures that any corruption or tampering is detected immediately upon read.

## About Libsodium

**Libsodium** is a modern, easy-to-use software library for encryption, decryption, signatures, and password hashing. 
It is a portable, cross-compilable, installable, packageable fork of NaCl (Networking and Cryptography library), with a compatible API and an extended API to improve usability even further.

### Libsodium
* **Industry Standard:** It is currently the de-facto standard for modern cryptography in software development, widely adopted across the industry (from Google to Facebook, Discord, and many open-source projects).
* **Security First:** Unlike older libraries (like OpenSSL) that include legacy and insecure algorithms, Libsodium *only* provides modern, secure-by-default primitives (Curve25519, ChaCha20, Poly1305, Argon2, BLAKE2). It is designed to be hard to misuse.
* **Side-Channel Resistance:** Its implementations are designed to be resistant to side-channel attacks (timing attacks), meaning the time it takes to perform an operation does not leak information about the secret keys.
* **Cross-Platform:** It runs on a vast array of operating systems and hardware architectures, ensuring the Franzen format remains portable and accessible (just about) everywhere.

By building on top of Libsodium, **Franzen** inherits this battle-tested security foundation, ensuring that the cryptography implementation is robust, vetted by experts, and free from common implementation pitfalls.

---

# Cryptographic Primitives
The security of the Franzen format relies on the **ChaCha20-Poly1305** construction for data encryption and **Argon2id** for key derivation.

### ChaCha20-Poly1305
* **ChaCha20 (Encryption):** A stream cipher developed by Daniel J. Bernstein. It is computationally faster than AES on platforms without specialized hardware acceleration (AES-NI) and remains competitive on those that do. Crucially, it is immune to cache-timing attacks that can plague AES implementations in software.
* **Poly1305 (Authentication):** A Message Authentication Code (MAC). It generates a tag for every encrypted block. If a single bit of the ciphertext is altered (due to disk rot or malicious tampering), the tag verification fails, and the library refuses to decrypt the data. This provides the "AEAD" (Authenticated Encryption with Associated Data) property.

### Argon2id
For deriving the encryption key from the user's password, Franzen uses **Argon2id** (winner of the Password Hashing Competition).
* **Memory-Hard:** Unlike SHA-256 or PBKDF2, Argon2id requires significant RAM to compute. This makes it prohibitively expensive to build ASIC or FPGA hardware for brute-force attacks.
* **Hybrid Defense:** The "id" variant resists both side-channel attacks (time-memory trade-offs) and GPU cracking farms.
* **Configurable:** The `opslimit` (CPU passes) and `memlimit` (RAM usage) are stored in the file header, allowing the security parameters to scale into the future.

### The Nonce Reuse Problem & Mitigation
A critical weakness of stream ciphers like ChaCha20 is **Nonce Reuse**. If the same Key and Nonce (Number used ONCE) pair is used to encrypt two different messages, the keystream is identical. An attacker can XOR the two ciphertexts to recover the XOR of the plaintexts, effectively breaking confidentiality.

**How Franzen Solves This:**
The class implements a strict **Unique Random Nonce** policy for every granular operation:
1.  **Per-File:** A unique 12-byte nonce is generated for the Header.
2.  **Per-Footer:** A unique 12-byte nonce is generated for the Footer.
3.  **Per-Block:** Most importantly, **every 64KB data block** has its own randomly generated nonce stored immediately before the ciphertext.

This means that even if you encrypt the exact same file twice with the same password, the resulting output files will be completely different at the binary level. This architecture allows blocks to be written or overwritten in any order without risking keystream reuse.

---

# Architecture: Parallelism & Rsync-Friendliness

### Independent Block Processing
Standard AES-CBC requires the output of Block $N-1$ to encrypt Block $N$. This forces encryption to run on a single thread.

Franzen breaks this dependency. Because each 64KB block carries its own authentication tag and nonce, they are mathematically independent.
* **Multi-threading:** The `encode_parallela` function can spawn $N$ threads. Thread 1 encrypts blocks 0-100, while Thread 2 encrypts blocks 101-200 simultaneously.
* **Random Access:** You can decrypt the last block of a 100GB file without reading the previous 99GB.

### Rsync-Friendly Append Strategy
Backup tools like `rsync` rely on checking the beginning of a file to see if it matches the destination. If the file header changes, `rsync` often re-transmits the whole file.

Franzen uses an **Immutable Header** strategy:
1.  **Header:** Written *once* at creation. Contains fixed parameters (Salt, Argon2 settings). It is *never* updated.
2.  **Variable Metadata:** Current file size and checksums are stored in a **Footer** at the end of the file.
3.  **Append Logic:** When data is appended:
    * The old footer is left in place (becoming "orphaned" garbage data).
    * New encrypted blocks are written after the old footer.
    * A *new* footer is written at the new end-of-file.
    * The class builds a "Segment Cache" upon opening to map these non-contiguous blocks into a logical stream.

**Result:** `rsync --append` sees that the header and existing blocks haven't touched, transferring only the new data segments.

---

## File Format Specification (V3)

The file consists of an immutable 144-byte header, followed by a stream of encrypted blocks (interspersed with orphaned footers if appends occurred), and terminated by a valid footer.

### A. The Header (Offset 0x00, 144 bytes)
| Offset | Size | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | 8 | `MAGIC` | "FRANZEN\x1a" |
| 8 | 16 | `Auth Tag` | Poly1305 tag for the header data. |
| 24 | 16 | `Salt` | Random salt for Argon2id. |
| 40 | 16 | `Key Check` | Encrypted null-message to verify password quickly. |
| 56 | 8 | `Block Size` | Default 65536 (64KB). |
| 96 | 8 | `OpsLimit` | Argon2id CPU cost. |
| 104 | 8 | `MemLimit` | Argon2id RAM cost. |
| 132 | 12 | `Header Nonce` | Nonce used to encrypt the header check tags. |

### B. The Data Block
Blocks are typically 64KB. To save space, the **final block** of any segment is variable-sized (not padded).
* **Structure:** `[Nonce (12B)] + [Ciphertext (N Bytes)] + [Auth Tag (16B)]`
* **Overhead:** 28 bytes per block.

### C. The Footer (End of File, 92 bytes)
Contains the mutable state of the file.
* **File Data Size:** The total logical size of the plaintext.
* **Segment Tracking:** (V3 feature) Keeps track of how many append operations occurred to reconstruct the file map correctly.
* **Footer Auth:** Own Nonce and Poly1305 tag to prevent metadata tampering.


# Operational Resilience & Use Cases

### Ransomware Resilience via Append-Only Architecture
A key architectural feature of Franzen is its **non-destructive append mechanism**. Unlike many file formats that rewrite headers or modify existing data structures when adding new content, Franzen strictly **appends** new data to the end of the file.

* **The Mechanism:** New transactions (segments) are added after the existing footer. The previous valid data is never overwritten.
* **The Benefit:** In a catastrophic ransomware scenario, if malware attempts to append encrypted garbage to the file or if a transfer is interrupted, the **previous valid portion of the file remains mathematically intact**. The original header and earlier segments are not touched.
* **Recovery:** This structure allows for the recovery of the "good" portion of the file by simply rolling back to the previous valid footer, limiting data loss only to the most recent, compromised transaction.

### Double Encryption & GDPR Compliance
Franzen is designed to be compatible with both unencrypted ZPAQ archives and ZPAQ archives already encrypted with AES. This capability introduces a powerful "Layered Security" model ideal for Cloud Backup Providers and GDPR compliance.



**The "Zero-Knowledge" Provider Model:**
1.  **Inner Layer (Client-Side):** The client encrypts the ZPAQ archive using ZPAQ's native AES-256. The client **keeps this password private** and never shares it.
2.  **Outer Layer (Franzen):** The client (or the backup software) wraps this AES-encrypted file in a Franzen container using a *second*, distinct password.
3.  **The Result:** The client shares the Franzen password with the Cloud/Backup Provider, but *not* the internal ZPAQ password.

**Why is this useful?**
* **End-to-End Privacy:** The provider holds the file and can perform maintenance, but cannot see the actual file contents (files, filenames, etc.) because they lack the inner AES password.
* **High-Speed Integrity Checks:** The provider can use the Franzen password to perform **rapid, multi-threaded integrity checks** on the server side (using NVMe SSDs). This verifies that the file is bit-perfect and hasn't suffered bit-rot or corruption, without ever exposing user data.
* **Defense in Depth:** Even if a vulnerability were found in AES (unlikely) or ZPAQ's implementation, the outer ChaCha20-Poly1305 layer protects the data. Conversely, if the Franzen layer is compromised, the inner AES layer remains.

### Integrity Verification vs. Decryption
Franzen serves a dual purpose:
1.  **Obfuscation:** Standard encryption to hide data.
2.  **Rapid Integrity Control:** By using the Poly1305 MAC (Message Authentication Code), the system can verify terabytes of data much faster than standard hashing methods, utilizing all available CPU cores.

### Current Development Behavior (Redundancy)
*Note for current versions:* To ensure maximum reliability during the maturation of the Franzen format, the system currently enforces a redundancy policy.
* When encrypting `backup.zpaq`, the system generates `backup.zpaq.franzen` but **keeps** the original `backup.zpaq`.
* **Space Usage:** This temporarily doubles the storage requirement (100% redundancy).
* **Verification:** This allows administrators to decrypt the `.franzen` file back to a temporary location and perform a bit-for-bit comparison against the original `.zpaq` source to guarantee absolute correctness.
* *Future Roadmap:* This redundancy will become optional once the format is deemed fully mature, allowing the deletion of the source file after successful encryption.

# Dependencies & Runtime Configuration

The Franzen encryption class relies heavily on **libsodium** for all cryptographic primitives. 

To ensure maximum portability and ease of use, `zpaqfranz` implements several strategies to handle this dependency depending on the operating system and environment.

### Windows Environments
On Windows, `zpaqfranz` handles the `libsodium.dll` requirement through three distinct mechanisms, ensuring functionality even in constrained environments.

1.  **Standard Execution (Pre-existing):**
    If a valid `libsodium.dll` is already present in the executable's directory or the system path, `zpaqfranz` will detect and load it immediately.

2.  **Automatic Retrieval (Online):**
    If the DLL is missing, the standard `zpaqfranz.exe` will attempt to download the correct version directly from the author's trusted (at least I think so 😄) repository.
    * **Security:** The downloaded file is hashed and verified against an internal whitelist before execution to prevent tampering.
    * **Requirement:** This method requires an active Internet connection.

3.  **Air-Gapped / Offline Systems (`zpaqfranz-full.exe`):**
    For high-security environments without Internet access (air-gapped servers) or for users who prefer a self-contained binary, there is the **`zpaqfranz-full.exe`** variant.
    * **Mechanism:** This version contains the `libsodium.dll` (+ others) binary embedded statically within the executable itself as a resource.
    * **Behavior:** Upon execution, if the library is missing, the executable "extracts" the DLL to the current folder automatically, guaranteeing functionality without external network requests.

### Linux, macOS, and BSD and others
On Unix-like systems, `zpaqfranz` adopts the standard philosophy of dynamic linking, respecting the operating system's package management.

* **Dynamic Loading:** The application makes a "best-effort" attempt to dynamically load the shared library (e.g., `libsodium.so`, `libsodium.dylib`).
* **User Responsibility:** It is expected that the administrator has installed the library via the system's package manager (e.g., `apt install libsodium23`, `brew install libsodium`, `pacman -S libsodium`).
* **Configuration:** The library must be in the standard library path (`LD_LIBRARY_PATH` or similar) for `zpaqfranz` to locate and utilize it.

# Performance Benchmarks & Overhead

Quantifying the exact performance penalty of the Franzen layer is complex due to the current **redundancy policy** (writing both `.zpaq` and `.zpaq.franzen` simultaneously effectively doubles the I/O load) and the variability of hardware (CPU instructions, NVMe/SSD throughput, OS caching etc).

However, to provide a realistic expectation of throughput, we performed benchmarks on a **high-end development workstation** equipped with fast NVMe storage.

### Test Scenario
* **Source:** Windows System Drive (C:) via Volume Shadow Copy (VSS) on NVMe
* **Source State:** The drive itself is encrypted, adding read overhead.
* **Operation:** Archiving and compression/encryption of the snapshot on another NVMe

### Benchmark Results

| Encryption Mode | Throughput | Impact vs Baseline |
| :--- | :--- | :--- |
| **None** (Plain zpaq) | 308.62 MB/s | Baseline (100%) |
| **Franzen Only** | **317.24 MB/s** | ~103% (Negligible/Variance)* |
| **AES-256 Only** | 296.69 MB/s | ~96% |
| **AES + Franzen** | **240.22 MB/s** | ~78% |

*\*Note: The slight speed increase in Franzen mode over the baseline is likely due to OS caching variances or I/O scheduling differences during the test run, rather than the encryption algorithm "accelerating" the drive. It indicates that the overhead of ChaCha20-Poly1305 on modern CPUs is effectively masked by disk I/O latency.*

### Analysis
1.  **Single Layer Efficiency:** Activating *either* AES-256 (native zpaq) or Franzen (external) results in **minimal performance loss**. Modern CPUs handle ChaCha20 and AES instructions so efficiently that the bottleneck remains the storage medium or the compression algorithm itself.
2.  **Double Layer Cost:** When enabling **Double Encryption** (AES + Franzen) for the "Zero-Knowledge" provider scenario, the throughput drops to approximately **240 MB/s**. While this represents a ~22% slowdown compared to the baseline, it remains highly performant for a backup operation that is simultaneously performing deduplication, compression, and two layers of authenticated encryption.