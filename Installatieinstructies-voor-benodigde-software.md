## Setup de werkfolder
Maak een folder aan waar je de app wil hebben en pull hiernaar de app van github.
Run alle command prompts vanaf nu vanuit de hoofdfolder van de app.

## Installeer LAMP of XAMPP
Volgens mij heb je die namelijk nog steeds nodig, maar dat weet ik niet zeker.
Het is basically een virtual server waarop je website-dingen kan testen.
Voor Windows is [XAMPP](https://www.apachefriends.org/download.html) de beste optie.
Voor Linux werkt Lamp het beste en is dit een awesome tutorial: http://howtoubuntu.org/how-to-install-lamp-on-ubuntu (phpmyadmin kun je los installeren via apt en vervolgens moet je even een symlink aanmaken in je /var/www(/html) folder naar je phpmyadmin folder)
Als PHP niet standaard in je $PATH komt, mag je dat zelf nog even toevoegen. 

## Installeer node.js
node.js is nodig voor PhoneGap
Op sommige linux's kan installeren door `sudo apt-get install node.js` te typen. Windowsgebruikers kunnen dit commando zonder 'sudo' gebruiken voor hetzelfde resultaat.
Als dat niet werkt, is deze site handig: [https://nodejs.org/download/](https://nodejs.org/download/)

## Installeer Ionic
http://ionicframework.com/getting-started/
Bij de installatie op Ubuntu kan het zijn dat ionic dan nog niet werkt.
Wanneer je de volgende foutmelding krijgt: 
`$ ionic serve --lab
/usr/bin/env: node: No such file or directory` 
Maak dan een symlink van /usr/bin/nodejs naar /usr/bin/node: `ln -s /usr/bin/nodejs /usr/bin/node`
Werkt de command 'npm' niet? Voeg ';C:\Program Files\nodejs\' toe aan de PATH-variabele in user variables.

## Installeer PhoneGap
Zorg dat je [npm](https://www.npmjs.com/) (package manager voor JavaScript) hebt geinstalleerd en kijk dan op [https://nodejs.org/download/](https://nodejs.org/download/)

## Optioneel: Installeer Android SDK als je PhoneGap wilt testen op je Android
Zoek zelf lekker uit.

## Installeer Ripple in Chrome
[Ripple for Chrome installatieinstructies](http://lmgtfy.com/?q=ripple+for+chrome)

## Installeer Ruby
Op meeste Unix-systemen standaard geinstalleerd. Op Windows is alles kut, dus dat mag je zelf uitzoeken.
Of luister naar de geweldige Niels en download het [hier](http://rubyinstaller.org/downloads/)

## Installeer SASS
Syntactically Awesome Style Sheets. Want dat gebruiken we. Echt.
[Dit is echt gewoon Google gebruiken, maar ik ben toch bezig](http://sass-lang.com/install)

Ionic heeft een ingebouwde sass compile functie zodat je je geen zorgen meer hoeft te maken over SASS. Volg de installatie-instructies op deze shizzle als je klaar bent met de rest van deze tutorial volgen:
https://github.com/driftyco/ionic-cli#using-sass
Hopen dat het goed gaat en zo niet, instructies in je terminal volgen en hopen dat het *dan* goed gaat. Vergeet sudo niet waar nodig!
Lukt dit nog niet? Uninstall nodejs (google even voor hoe je dit volledig doet) en installeer nodejs 0.10.36.

## config.js
Vergeet niet het bestand `config.js` aan te passen. Deze komt in de map `www/js` naast het `config_example.js` bestand te staan. Wat de inhoudt van dit bestand is, kan je vinden in de mail van Tim van 27 februari 2015

## Starten en testen
Pull de app van Github.
Open een terminal en navigeer naar de appcki directory
Type `ionic serve --lab` Je krijgt dan een inlogscherm te zien. Wil je kunnen inloggen zie dan de mail van Tim van 05 mei 2015.

Dat start een browser die je laat zien hoe het er uit ziet op iOS en Android.
Open je favoriete text editor (die niet rich is. Jongens, we kunnen allemaal programmeren. Gebruik gewoon geen Microsoft Word voor dit soort dingen) en begin dingen te editten. Zodra je een HTML-bestand aanpast refresht ionic je preview automatisch (bij mij iig).