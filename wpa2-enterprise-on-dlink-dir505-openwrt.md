I'm assuming openwrt already flashed to the device. Default ip configuration is 192.168.1.1, static, on the first ethernet device. Let's connect to it.
<pre>
root@workstation:~# systemctl stop network-manager
root@workstation:~# ifconfig eth0 192.168.1.2
root@workstation:~# exit
user@workstation:~$ ssh root@192.168.1.1
root@OpenWrt:~#
</pre>

Now we are inside the openwrt flashed device, but the wireless is still off.
<pre>
root@OpenWrt:~# ifconfig
br-lan    Link encap:Ethernet  HWaddr C0:A0:BB:F0:F6:E3  
          inet addr:192.168.1.1  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fd02:4225:3ca0::1/60 Scope:Global
          inet6 addr: fe80::c2a0:bbff:fef0:f6e3/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:497 errors:0 dropped:0 overruns:0 frame:0
          TX packets:332 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:51793 (50.5 KiB)  TX bytes:45416 (44.3 KiB)

eth1      Link encap:Ethernet  HWaddr C0:A0:BB:F0:F6:E3  
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:610 errors:0 dropped:0 overruns:0 frame:0
          TX packets:306 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:75053 (73.2 KiB)  TX bytes:42060 (41.0 KiB)
          Interrupt:4 

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:1057 errors:0 dropped:0 overruns:0 frame:0
          TX packets:1057 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:0 
          RX bytes:72040 (70.3 KiB)  TX bytes:72040 (70.3 KiB)
</pre>

So let's enable wireless:
<pre>
uci set wireless.@wifi-device[0].disabled=0; uci commit wireless; wifi
</pre>

Now we have the wireless adapter available. Note I'm leaving out the br-lan, eth1 and lo devices here for brevity.:
<pre>
wlan0     Link encap:Ethernet  HWaddr C0:A0:BB:F0:F6:E2  
          inet6 addr: fe80::c2a0:bbff:fef0:f6e2/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:20 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:2689 (2.6 KiB)
</pre>

This device has an Atheros chipset. That requires the wpa_supplicant package for wpa2 enterprise support. We learned that from https://wiki.openwrt.org/doc/uci/wireless/encryption#atheros_and_generic_mac80211_wifi . Let's get the wpa_supplicant package locally on our workstation and copy it across.... Since we have an ar71xx device, we need to get it from the right tree. We found this out from looking at https://wiki.openwrt.org/toh/d-link/dir-505 and verifying in http://downloads.openwrt.org/chaos_calmer/15.05.1 .
<pre>
user@workstation:/tmp$ wget http://downloads.openwrt.org/chaos_calmer/15.05.1/ar71xx/generic/packages/base/wpa-supplicant_2015-03-25-1_ar71xx.ipk
user@workstation:/tmp$ scp wpa-supplicant_2015-03-25-1_ar71xx.ipk root@192.168.1.1:~/
</pre>

Now let's try to install the wpa-supplicant package. https://wiki.openwrt.org/doc/techref/opkg will tell you more about this.
<pre>
root@OpenWrt:~# opkg install wpa-supplicant_2015-03-25-1_ar71xx.ipk 
Installing wpa-supplicant (2015-03-25-1) to root...
Collected errors:
 * check_conflicts_for: The following packages conflict with wpa-supplicant:
 * check_conflicts_for: 	wpad-mini * 
 * opkg_install_cmd: Cannot install package wpa-supplicant.
</pre>

Ah, we needed to remove the wpad-mini package first, then install wpa-supplicant:
<pre>
root@OpenWrt:~# opkg remove wpad-mini
Removing package wpad-mini from root...
root@OpenWrt:~# opkg install wpa-supplicant_2015-03-25-1_ar71xx.ipk 
Installing wpa-supplicant (2015-03-25-1) to root...
Configuring wpa-supplicant.
</pre>

Now let's configure the wireless network. More info at https://wiki.openwrt.org/doc/uci/wireless .

This is a wpa2 network:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].encryption=wpa2
</pre>

We want this device to be a client:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].mode="sta"
</pre>

We want this device to connect to the "Lede-Intern" network:
</pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].ssid="Lede-Intern"
</pre>

We want secure EAP connection:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].eap_type=peap
</pre>

We want MS CHAP v2 authentication:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].auth=MSCHAPV2
</pre>

We need to copy the CA certificate:
<pre>
user@workstation:/tmp$ scp wlan2008r2-ca.cer root@192.168.1.1:~/
root@192.168.1.1's password: 
wlan2008r2-ca.cer                                                                                                   100%  894    62.0KB/s   00:00 
</pre>

...and configure it:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].ca_cert="/root/wlan2008r2-ca.cer"
</pre>

Let's configure our user name:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].identity="leerkracht"
</pre>

Let's configure our password:
<pre>
root@OpenWrt:~# uci set wireless.@wifi-iface[0].password="hahanottellingyouthisone"
</pre>

We don't want to lose our config, so let's save it:
<pre>
root@OpenWrt:~# uci commit wireless
</pre>

Let's see what happens:
<pre>
root@OpenWrt:~# wifi
</pre>

This makes for the following config in /etc/config/wireless:
<pre>

config wifi-device 'radio0'
        option type 'mac80211'
        option channel '11'
        option hwmode '11g'
        option path 'platform/ar933x_wmac'
        option htmode 'HT20'
        option disabled '0'

config wifi-iface
        option device 'radio0'
        option network 'lan'
        option ssid 'Lede-Intern'
        option encryption 'wpa2'
        option mode 'sta'
        option eap_type 'peap'
        option auth 'MSCHAPV2'
        option ca_cert '/root/wlan2008r2-ca.cer'
        option identity 'leerkracht'
        option password 'hahanottellingyouthisone'
</pre>