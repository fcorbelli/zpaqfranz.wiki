Let's now talk about archive corruption, whether monolithic, multipart, chunked, or encrypted. 

The zpaq file format does not contain redundant information (only minimal amounts) that would allow corrections on corrupted archives. 

An unintended modification of an archive can easily make it impossible to extract its content, in the worst case, the entire archive.

It is not possible to "strengthen" the archive format without losing backward compatibility, meaning preventing zpaq from extracting the contents of the archives. Therefore, to summarize, it is necessary to try to minimize potential issues based on what is actually available, rather than what would be ideal to implement.


Let’s go through the various possibilities step by step. 

### The first scenario is the so-called incomplete transaction. 

During archive updates, zpaq begins by writing a specific portion (the so-called **jidacheader**) initially filled with placeholder data. It then adds the compressed files one by one, in strictly sequential order. At the end, it rewinds to the temporary **jidacheader** and writes the final version.

Practically all zpaq functions (such as adding files, listing files, and so on) rely on the `read_archive` function, which reads the archive by identifying these specific data blocks (marking the boundaries of transactions). When it encounters a block written with placeholder data, it concludes that the transaction was not completed correctly and therefore considers the archive corrupted.