# Installatie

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
Zie http://www.pakban.net/koha/tut/newbie.html
<pre>
admin -> item types
-> itemtype bladmuziek creëren opgelet: in summary-veld: <a href="[856u]">pdf</a>
</pre>
... andere types



TODO:
* een record creëren (ISMN!)
* een 