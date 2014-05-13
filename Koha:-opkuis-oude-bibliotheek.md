<pre>
#! /bin/bash

BRON=~/kohamigration/oudebib
TMP=~/kohamigration/tmp
DOEL=~/kohamigration/nieuwebib

rm -rf $TMP
rm -rf $DOEL
mkdir -p $TMP
mkdir -p $DOEL

echo "Werkkopie maken..."
cp -rux $BRON $TMP
chown -R mark.mark $TMP $DOEL
chmod -R 755 $TMP $DOEL

cd $TMP

echo "Alle bestanden die niet pdf zijn verwijderen..."
find ./ -type f -not -iname *.pdf -delete

echo "Voordehandliggend foutgeparkeerde bestanden verwijderen..."
cd $TMP
find $TMP -iname '*puntenlijst*'  -delete
find $TMP -iname *telefoonlijst* -delete

echo "rdfind voorbereiden: pdf-documenten met academiebibcode in root zetten..."
for i in acc akk amt amv bfl bfl blf cel dfl git guit har jlm.git kla klar kop org kop pia sax sla trp tro vio zan; do
  find $TMP -type f -iname "$i.sam" -exec mv {} $DOEL \;
  find $TMP -type f -iname "sam.$i" -exec mv {} $DOEL \;
  find $TMP -type f -iname "$i-*" -exec mv {}  $DOEL \;
  find $TMP -type f -iname "$i[0-9]*" -exec mv {} $DOEL \;
  find $TMP -type f -iname [0-9]??$i* -exec mv {} $DOEL \;
  find $TMP -type f -iname [0-9]???$i* -exec mv {} $DOEL \;
done

echo "Lege mappen verwijderen..."
find . -empty -type d -delete

echo "rdfind voorbereiden: pdf-documenten met instrumentnaam in $DOEL/instrumentnaam zetten"
mkdir -p $DOEL/instrumentnaam
for instrument in accordeon akkorrdeon amv amt blokfluit brass bratsche cello clarinet cornet drums dwarsfluit euphonium fluit flute gitaar gitar guitar harmonium harp klarinet keyboard klavier organ orgel piano sax saxofoon saxophone slagwerk streich strijk trompet trumpet trombone tuba vio viool zang; do
  find $TMP -type f -iname "*$instrument*" -exec mv {} $DOEL/instrumentnaam/ \;
done

echo "rdfind voorbereiden: pdf-documenten met letters in de naam in $DOEL/instrumentnaam/letters zetten"
mkdir -p $DOEL/instrumentnaam/letters
find $TMP -iname "*[A-z]*.pdf" -exec mv {} $DOEL/instrumentnaam/letters/ \;

echo "rdfind voorbereiden: pdf-documenten zonder letters in de naam in $DOEL/instrumentnaam/letters/tijdstempel"
mkdir -p $DOEL/instrumentnaam/letters/tijdstempel
find $TMP -type f -iname *.pdf -exec mv {} $DOEL/instrumentnaam/letters/tijdstempel \;

echo "Duplicaten verwijderen..."
rdfind -makeresultsfile true -deleteduplicates true $DOEL

# Alles in zelfde dir verzamelen
# find ./ -name '*.pdf' -exec cp {} $DOEL \;

# Naar nieuwe bib gaan
cd $DOEL

echo "Bestandsnamen opkuisen voor het web..."
# OK alles kleine letters
# OK spaties vervangen door "_"
# OK "-" vervangen door "_"
# TODO letters met accenten (äçéèöü) vervangen door basisletter 
# TODO andere speciale tekens en leestekens (onder andere */+-=\"'$€ &|.:;,?!°²³) verwijderen
for f in *.pdf; do
  file=$(echo $f | tr A-Z a-z | tr ' ' _| tr \' \_|tr \- \_);
  [ ! -f $file ] && mv "$f" $file;
done

echo "Instrumentmappen aanmaken..."
for instrument in 'accordeon amv amt blokfluit dwarsfluit euphonium harp klarinet saxofoon slagwerk trompet trombone viool zang cello gitaar harmonium orgel piano '; do
  mkdir -p $instrument
done

echo "Sorteren op instrument..."
mv acc* accordeon/
mv acc-par* accordeon/
mv amt* amt/
mv amv* amv/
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

# Documenten die in stukken getrokken waren terug samenstellen
for i in voorp 2 3 4 5 6 7 8 9; do mv mastering_improvisation_$i.pdf mastering_improvisation_0$i.pdf; done
pdftk mastering_improvisation* cat output mastering_improvisation.pdf
rm mastering_improvisation_*

for i in voorp 2 3 4 5 6 7 8 9; do mv mastering_chordmelody_$i.pdf mastering_chordmelody_0$i.pdf; done
pdftk mastering_chordmelody_* cat output mastering_chordmelody.pdf
rm mastering_chordmelody_*.pdf

for i in voorp 2 3 4 5 6 7 8 9; do mv 104_free_play_$i.pdf 104_free_play_0$i.pdf; done
pdftk 104_free_play_* cat output 104_free_play.pdf
rm 104_free_play_*.pdf

# TODO: verdere opkuis
# ls *voorp.pdf

# Pdf-documenten met enkel tijdstempel in titel sorteren op aantal pagina's 
mkdir -p tijdstempel
mv 20[0-1][0-9]* tijdstempel/
cd tijdstempel
for i in $(pdfaveragesize . | cut -dp -f1 | sort -n | uniq|grep -v TOTAL); do
  mkdir -p ../aantalpaginas_$i && pdfaveragesize . | grep "$i p" | cut -d\/ -f2| xargs -i mv '{}' ../aantalpaginas_$i
done
</pre>