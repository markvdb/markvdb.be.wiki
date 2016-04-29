# Voorbereiding

## DNS-aanpassingen
* via Luc systeem
* A bib.kunstacademie.geraardsbergen.be 10.154.5.2 
* A bib-admin.kunstacademie.geraardsbergen.be intern 10.154.5.2

## Bibliotheekstandaard
* Vlaanderen gebruikt marc21 in plaats van unimarc. Zie http://www.bibnet.be/portaal/Bibnet/Open-Vlacc/Open_Vlacc .

## Export iTunes
* propere manieren van exporteren getest, werkt niet
* alternatief: maak afspeellijst met alle pdf
 * selecteer en kopieer alles (Cmd-a, Cmd-c)
 * plak alles in LibreOffice (Cmd-v)
 * resultaat in "metadata pdf itunes" (zie email)

## Conversiegereedschap installeren
* **Dit moet op een machine met KOHA geïnstalleerd gebeuren!**
* <pre>git clone https://git.gitorious.org/koha-toolbox/koha-migration-toolbox.git</pre>
* pakket maken voor Encoding/FixLatin.pm
<pre>apt-get install dh-make-perl
dh-make-perl --build --cpan Encoding::FixLatin
</pre> 
* afhankelijkheden installeren
<pre> dpkg -i libencoding-fixlatin-perl_1.02-1_all.deb
apt-get install libtext-csv-xs-perl libmarc-record-perl libmarc-xml-perl libbusiness-isbn-perl libbusiness-issn-perl
</pre>

## Csv naar marc21-indeling converteren
* <pre>root@bib:~/koha-migration-toolbox/old3/migration/Generic/csvtomarc.pl</pre>
* Om te zetten hoofdingen: code (090_n), titel (245_a), componist (100_a), instrument(382_a), graad (521_2_a), type (500_a).
* TODO: toevoegen ISBN (020_a), ISMN (024_a), uitgeversnummer (028_a), uitgever (260b)  
<pre>./csvtomarc.pl --input=/root/metadata_itunes_geraardsbergen.csv --output=/root/bib_gbergen.marc --mapping='titel=marc:245_a' --mapping='componist=marc:100_a?' --mapping='code=marc:090_n?' --mapping='instrument=marc:382_a?' --mapping='graad=marc:521_a?' --mapping='type=marc:500_a?' --mapping='url=marc:856_u?' --kohaconf=/etc/koha/sites/gbergen/koha-conf.xml --kohalibs=/usr/share/koha/lib --fieldsep=';' --format=usmarc
</pre>

<pre>
root@bib:~/koha-migration-toolbox/old3/migration/Generic# ./csvtomarc.pl --debug --input=/root/migratiefiles/dwarsfluit.csv --output=/root/migratiefiles/dwarsfluit.marc --mapping='titel=marc:245_a' --mapping='componist=marc:100_a?' --mapping='code=marc:090_n?' --mapping='instrument=marc:382_a?' --mapping='graad=marc:521_a?' --mapping='type=marc:500_a?' --mapping='url=marc:856_u?' --fieldsep=',' --kohaconf=/etc/koha/sites/bib/koha-conf.xml --kohalibs=/usr/share/koha/lib --format=usmarc
</pre>
* Volledige url toevoegen aan academiebibcode in url-veld:
<pre>sed -e 's/\(.*,\)\(.*$\)/\1http:\/\/bib.kunstacademie.geraardsbergen.be\/media\/\2.pdf/g' <bestandsnaam></pre>


# Installatie

## Testen op virtuele machine
* virtualbox, 1 Gb ram, 8Gb schijf
* network bridging adapter (vereist bedraad netwerk!)
* <pre>ifconfig eth0 10.154.5.236</pre>
* <pre>route add default gw 192.168.1.254</pre>
* /etc/resolv.conf 8.8.8.8
* productie: http://bib.kunstacademie.geraardsbergen.be (enkel intern beschikbaar!)

## Productiemachine
* minimale Debian 7.5-installatie
* <pre>apt-get install vim-scripts</pre>
* <pre>/etc/vim/vimrc</pre> <pre>syntax on</pre>

## Koha zelf
* Koha-pakketten en benodigdheden installeren: <pre>apt-get install koha-common mysql-server</pre>
* Apache ook laten luisteren op poort 8080.
<pre>
vi /etc/apache2/ports.conf
Listen 80
+Listen 8080
</pre>
* Apache mod-rewrite inschakelen:
<pre>
cd /etc/apache2/mods-available
a2enmod rewrite</pre>
* Nederlandse vertalingen inschakelen:
<pre>koha-translate -i nl-BE</pre>
* Standaard apache-pagina uitschakelen (conflict met koha-gebruikerstoepassing): <pre>a2dissite 000-default</pre>
* Apache herladen: <pre>/etc/init.d/apache2 reload</pre>
* De beheertoepassing is nu beschikbaar op http://bib-admin.kunstacademie.geraardsbergen.be , de gebruikerstoepassing op http://bib.kunstacademie.geraardsbergen.be .

