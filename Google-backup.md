# cloudgoogle: backups to Google Drive

---

## In plain words

Free Gmail accounts, with the free 15 GB of Google Drive that come with them, are very common. 
Many people hardly use that space; others put into it (say) the backups of their phone, and so on
(The 15 GB are shared by Gmail, Drive and Google Photos).

The free space is not huge, but it is more than enough to keep, typically, the main documents of an ordinary home user: 
the ones usually kept on the desktop, such as invoices, deeds, contracts and so on.

zpaqfranz can now upload them easily to your Google account, as copies that can be 
(indeed, you are strongly invited to do it) 
encrypted end to end: on your computer, before they leave it, with one or even two passwords.

In practice, the multipart archives that zpaqfranz makes are uploaded automatically, with very little for you to do:

- **The first time**, your default browser opens, and Google asks you whether zpaqfranz may connect to your account (strictly speaking it is the other way round, but let me skip the technical details).
- Once you have done it, a small file is saved on your computer. Let's call it **the token**: it is what tells zpaqfranz which account the data go to (I am simplifying a lot: the details are below).
- **From then on**, every run of `cloudgoogle` updates the local `.zpaq` files and uploads them to your Google Drive, into a folder `zpaqfranz`, with a subfolder for each backup.

You can see the files, download them, even delete them, straight from the usual web page of Google Drive.

zpaqfranz, by choice, has no code to delete files: if needed (say, when the space is full) you have to do it yourself, by hand. 
Delete whole backup folders, not single parts of a backup you still run: a missing part would just be uploaded again.

### Standard encryption (strongly recommended)

An important note: it is wise, and recommended, to turn on the encryption of the files. zpaqfranz has three kinds.

**AES** is the standard one, compatible with zpaq 7.15. This means that files encrypted this way can be downloaded (from your Drive) and extracted with zpaq 7.15.

You turn it on simply with `-key password`.

Here the most important thing is the **LENGTH** of the password. 
A long password (10-20 characters or more) is stronger than a short one with strange characters: 
`thisisaverylongpasswordreallyveryverylong` is better than `Kn£$2` (they are just examples).

Keep in mind that **the password cannot be recovered**: if you lose it, the data are lost, 
and I cannot help you get them back.

### Franzen encryption (optional)

zpaqfranz has one more way of encrypting, turned on with `-franzen password`. 
It uses a different technology from the standard encryption of zpaq (ChaCha20-Poly1305 and Argon2id: see [FRANZEN.md](FRANZEN.md)).

I will not go into the details: it should be strong and reliable, **BUT** it has not been through an external review. 
That is: I do not know expert cryptographers, so I cannot give guarantees. 
I did my best.

The key point is that the two can be added together, giving the so-called **FRENZEN** encryption 
(yes, I am not very good at picking names). 
You just write, for example, `-key pippo -franzen pluto`: both pippo and pluto will be needed to open the files.

This kind of encryption is **NOT** compatible with zpaq 7.15: you need an up-to-date zpaqfranz to open it.

Do I recommend it? 
I do not want to give advice on matters like encryption; 
but if you are kind enough to turn on both, I would appreciate it, because you would be my... guinea pig :)

Joking aside: the more users use zpaqfranz and report anomalies to me, the easier it is for me to fix them. 
If you are afraid of not being able to open your files any more, say because of a defect of Franzen nobody knows yet, 
use the normal encryption of zpaq.

### To sum up

Suppose you have a `mailbox@gmail.com` with Drive space you do not use.

Suppose you have some important documents, not very big (no videos, no photos, no big files in general), 
within the 15 GB limit (which in practice means about 10 GB compressed, plus room for the updates).

Then you can keep a copy of them, completely free, in your cloud, with a single line of zpaqfranz:

```
zpaqfranz cloudgoogle c:\backup\docs.zpaq c:\users\me\documents -key thisisaverylongpassword
```

The first time the browser opens: choose your account, allow, close the page. 
Then run the same line again every day (by hand, or from a scheduled task): 
every run uploads only what is new.

More backups can stay in the same folder (`c:\backup\docs.zpaq`, `c:\backup\photos.zpaq`): 
each one goes to its own folder on the Drive.

I **CANNOT** read these data: they stay on **YOUR** Google Drive, which only you can access.

Still, as a further safety measure, I advise you to encrypt them with a key (`-key pippo`) 
that only you know (at least 8 characters long, better 10 or 20).

If you want to help me, use a second one too (`-franzen pluto`): this way your data will have **TWO** encryptions. 
If one has a defect unknown today, maybe the other one does not: they are based on really different technologies, 
as one more layer of safety.

### Downloading and extracting

