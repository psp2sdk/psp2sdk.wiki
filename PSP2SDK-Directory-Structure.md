Any opinion is appreciated!

```
devkitPro $DEVKITPRO
    |-devkitARM $DEVKITARM
          |
          |-bin
          |  |
          |  |- arm-none-eabi-ar     GNU Toolchains for ARM without EABI
          |  |- arm-none-eabi-ld      Shared with other ARM devices
          |  |- arm-none-eabi-as      like GBA/NDS/3DS
          |  |- arm-none-eabi-gcc
          |  |- arm-none-eabi-g++
          |  |- arm-none-eabi-ranlib
          |  |- arm-none-eabi-objcopy
          |  |- arm-none-eabi-strip
          |  |- arm-none-eabi-objdump
          |  ...
          |
          ...
          |
          |-psp2 $PSP2SDK            All PSP2 stuff will be in this subdirectory.
             |                       The structure has two advantages.
             |-bin                   1. Can prevent devkitARM from getting mess
             |  |                       (e.g.) devkitARM has "gbafix", but most
             |  |-psp2-fixup                   users won't use that.
             |  ...                            However, it can't be reomved
             |                                 because of compatibility.
             |-lib                   2. Can be used without devkitARM
             |  |                        Anybody who don't like devkitARM can
             |  |-psp2.x                 use the SDK.
             |  |-crt0.o             3. Can contain files which has names
             |  |-libc.a                same with shared files.
             |  |-libSceLibc.a          (e.g.) libc which has PSP2-specific code
             |  ...
             |-include
             |  |
             |  |-psp2                All the header files for API should be
             |  |  |                 installed in psp2 subdirectory.
             |  |  |-moduleinfo.h     It prevents include directory from getting
             |  |  ...               mess and allow users to add header files
             |  |                    which has psp2- prefix. For example,
             |  |-stdio.h            if you made cheating library for PSP2
             |  ...                  (libpsp2cheat), you can add psp2cheat.h
             ...                     without confusing.
                                      The directory structure is similar to
                                     ctrulib.
```