## Edit:
http://blog.ionic.io/view-app-is-alive/
How 'bout that

# Ok
Ok. Ik schrijf deze wiki terwijl ik nog aan het aankloten ben, maar ik ben inmiddels 2 errors verder, dus voor ik het vergeet. Ik weet niet of elke stap die ik hier op schrijf strikt noodzakelijk is, want ik heb bepaalde dingen gedaan die niet werkten en toen nieuwe dingen geprobeerd waarna het wel werkte, zonder die eerste dingen ongedaan te maken. Feel free to het zelf proberen.

### Klaarmaken van je Android Phone
Zet `debugging via USB` aan via settings --> applications --> development --> USB Debugging

### Opzetten
Download the Android SDK Tools (je hebt niet de hele studio nodig, alleen de tools). Dit is een .tar.gz file, which is nice. 

Pak het bestand uit op een chille plek waar die blijft staan (niet /tmp dus). Bij mij staan de mappen `add-ons`, `platforms` en `tools` in `~/Android-SDK/`
Onthoudt dat pad in ieder geval wel.

<begin stap waar het nog niet werkte, maar waarvan ik niet weet of het niet nodig is>
Open `~/.bashrc` als sudo in je favoriete text-editor en voeg daaraan de volgende regels toe aan het eind
```
# Add android sdk to path
export ANDROID_HOME=~/Android-SDK/sdk
export PATH=${PATH}:~/Android-SDK/sdk/tools
export PATH=${PATH}:~/Android-SDK/sdk/platform-tools
```

Installeer extra tools:
```
sudo apt-get install lib32stdc++6
```
</stap waar het nog niet werkte, maar waarvan ik niet weet of het niet nodig is>

Open `~/.profile` met je favoriete text editor als sudo again. Voeg de volgende regels toe aan het eind:

```
# Add Android SDK to path
export ANDROID_HOME=~/Android-SDK #Path to Android SDK Folder
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platforms-tools
export PATH=$PATH:$NODE_PATH/bin
```

Herstart PC.

### Poging doen tot runnen
Nadat je opnieuw hebt opgestart, ga naar de folder waar je appcki-project staat.
Heb een schijthekel aan alles en zeg in de parent daar van:
```
sudo chmod -R 777 appcki
```
(Let op, dit geeft iedereen volledige rechten op de hele map. Doe dit soort grapjes vooral niet op mappen die prive zijn, of op je root, want dan ben je Linux gewoon kwijt).

Sluit je telefoon aan op je PC via een micro-usb kabel
Ga weer je appcki folder in en type
```
ionic run android
```

Ik kreeg hier de volgende error
```
ERROR: Error: Please install Android target: "android-22".

Hint: Open the SDK manager by running: ~/Android-SDK/tools/android
You will require:
1. "SDK Platform" for android-22
2. "Android SDK Platform-tools (latest)
3. "Android SDK Build-tools" (latest)
```
Dit vertelt mij dat mijn telefoon android-22 is en dat ik packages moet downloaden.

Run die command die zij je geven, zodat je de GUI van de sdk geopend krijgt. Selecteer hierin alle android versies die je wil testen en klik op installeren. Eventueel kan je later nog toevoegen, maar dat is aan jou.

### I give up
Als iemand weet hoe je dit af kan maken, do tell. Until then, osX is waarschijnlijk beste optie.


