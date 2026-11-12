# Data first, metadata when you need it

`zpaqfranz` is built around one idea, inherited from ZPAQ: save the **data**. It takes the content of your files (documents, photos, videos, PDFs, databases...) and puts it into a `.zpaq` archive, with versions and deduplication, from which you can of course restore it.

What the default mode does **not** do is preserve everything the filesystem knows about those files. In particular:

- ownership (user and group) on *nix systems is not always stored
- symlinks, hard links and "strange" NTFS objects are not handled as such

If what you want is your files back, intact and verified, this is exactly the point. If you need to rebuild a system exactly as it was, metadata included, the default mode is not enough. That's what the special modes are for.

## When metadata matters

Over time `zpaqfranz` gained several modes that go beyond plain data:

- **`-tar` switch** (*nix): stores and restores files much like `tar` does, metadata included.
- **Disk imaging** (Windows): backs up a whole partition, for example `C:`, while the system is running. The image can be used for a bare-metal restore, or converted to VHD, VHDX or VMDK.
- **ZFS backups**: modes based on ZFS snapshots.
- **Proxmox**: backup of entire virtual machines.

## So, what is the main goal?

The same as ZPAQ: getting your data back, and being able to prove it is really what you put in. The special modes cover the cases where data alone is not enough.