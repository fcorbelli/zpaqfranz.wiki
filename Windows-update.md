zpaqfranz, in its Windows version, has the ability to update its three executables (`zpaqfranz.exe` is the 64-bit version, `zpaqfranz32.exe` is the 32-bit version, and `zpaqfranzhw.exe` is the 64-bit version with linked SHA1 acceleration). 

Nothing prevents you from compiling the executable from source, but as is usual on Windows, it’s common to download the `.EXE` files directly. 

I recommend choosing reliable sources, such as a release on GitHub or SourceForge.

You can check for the availability of a new release by downloading it directly from my website ([www.francocorbelli.it](http://www.francocorbelli.it)). 
As I am the developer, I believe it can be considered a reliable source 😄 

Alternatively, by using the command `zpaqfranz update` (or similarly `zpaqfranz upgrade`), the latest version I have released is checked online and compared with the current running version. In practice, within this link [https://www.francocorbelli.it/zpaqfranz/](https://www.francocorbelli.it/zpaqfranz/), there are various folders containing different compiled files. The ones for Windows are named `win64`, `win32`, and `win64hw`.


![esempio](https://github.com/user-attachments/assets/98f11687-9944-48c6-aa86-668d9e645a4d)

It’s fairly easy to deduce that these are the various files, along with their MD5, SHA1, and SHA256 hashes.

There’s also a file with a `.p7m` extension, which I’d like to discuss further. 

As is well known, digital signing of executable files requires certificates (such as those stored on USB tokens) that come at a considerable cost, often around $500 per year or more. 

This is clearly an unsustainable amount for an open-source project. 

Therefore, I implemented a verification feature using Italian digital signatures (yes, I’m Italian for those who may not know). 

These signatures have full legal value in Italy (meaning you could, for example, file a civil lawsuit and sign the power of attorney with this type of electronic signature).

Unfortunately, nothing is straightforward, and extracting data from a `.p7m` file is far from trivial (I can do it with Delphi, but it's extremely challenging in C++). In short, additional software is required, which is very common among professionals in Italy but much less so internationally. Therefore, to save costs (if anyone offers to pay for the certificate, I’ll commit to using Windows digital signatures), I digitally signed the SHA-256 hash of the executable. The signature can be verified in several ways. The first and simplest is to use `zpaqfranz update -paranoid`. This will download the digitally signed file to a local folder inside TEMP. If you have OpenSSL installed, you can verify the signature, for example, like this:

```
openssl smime -verify -in "C:\Users\user\AppData\Local\Temp\_zpaqfranz\wherever\zpaqfranz_verfile.sha256.p7m" -inform DER -noverify
```

If you don’t have OpenSSL, zpaqfranz will attempt to open the default browser to the official page of Italian Notaries. The file path will be copied to the Windows clipboard (making it easier to proceed). At that point, you can simply paste (Control-V) the full path on the site.


![notai](https://github.com/user-attachments/assets/9e1d9cd2-1fdd-4b24-a254-1678ab41989f)

You should get something like that


![good](https://github.com/user-attachments/assets/382dd081-3c5a-4d7a-b4c3-92dbbe6ec457)

