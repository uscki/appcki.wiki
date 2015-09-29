## Edit:
http://blog.ionic.io/view-app-is-alive/
How 'bout that

# Ok
Ik weet niet of elke stap die ik hier op schrijf strikt noodzakelijk is, want ik heb bepaalde dingen gedaan die niet werkten en toen nieuwe dingen geprobeerd waarna het wel werkte, zonder die eerste dingen ongedaan te maken. Feel free to het zelf proberen.

### Klaarmaken van je Android Phone
Zet `debugging via USB` aan via settings --> applications --> development --> USB Debugging

Met Android versies hoger dan 5.0 moet je eerst naar Settings --> About phone en daar 7 keer op Android version klikken om developer mode te activeren. Hierna kun je naar Settings --> Developer options --> USB Debugging en deze activeren.

### Opzetten
Download the Android SDK Tools (je hebt niet de hele studio nodig, alleen de tools). Dit is een .tar.gz file, which is nice. 

Pak het bestand uit op een chille plek waar die blijft staan (niet /tmp dus). Bij mij staan de mappen `add-ons`, `platforms` en `tools` in `~/Android-SDK/`
Onthoudt dat pad in ieder geval wel.

Open `~/.profile` met je favoriete text editor als sudo again. Voeg de volgende regels toe aan het eind:

```
# Add Android SDK to path
export ANDROID_HOME=~/Android-SDK #Path to Android SDK Folder
export PATH=$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platforms-tools
export PATH=$PATH:$NODE_PATH/bin
```

Installeer een shitload aan 32-bit libraries als je een 64-bit machine hebt:
```
sudo apt-get install lib32stdc++6
sudo apt-get install lib32z1 lib32z1-dev
sudo apt-get install -y libc6:i386 libgcc1:i386 libstdc++6:i386 libz1:i386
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
Ionic heeft android-22 nodig om te kunnen werken, omdat het daarop gebaseerd is. Deze tools moet je dus nog installeren.

Run die command die zij je geven, zodat je de GUI van de sdk geopend krijgt. Selecteer hierin alle android versies die je wil testen en klik op installeren. Eventueel kan je later nog toevoegen, maar dat is aan jou.

### Build and run
```ionic run android```
Dit zou hem automatisch moeten builden (= compilen). Als dat niet zo is, 
```
ionic build android
ionic run android
```
Resulting APK staat in platforms/android/build/outputs/apk (gebruik android-debug.apk of android-debug-unaligned.apk; ik heb het verschil niet kunnen ontdekken).

