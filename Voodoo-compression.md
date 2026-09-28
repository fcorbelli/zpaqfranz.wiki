_The developer of ZPAQ (Dr. Matt Mahoney http://mattmahoney.net/dc/zpaq.html) is a world-class compression expert and has implemented many parameters within ZPAQ which, for simplicity, I will call voodoo. If you don't know what we are talking about ... don't worry, it's pretty normal_

### Short version: 

    -m0 = no compression (only deduplication), use with encrypted container ex. TrueCrypt, VMDHx, MP4, MKV etc
    -m1 = default. Fast and no too much RAM used. Highly suggested ex vmdk    
    -m2 = better compression than -m1, slower, more RAM. Use on DOC, XLS etc. Compresses slower but decompresses just as fast as 1. It is recommended for archives to be compressed once and decompressed many times, such as downloads.
    -m3 = good compression, but much RAM needed  
    -m4 = very good compression, huge RAM  
    -m5 = placebo-level, too slow and too much RAM for practical use
    -m6 = (65.5) the "m4.5": -m4 plus three sparse contexts, -1..-5% of -m4 for ~+25% of time
    -m7 = no dedicated method: today it goes through the same code as -m5
    -m8 = (65.5, experimental) zstd 1.5.7, extractable by ANY zpaq (7.15 too)

Short forms: `-mx...` is the same as `-method x...` (for example `-mx6.0ci1,1,1,1,2am` = `-method x6.0ci1,1,1,1,2am`).  
The old -m6 (LZ4) and -m7 (LZAV) of 65.3-65.5c are gone since 65.5d.

[Original PDF from the author](https://github.com/fcorbelli/zpaqfranz/blob/main/zpaq206.pdf)


**-mtype[Blocksize[.pre[.arg][comp[.arg]]...]]**  
**-method type[Blocksize[.pre[.arg][comp[.arg]]...]]**  
With add, select a compression method. type may be 0, 1, 2, 3, 4, 5, x, or s. The optional Blocksize may be 0..11, written with no space after the type, like -m10 or -method 511. The remaining arguments, separated by periods or commas without spaces, are only allowed for types x or s, for example -mx4.3ci1.

If type is numeric, then higher numbers compress better but are slower. 

Blocksize says to pack fragments into blocks up to 2^Blocksize MiB. Using larger blocks can improve compression but require more memory and may be slower because each block is compressed or decompressed by a separate thread. The memory requirement is up to 8 times Blocksize per thread for levels up to 4 and 16 times block size per thread for level 5. The default Blocksize is 4 (16 MiB) for types 0 and 1, and 6 (64 MiB) otherwise.

Types x and s are for experimental use. Normally, zpaq selects different methods depending on the compression level and an analysis of the data (text, executable, or other binary, and degree of compressibility). type selects journaling or streaming format. pre is 0..7 selecting a preprocessing step (LZ77, BWT, E8E9), comp is a series of context modeling components from the set {c,i,a,w,m,s,t} selecting a CM or ICM, ISSE chain, MATCH, word model, MIX, SSE, or MIX2 respectively. pre and comp may be followed by a list of numeric arguments (arg) separated by periods or commas. For example:

    -method x6.3ci1
selects a journaling archive (x), block size 2^6 = 64 MiB, BWT transform (3), an order 0 ICM (c), and order 1 ISSE (i1). (zpaq normally selects this method for level 3 text compression). type is as follows.

**x**  
Selects normal (journaling) mode. Files are split into fragments, deduplicated, packed into blocks, and compressed by the method described. The compressed blocks are preceded by a transaction header giving the date of the update. The blocks are followed by a list of fragment hashes and sizes and a list of files added, updated, or deleted. Each added or updated file lists the last-modifed date, attributes, and a list of fragment IDs.

**s**  
Selects streaming mode for single-pass extraction and compatibility with zpaq versions prior to 6.00 (2012). Streaming archives do not support deduplication or rollback. Files are split into fragments of size 2^blocksize MiB - 4 KiB. Each file or fragment is compressed in a separate block with no attempt at deduplication. The file name, date, and attributes are stored in the header of the first fragment. The hashes are stored in the trailers of each block. There is no transaction block to allow rollback. Files are added to the previously dated update. Streaming mode with -index is an error.  
### _Strongly DEPRECATED_

**pre[.min1.min2.depth.size[.lookahead]]**  
pre selects a pre/post processing step before context modeling as follows.

    0 = no preprocessing
    1 = Packed LZ77
    2 = Byte aligned LZ77
    3 = BWT (Burrows-Wheeler Transform)
    4 = E8E9
    5 = E8E9 + packed LZ77 
    6 = E8E9 + byte aligned LZ77
    7 = E8E9 + BWT
The E8E9 transform (4..7) improves the compression of x86 executable files (.exe or .dll). The transform scans backward for 5 byte patterns of the form (E8|E9 xx xx xx 00|FF) hex and adds the block offset to the three middle bytes. The E8 and E9 opcodes are CALL and JMP, respectively. The transform replaces relative addresses with absolute addresses. The transform is applied prior to LZ77 or BWT. Decompression reverses the transforms in the opposite order.

LZ77 (1, 2, 5, 6) compresses by searching for matching strings using a hash table or suffix array and replacing them with pointers to the previous match. Types 1 and 2 select variable bit length coding or byte aligned coding respectively. Variable bit length encoding compresses better by itself, but byte aligned coding allows for further compression using a context model. Types 6 and 7 are the same as 1 and 2 respectively, except that the block is E8E9 transformed first.

BWT (Burrows Wheeler Transform, 3 or 7), sorts the input block by context, which brings bytes with similar contexts together. It does not compress by itself, but makes the input suited to compression with a fast adapting low order context model.

The remaining arguments apply only to LZ77. min1 selects the minimum match length, which must be at least 4 for packed LZ77 or 1 for byte aligned LZ77. min2 selects a longer minimum match length to try first, or is 0 to skip this step. The block is encoded by testing 2^depth locations indexed by a hash table of 2^size elements indexed by hashes of the next min2 and then min1 characters. If lookahead is specified and greater than 0, then, the search is repeated lookahead + 1 times to consider coding the next 0 to lookahead bytes as literals to find a longer match.

If size = blocksize + 21, then matches are found using a suffix array instead of a hash table, scanning forward and backward 2^depth elements to find the longest past match. min2 has no effect. A suffix array requires 4.5 x 2^blocksize MiB memory. A hash table requires 4 x 2^size bytes memory. For example:

    -method x6.1.4.0.5.27.1
specifies 64 MiB blocks (6), variable length LZ77 without E8E9 (1), minimum match length 4, no secondary search (0), search depth 2^5 = 32 in each direction in the suffix array (27 = 6 + 21), and 1 byte lookahead.

comp specifies a component of a context model. If this section is empty, then no further compression is performed. Otherwise the block is compressed by an array of components. Each component takes a context and possibly the outputs of earlier components, and outputs a prediction, a probability that the next bit of input is a 1. The final prediction is used to arithmetic code the bit. Components normally allocate memory equal to the block size, or less for smaller contexts as needed. Components are as follows:

**c[.maxcount[.offset[.mask]...]]**
Specifies a context model (CM), or indirect context model (ICM). A CM maps a context hash to a prediction by looking up the context in a table, and then adjusts the prediction to reduce the coding error by 1/count, where count is bounded by maxcount x 4, and maxcount is in 1..255.

If maxcount is 0, then specify an ICM. An ICM maps a context to a state representing two bit counts and the most recent bit. That state is mapped to a prediction and updated at a fixed rate. An ICM adapts faster to changing statistics. A CM with a high count compresses stationary data better. The default is 0 (ICM).

If maxcount has the form 1000m + n, then the effect is the same as maxcount = n while reducing memory to 1/2^m of block size.

The remaining arguments represent contexts, all of which are hashed together. If offset is 1..255, then the block offset mod offset is hashed in. If offset is 1000..1255, then the distance to the last occurrance of offset - 1000 is hashed in. For example, c0.1010 specifies an ICM taking the text column number (distance back to the last linefeed = 10) as context. The default is 0 (no context).

Each mask is ANDed with previous bytes. For example, c0.0.255.255.255 is an ICM with order 3 context. A value in 256..511 specifies a context of mask - 256 hashed together with the byte aligned LZ77 parse state (whether a literal or match code is expected). For example, -method x6.2.12.0.8.27c0.0.511.255 specifes block size 2^6 MiB, byte aligned LZ77 (2), minimum match length 12, search depth 2^8, suffix array search (27 = 6 + 21), an ICM (c0), no offset context (0), and order 2 context plus LZ77 state (511.255).

A mask greater than 1000 is shorthand for mask - 1000 zeros. For example, the sparse context c0.0.255.1003.255 is equivalent to c0.0.255.0.0.0.255.

**m[size[.rate]]**  
Specifies a MIX (mixer). A MIX computes a weighted average of the predictions of all previous components. (The averaging is in the logistic domain: log(p / (1 - p))). The weights are then adjusted in proportion to rate (0..255) to reduce the prediction error. A size bit context can be used to select a set of weights to be used. The first 8 bits of context are the previously coded bits of the current byte. The default is m8.24. A MIX with n inputs requires 4n x 2^size bytes of memory.

**t[size[.rate]]**  
Specifies a MIX2. A MIX2 is like a MIX except that it takes only the last 2 components as input, and its weights are constrained to add to 1. A MIX2 requires 4 x 2^size bytes of memory. The default is t8.24.

**s[size[.mincount[.maxcount]]]**  
Specifes a SSE (secondary symbol estimator). A SSE takes the last size bits of context and the quantized and interpolated prediction of the previous component as input to output an adjusted prediction. The output is adjusted to reduce the prediction error by 1/count, where the count is constrained between mincount and 4 x maxcount. The default is s8.32.255.

**iorder[.increment]...**  
Specifies an ISSE (indirect secondary symbol estimator) chain. An ISSE adjusts the predition of the previous component by mixing it with a constant 1. The pair of mixing weights is selected by a bit history state (like an ICM). The bit history is selected by a hash of the last order bytes hashed together with the context of the previous component. Each increment specifies an additional ISSE whose context order is increased by increment. For example, ci1.1.2 specifies an order 0 ICM and order 1, 2, and 4 ISSEs.

**w[order[.A[.Z[.cap[.mul[.mem]]]]]]**  
Specifies an ICM-ISSE chain of length order taking as contexts the hashes of the last 1, 2, 3..., order whole words. A word is defined as a sequence of characters in the range A to A + Z - 1, ANDed with cap before hashing. The hash H is updated by byte c as H := (H x mul + c) (mod 2^(blocksize + 24 - mem)). Each component requires 2^(blocksize - mem) MiB. The default is w1.65.26.223.20.0, which defines a word as 65..90 (A..Z). ANDing with 223 converts to upper case before hashing. mul = 20 has the effect of shifting 2 bits left. For typical block sizes (28 or 30 bit H), the word hash depends on the last 14 or 15 letters.

**a[mul[.bmem][.hmem]]]**  
Specifies a MATCH. A MATCH searches for a past matching context and predicts whatever bit came next. The search is done by updating a context hash H with byte c by H := H x mul + c (mod 2^(blocksize + 18 - hmem)). A MATCH uses 2^(blocksize - bmem) MiB history buffer and a 2^(blocksize - hmem) MiB hash table. The default is a24.0.0. If blocksize is 6, then H is 24 bits. mul = 24 shifts 4 bits left, making the context hash effectively order 6.

## Lo spiegone: -m6 and -m8 (65.5)

### -m6, the "m4.5"
`-m6` is level 4 with one difference in the CM branch (the one chosen by the analysis of the block for "normal" binary data):
```
m4   x6,<e8>ci1,1,1,1,2a[w]m
m6   x6,<e8>ci1,1,1,1,2ac0,2,0,255c0,3,0,0,255c0,4,0,0,0,255[w]m
```
The three extra components are ICMs on the byte 2, 3, 4 positions back (the byte right before is masked out) plus the position mod 2, 3, 4: aligned "sparse" contexts, good for 16/32 bit integers, tables, structures, x86 code.
Everything else is exactly -m4: the pre-check of compressibility, store/LZ77/BWT/CM choice, E8E9, the word model on text, 64 MB blocks. Standard zpaq components only: any zpaq extracts it.

Why so cheap: -m5 has the same sparse contexts, but each one is followed by an order-1 ISSE (32-64 MB tables, a cache miss for every bit). Without the ISSE they are 0.5-1 MB tables that stay in cache.

Measured on a Ryzen 7950X3D:

| | VM 11.7 GB | vs -m4 | time | 116,703 files | vs -m4 | time |
|---|---:|---:|---:|---:|---:|---:|
| -m4 | 4,888,062 KB | | 409 s | 885,432 KB | | 244 s |
| -m6 | 4,827,398 KB | -1.2% | 509 s | 847,422 KB | -4.3% | 302 s |
| -m5 | 4,744,893 KB | -2.9% | 1921 s | 790,770 KB | -10.7% | 810 s |

It improves -m4 a bit, it does not try to reach -m5. Extraction costs about as much as compression (it is a CM).

### -m8, zstd
- zstd 1.5.7 (official amalgamation) built inside zpaqfranz.
- Each block is stored with a PCOMP: a ZPAQL program that decodes a zstd frame. zpaq 7.15 (or any zpaq) runs it and gets the data back; zpaqfranz recognizes that exact PCOMP and uses native zstd instead.
- The PCOMP is frozen: `autotest` checks its SHA-1, and a build where it changed refuses to write -m8 blocks.
- Syntax: `-m8` = zstd level 3, 16 MB blocks; `-m8hN` level 1..22; `-m8aN` fast level -N; `-m86...` 64 MB blocks. The window is the whole block, the PCOMP needs a block-sized buffer + 2 MB.
- Not in builds without `ZPAQZSTD` (`-DESX`, `-DANCIENT` without `-DNAS`): there -m8 falls back to the slow CM branch, like -m5.
- Cons: `zpaqfranz.cpp` grew from 148,378 lines (65.4m) to 188,109 (65.5f), about 47,600 of them are zstd; when zpaq 7.15 runs the ZPAQL decoder it is usable but not fast.

### VERY short version: leave the default on :)