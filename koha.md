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
* Voorsmaakjes maken: <pre>/usr/bin/pdf2jpgthumb</pre>
<pre>
#! /bin/bash
for infile in "$@"; do
  echo $infile
  gs -q -o $(basename "${infile}" .pdf).jpg  -sDEVICE=jpeg -dFirstPage=1 -dLastPage=1 "${infile}"
done
</pre>
* Lijst met paren biblionumber, bestandsnaam voorsmaakje maken (MySQL):
<pre>
SELECT biblionumber, concat(ExtractValue(marcxml,'//datafield[@tag="090"]/*'),".jpg") AS ITEM FROM biblioitems;
</pre>

# Overzichtsblad per partituur maken
Soms heeft een partituur verschillende partijen in aparte documenten. Soms hoort er een begeleiding bij, ...

Eerste aanzet:
<pre>for f in $(ls -f1); do touch ${f%.*}.html; done</pre>

# TODO
* via Annemie: communicatie over nieuwe bib naar leerkrachten
  * investering: geld (nieuwe server), tijd
  * betrouwbaar: Mark staat erachter, het verdwijnt niet
  * vraag tot feedback: commentaren leveren rechtstreeks bij stukken die nog niet OK zijn (dubbels, foute pdf, inconsistenties in de titel, ...)
  * voorlopig nog minimaal (nog geen voorpagina's, ...)
* Sylvia:
 * opkuis inconsistenties: slecht geconverteerde tekens, dubbels, ontbrekend instrument, ...
 * url's pdf (856u) toevoegen (csv-lijst)
 * feedback van gebruikers verwerken
  * email
  * "Home"-> "Tools" -> "Comments"-> commentaren van gebruikers verwerken
 * toevoegen ISMN-nummers voor boeken die er een hebben

* Mark:
 * bestaande sets partituren (laten?) vergelijken (md5? handmatig?)
 * workflow: hoe partituren toevoegen?
 * opleiding Veerle en/of Sylvia
 * editor-interface voor Veerle/Sylvia
 * cover images:
  * http://manual.koha-community.org/3.14/en/catalogtools.html#uploadlocalimages
  * http://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=1633
  * "Home"-> "Administration"->"System preferences"-> "Enhanced content preferences"
  * paxed: > if the cover images are in a predictable URL, you could just add the image url in the xslt. just copy the stock xslt, and set the syspref to use your own version of it.
  * jcamins: > That's way more complicated than just using the built-in cover image feature. There's an option to upload a zip file with all your cover images and an index. You'll have to do it in several batches because the maximum upload size is probably 5mb, but that shouldn't be too bad. I don't remember the exact format for the cover image index. It should be in the manual.
  * <pre>
add a patron with admin access
create a csv profile with biblio.number and 090n
create a list with all media in it
export this list
set my apache max file upload size to a really high number
auto create first page thumbnails of all pdf documents in the catalog 
add some .jpg extension to the 090n field in the csv list exported from koha
zip this list together with the auto generated image files and upload a batch of cover images into koha                     
</pre>  
 * apache-configuratie voor pdf-directory: http://koha.1045719.n5.nabble.com/URI-field-link-options-td3056466.html


# Documentatie
* https://gitorious.org/koha-migration-toolbox : gereedschap voor converteren van csv naar koha
* http://www.loc.gov/marc/bibliographic/ en http://oclc.org/bibformats/en/0xx.html : de marc-structuur uitgelegd
* http://manual.koha-community.org/3.14/en
* http://www.pakban.net/koha/tut/newbie.html
* irc.oftc.net #koha vriendelijke gebruikers: cait, jcamins, gmcharlt, talljoy, ...

# Varia
## Bib leegmaken
<pre>mysql -u root -p
mysql> use koha_gbergen;
mysql> delete from biblio;
mysql> delete from biblioitems;
mysql> delete from items;
</pre>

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