# Configuratie Koha
## Aanmaken
* Algemene instellingen koha (los van specifieke instance) aanpassen in /etc/koha/koha-sites.conf:
<pre>
## Apache virtual hosts creation variables
#
# Please note that the URLs are built like this:
# OPAC:  http://<OPACPREFIX><INSTANCE NAME><OPACSUFFIX><DOMAIN>:<OPACPORT>
# STAFF: http://<INTRAPREFIX><INSTANCE NAME><INTRASUFFIX><DOMAIN>:<INTRAPORT>
DOMAIN=".kunstacademie.geraardsbergen.be"
INTRAPORT="80"
INTRAPREFIX=""
INTRASUFFIX="-admin"
OPACPORT="80"
OPACPREFIX=""
OPACSUFFIX=""
</pre> 
* Een koha-instance aanmaken: <pre>koha-create --create-db gbergen</pre>
* De gebruikersnaam voor gebruiker koha_gbergen is te vinden in autogegenereerde <pre>/etc/koha/sites/gbergen/koha-conf.xml</pre>:
<pre>grep -A1 user /etc/koha/sites/gbergen/koha-conf.xml</pre>
* Aanmelden op http://bib-admin.kunstacademie.geraardsbergen.be .
* Taal instellen op nl-BE.
* Marc flavor instellen op marc21.
* Standaard marc21-instellingen.
* Admin -> More-> Administration -> Global System Preferences -> OPAC:
 * LibraryName "Kunstacademie Geraardsbergen"
 * OpacKohaUrl -> Don't show
 * OpacNav -> leegmaken
 * OpacNavBottom -> leegmaken
 * OpacShowUnusedAuthorities -> Don't show
 * OpacAuthorities -> Don't allow
 * opacsmallimage -> bib.kunstacademie.geraardsbergen.be/media/leeg.png
 * LocalCoverImages, OPACLocalCoverImages -> Display

## Geconverteerde bib importeren in koha
* "Home" -> "Tools" -> "Stage MARC records for import" http://bib-admin.kunstacademie.geraardsbergen.be/cgi-bin/koha/tools/stage-marc-import.pl
* "Staged MARC record management"-> importeren met standaard instellingen
* Zoekinfo herindexeren:
<pre>time koha-rebuild-zebra -v --full $(/usr/sbin/koha-list)</pre>

## Aanpassingen taal en andere
* "Home"-> "Administration"-> "System preferences"->"I18N/L10N":
 * maandag als eerste dag van de week instellen
 * language en opaclanguages: nl-be aanzetten
* "Tagsinputonlist" aanzetten.

## Enkel de nodige velden voor beheerders overhouden
* "Home"-> "Administration"-> "MARC frameworks"
* Default framework -> export -> ods
* LibreOffice, tabblad marc_subfield_structure:
 * kolom "tab" alles op -1 zetten, relevante subvelden (zie conversie) op 0 zetten
 * kolom "hidden" alles op -5 zetten, relevante subvelden (zie conversie) op 1 zetten
 * beschrijving relevante subfields aanpassen (Nederlands, toepasselijker)
* LibreOffice, tabblad marc_tag_structure:
 * beschrijving relevante tagvelden (zie conversie en subvelden) aanpassen
* New framework "GBGN"/"kunstacademie Geraardsbergen".
* Import gewijzigde ods.
* De componist rechtstreeks invoeren is standaard niet mogelijk. "Home"-> "Administration"-> "System preferences"-> "Authorities preferences"-> BiblioAddsAuthorities op "allow" zetten.

# Partituren overpompen
* manuele triage op oude academiebibcode door Reinoud aan balie (10.154.5.22).
* Apache-config aanpassen in /etc/apache2/sites-enabled/bib.conf :
<pre><VirtualHost *:80>

   Alias /media /var/www/partituren/koha
</pre>
* rsyncen naar bibserver (in screen-sessie!):
<pre>
rsync -avz balie@10.154.5.22:/Users/balie/koha_reinoud/koha/koha /var/www/partituren
</pre>

# Voorsmaakjes maken
* Bestand `/usr/bin/pdf2jpgthumb` aanmaken:
<pre>
#! /bin/bash
for infile in "$@"; do
  echo $infile
  gs -q -o $(basename "${infile}" .pdf).jpg  -sDEVICE=jpeg -dFirstPage=1 -dLastPage=1 "${infile}"