To get your data back from the cloud copy, you download them and then extract them.

You can download them straight from the web (Chrome, Firefox, whatever you like). 
Downloading a whole folder, Google packs it into a `.zip` (more than one, for a big folder): 
unzip them all into the same folder.

Once they are on your computer, they are ordinary zpaqfranz archives, 
and you can extract them (from the command line, from the text interface, from other programs and so on).

Please note: exactly eight (8) ? are needed in the archive name. Use "" (double quote) on non-Windows system.

```
zpaqfranz x d:\restore\docs_????????.zpaq -to d:\out -key thisisaverylongpassword
```

This is the normal way.

You can also use the command `zpaqfranz work google`, which, through an 80s-style command line interface, 
downloads the files without a browser. 
It is meant, normally, for more skilled users.

### The token: what is?

It is a small file kept on your computer. 
If you delete it, zpaqfranz asks you to make another one (from the browser).

Be careful not to make a mistake: if you make a backup on `john.smith@gmail.com` and then, 
by mistake, you choose `jon.smith@gmail.com`, the backup is uploaded from scratch to `jon.smith@gmail.com`. 
That may be just what you want, or not.

It is a common experience that users have **MORE** than one Gmail account, and so **MORE** than one Google Drive.

Generally nothing bad happens: you lose time with a useless upload (hours, with a slow line) 
and maybe you fill the free space of the wrong account.

zpaqfranz warns you, and asks you to confirm by typing the e-mail of the account, before it uploads everything again:

- when you choose another account than the one of the token;
- when, just authorized, it finds on that Drive nothing of a backup that has already been running for a while (say, you deleted the token and then chose the wrong account).

Just read what it says. 
If the account is the wrong one, type anything else: nothing is uploaded, and you run it again choosing the right one.

### You and zpaqfranz

The key point is that the files, once uploaded, are on **YOUR** Google Drive. 
So they are yours.

If zpaqfranz "disappears", the archive is still there for you, and you can download it at any time, without zpaqfranz. 
This makes you independent.

And if you use only the AES encryption (that is, `-key pippo` and nothing else), 
you can extract the files with zpaq 7.15 too: so without zpaqfranz **AT ALL**.

Again, the idea is to avoid lock-in with the supplier, in full zpaqfranz style. 
That is: freedom, as wide as possible.

### A request

OK, if you got this far, I have a request for you.

No, I do not want money, nor your credit card :)

I ask you the kindness of reporting improvements, errors and observations about the program, 
so that I can keep making it better. 
Do not be shy: sometimes I think something is "simple", when for users it is actually very awkward to use. 
Feedback is essential.

The right place for reports is this:
https://github.com/fcorbelli/zpaqfranz/issues

while for reviews (always welcome: the last one pointed me to a huge improvement) this:
https://sourceforge.net/projects/zpaqfranz/

Thanks. 

Now the longer, more "technical" explanation (aka: gli spiegoni)

---

## In short

`cloudgoogle` is `cloudbackup` with Google Drive in place of an SFTP server. It makes the backup here (the same `backup` as always: parts, `_backup.index`, `_backup.txt`), tests it, uploads what is new to your Google Drive, and checks that Drive really has every byte. No server, no `-host -user -ssh -remote`: an ordinary Google account, even a free one (15 GB), is enough.

```
zpaqfranz cloudgoogle u:\bk.zpaq c:\data -key -test -verify
zpaqfranz cloudgoogle /bk/bk.zpaq /data -device                 (a NAS, ssh: a code on google.com/device)
zpaqfranz cloudgoogle u:\bk.zpaq c:\data -googletoken c:\x\google.token
zpaqfranz work google                                           (what is on the Drive: list, check, verify, download)
```

The first run asks you to authorize zpaqfranz in the browser, **once**. 
After that, every run goes by itself (a scheduled task too).

---

## What goes on the Drive

```
My Drive
 └─ zpaqfranz
     ├─ 2026_12_10__20_50_30_bk_vhmJUV_001
     │    bk_00000001.zpaq
     │    bk_00000002.zpaq
     │    ...
     │    bk_00000000_backup.index
     │    bk_00000000_backup.txt
     └─ 2026_12_11__08_12_44_photo_Qa7rT2_001
          ...
```

