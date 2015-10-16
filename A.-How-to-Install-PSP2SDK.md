Both of the source code and the nightly builds are available. You can choose one of them.

Before installing PSP2SDK, you should install GNU toolchain for arm-none-eabi. It's included in
[devkitARM](http://devkitpro.org/) and gnu-arm-embedded. I recommend using devkitARM because it's
updated frequently, but gnu-arm-embedded is easy to use for Ubuntu users because its repository includes
the package. For example, [Travis CI](https://travis-ci.org/), which provides nightly builds, uses gnu-arm-embedded.

#Install with the source code
If you have Linux (or maybe other UNIX-like OS like OSX) or you have an environment to develop open source
software for PC, this is the easiest way. PSP2SDK is designed to make it easy to compile and install.
##Requirements
Google repo, GNU toolchain for PC / ARM, GNU make, GNU autotools, and (if you compile documents) doxygen.
Those tools are useful even for developing other types of software.

You also need libcrypto (OpenSSL) and libxml2-dev

##Procedure
###1. Download the source code.
You can download easily with Google repo.
```shell-session
mkdir psp2sdk
cd psp2sdk
repo init -u https://github.com/psp2sdk/manifests.git
repo sync
./gcc/contrib/download_prerequisites
```

###2. Preparations 
If you are using MacOS X and clang then edit the `Makefile`. Search for `out/gcc/Makefile: gcc/configure out/gcc` and add `CXXFLAGS="-g -O2 -fbracket-depth=2048" CFLAGS_FOR_TARGET="-O2" CXXFLAGS_FOR_TARGET="-O2"` to the configure arguments.

###3. Run `make`
Use `-j` option to shorten the time to compile. It enables compilation of several files in the same time.
I use twice the number of the CPU's virtual threads. For example, my CPU has 2 cores and 4 threads with Hyper-Threading. So there are 8 virtual threads.

If you are not using devkitARM, set `PREFIX` with the path to GNU toolchain. You may have to add CFLAGS to compile tools with libxml2
```shell-session
make -j8 CFLAGS=-I/usr/include/libxml2 PREFIX=/path/to/gnu
```

###4. Run `make install`
```shell-session
make install -j8 PREFIX=/path/to/gnu
```

###5. Set PATH environment variable
Set PATH environment variable to enable the shell to find GNU toolchain and PSP2SDK toolchain.
```shell-session
export PATH=$PATH:$DEVKITARM/bin:$DEVKITARM/psp2/bin
```

##Install via cmake branch [in construction]

```shell-session
cd src && mkdir build && cd build
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/toolchain-arm-none-eabi-psp2.cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/opt/psp2sdk
sudo make install -j8
```

#Install nightly builds
If you are using devkitARM on Windows, this may be easier. Download, extract, input path. That's what you should do. However, currently builds for i686 and for OSX are not provided.

##Procedure
###1. Download builds
You can download from GitHub (psp2sdk/psp2sdk).
GitHub provides ZIP packages of repositories. Download from the following links.

[all](https://github.com/psp2sdk/psp2sdk/archive/all.zip)

[amd64-pc-linux-gnu](https://github.com/psp2sdk/psp2sdk/archive/amd64-pc-linux-gnu.zip)

[x86_64-w64-mingw32](https://github.com/psp2sdk/psp2sdk/archive/x86_64-w64-mingw32.zip)

The branch name is the name of the environment which need the package.
For example, if you are using 64 bit Windows, download and extract `all` and `x86_64-w64-mingw32`.

You must put them to appropriate places. If you are using devkitARM, put them in `devkitARM` (`C:\devkitPro\devkitARM` on Windows) directory. Keep the directory structure.

###2. Download `psp2.specs.in`
Download `psp2.specs.in` from [here](https://github.com/psp2sdk/libs/blob/master/start/psp2.specs.in).

###3. Replace `@prefix@` in `psp2.specs.in`. and save it as `psp2.specs` in an appropriate directory
Open `psp2.specs.in` with a text editor. Programmers Notepad in devkitPro may be useful.
You'll find these lines.
```
*path:
@prefix@
```
Replace @prefix like this. (use \\\\ instead of \\)
```
*path:
C:\\devkitPro\\devkitARM\\psp2
```
If you are using devkitARM, put it into `C:\devkitPro\devkitARM\arm-none-eabi\lib`.

###4. Set PATH environment variable
Set PATH environment variable to enable shell to find GNU toolchain and PSP2SDK toolchain.
```
set PATH=%PATH%;C:\devkitPro\devkitARM\bin;C:\devkitPro\devkitARM\psp2\bin
```

#How to use it after installing
There is an example which named vitahelloworld, written by xerpi and ported by 173210. Now you can build it only by typing `make`

[173210/psp2helloworld](https://github.com/173210/psp2helloworld)