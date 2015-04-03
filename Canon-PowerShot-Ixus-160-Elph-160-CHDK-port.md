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