- One folder `zpaqfranz` in My Drive, and inside it **one folder per backup**: the date of its first run (Drive sorts by name, so by date), the name of the archive, a code of 6 letters (another backup with the same name, from another computer, gets another folder), and `_001` (kept for backups spread over more accounts, in the future: today always `001`).
- Inside, **the same files, with the same names and the same bytes** as here. Nothing is converted. You can always download them from the browser, with or without zpaqfranz, and `x` works on them as they are. (With `-franzen` the parts and the index end with `.franzen`, as with `backup`.)
- **The folder of a backup is written nowhere.** At every run zpaqfranz takes the folders with the name of the archive and uses the one whose parts have the MD5 written in `_backup.txt`. None: a new folder. So it also works from another computer, or after a reinstall.
- zpaqfranz sees **only the files it made** (see below). A folder `zpaqfranz` you make by hand in the browser is invisible to it, and it makes its own.

### The checks

Google computes the MD5 of every file it stores, and gives it in the list of a folder. 
So every part is checked **whole, against `_backup.txt`, without downloading anything**: 
after every upload, and again at the end for all of them. 
(With SFTP, cloudbackup can only check a few KB of each part on the server). 
This is why `cloudgoogle` refuses `-xxh3`, `-backupxxh3` and `-backupzeta`: the registry must be MD5.

BTW: MD5 is more then enough to catch file upload corruption, no need for something stronger here.

- A part already on the Drive and identical: nothing to do. Different: ERROR; with `-force` the one here goes up again in its place (also when the folder has the other parts of this backup: say, a part that went wrong once).
- The index and the registry grow at every run, so they are replaced: **only when every part got there** (and the registry only after the index). If one did not, the ones on the Drive stay those of the run before (true: they say what is there), and the next run goes on from there.
- Only the files of the backup go up. What else is in the folder of the parts (another backup, a note, the token) stays here, and the final check does not look for it on the Drive.
- The upload goes in pieces of 8 MB, and a piece that fails is sent again (the upload is resumed, not restarted).
- The result is the one of `cloud`: **it ends OK, or it is an ERROR**. The local backup is made anyway.

---

## The Google account: which one, and how to choose it

zpaqfranz never asks for the password of the account, and never sees it. 
The account is chosen **on the page of Google**, when you authorize zpaqfranz. 
From then on, zpaqfranz uses the account of that authorization (the token, below), 
until you remove it.

### The first run: the browser

When there is no token, zpaqfranz opens the browser on the page of Google:

```
46557: No token of Google in C:/Users/me/AppData/Roaming/zpaqfranz/google.token: zpaqfranz must be authorized (once)
46535: Google Drive: authorize zpaqfranz in the browser (it opens now). If it does not, open this:
https://accounts.google.com/o/oauth2/v2/auth?client_id=...
46536: Waiting for the answer of Google, 5 minutes (no browser here? -device)
```

1. **Choose the account** on the page. If the browser is signed in to more than one Google account, Google shows them all: click the one where the backups must go. To use an account the browser is not signed in to, choose "Use another account", or copy the link that zpaqfranz writes into a **private window** of the browser (it works the same: Google sends the answer back to zpaqfranz on this computer, at `127.0.0.1`).
2. Google shows the name of the program, **zpaqfranz**, the account you chose (at the top), and the only permission it asks: to see, create and delete **only the Google Drive files used with this app**. Allow it.
3. The page says `zpaqfranz: authorized. You can close this page`, and the backup goes on.

Then zpaqfranz says where it put the token, and **for which account**:

```
46532: The token of Google is in C:/Users/me/AppData/Roaming/zpaqfranz/google.token (who has it opens the files of zpaqfranz on that Drive)
46560: Google Drive of someone@gmail.com: 14.98 GB free of 15.00 GB
```

The line `46560` is written **at every run**: it is Google that says which account it is (not the token file), 
so you always see where the backup is going, and how much space is left.

### No browser here: -device

On a NAS, over ssh, on a server without graphics, there is no browser to open. Then zpaqfranz asks Google for a code:

```
46540: Google Drive: on any device with a browser (a phone too) open  https://www.google.com/device
46541: and type the code  ABCD-EFGH
46542: Waiting, 10 minutes
```

Open that page on any device, a phone too, **signed in to the account you want** (or choose it there), type the code, allow. The account is the one of that page.

`-device` is automatic over ssh (`SSH_CONNECTION` or `SSH_CLIENT`), and on Linux/BSD without graphics (no `DISPLAY`, no `WAYLAND_DISPLAY`). On a desktop you can ask for it with `-device` (say, to authorize from the phone).

### Changing account

There is no switch with the name of the account: **the account is the token**. To change it:

1. delete (or rename) the token file (the path is the one of line `46532`);
2. run `cloudgoogle` (or `work google`) again: it asks for the authorization, and you choose the other account.

