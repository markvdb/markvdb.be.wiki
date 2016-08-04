https://github.com/krokodilerian/fostest (script not finished)
https://github.com/krokodilerian/ttee

There's almost nothing on the boxes yet in terms of automation. There's ttee installed, and a script that does
<pre>
mknod av.ts p
./bmd-streamer -S hdmi -k 10000 | ttee av.ts /ssd/log.`date +%s`.ts  &
</pre>

and also
<pre>avconv -i av.ts -c copy udp://227.0.0.1:9000</pre>

Need to see how to run them properly in parallel. Currently still testing and doing that manually.