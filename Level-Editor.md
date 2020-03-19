![](https://user-images.githubusercontent.com/52500754/77016519-28386d00-6978-11ea-9777-a9c19481ceaf.gif)
# Level Editor
## Yannic Basin
_Es sind Teils veraltete Bilder vorhanden. Die Funktionen bleiben jedoch gleich._


### 1. Starten
Starte den Editor indem du im Projektordner die 'levelEditor.py' ausführst.

### 2. Bedienung:
**Linksklick** - Erste Markierung setzen, danach mit zweitem Klick den Block vervollständigen

**Character Spawn** - automatisch auf dem ersten Block

**Rechtsklick** - löschen des ausgewählten Objekts

**Pfeiltasten** - Bewegung der Kamera

**W, A, S, D** - GUI Bedienung _(beschriftet)_

### 3. Material wählen:
![](https://user-images.githubusercontent.com/52500754/76965013-e7166d80-6923-11ea-8ebd-0a3296217438.png)

### 4. Block Range wählen (vor dem Platzieren):
![](https://user-images.githubusercontent.com/52500754/76965141-17f6a280-6924-11ea-925e-1171bd2a4b81.png)

### 5. Hintergrundfarbe anpassen
![](https://user-images.githubusercontent.com/52500754/76984941-cc51f200-693f-11ea-8b7d-1b64a18cdd8e.png)

### 6. Level Abspeichern
Nach der Bearbeitung kann der Code für das Level **aus der Konsole kopiert und in eine leere Datei eingesetzt** werden.
Optional kann das Modul **Pyperclip** installiert werden. Dann wird der Code nach der Bearbeitung automatisch in deinen Zwischenspeicher kopiert und du kannst ihn sofort in eine leere Level-Datei mit **STRG+V** kopieren.
Führe '_pip install pyperclip_' für die Installation in der Konsole aus.

Das Blickfeld zum Start des Editors ist durch eine schwarze Umrahmung gekennzeichnet.

### 7. Beispiel

Erstes Öffnen...
![](https://user-images.githubusercontent.com/52500754/76966248-f4345c00-6925-11ea-8804-6453bc28b2d0.png)

Plattform gesetzt, zu Gras gewechselt und Bereich markiert...
![](https://user-images.githubusercontent.com/52500754/76966492-5b521080-6926-11ea-8859-d3baa464e114.png)

Gras gesetzt, Stein Korpus platziert...
![](https://user-images.githubusercontent.com/52500754/76966641-95231700-6926-11ea-9741-aa6976db54de.png)

Enemy Range verstellt und Enemy platziert. End-Block gesetzt...
![](https://user-images.githubusercontent.com/52500754/76966805-ce5b8700-6926-11ea-9cda-5b67c2f0ecec.png)

Code aus der Konsole kopiert und in eine neue Level-Datei gesetzt...
![](https://user-images.githubusercontent.com/52500754/76966928-006ce900-6927-11ea-9e58-738a058a99eb.png)

'tester.py' ausgeführt und Ergebnis getestet...
![](https://user-images.githubusercontent.com/52500754/76967267-7a04d700-6927-11ea-9614-7a94ee3dabfe.png)

**Level Fertig**

### 8. Updates

_18.03.2020 - 23:32_
- **Hintergrundfarbe** frei wählbar (_siehe_ 'Hintergrundfarbe anpassen')

- **Tastenbelegung** (_siehe_ 'Bedienung')

- **'movingBlock'** mit Oberflächen-Selektion
![](https://user-images.githubusercontent.com/52500754/77010754-b73e8880-696a-11ea-9243-faa157467223.png)

_19.03.2020 - 14:16_
- Ausgewählte Blöcke können nun mit Rechtsklick entfernt werden

- Benutzerfreundliche Bedienung
     -> Der Bereich wird nun nicht mehr in Punkten, sondern in Blöcken markiert.

- Bugg behoben
       ->Blöcke mit Größe (0,0) können nicht mehr erstellt werden

- 'MovingRange' Label korrigiert