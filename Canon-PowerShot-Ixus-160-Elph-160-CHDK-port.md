## Create camera wiki page

## USB ID

First, we get the device's USB ID
<pre>
mark@looksaus:~$ lsusb|grep Canon
Bus 002 Device 006: ID 04a9:32aa Canon, Inc.
</pre>

## Dump firmware

Now we dump the camera firmware.

### Create CHDKBasic card

### Firmware dumper script

### Run firmware dumper script

## Set up build environment

### Some prerequisites
<pre>apt-get install build-essential ed gcc make subversion subversion-tools termcap-dev texinfo</pre>

### Build the cross compiler env
<pre>mkdir ~mark/crosscompiler</pre>
Get the raw file from http://pastebin.com/hvG5nkQj (raw-> select all -> copy into build_chain.sh)
<pre>./build_chain.sh /home/mark/crosscompiler arm-elf</pre>

### Test firmware build
<pre>
export PATH=${HOME}/crosscompiler/arm-elf/bin:$PATH
cd ~/chdk/chdk/
make PLATFORM=sx200is PLATFORMSUB=100c fir</pre>

### Create new directories for the new camera (by copying a current camera that is 'close' )
* TODO how to find an architecturally close camera? Check processor class (DIGIC IV, IV+, V, VI, ?) first, but then?
* create loader/ixus160_elph160  and copy the files from loader/ixus140_elph130 (for example)
* create platform/ixus160_elph160 and copy the files and subdirectories from platform/ixus140_elph130 (for example)
* modify the platform/ixus160_elph160/sub so that only know firmware versions have directories there
* perform a test build of the new camera  (which of course won't actually work)

### Copy the PRIMARY.BIN rom dump file for the camera to the platform/ixus160_elph160/sub/100a directory
* rebuild - this will create a new stubs_entry.S file for the new camera - the first step.

