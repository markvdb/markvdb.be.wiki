# Nieuwe academiebib: sorteren oude pdf-documenten 

## Vragen
* **SUPERBELANGRIJK** Heeft Veerle een overzichtsdocument met academiebibcodes, titels en meer? Of zit dat enkel in iTunes?

## Wat krijg je van mij? Een woordje uitleg...
Je krijgt van mij een Libreoffice-**rekenblad**. Dat is een **export van iTunes**. Er zitten **2702 steekkaarten** in,  maar **zonder een link naar de pdf-documenten** waarvan de eigenschappen worden beschreven. Dat was technisch niet mogelijk om te exporteren.

Je krijgt ook een **map met partituren in pdf-formaat**. Deze is onderverdeeld in **vier submappen**:
 * submap **academiebibcode**: Deze map bevat de pdf-documenten met een academiebibcode.
 * submap **instrumentnaam**: Deze map bevat pdf-documenten met een instrumentnaam in de titel. Zou vrij gemakkelijk te triëren moeten zijn.
 * submap **letters**: Deze map bevat pdf-documenten met letters in de titel. Dikwijls te linken aan een titel van een document in het rekenblad...
 * submap **tijdstempel**: Deze map bevat pdf-documenten met enkel een tijdstempel in de titel en bevat meer dan 5000 documenten. Ik heb ze opgedeeld in submappen op basis van het aantal pagina's in het pdf-document. De grootste documenten zijn allicht de belangrijkste.

## Wat zou ik graag hebben dat je doet?
### STAP 1
* Het rekenblad met iTunes-metadata openen.
* De stukken afgaan die waarvoor de kolom "academiebibcode" ingevuld is.
* De het veld academiebibcode aanpassen: kleine letters, "-" vervangen door "_". Voorbeeld: "dfl-sam-par-028" wordt "dfl_sam_par_028".
* Kijken of het pdf-document met de bijhorende code in de map "academiebibcode" staat.
* Hoort er één pdf-document bij de academiebibcode? Dan:
 * de bestandsnaam van het pdf-document aanpassen: kleine letters, "-" vervangen door "_". Voorbeeld: "dfl_sam_par_028.pdf"
 * het pdf-document verplaatsen naar de map "koha".
<pre>
  dfl-sam-par-028;After Hokusai;;Stukken;Dwarsfluit;Carey Blyton;
</pre>
Dit wordt:
<pre>
  dfl_sam_par_028;After Hokusai;;Stukken;Dwarsfluit;Carey Blyton;dfl_sam_par_028.pdf
</pre>
* Horen er meerdere pdf-documenten bij de academiebibcode? Dan:
 * de bestandsnaam van de pdf-documenten aanpassen: kleine letters, alle speciale karakters vervangen door "_". Voorbeeld: "dfl_sam_par_028.pdf"
 * in de map "koha" een submap voor deze academiebibcode aanmaken. Voorbeeld: <pre>/koha/dfl_sam_par_028</pre> 
 * de pdf-documenten verplaatsen naar de map "koha". Voorbeeld:
<pre>
/koha/dfl_sam_par_028/dfl_sam_par_028a.pdf
/koha/dfl_sam_par_028/dfl_sam_par_028b.pdf
</pre>

### STAP 2
Je krijgt van mij een bijgewerkt rekenblad met iTunes-metadata. De bedoeling is nu dit te sorteren per instrument.
* Het rekenblad met de iTunes-metadata openen. Onderaan starten bij de eerste rij waar geen academiebibcode aangegeven staat.
* Staat er geen instrument aangegeven? Open dan iTunes. Zoek deze rij op aan de hand van de gegevens die er wel instaan (titel, componist, ...).
* Open het bijhorend pdf-bestand vanuit iTunes. Krijg je het niet open, vul dan academiebibcode "rot" in.
* Kijk in het pdf-bestand voor welk instrument het is, en welke academiebibcode er bijhoort.
* Vind je geen academiebibcode, vul dan academiebibcode aan als "geen".
* Vul het rekenblad aan met academiebibcode en het instrument. Is er geen instrument(groep)? vul dan "nvt" in bij instrument.
* Sla het document op bij de andere partituren in de map "/Users/balie/koha_reinoud/koha/koha" met als naam de academiebibcode.pdf. Voorbeeld "git_par_029.pdf".