done
</pre>
* Uitvoerbaar maken: `chmod a+x /usr/bin/pdf2jpgthumb` .
* Voorsmaakjes aanmaken: `cd /var/www/partituren/koha && pdf2jpgthumb`
* Aparte dir voor voorsmaakjes aanmaken: `mkdir -p coverimages`.
* Voorsmaakjes verhuizen: `mv *.jpg coverimages`.
* Nieuw rapport met paren biblionumber, bestandsnaam voorsmaakje aanmaken: [Admin -> Reports -> Guided reports -> Create from SQL](http://bib-admin.kunstacademie.geraardsbergen.be/cgi-bin/koha/reports/guided_reports.pl?phase=Create%20report%20from%20SQL)
<pre>
SELECT biblionumber, concat(ExtractValue(marcxml,'//datafield[@tag="090"]/*'),".jpg") AS ITEM FROM biblioitems;
</pre>
* Rapport genereren: [Admin -> Reports -> Guided reports wizard ->  Use saved](http://bib-admin.kunstacademie.geraardsbergen.be/cgi-bin/koha/reports/guided_reports.pl?phase=Use%20saved)
* Download the report -> Tab separated text.
* Bovenste lijn rapport verwijderen, hernoemen tot datalink.txt en in map coverimages zetten.
* Map coverimages comprimeren tot zip-document: `cd coverimages && zip covers.zip *`
* Covers downloaden: `scp bib:/var/partituren/koha/coverimages/covers.zip /tmp`
* Batch-upload van cover images: [Admin -> Tools -> Catalog -> Upload cover image](http://bib-admin.kunstacademie.geraardsbergen.be/cgi-bin/koha/tools/upload-cover-image.pl)
* Voorsmaakjes zichtbaar maken in admin- en gebruikersmodus: Administration -> System Preferences -> Enhanced Content Preferences -> LocalCoverImages , OPACLocalCoverImages -> "Display"

# Overzichtsblad per partituur maken
Soms heeft een partituur verschillende partijen in aparte documenten. Soms hoort er een begeleiding bij, ...

Eerste aanzet:
<pre>for f in $(ls -f1); do touch ${f%.*}.html; done</pre>

# TODO
* gitaar: partituren 055, 135, 141, 146, 160, 161, 162, 172 bijwerken
* via Annemie: communicatie over nieuwe bib naar leerkrachten
  * investering: geld (nieuwe server), tijd
  * betrouwbaar: Mark staat erachter, het verdwijnt niet
  * vraag tot feedback: commentaren leveren rechtstreeks bij stukken die nog niet OK zijn (dubbels, foute pdf, inconsistenties in de titel, ...)
  * voorlopig nog minimaal

* Reinoud:
 * opkuis inconsistenties: slecht geconverteerde tekens, dubbels, ontbrekend instrument, ...
 * feedback van gebruikers verwerken
  * email
  * "Home"-> "Tools" -> "Comments"-> commentaren van gebruikers verwerken
 * (toekomst) toevoegen ISMN-nummers voor boeken die er een hebben

* Mark:
 * workflow: hoe partituren toevoegen?
   * fast add framework kan je toevoegen op sql-niveau:
    * http://git.koha-community.org/gitweb/?p=koha.git;a=blob;f=installer/data/mysql/en/marcflavour/marc21/optional/marc21_fastadd_framework.sql;h=bccbfffe00eacb46e095648a8fa41611ec8a2458;hb=refs/heads/3.16.x
   * standaard marc21 framework kan je bekijken op sql-niveau:
    * http://git.koha-community.org/gitweb/?p=koha.git;a=blob;f=installer/data/mysql/en/marcflavour/marc21/mandatory/marc21_framework_DEFAULT.sql;h=bc08e76fb7016e311245732b2cf5847132eddd56;hb=refs/heads/3.16.x
   * samengevoegd op sql-niveau tot iets bruikbaars:
   * fast add framework aanpassen: http://manual.koha-community.org/3.16/en/catadmin.html
   * bladwijzer toevoegen: /cgi-bin/koha/cataloguing/addbiblio.pl?frameworkcode=FA
   * _enkel_ nieuwe items toevoegen op deze manier!!! (anders verdwijnt er mogelijk info van!)
 * opleiding Sylvia
 * editor-interface voor Sylvia

# Documentatie
* https://gitorious.org/koha-migration-toolbox : gereedschap voor converteren van csv naar koha
* http://www.loc.gov/marc/bibliographic/ en http://oclc.org/bibformats/en/0xx.html : de marc-structuur uitgelegd
* http://manual.koha-community.org/3.16/en
* http://www.pakban.net/koha/tut/newbie.html
* irc.oftc.net #koha vriendelijke gebruikers: cait, jcamins, gmcharlt, talljoy, ...

# Varia
## Item types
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