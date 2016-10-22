* Let's install adb:
<pre>root@workstation:~# apt-get install adb</pre>

* Now we want to connect to our device. We have no other devices, so USB mode is the safest way:
<pre>root@workstation:~# adb usb
restarting in USB mode
</pre>

* Let's see what devices we have available.
<pre>
<pre>root@workstation:~# adb devices
List of devices attached
0123456789ABCDEF	recovery
</pre>

