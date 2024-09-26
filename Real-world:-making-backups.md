## Introduction

**zpaqfranz** is a hybrid data archiving tool. What does that mean? It compresses data, which can be used for backups and later restored if needed. While it does offer advanced backup features (mostly for advanced users), it’s more similar to a traditional archiver like WinZIP, RAR, or 7zip. 

If you need a **"true" backup program**, you might want to look elsewhere. Now, let's briefly explore how zpaqfranz works and how it differs from other archivers, using **7zip** as a reference since it’s likely familiar to you.

Essentially, zpaqfranz reads a set of files and folders, processes them, and writes them into an archive. This archive is a file with the `.zpaq` extension, containing all the selected files, just like how you would store documents in a `.7z` file with 7zip.

## Versioning

Here’s where the key difference lies. **zpaqfranz** can store **multiple versions** of files within the same `.zpaq` archive. If you're familiar with **ZFS snapshots** or **TimeMachine** on Mac, this concept should sound familiar.

### Example:
Let's say you have a document called `pippo.doc`. You archive it in a compressed file, `thebackup.zpaq`, creating **version 1**.

Now, you modify the content of `pippo.doc`. This new file is **different** from version 1. When you archive it again using zpaqfranz in the same `thebackup.zpaq`, it will store **both** versions: 
- Version 1 (the original)
- Version 2 (the modified version)

This process can continue with versions 3, 4, 5, and so on.

### Summary:
Within a single `.zpaq` archive, you can maintain **multiple versions** of the same file. Each time you archive a file again, a new version is stored. You can then extract any specific version later. For example, you might want to restore **yesterday's version** of `pippo.doc` today.

This versioning feature is typically **not supported** by conventional archivers, where only the **latest** version of a file is stored in the archive.


## Repeated Backups

In real-world scenarios, it's common to perform **repeated backups** at regular intervals. For example, let's say you have a folder `C:\dati`, and every night, you create a backup on another storage device, such as a USB hard drive, `D:\thebackup.zpaq`.

For now, let's not worry about the "how" — we’ll cover that later. The key idea is that, by scheduling a **batch process** to run at 3:00 AM every night, you can back up all the data in your folder, ensuring it's stored safely.

### Clear (?) example:
If today you delete `pippo.doc` from `C:\dati` and continue running backups, you can still **restore** both:
- **Version 1** of `pippo.doc`
- **Version 2** of `pippo.doc`

Even though the file is deleted from your original folder, it remains intact in the `.zpaq` backup, along with all its previous versions.
