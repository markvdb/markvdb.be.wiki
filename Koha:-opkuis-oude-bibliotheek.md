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
* letters met accenten vervangen door basisletter
* spaties vervangen door "_"
* speciale tekens en leestekens (onder andere "'$€&|.,) verwijderen