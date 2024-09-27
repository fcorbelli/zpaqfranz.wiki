### THE MOST COMMON COMMANDS

zpaqfranz has many commands, but let's focus on the most important ones.

a (add) is the command to add data to a .zpaq archive. I have already covered it, so I won't go into further detail.

i (info) is the command to get information about an archive. How many versions it contains, when they were created, etc. There are many switches (refer to the related pages), but the most straightforward way to use it is simply:

```
zpaqfranz i nameofthe.zpaq
```
This will display the version number, the date, how many files were added, how many were removed, and the compressed size.

Another fundamental command is l (list). You can also run this directly with:

```
zpaqfranz l nameofthe.zpaq
```

There's one switch worth remembering, which is -all. This will show information for all versions instead of just the latest (which is the default).

Then there's the t (test) command, which you can call directly, for example with:

```
zpaqfranz t nameofthe.zpaq
```

Finally, there is the x (extract) command, but it is somewhat more complex, so I refer you to the relevant documentation.


The x (extract) command is one of the most commonly used since it allows you to extract files from a .zpaq archive. Even though it is more complex than the other commands, its basic usage is straightforward. To extract
all files from an archive, you can simply use:

```
zpaqfranz x nameofthe.zpaq
```
However, the x command also allows you to specify versions or individual files to extract. For example, to extract only the files present in a specific version of the archive, you can use the -to switch followed by the directory where you want the files to be extracted:
```
zpaqfranz x nameofthe.zpaq -to extracted_folder/
```
There are other advanced commands and options for handling more complex scenarios, but for most users, the commands mentioned (a, i, l, t, x) will cover almost all common needs.

As you can see, you don't need extensive expertise to use zpaqfranz, as you can rely on the default parameters.


