# Hints for inexperienced users: FreeBSD

This is NOT for advanced users, so go step by step.  
zpaqfranz is an opensource software, so you have to download from "somewhere", then compile, then install.  
On a fresh-installed FreeBSD 13 system (almost identical for other versions) you need some tools  


* internet connection. A working connection to download 
* the compiler. Typically **gcc** (or clang), in fact g++
* something to download the source and the Makefile. Typically **wget**
* something to make sure that Makefile is in "Unix" style. Typically **dos2unix**
* **make** command. If you want to use the Makefile, usually already installed  
You can have one (or all) of this tools already installed, in the example I suppose none

Here the short list
```
pkg install -y gcc wget unix2dos
mkdir /tmp/zp
cd /tmp/zp
wget https://raw.githubusercontent.com/fcorbelli/zpaqfranz/main/zpaqfranz.cpp
wget https://raw.githubusercontent.com/fcorbelli/zpaqfranz/main/Makefile
dos2unix Makefile
make install clean
```

Explaination


### pkg install -y gcc wget unix2dos  
_Download and install gcc (the compiler), wget (the downloader), unix2dos (convert in Unix-style text file)_  
### mkdir /tmp/zp
_Create ("makedir") a temporary directory "zp" into "/tmp"_  
### cd /tmp/zp
_Enter in this directory (cd=change dir)  
### wget https://raw.githubusercontent.com/fcorbelli/zpaqfranz/main/zpaqfranz.cpp  
_Download the zpaqfranz.cpp source code from github_  
### wget https://raw.githubusercontent.com/fcorbelli/zpaqfranz/main/Makefile  
_Download the Makefile from github_
### dos2unix Makefile  
_Make sure that the Makefile do NOT carry CR/LF, but only LF, otherwise make will abort_  
### make install clean
_Compile zpaqfranz.cpp to zpaqfranz, and copy into /usr/local/bin_

# A bit deeper: how to manually compile (without Makefile)  

A lot of efforts (and tradeoffs) are used to make compiling as straightford as possible  

The Makefile simply does something like
### g++ -Dunix -O3 -march=native zpaqfranz.cpp -o zpaqfranz -pthread -static

```
CXX=g++
CPPFLAGS+=-Dunix
CXXFLAGS=-O3 -march=native
PREFIX=/usr/local
BINDIR=$(PREFIX)/bin

all: zpaqfranz

zpaqfranz: 
	$(CXX) $(CPPFLAGS) $(CXXFLAGS) zpaqfranz.cpp -o $@ -pthread -static

install: zpaqfranz
	install -m 0755 -d $(DESTDIR)$(BINDIR)
	install -m 0755 zpaqfranz $(DESTDIR)$(BINDIR)
	
clean:
	rm -f zpaqfranz
```

The shortest list is
```
pkg install -y gcc wget
mkdir /tmp/zp
cd /tmp/zp
wget https://raw.githubusercontent.com/fcorbelli/zpaqfranz/main/zpaqfranz.cpp
g++ -Dunix -O3 -march=native zpaqfranz.cpp -o zpaqfranz -pthread -static
```
And you will get (into /tmp/zp/zpaqfranz) the executable
