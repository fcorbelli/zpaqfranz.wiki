Let's now talk about archive corruption, whether monolithic, multipart, chunked, or encrypted. 

The zpaq file format does not contain redundant information (only minimal amounts) that would allow corrections on corrupted archives. 

An unintended modification of an archive can easily make it impossible to extract its content, in the worst case, the entire archive.

It is not possible to "strengthen" the archive format without losing backward compatibility, meaning preventing zpaq from extracting the contents of the archives. Therefore, to summarize, it is necessary to try to minimize potential issues based on what is actually available, rather than what would be ideal to implement.


Let’s go through the various possibilities step by step. 

### The first scenario is the so-called incomplete transaction. 

During archive updates, zpaq begins by writing a specific portion (the so-called **jidacheader**) initially filled with placeholder data. It then adds the compressed files one by one, in strictly sequential order. At the end, it rewinds to the temporary **jidacheader** and writes the final version.

Practically all zpaq functions (such as adding files, listing files, and so on) rely on the `read_archive` function, which reads the archive by identifying these specific data blocks (marking the boundaries of transactions). When it encounters a block written with placeholder data, it concludes that the transaction was not completed correctly and therefore considers the archive corrupted.

This type of problem is serious and usually occurs because zpaq was interrupted mid-operation for some reason. Common causes include running out of disk space, an unexpected power outage, or a kill command that abruptly terminates the process. Whatever the case, it’s not something that zpaq can generally control. It happens, and there’s nothing that can be done about it.

With other archivers (e.g., 7z), a temporary file is initially created; if the compression is successful, the file is renamed with a .7z extension. Otherwise, the temporary file remains orphaned on the storage device. With RAR, a .rar file is created, but if there is an abrupt interruption, the file remains empty, and so on.  

zpaq, due to historical reasons, provides a very understated warning about the existence of an incomplete transaction, without much emphasis. It simply states *Incomplete transaction ignored* and moves on to ignore it.  

The problem arises when new data is added to an archive containing an incomplete transaction. The new data is (almost always) lost. The archive remains extractable up to the incomplete transaction (excluded), but in general, everything after that point is corrupted. Understandably, incomplete transactions should NOT be underestimated; they need to be addressed as soon as possible.  

zpaqfranz, following zpaq’s style, did not initially place much emphasis on this condition (up to version 60.10). Now, however, the warnings are significantly more noticeable and alarming.

The issue becomes potentially even worse in the case of multipart archives, where transactions are written to separate files (e.g., `file0001.zpaq`, `file0002.zpaq`, and so on). In this scenario, an incomplete transaction at, for example, point 27 will result in all subsequent versions (27, 28, 29 ... 100) appearing to be intact but actually being corrupted. Only the data up to version 26 (in our example) will be extractable.  

It is, therefore, up to the operator to pay close attention to this type of error and handle it with particular care.