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

# Installation
Lade das Programm «Microchip Studio» von dieser Seite herunter:

[https://www.microchip.com/en-us/development-tools-tools-and-software/microchip-studio-for-avr-and-sam-devices](https://www.microchip.com/en-us/development-tools-tools-and-software/microchip-studio-for-avr-and-sam-devices)

Die Installation kann mit den Standardeinstellungen durchgeführt werden.

# Empfohlene Einstellungen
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


# Ein neues Projekt erstellen
ACHTUNG: Hier wird gezeigt wie ein allgemeines neues Projekt in «Microchip Studio» Erstellt wird. Um eine Vorlage für das uC-Board zu herunter zu laden gehe zu [Vorlagen](https://github.com/msw-winterthur/uC_Board/wiki#programmvorlagen).

1. Microchip Studio öffnen
1. File --> New --> Project
1. Wähle "GCC Executable Project C/C++"
1. Gib einen aussagekräftigen Namen ein. Achtung: keine Sonderzeichen (auch nicht ä ö ü)!
1. Wähle einen Speicherort, dieser muss in einem Ordner sein, von dem du ein automatisiertes Backup hast.
1. Weiter
1. Wähle in der "Device Selection" den "ATmega2560". Tipp: Nutze das Suchfeld oben rechts.
1. Weiter
1. Das Projekt ist jetzt eingerichtet.

## Projektverzeichnis (Solution Explorer) Anzeigen
Falls ein Projekt geöffnet ist, aber das Projektverzeichnis (Solution Explorer) nicht angezeigt wird kann dieser über das Menu eingeblendet werden:

View --> Solution Explorer

# Projekt öffnen
Um ein Projekt zu öffnen, muss das File mit der Endung **".atsln"** geöffnet werden. Andere Datentypen können von "Microchip Studio" zwar angezeigt und bearbeitet werden, spätestens wenn man die Änderungen aber ausprobieren will, muss das gesamte Projekt anstatt ein einzelnes File geöffnet werden.

Falls es sich um ein ZIP-File oder ein anderes Archiv handelt, muss dieses entpackt werden bevor das ".atsln"-File geöffnet wird.

Falls das Projektverzeichnis nicht angezeigt wir, öffne den [Solution Exploreer](https://github.com/msw-winterthur/uC_Board/wiki/Microchip-Studio#projektverzeichnis-solution-explorer-anzeigen)

# Programm testen/herunterladen

## Verbinden
Das uC-Board muss gespiesen sein --> die Power LED muss leuchten.

Die Atmel ICE Box beziehungsweise den Atmel ICA PCBA mit dem USB-Kabel an den Computer anschliessen. Die Rote LED auf der Box/dem PCB sollte leuchten.

Jetzt den AVR-Anschluss (auf beiden Bildern **rechts**) mit Hilfe des Flachbandkabels mit dem uC-Board verbinden. Die Grüne LED auf der Box/dem PCB sollte leuchten.

<details>
  <summary>Atmel ICE Box</summary>

![Atmel ICE Box](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/IT_ATMEL_ICE_02.png)
</details>

<details>
  <summary>Atmel ICE PCBA</summary>

![Atmel ICE PCBA](https://raw.githubusercontent.com/wiki/msw-winterthur/uC_Board/media/ATMEL-ICE_PCBA_01.png)
</details>

## Programm herunterladen
### Übersetzen (kompilieren, engl: compile)
1. Im Menu auf "Build"
1. "Build Solution"
Falls ein Fehler auftritt muss dieser im Code behoben werden, bevor das Programm heruntergeladen werden kann.

### Herunterladen
Wird ein Projekt zum ersten Mal heruntergeladen, muss noch eine ICE-Box gewählt werden:
1. Im Menu auf "Project"
1. ganz unten auf "_Projektname_ Properties"
1. links auf "Tools"
1. "selected debugger/programmer" auf "Atmel-ICE ..." setzen
1. "Interface" auf "JTAG" setzen
1. optional kann die "JTAG Clock" auf maximal ca. 2.5 MHz gesetzt werden. Falls das Herunterladen häufig fehlschlägt sollte die "JTAG Clock" wieder zurück auf 200 kHz gestellt werden.
1. optional kann "Use external Reset" aktiviert werden. Dies empfiehlt sich vor allem, wenn das Herunterladen häufig fehlschlägt.

Ab jetzt kann das Programm mit folgenden Befehlen heruntergeladen werden.

1. Im Menu auf "Debug"
1. "Start Without Debugging"

Falls die das Herunterladen fehlschlägt, am besten nochmals **alles** ausstecken und wieder einstecken. Falls das nicht hilft, "Microchip Studio" schliessen und erneut öffnen...
