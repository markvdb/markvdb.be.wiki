# Voorbereiding

## Bibliotheekstandaard
* Vlaanderen gebruikt marc21 in plaats van unimarc. Zie http://www.bibnet.be/portaal/Bibnet/Open-Vlacc/Open_Vlacc .

## Export iTunes
* propere manieren van exporteren getest, werkt niet
* alternatief: maak afspeellijst met alle pdf
 * selecteer en kopieer alles (Cmd-a, Cmd-c)
 * plak alles in LibreOffice (Cmd-v)
 * resultaat in "metadata pdf itunes" (zie email)


# Installatie

## Virtuele machine
* virtualbox, 1 Gb ram, 8Gb schijf
* network bridging adapter (vereist bedraad netwerk!)
* <pre>ifconfig eth0 10.154.5.236</pre>
* <pre>route add default gw 192.168.1.254</pre>
* /etc/resolv.conf 8.8.8.8

## Koha zelf
* Koha-pakketten en benodigdheden installeren: <pre>apt-get install koha-common mysql-server</pre>
* Apache ook laten luisteren op poort 8080.
<pre>
vi /etc/apache2/ports.conf
Listen 80
+Listen 8080
</pre>
* Apache mod-rewrite inschakelen:
<pre>a2enmod rewrite</pre>
* Nederlandse vertalingen inschakelen:
<pre>koha-translate -i nl-BE</pre>
* Standaard apache-pagina uitschakelen (conflict met koha-gebruikerstoepassing): <pre>a2dissite 000-default</pre>
* Apache herladen: <pre>/etc/init.d/apache2 reload</pre>
* De beheertoepassing is nu beschikbaar op http://10.154.5.236:8080 , de gebruikerstoepassing op http://10.154.5.236 .

# Configuratie Koha
## Aanmaken
* Een koha-instance aanmaken: <pre>koha-create --create-db gbergen</pre>
* De gebruikersnaam voor gebruiker koha_gbergen is te vinden in autogegenereerde <pre>/etc/koha/sites/gbergen/koha-conf.xml</pre>:
<pre>grep -A1 user /etc/koha/sites/gbergen/koha-conf.xml</pre>
* Aanmelden op http://bib.kunstacademie.geraardsbergen.be:8080 .
* Taal instellen op nl-BE.
* Marc flavor instellen op marc21.
* Standaard marc21-instellingen.

## Conversiegereedschap csv naar MARC-indeling installeren
* **Dit moet op een machine met KOHA geïnstalleerd gebeuren!**
* https://gitorious.org/koha-migration-toolbox
* pakket maken voor Encoding/FixLatin.pm
<pre>apt-get install dh-make-perl
dh-make-perl --build --cpan Encoding::FixLatin
</pre> 
* afhankelijkheden installeren
<pre> dpkg -i libencoding-fixlatin-perl_1.02-1_all.deb
apt-get install libtext-csv-xs-perl libmarc-record-perl libmarc-xml-perl libbusiness-isbn-perl libbusiness-issn-perl
</pre>

## Csv naar MARC-indeling converteren
<pre>./csvtomarc.pl --input=/root/metadata_itunes_geraardsbergen.csv --output=/root/bib_gbergen.marc --mapping='titel=marc:200_a' --mapping='componist=marc:200_f?' --mapping='code=marc:500_2?' --mapping='instrument=marc:500_r?' --mapping='graad=marc:500_n?' --mapping='type=marc:500_x?' --kohaconf=/etc/koha/sites/gbergen/koha-conf.xml --kohalibs=/usr/share/koha/lib --fieldsep=';'p --format=usmarc
</pre>

## Geconverteerde bib importeren in koha
* "Home" -> "Tools" -> "Stage MARC records for import" http://bib.kunstacademie.geraardsbergen.be:8080/cgi-bin/koha/tools/stage-marc-import.pl

## Bib leegmaken
<pre>mysql -u root -p
mysql> use koha_gbergen;
mysql> delete from biblio;
mysql> delete from biblioitems;
mysql> delete from items;
</pre>

## Tag cloud in de browser opvullen (niet meer ondersteund?)
* "Home" -> "Administration" -> "System preferences"-> OPAC preferences -> Features -> OpacBrowser -> "Allow"
* <pre>export KOHA_CONF=/etc/koha/sites/gbergen/koha-conf.xml; /usr/share/koha/bin/cronjobs/build_browser_and_cloud.pl -b -f 200r -t 500f -c</pre>

* "Home" -> "koha administration" -> "item types" -> new item type "bladmuziek"
 *  OPGELET: in summary-veld: <pre><a href="[856u]">pdf</a></pre>
* andere types toevoegen

## marc framework op maat bouwen
* zie o.a. http://manual.koha-community.org/3.14/en/catadmin.html#marcbibframeworks
* default framework -> export-> csv -> libreoffice
* naar beneden scrollen -> zoek op "hidden"
* in kolom "hidden" ongewenste zaken op "-5" zetten en ze worden onzichtbaar
* http://www.ifla.org/en/publications/unimarc-formats-and-related-documentation

## Sorteren
* alleen mandatory fields
* add library
* add patron category
* add patron markvdb/markvdb


## Zie ook
* https://gitorious.org/koha-migration-toolbox : gereedschap voor converteren van csv naar koha
* http://oclc.org/bibformats/en/0xx.html : de marc-structuur uitgelegd
* http://manual.koha-community.org/3.14/en
* http://www.pakban.net/koha/tut/newbie.html
* irc.oftc.net #koha vriendelijke gebruikers: cait, jcamins, gmcharlt, talljoy, ...