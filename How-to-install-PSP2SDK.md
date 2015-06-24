Both of the source code and the nightly builds are available. You can choose one of them.

Before installing PSP2SDK, you should install GNU toolchain for arm-none-eabi. It's included in
[devkitARM](http://devkitpro.org/) and gnu-arm-embedded. I recommend to use devkitARM because it's
updated frequently, but gnu-arm-embedded is easy to use for Ubuntu users because its repository includes
the package. For example, [Travis CI](https://travis-ci.org/), providing nightly builds, is using
gnu-arm-embedded.

#Install with the source code
If you have Linux (or maybe other UNIX-like OS like osx) or you have environment to develop open source
software for PC, this is the easiest way. PSP2SDK is designed to make it easy to compile and install.
##Requirements
Git, GNU toolchain for PC / ARM, GNU make, GNU autotools, and (if you compile documents) doxygen.
Those tools are useful even for other developments.

##Procedure
###1. Download the source code and move to the directory.
You can download easily with Git.
```shell-session
git clone git://github.com/173210/psp2sdk
cd psp2sdk
```

###2. Run autogen.sh.
It'll provide Makefiles necessary to compile and install PSP2SDK. You can specify the destination where to install with `--prefix` option.
```shell-session
./autogen.sh --prefix=$(DEVKITARM)/psp2
```

###3. Run `make`
Use -j option to shorten the time to compile. It enables to compile several files in the same time.
I use twice as many as the number of virtual threads of CPU. For example, my CPU has 2 cores and threads twice as many as cores with Hyper-Threading. So the number of virtual threads is 4.
```shell-session
make -C src install -j8
make -C tools install -j8
```

###4. Move the spec file to an appropriate place.
Move psp2.specs from the installed directory to a place which GCC search for it. For example, if you are
using devkitARM, move it to `$(DEVKITARM)/arm-none-eabi/lib`

###5. Set PATH environment variable
Set PATH environment variable to enable shell to find GNU toolchain and PSP2SDK toolchain.
```shell-session
export PATH=$PATH:$(DEVKITARM)/bin:$(DEVKITARM)/psp2/bin
```

#Install nightly builds
If you are using devkitARM on Windows, this way may be easier. Download, extract, input path. That's what you should do. However, currently builds for i686 and for osx are not provided.

##Procedure
###1. Download a nightly build.
You can download from [wololo.net](http://wololo.net/psp2sdk/?C=M;O=D) Choose `mingw32` if you are using Windows.

###2. Extract the package.
I extracted it to C:\devkitPro\devkitARM\psp2

###3. Move psp2.specs to an appropriate place.
Move psp2.specs from the installed directory to a place which GCC search for it. For example, if you are
using devkitARM, move it to `C:\devkitPro\devkitARM\arm-none-eabi\lib`

###4. Replace the path in psp2.specs.
Open psp2.specs with a text editor. Programmers Notepad in devkitPro may be useful.
You'll find these lines.
```
*path:
/home/travis/build/173210/psp2sdk/out
```
Replace the path like this. (use \\ instead of \\\\)
```
*path:
C:\\devkitPro\\devkitARM\\psp2
```

###5. Set PATH environment variable
Set PATH environment variable to enable shell to find GNU toolchain and PSP2SDK toolchain.
```
set PATH=%PATH%;C:\devkitPro\devkitARM\bin;C:\devkitPro\devkitARM\psp2\bin
```

#How to use it after installing
There is an example which named vitahelloworld, written by xerpi and ported by 173210. Now you can build it only by typing `make`

[173210/psp2helloworld](https://github.com/173210/psp2helloworld)