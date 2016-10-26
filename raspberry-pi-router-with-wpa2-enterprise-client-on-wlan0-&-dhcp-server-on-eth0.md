Executive summary: We want web access on some device. It has an ethernet port, and it expects a dhcp lease. No wired network nearby, but there is a wpa2 enterprise wireless network available. Here's a raspberry pi 3. Make it work. 

# Flash raspbian
The latest stable version of raspbian seems to be 8.0. Flashing is out of scope for this one.

# General network interfaces config
We have three important ip addresses:
 * eth0 has 192.168.2.100
 * wlan0 in our case gets a dhcp lease, so no static ip. It gets configured using wpa_supplicant. More on that later.
 * Our internet gateway is reachable through wlan0. It has 192.168.178.1 as its IP address.

Here's how `/etc/network/interfaces` looks:

<pre>
# interfaces(5) file used by ifup(8) and ifdown(8)

# Please note that this file is written to be used with dhcpcd
# For static IP, consult /etc/dhcpcd.conf and 'man dhcpcd.conf'

# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d

auto lo wlan0 
iface lo inet loopback

iface eth0 inet manual

iface eth0 inet static
  metric 1
  address 192.168.2.100
  netmask 255.255.255.0
  broadcast 192.168.2.255
  gateway 192.168.178.1

allow-hotplug eth0 wlan0

iface wlan0 inet manual
    metric 0
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf

pre-up iptables-restore < /etc/network/iptables
</pre>

# Wpa2 enterprise client configuration

Let's set the wpa_supplicant configuration in `/etc/wpa_supplicant/wpa_supplicant.conf`:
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

(Note that using certificates is best practice from a security point of view. Feel free to ignore that at your own peril.) 

Now let's bring the wireless interface up:
<pre>service networking restart</pre>

In `/etc/network/interfaces`, modify the line reading `auto lo` to say `auto lo wlan0`. This will make the wireless lan come up on boot.

Reboot and check.
<pre>/sbin/ifconfig</pre>

# Ip forwarding
We need to enable ip forwarding at the kernel level.
<pre>
root@raspberry:~# echo 'net.ipv4.ip_forward=1' > /etc/sysctl.conf
</pre>

Ip forwarding is now active on the next boot. To avoid having to reboot:
<pre>
root@raspberry:~# service procps restart
</pre>

# Enable masquerading
On IPv4, you will probably only get one IP-address from your ISP. All your clients share this one address when interacting with systems on the internet. Masquerading takes care of everything to handle this sharing of an IP-address. Here's how we tell iptables when to apply masquerading:
<pre>
root@raspberry:~# iptables -t nat -A POSTROUTING -s 192.168.2.0/24 ! -d 192.168.2.0/24 -j MASQUERADE
</pre>

We want the pi to use these iptables rules every time it boots. Let's first save this:

<pre>
root@raspberry:~# iptables-save > /etc/network/iptables
</pre>

Now we can add a line to `/etc/network/interfaces` so these rules will be set on every boot:
<pre>pre-up iptables-restore < /etc/network/iptables</pre>

# DHCP server
Let's install a dhcp server:
<pre>root@raspberry:~# apt-get install isc-dhcp-server</pre>

Our dhcp server config goes into /etc/dhcp/dhcpd.conf:
<pre>
ddns-update-style none;
option domain-name "lede.be";
option domain-name-servers 8.8.8.8, 8.8.4.4;
default-lease-time 600;
max-lease-time 7200;
authoritative;
log-facility local7;

subnet 192.168.2.0 netmask 255.255.255.0 {
  range 192.168.2.101 192.168.2.254;
  option subnet-mask 255.255.255.0;
  option broadcast-address 192.168.2.255;
  option routers 192.168.2.100;
}
</pre>
Fairly standard, really. Note that:
* We use the google public dns servers as the dns servers to share with our dhcp clients.
* We use eth0 as our router address.

We need to restart the dhcp server service now:
<pre>root@raspberry:~# service isc-dhcp-server restart</pre>

That's it. You should have a working internet connection now.