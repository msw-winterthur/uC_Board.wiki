# Microchip Studio
«Microchip Studio» ist eine «Integrated Developer Environment» (IDE). Es ist also eine Entwicklungsumgebung, die alles beinhaltet:
* Editor
  * Hier kann Programmcode geschrieben werden.
* Compiler
  * Der Compiler übersetzt den geschriebenen Programmcode in einen Maschinencode. Der Maschinencode kann von einem Mikrocontroller interpretiert werden, nicht aber von einem Menschen.
* Downloader
  * Der Downloader wird verwendet, um Maschinencode auf einen Prozessor zu laden. Nach dem downloaden des Maschinencodes kann der Code vom Mikrocontroller ausgeführt werden.

Um ein Programm auf einer Hardware zu testen sind folgende Schritte notwendig:
1. Programmcode schreiben (Editor)
1. Programm in Maschinensprache übersetzen (kompilieren)
1. Programm auf den Mikrocontroller herunterladen (Downloader)
1. Programm auf dem Mikrocontroller ausführen.

## Installation
Lade das Programm «Microchip Studio» von dieser Seite herunter:

[https://www.microchip.com/en-us/development-tools-tools-and-software/microchip-studio-for-avr-and-sam-devices](https://www.microchip.com/en-us/development-tools-tools-and-software/microchip-studio-for-avr-and-sam-devices)

Die Installation kann mit den Standardeinstellungen durchgeführt werden.

## Einrichtung
Es Empfiehlt sich «Microchip Studio» wie folgt einzurichten (aufklappen).

### Advanced Mode
<details>
  <summary>Anzeigen</summary>

Oben rechts im Fenster kann der Modus gändert werden.

![oben Rechts auf den Modus klicken](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/advancedMode.png)
</details>



### Color Theme
<details>
  <summary>Anzeigen</summary>

Tools --> Options -->

![Envirinment, General](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/colorTheme.png)
</details>


### Zeilennummern
<details>
  <summary>Anzeigen</summary>

Tools --> Options -->

![Texteditor, All Languages, General, Line Numbers](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/zeilennummern.png)
</details>


### Einrücken mit Leerzeichen
Häufig arbeiten an einem Softwareprojekt verschiedene Entwickler mit verschiedenen Entwicklungsumgebungen. Das bedeutet, dass in ein und dem selben Softwareprojekt verschiedene Editoren zum Einsatz kommen. Dies wiederum führt zu Problemen, weil jeder Editor eine andere Tabulatorbreite und Tabulatoren beim Programmieren häufig verwendet werden. Dieses Problem wird gelöst, indem anstelle von Tabulatoren Leerzeichen eingesetzt werden. Ein Tabulator ist also nicht mehr ein grosses Abstand, sondern eine gewisse Anzahl Leerzeichen. Die meisten Editoren unterstützen diese Funktion von Haus aus:
<details>
  <summary>Anzeigen</summary>

Tools --> Options -->

![Text Editor, All Languages, Tabs](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/tabsLeerzeichen.png)
</details>


### Passende Klammern hervorheben
<details>
  <summary>Anzeigen</summary>

VAssistX --> Visual Assist Options -->

![Highlighting](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/klammernHervorheben.png)
</details>




