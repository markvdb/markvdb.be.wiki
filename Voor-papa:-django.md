Lokaal op uw mac het bestandssysteem van de server op afstand aankoppelen. In de terminal:

<pre>sshfs computerklas.be:/home/jan/ /Users/jan/Desktop/server/ -o defer_permissions -o volname=Server</pre>

Aanmelden op de server:
<pre>ssh jan@computerklas.be</pre>

Kijken welke mappen er zijn:
<pre>ls</pre>

Veranderen naar de map speeltuin.computerklas.be:
<pre>cd speel...<TAB></pre>

De inleiding volgen op https://docs.djangoproject.com/en/1.8/intro/tutorial01/ .

Enkel als er nog geen django-project is(!), een nieuw django-project aanmaken:

<pre>django-admin startproject speeltuin</pre>

In de projectmap stappen:

<pre>cd speeltuin</pre>

De instellingen wat soepeler zetten. speeltuin/speeltuin/settings.py veranderen van:
<pre>ALLOWED_HOSTS = []</pre> naar:

<pre>ALLOWED_HOSTS = ['*.computerklas.be']</pre>

De django-ontwikkelserver starten:

<pre>python manage.py runserver 0.0.0.0:9000</pre>

Nu controleren in de browser of alles werkt. Browser openen en `computerklas.be:9000` in het adresveld invullen.