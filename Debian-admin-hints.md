* Get the authorative name servers for a domain name:
<pre>dig +short domain.com NS</pre>
* Not strictly Debian, but can come in quite handy:
  * [zonemaster](https://www.zonemaster.net/) general NS record check
  * [online spf validator](http://www.kitterman.com/spf/validate.html)
* Copying large files in multiple shorter sessions
<pre>rsync --partial --progress --rsh=ssh local_file remote_server:/remote/dir</pre>
* List of nicknames in an irc channel:
<pre>/names</pre>
* Autossh reverse ssh explained really well:
https://raymii.org/s/tutorials/Autossh_persistent_tunnels.html