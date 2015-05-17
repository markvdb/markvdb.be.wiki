## Create camera wiki page

## USB ID

First, we get the device's USB ID
```
mark@looksaus:~$ lsusb|grep Canon
Bus 002 Device 006: ID 04a9:32aa Canon, Inc.
```

### Disable gphoto

Todo: udev filter

## Dump firmware

Now we dump the camera firmware.

### Create CHDKBasic card

### Firmware dumper script
### Run firmware dumper script

## Set up build environment

### Some prerequisites
```apt-get install build-essential ed gcc make subversion subversion-tools termcap-dev texinfo```

### Build the cross compiler env
```mkdir ~mark/crosscompiler```
Get the raw file from http://pastebin.com/hvG5nkQj (raw-> select all -> copy into build_chain.sh)
```./build_chain.sh /home/mark/crosscompiler arm-elf```

### Test firmware build
```
export PATH=${HOME}/crosscompiler/arm-elf/bin:$PATH
cd ~/chdk/chdk/
make PLATFORM=sx200is PLATFORMSUB=100c fir
```

### Create new directories for the new camera by copying a current camera that is close

* You can choose a 'close' camera by check the [P-ID table][pid], and selecting a camera with the same DryOS revision.  Another neat trick is to use the Canon compact camera timeline on the dpreview web site to find a camera releases at the same time (or as close as possible) to yours : http://www.dpreview.com/products/timeline?year=2015&brand=canon&category=compacts
* create loader/ixus160_elph160 and copy the files from loader/ixus140_elph130 (for example)
* create platform/ixus160_elph160 and copy the files and subdirectories from platform/ixus140_elph130 (for example)
* modify the platform/ixus160_elph160/sub so that only known firmware versions have directories there (if firmware version is unknown we can find it later on)
* perform a test build of the new camera  (which of course won't actually work)

[pid]: http://chdk.wikia.com/wiki/P-ID_%28Table%29

### Copy the PRIMARY.BIN rom dump file for the camera to the platform/ixus160_elph160/sub/100a directory
* edit the makefile.inc file, and change PLATFORMOS and ROMBASEADDR accordingly. For new cameras, this will most likely be `dryos` and `0xFF000000`, `0xFF810000` or `0xFFC00000` (check the `CBDUMPER.LOG` file).
* rebuild using `make rebuild-stubs` - this will create a new stubs_entry.S (or `stubs_entry.S.err` if there were errors) file for the new camera - the first step.

### First files
* `stubs_min.S` is supposed to be any `DEF` overrides, while `stubs_entry_2.S` contains `NHSTUB` overrides.
* edit the entries file. At the beginning there is a bunch of useful information, and it tells where to put them.
* If your didn't know your firmware version, you can find it in the "Camera Info" section.
* Do not hesitate to fill the CHDK [P-ID table][pid].

The files referenced are as such:

```
PLATFORMSUB:
	makefile.inc
	stubs_entry_2.S
	stubs_min.S

PLATFORM:
	kbd.c
	lib.c // these two are actually firmware dependant and should go to the PLATFORMSUB folder, but we'll make do with it for now
	shooting.c
	platform_camera.h
	platform_palette.h
```

TODO: is wrappers.c referenced ? (or any other file)

Now search for the stubs that were not found. Here is an example with the IXUS160:

```
// Stubs below should be checked. Stub not matched 100%, or difference found to current 'stubs_entry_2.S'
//    Name                                     Address      Rule  %  Comp to stubs_entry_2.S
//NHSTUB(DeleteFile_Fut                       ,0xff8274a4) //  1 90%
//NHSTUB(GetFocusLensSubjectDistanceFromLens  ,0xff98df94) //  3 90%
// ERROR: MakeDirectory_Fut is not found.                  //--- ---
// ERROR: RefreshPhysicalScreen is not found.              //--- ---
// ERROR: _log10 is not found.                             //--- ---
// ERROR: time is not found.                               //--- ---
```

Let's start with these. Create `stubs_entry_2.S`, and define everything that's missing.

```
#include "stubs_asm.h"

NHSTUB(DeleteFile_fut, 0xff8274a4)
NHSTUB(GetFocusLensSubjectDistanceFromLens, 0xff98d94)
NHSTUB(MakeDirectory_Fut, )
NHSTUB(RefreshPhysicalScreen, )
NHSTUB(_log10, )
NHSTUB(time, )
```

Where do you find these addresses ? Always compare with other ports, preferably ones with the same DRYOS revision as yours (check [the P-ID table][pid]).
In our case, we quickly learn that `MakeDirectory_Fut` is commonly replaced with `mkdir`, so we find in the stubs `mkdir` and change the `MakeDirectory_Fut` to its address. Add `#define MKDIR_RETURN_ONE_ON_SUCCESS` to the `platform_camera.h` to end the patch.

Sometimes, the functions simply don't exist (anymore). A common way to fix it is to point the function to a null sub instead of the null pointer.

Use your favourite ARM disassembler to find a nullsub. A 'nullsub' is any subroutine in the firmware that does nothing - it consist of just a 'BX LR' return instruction, or is just a branch to a 'BX LR'.  The first one in the IXUS160 firmware is at `0xff83441c`, so we add to the `stubs_entry_2.S` `#define NULL_SUB 0xff83441c`, and we put it for the deprecated functions.

### Dancingbits and keysys
New Canon cameras uually only run encoded DISKBOOT.bins, so we have to find what is called _dancing bits_. Known dancing bits are automatically recognized by `finsig`, but in our case, the fi keys and dancing bits were new (they are usually consistent across dryos revisions).

The `stubs_entry.S` file tells us:

```
//   KEYSYS = ? Not found, possible new firmware encryption key.              // Found @ 0xff81296c
```

So go to this address, and you'll immediately find the `FI2KEY` (16 bytes long), followed by the dancing bits. In our case, the `FI2KEY`starts with `0x216EA8C8`, and the dancing bits are `{6,5,3,7,0,2,4,1}`.  If finsig does not provide a "hint" about where the dancing bits are located, you will need to study the known patterns for existing dancing bits and then search the camera's ROM image for something similar (which is essentially what finsig does but it might not find a close enough match to satisfy its search criteria).


Open up `tools/dancingbits.h` and `tools/firmware_load.c`, make appropriate edits. What CHDK calls keysys follows the following convention: `d` for DryOS, then the digic version, then increment the letter. (TODO: is this true ?)

Rebuild the stubs, now it should find the KEYSYS and indicate what you should put in NEED_ENCODED_DISKBOOT. If this works, please post the results on the CHDK forum so that they can be included in the svn source repository.


### Dumping RAM
Once either some basic menu or chdkptp is working, it makes sense to start doing RAM dumps to be able to find buffers.

#### Using a script

First save the below script as dump_8MB.lua in CHDK/SCRIPTS on the sd card.
```
if (call_event_proc("SystemEventInit") == -1) then
    -- Newest cams (DryOS rel 43 and later) only have System.Create()
    -- on older dryos cams SystemEventInit is an alias for System.Create()
    if (call_event_proc("System.Create") == -1) then
        error("ERROR: SystemEventInit and System.Create failed")
    end
end

DUMPFILE="A/LIVE.BIN"
addr=0x00000000
size=8388608
f=call_event_proc("Fopen_Fut",DUMPFILE,"wb")
if (f==0 or f==-1) then
    errf("Fopen_Fut %s failed %d",DUMPFILE,f)
end
r=call_event_proc("Fwrite_Fut",addr,size,1,f)
if (r ~= 1) then
    printf("Fwrite_Fut return %d expect 1",size)
end
call_event_proc("Fclose_Fut",f)
```

Make sure to have at least one picture saved on the camera, and preferably have the normal Canon firmware active. That will yield more useful information in the RAM dump.

Now connect to the camera using chdkptp and execute the script.
```
=loadfile('A/CHDK/SCRIPTS/dump_8MB.lua')()
```

#### Using chdkptp

An easier version uses chdkptp. Simply connect to the camera using `chdkptp -i -c` and adapt the following command:

```
!s=con:getmem(offset,size) f=io.open('mydump.bin', 'w') f:write(s) f:close()
```

### Troubleshooting double triggering
For some reason, using **shoot** or **remoteshoot** on the chdkptp command line triggered the camera twice.

Let's investigate what happens. First, we create a lua script named shoot_test.lua.
```
press("shoot_half")
repeat
     sleep(50)
     until get_shooting() == true
click("shoot_full")
```

Now we upload it to the camera:
```
con 3> upload /home/mark/shoot_test.lua CHDK/SCRIPTS
/home/mark/shoot_test.lua->A/CHDK/SCRIPTS/shoot_test.lua
```

Let's test it now we have it on the camera:
```con 10> luar loadfile('A/CHDK/SCRIPTS/shoot_test.lua')()```

Hm, this triggers the camera only once!