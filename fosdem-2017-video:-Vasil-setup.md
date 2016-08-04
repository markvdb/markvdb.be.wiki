https://github.com/krokodilerian/fostest
https://github.com/krokodilerian/ttee

There's almost nothing on the boxes yet in terms of automation. There's ttee installed, and a script that does
<pre>
mknod av.ts p
./bmd-streamer -S hdmi -k 10000 | ttee av.ts /ssd/log.`date +%s`.ts  &
</pre>