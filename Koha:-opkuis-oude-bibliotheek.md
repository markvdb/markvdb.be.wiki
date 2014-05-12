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