The backups of the old account stay where they are. On the new account there is no folder of that backup yet, so the first run uploads all the parts again: zpaqfranz says so, and asks you to type the e-mail of the new account (see [Just authorized, and nothing of this backup on that Drive](#just-authorized-and-nothing-of-this-backup-on-that-drive)).

### Two accounts, two backups

Today one backup goes to one account. For two backups on two different accounts (say the photos on one, the documents on another, because 15 GB are not enough for both), give each one its own token file:

```
zpaqfranz cloudgoogle u:\photo.zpaq c:\photo
zpaqfranz cloudgoogle u:\docs.zpaq c:\docs -googletoken c:\Users\me\AppData\Roaming\zpaqfranz\google_docs.token
```

The first run of each one asks for its authorization: choose the right account each time. Line `46560` says which one is in use. (One backup spread over two or three accounts is planned, not done.)

### When Google asks again

A token does not expire by itself, but Google stops accepting it when:

- you take the access away from the account (below);
- it has not been used for about **six months**.

Then zpaqfranz says so and asks for the authorization again, in the same way:

```
46558$ Google said no to the token of C:/Users/me/AppData/Roaming/zpaqfranz/google.token (revoked from the account, or not used for months): authorize again
```

**Choose the same account as before.** zpaqfranz knows which one it was (the line `account=` of the token file). If you choose another one, it stops before writing anything, says how much would go up again, and asks you to type the e-mail of the new account:

```
46647$ The token of C:/Users/me/AppData/Roaming/zpaqfranz/google.token was of john.smith@gmail.com, this authorization is of jon.smith@gmail.com: ANOTHER Google Drive
46648$ Every next run with this token goes there (scheduled ones too): a backup not there yet goes up again, ALL of it
46649$ This one, if not there: 14.20 GB to upload again (at 1.5 MB/s: 2h 49m)

To confirm a dangerous command
>>> Google Drive of jon.smith@gmail.com in place of john.smith@gmail.com
...
Captcha to continue:     jon.smith@gmail.com
```

- **You type the e-mail**: the new account it is (say, the old one is gone, or full). The token is written, and the backup goes on there.
- **Anything else** (or nothing): the token file stays as it was, and zpaqfranz ends with an ERROR (`46650`). Run it again and choose the right account.
- `-nocaptcha`: the warning is written, the question is not asked.

`work google` does the same check (its warning has no `46649`: it has no backup of its own), because it writes the token file too.

### Just authorized, and nothing of this backup on that Drive

Also with no token to compare with (deleted, or never there): when zpaqfranz has just been authorized, and the backup here already has parts of earlier runs, but on that Drive there is none of them, `cloudgoogle` stops before making anything there:

```
46652$ On the Google Drive of jon.smith@gmail.com there is no part of this backup, which here has 31 parts: ALL of it goes up
46653$ 14.20 GB to upload (at 1.5 MB/s: 2h 49m). Was this backup on another Google account? Then this one is WRONG

To confirm a dangerous command
>>> All of this backup to the Google Drive of jon.smith@gmail.com
...
Captcha to continue:     jon.smith@gmail.com
```

- **You type the e-mail**: it goes on, and uploads everything. That is what you want with a new account, with a backup new to `cloudgoogle`, or with its folder deleted from the browser.
- **Anything else** (or nothing): nothing goes to that Drive, and the token of this authorization is not saved: the token file stays as it was (or there is none, if there was none). ERROR (`46654`): run again and choose the right account.
- The same if you close the window, or press Ctrl+C, at the question: the token goes into its file only after this check, so the next run asks again.
- It asks only right after an authorization, when somebody is in front of the screen. A scheduled run with its token uploads everything without asking (say, when you deleted the folder of the backup from the browser).
- Already asked for another account (`46647`): not asked twice.
- `-nocaptcha`: the warning is written, the question is not asked.

A scheduled run has nobody in front of the screen: it waits 5 minutes (10 with `-device`), then it is an ERROR, and the e-mail report (if any) says so. Run it once by hand to authorize again.

---

## What stays on this computer

**Only one file: the token.**

| System | Where (default) |
|---|---|
| Windows | `%APPDATA%\zpaqfranz\google.token`, that is `C:\Users\<you>\AppData\Roaming\zpaqfranz\google.token` |
| Linux, BSD, macOS | `~/.zpaqfranz/google.token`: the folder with rights 700 (when zpaqfranz makes it), the file 600 (the user only) |
| anywhere | the file you give with `-googletoken` (on *nix: the file 600; its folder 700 only if zpaqfranz makes it, a folder already there is never touched) |

It is a text file of four lines:

```
$zpaqfranz google token|1
client=desktop
refresh=1//0g...
account=someone@gmail.com
```

- `client`: how it was authorized, `desktop` (the browser) or `device` (the code on google.com/device).
- `refresh`: the **refresh token** that Google gave. From it, at every run, zpaqfranz asks Google for an access token valid for one hour, which stays in memory only and is never written.
- `account`: the e-mail of the account, written so that you know whose token it is. zpaqfranz reads it only when it must ask for the authorization again: to warn you if you choose another account (above). The account in use is always the one Google says (line `46560`).

What is **not** on this computer:

- **the password of the account**: zpaqfranz never sees it;
- **the folder of the backup on the Drive**: it is found again at every run, from the MD5 (see above);
- **the identity of the program** (the client of my project "zpaqfranz" at Google): it is inside the executable;
- nothing in the registry of Windows, no cache, no other file. Nothing goes to me or to any server but Google's.

Of course, the backup itself stays here as with `backup`: the parts, `_backup.index` and `_backup.txt`, where you said (`u:\bk.zpaq`).

### Keep the token as a key

**Who has the file has your backups on that Drive**: they can download them, replace them, delete them, from any computer. Not the rest of the Drive (the permission is only for the files of zpaqfranz), not your mail, not the password. With `-key` (or `-franzen`) the parts are encrypted, so whoever downloads them still sees nothing; but they could delete them.

So: do not copy it around, and on Windows put a `-googletoken` file only in a folder that other users cannot read. A token in the folder of the parts is not uploaded to the Drive, but it would follow the parts wherever you copy them.

### A scheduled task (as SYSTEM, or as another user)

The default file is in the profile of the user who runs zpaqfranz. A task that runs as SYSTEM has its own profile (`C:\Windows\System32\config\systemprofile\AppData\Roaming`), and no browser. So authorize once by hand, as yourself, with a file of your choice, and give the same file to the task:

```
zpaqfranz work google -googletoken c:\backup\google.token           (once, by hand: the authorization)
zpaqfranz cloudgoogle u:\bk.zpaq c:\data -googletoken c:\backup\google.token   (the task)
```

A task that runs as yourself needs nothing: it finds the default file.

---

## Taking the access away

From the account, not from zpaqfranz: **myaccount.google.com/connections** (Security, "Your connections to third-party apps & services"), zpaqfranz, delete the connection. It is valid for every computer where zpaqfranz was authorized with that account: the next run of each one says `46558` and asks again.

**The files stay on the Drive**: taking the access away from zpaqfranz deletes nothing, and you can download them from the browser as any other file. Deleting the token file here is not enough to take the access away (it only makes zpaqfranz ask again on this computer).

---

## work google: what is on the Drive

```
zpaqfranz work google                                   the menu
zpaqfranz work google verify all                        for scripts: the rc
zpaqfranz work google paranoid all                      the Drive AND the parts here
zpaqfranz work google download bk d:\restore            the backup bk, into d:\restore
```

It only reads from the Drive, it never deletes. It uses the same token (and takes `-googletoken` and `-device`):

- **list**: the backups in `zpaqfranz`, with parts, size, date of the first and of the last part, and warnings (missing parts, missing registry, extra files, empty folder);
- **check**: every part of the registry is there, with its size; **verify**: also its MD5 (from Google: nothing downloaded);
- **paranoid**: verify, and then every part *here* too: its size and its MD5 against the registry on the Drive. `verify` only looks at the Drive: if a `.zpaq` here gets damaged, `verify` still says all good (and the next `cloudgoogle` does not upload it again, because on the Drive the good one is already there). The parts are looked for where the backup wrote them (the path in the registry); if they were moved, or the backup was made with a relative path, give the folder: `work google paranoid bk d:\backup`. A backup with no part here (made on another computer) is "to look at", not an error;
- **download**: every file as `<name>.part`, renamed when complete; an interrupted download goes on from where it stopped; the MD5 of Google checked; at the end, `testbackup -verify` of the folder.

rc: 0 good, 1 to look at (complete, but with something to see), 2 not good. `work sftp` does the same for the backups that `cloudbackup` sends to an SFTP server.

---

## Not yet

- **one backup on more accounts** (two or three free accounts as one bigger Drive): planned, the folders already end with `_001` for it;

# Finally, for the paranoid (just like me)

By default, the `cloudgoogle` command uses *my* Google Cloud project.

Nothing to worry about, really.

**BUT** if you're as paranoid as I am, you may want to use your very own Google Cloud project instead.

And yes, you can! 😄 

Here's the long, boring, step-by-step explanation (aka: the spiegone)

[[Google backup on your own project](https://github.com/fcorbelli/zpaqfranz/wiki/Google-backup-on-your-own-project)](https://github.com/fcorbelli/zpaqfranz/wiki/Google-backup-on-your-own-project)
