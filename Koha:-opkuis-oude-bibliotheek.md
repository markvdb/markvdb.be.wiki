## Kopie oude bib
* Genoeg schijfruimte vrijmaken lokaal.
* rsync
* Gereedschap voor uitfilteren dubbels installeren: <pre>apt-get install rdfind</pre>

## Alles in zelfde dir dumpen
<pre>find ./ -name '*.pdf' -exec cp {} ../nieuwebib/ \;</pre>

## Duplicaten verwijderen
<pre>
cd nieuwebib
rdfind -makeresultsfile true -deleteduplicates true .
</pre>

## Bestandsnamen opkuisen voor het web
* alles kleine letters
* TODO letters met accenten (äçéèöü) vervangen door basisletter 
* spaties vervangen door "_"
* speciale tekens en leestekens (onder andere */+-=\"'$€ &|.:;,?!°²³) verwijderen
<pre>
for f in *.pdf; do
  file=$(echo $f | tr A-Z a-z | tr ' ' _| tr \' \_);
  [ ! -f $file ] && mv "$f" $file;
  done
</pre>

## Voordehandliggend foutgeparkeerde bestanden verwijderen
<pre>
find ./ -iname '*puntenlijst*'  -exec rm {} \;
</pre>

## Pdf-documenten met enkel tijdstempel in titel opzij zetten 
<pre>
mkdir -p 2007
mv 2007* 2007/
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

</pre>


## Wat is er nog over?
<pre>
ls 200[0-9]*|wc -l

mv mastering_improvisation_voorp.pdf mastering_improvisation_01.pdf
mv mastering_improvisation_2.pdf mastering_improvisation_02.pdf
mv mastering_improvisation_3.pdf mastering_improvisation_03.pdf
mv mastering_improvisation_4.pdf mastering_improvisation_04.pdf
mv mastering_improvisation_5.pdf mastering_improvisation_05.pdf
mv mastering_improvisation_6.pdf mastering_improvisation_06.pdf
mv mastering_improvisation_7.pdf mastering_improvisation_07.pdf
mv mastering_improvisation_8.pdf mastering_improvisation_08.pdf
mv mastering_improvisation_9.pdf mastering_improvisation_09.pdf

pdftk mastering_improvisation* cat output mastering_improvisation.pdf
rm mastering_improvisation_*

mv mastering_chordmelody_voorp.pdf mastering_chordmelody_01.pdf
mv mastering_chordmelody_2.pdf mastering_chordmelody_02.pdf
mv mastering_chordmelody_3.pdf mastering_chordmelody_03.pdf
mv mastering_chordmelody_4.pdf mastering_chordmelody_04.pdf
mv mastering_chordmelody_5.pdf mastering_chordmelody_05.pdf
mv mastering_chordmelody_6.pdf mastering_chordmelody_06.pdf
mv mastering_chordmelody_7.pdf mastering_chordmelody_07.pdf
mv mastering_chordmelody_8.pdf mastering_chordmelody_08.pdf
mv mastering_chordmelody_9.pdf mastering_chordmelody_09.pdf

pdftk mastering_chordmelody_* cat output mastering_chordmelody.pdf
rm mastering_chordmelody_*.pdf
</pre>