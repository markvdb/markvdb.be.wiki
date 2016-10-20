Let's set the wpa_supplicant configuration in ´´´/etc/wpa_supplicant/wpa_supplicant.conf´´´:
<pre>
country=BE
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
network={
	scan_ssid=1
	ssid="Lede-Intern"
	identity="leerkracht"
	password="hahanottellingyoureplacethiswithyourown"
	key_mgmt=WPA-EAP
	phase2="MSCHAPV2"
	eap=PEAP
	proto=RSN
}
</pre>

Now let's bring the wireless interface up:
<pre>service networking restart</pre>

In '''/etc/network/interfaces''', modify the line reading '''auto lo''' to say '''auto lo wlan0'''. This will make the wireless lan come up on boot.

Reboot and check.
<pre>/sbin/ifconfig</pre>