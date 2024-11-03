zpaqfranz, in its Windows version, has the ability to update its three executables (`zpaqfranz.exe` is the 64-bit version, `zpaqfranz32.exe` is the 32-bit version, and `zpaqfranzhw.exe` is the 64-bit version with linked SHA1 acceleration). 

Nothing prevents you from compiling the executable from source, but as is usual on Windows, it’s common to download the `.EXE` files directly. 

### I recommend choosing reliable sources, such as a release on GitHub or SourceForge.

You can check for the availability of a new release by downloading it directly from my website ([www.francocorbelli.it/zpaqfranz](http://www.francocorbelli.it/zpaqfranz)). 
As I am the developer, I believe it can be considered a reliable source 😄 

Alternatively, by using the command `zpaqfranz update` (or similarly `zpaqfranz upgrade`), the latest version I have released is checked online and compared with the current running version. 

In practice, within this link [https://www.francocorbelli.it/zpaqfranz/](https://www.francocorbelli.it/zpaqfranz/), there are various folders containing different compiled files. 
The ones for Windows are named `win64`, `win32`, and `win64hw`, of course


![esempio](https://github.com/user-attachments/assets/98f11687-9944-48c6-aa86-668d9e645a4d)

It’s fairly easy to deduce that these are the various files, along with their MD5, SHA1, and SHA256 hashes.

### Digital signature

There’s also a file with a `.p7m` extension, which I’d like to discuss further. 

As is well known, digital signing of executable files requires certificates (such as those stored on USB tokens) that come at a considerable cost, often around $500 per year or more. 

This is clearly an unsustainable amount for an open-source project. 

Therefore, I implemented a verification feature using Italian digital signatures (yes, I’m Italian for those who may not know). 

Unfortunately, nothing is straightforward, and extracting data from a `.p7m` file is far from trivial (I can do it with Delphi, but it's extremely challenging in C++). 

In short, additional software is required, which is very common among professionals in Italy but much less so internationally. 

Therefore, to save costs (**if anyone offers to pay for the certificate, I’ll commit to using Windows digital signatures** 😄), I digitally signed the SHA-256 hash of the executable. 

The signature can be verified in several ways. 

### Check with openssl

The first and simplest is to use `zpaqfranz update -paranoid`. 

This will download the digitally signed file to a local folder inside TEMP. 

If you have OpenSSL installed, you can verify the signature, for example, like this:

```
openssl smime -verify -in "C:\Users\user\AppData\Local\Temp\_zpaqfranz\wherever\zpaqfranz_verfile.sha256.p7m" -inform DER -noverify
```

### Online check

If you don’t have OpenSSL, zpaqfranz will attempt to open the default browser to the official page of Italian Notaries. 
The file path (of the .p7m file) will be copied to the Windows clipboard (making it easier to proceed). 
At that point, you can simply paste (Control-V) the full filename on the site (or wherever you like)

![notai](https://github.com/user-attachments/assets/9e1d9cd2-1fdd-4b24-a254-1678ab41989f)

You should get something like that

![good](https://github.com/user-attachments/assets/382dd081-3c5a-4d7a-b4c3-92dbbe6ec457)

In the latest versions, `zpaqfranz` checks that the hash within the digitally signed file matches the expected hash. Essentially, this ensures that no one has "tampered" with the executable by, for instance, hacking my website. 
While it is technically possible to replace the digital signature file with a rogue one, the verification of the Electronic Signature will not display my code, which is `CRBFNC72T25H294X`. 
That is, of course, unless someone also modifies the wiki, as it’s currently open for editing 😄 

# Short version
If you suspect that the `zpaqfranz` executable has somehow been replaced with malicious code, download the `.p7m` file directly from my website and open it, for example with notepad++. 
Check that the hash code within the `.p7m` file matches the SHA-256 hash of the executable file. 
If they do, it means that I personally prepared the file. 
If they don’t, something has gone wrong.

![sha](https://github.com/user-attachments/assets/9f47ffa9-8315-4637-83e5-fd48a4eb050c)

For a more thorough verification, use OpenSSL or an Italian signature verification website for `.p7m` files.

### Finally, what about *nix?

For *nix systems, `zpaqfranz` does NOT download executables, but only the text file with the version of the program. 
This is essentially used to quickly determine if there is a more recent version of `zpaqfranz` available. 
It will be up to you to do this, either by downloading the source code and compiling it manually, or by using an existing package channel, and so on. 
The use of executable files for *nix is generally discouraged, except (once again) in cases where they come from reliable sources.
