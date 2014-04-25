# Export iTunes
* getest, werkt niet:
 * maak afspeellijst met alle pdf
 * selecteer alles (Cmd-a)
 * export

# Installatie

## Virtuele machine
* virtualbox, 1 Gb ram, 8Gb schijf
* network bridging adapter (vereist bedraad netwerk!)
* <pre>ifconfig eth0 10.154.5.236</pre>
* <pre>route add default gw 192.168.1.254</pre>
* /etc/resolv.conf 8.8.8.8

## Koha zelf
<pre>apt-get install koha-common
apache listen 8080
a2enmod rewrite
apt-get install mysql-server
koha-translate -i nl-BE
koha-create --create-db gbergen
weblogin op 8080
gebruikersnaam te vinden in autogegenereerde /etc/koha/sites/gbergen/koha-conf.xml
unimarc voor Europa
alleen mandatory fields
add library
add patron category
add patron markvdb/markvdb
</pre>

# Configuratie
http://manual.koha-community.org/3.14/en
Zie http://www.pakban.net/koha/tut/newbie.html
<pre>
admin -> item types
-> itemtype bladmuziek creëren opgelet: in summary-veld: <a href="[856u]">pdf</a>
</pre>
... andere types

## marc framework op maat bouwen
* zie o.a. http://manual.koha-community.org/3.14/en/catadmin.html#marcbibframeworks
* default framework -> export-> csv -> libreoffice
* naar beneden scrollen -> zoek op "hidden"
* in kolom "hidden" ongewenste zaken op "-5" zetten en ze worden onzichtbaar
* http://www.ifla.org/en/publications/unimarc-formats-and-related-documentation

## TODO:
* een record creëren (ISMN!)
* een 