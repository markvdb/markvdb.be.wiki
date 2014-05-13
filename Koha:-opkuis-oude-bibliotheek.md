## Kopie oude bib
* Genoeg schijfruimte vrijmaken lokaal.
* rsync
* Gereedschap voor uitfilteren dubbels installeren: <pre>apt-get install rdfind</pre>

## Alles in zelfde dir dumpen
<pre>find ./ -name '*.pdf' -exec cp {} ../nieuwebib/ \;</pre>

## Verborgen bestanden wegsmijten
<pre>cd ../nieuwebib && rm ./.??*</pre>

## Duplicaten verwijderen
<pre>
cd nieuwebib
rdfind -makeresultsfile true -deleteduplicates true .
</pre>

## Bestandsnamen opkuisen voor het web
* alles kleine letters
* spaties vervangen door "_"
* **TODO** letters met accenten (äçéèöü) vervangen door basisletter 
* **TODO** "-" vervangen door "_"
* andere speciale tekens en leestekens (onder andere */+-=\"'$€ &|.:;,?!°²³) verwijderen
<pre>
for f in *.pdf; do
  file=$(echo $f | tr A-Z a-z | tr ' ' _| tr \' \_|tr \- \_);
  [ ! -f $file ] && mv "$f" $file;
  done
</pre>

## Voordehandliggend foutgeparkeerde bestanden verwijderen
<pre>
find ./ -iname '*puntenlijst*'  -exec rm {} \;
</pre>

## Pdf-documenten met enkel tijdstempel in titel opzij zetten 
<pre>
mkdir -p tijdstempel
mv 20[0-1][0-9]* tijdstempel/
</pre>

## Op instrument in titel sorteren
<pre>
for instrument in 'accordeon amv blokfluit dwarsfluit euphonium harp klarinet saxofoon trompet trombone viool zang cello gitaar harmonium orgel piano '; do
  mkdir -p $instrument
  find ./ -maxdepth 0 -iname "*instrument*" -exec mv {} $instrument \;
done

mv acc* accordeon/
mv acc-par* accordeon/
mv blf* blokfluit/
mv bfl* blokfluit/
mv cel* cello/
mv dfl* dwarsfluit/
mv kop-eup* euphonium/
mv git-par* gitaar/
mv git* gitaar/
mv har[0-9]* harp/
mv har-par* harp/
mv kla[0-9]* klarinet/
mv org-par* orgel/
mv pia* piano/
mv kop-trp* trompet/
mv vio-par* viool/
mv zan-par* zang/
mv zan* zang/

mv *accordion* accordeon/
mv *amv* amv/
mv *blokfluit* blokfluit/
mv *altblo* blokfluit/
mv *clari* klarinet/
mv *fluit* dwarsfluit/
mv *flute* dwarsfluit/
mv *recorder* blokfluit/
mv *violin* viool/
mv *trumpet* trompet/
mv *klavier* piano/
mv *organ* orgel/
mv *gitar* gitaar/
mv *guitar* gitaar/
mv *violoncelle* cello/
mv *violon* viool/

# Dwaas, maar het werkt en ik ben moe
find ./ -maxdepth 1 -iname '[0-9]???_kla*' -exec mv {} klarinet/ \;
find ./ -maxdepth 1 -iname '[0-9]??_kla*' -exec mv {} klarinet/ \;

find ./ -maxdepth 1 -iname '[0-9]???_pia*' -exec mv {} piano/ \;
find ./ -maxdepth 1 -iname '[0-9]??_pia*' -exec mv {} piano/ \;

find ./ -maxdepth 1 -iname '[0-9]??_bfl*' -exec mv {} blokfluit/ \;
find ./ -maxdepth 1 -iname '[0-9]???_bfl*' -exec mv {} blokfluit/ \;

find ./ -maxdepth 1 -iname '[0-9]???_dfl*' -exec mv {} dwarsfluit/ \;
find ./ -maxdepth 1 -iname '[0-9]??_dfl*' -exec mv {} dwarsfluit/ \;

</pre>


## Wat is er nog over?
<pre>
ls 200[0-9]*|wc -l

for i in voorp 2 3 4 5 6 7 8 9; do mv mastering_improvisation_$i.pdf mastering_improvisation_0$i.pdf; done
pdftk mastering_improvisation* cat output mastering_improvisation.pdf
rm mastering_improvisation_*

for i in voorp 2 3 4 5 6 7 8 9; do mv mastering_chordmelody_$i.pdf mastering_chordmelody_0$i.pdf; done
pdftk mastering_chordmelody_* cat output mastering_chordmelody.pdf
rm mastering_chordmelody_*.pdf

for i in voorp 2 3 4 5 6 7 8 9; do mv 104_free_play_$i.pdf 104_free_play_0$i.pdf; done
pdftk 104_free_play_* cat output 104_free_play.pdf
rm 104_free_play_*.pdf

#Inspiratie voor verdere opkuis
ls *voorp.pdf
</pre>

## Pdf-documenten met enkel tijdstempel opkuisen
<pre>
cd tijdstempel
# Sorteren: een directory per aantal pagina's
for i in $(pdfaveragesize . | cut -dp -f1 | sort -n | uniq|grep -v TOTAL); do
  mkdir -p ../aantalpaginas_$i && pdfaveragesize . | grep "$i p" | cut -d\/ -f2| xargs -i mv '{}' ../aantalpaginas_$i
done
</pre>