To deploy the application to URL http://nexxus.eco/app on shared hosting:

1. Map "nexxus" aangemaakt in root van ftp. Bestanden op deze plek zijn niet toegankelijk via een URL en dat is de bedoeling.
1. Alle bestanden in folder public_html/app, behalve public_html/app/public_html, verplaatst naar de nieuwe nexxus-map.
1. Alle bestanden in folder public_html/app/public_html verplaatst naar public_html/app
1. Een aantal bestanden in public_html/app verwijderd. Bijvoorbeeld app_dev.php hoort hier echt niet thuis. Zo ook /nexus opgeschoond, veel bestanden niet nodig in prod omgeving.
1. Eerste twee regels in public_html/app/app.php aangepast zodat dit startscript de eigenlijke applicatie in /nexxus weet te vinden.
1. Voor de zekerheid nexxus/var opgeschoond en rechten 777 gegeven

Kortom, de webapplicatie is nu verdeeld over twee mappen:

* /public_html/app met alle bestanden waar de webbezoeker bij mag komen, zoals js, css, images
* /nexxus met alle bestanden waar de webbezoeker NIET bij mag komen, zoals broncode

De site is vanaf nu bereikbaar http://nexxus.eco/app