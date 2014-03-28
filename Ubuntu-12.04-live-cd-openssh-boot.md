An all-in-one iMac had a broken screen. Here's how I solved it:

* Boot with Ubuntu 12.04 dvd.
* Wait for "drum" ready sound (+-4').
* Press tab key 1x. "Try Ubuntu" gets focus.
* Press enter key.
* Wait +- 1' until desktop environment is ready.
* Press left cmd key.
* Press "ter" (first three letters of "terminal").
* Press down key 2x.
* Press enter key.
* Type "sudo su -". No password required. (enter).
* Type "/etc/init.d/network-manager stop" (enter).
* Type "ifconfig eth0 <pc ip>" (enter).
* Type "route add default gw <default gw ip for your network>" (enter).
* Type "echo 'nameserver 8.8.8.8' > /etc/resolv.conf" (enter).
* Type "apt-get update" (enter).
* Wait for a minute.
* Type "apt-get -y install openssh-server".
* Wait for a minute.
* Type "passwd" (enter).
* Existing password is empty. Press enter.
* Type "qwertyuiop" (enter) 2x.
* Open an ssh session to this machine (root/qwertyuiop).
* apt-get install hfsplus hfsutils.
* mount -t auto /dev/sda2 /media (sda1 is EFI boot partition).