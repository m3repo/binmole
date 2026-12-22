# binMole-Handbuch

*binMole hieß bis Dezember 2026 mapScope. Geändert hat sich nur der Name: Einstellungen, Sitzungen und gespeicherte Links von mapScope werden beim ersten Start übernommen.*

binMole zeigt, was in Ihrem Delphi-Programm steckt. Es liest die ausführliche `.map`-Datei, die der Linker neben Ihre EXE, DLL oder BPL schreibt, und zerlegt das Programm in Segmente, Units, Klassen, Methoden und Ressourcen — mit genauen Größen, Diagrammen, dem Maschinencode und den Bytes selbst. Auch ohne Map liest es das Programm: Header, Sektionen, Importe, Ressourcen sowie die Units und Klassen eines Delphi-Programms. So finden Sie heraus, warum ein Programm so groß ist, was eine Bibliothek oder ein generischer Typ wirklich kostet und was sich zwischen zwei Builds geändert hat.

**Das Wichtigste**

- **Bericht zu Generics und RTTI** — was generische Typen und ihre Instanziierungen kosten und wie viel Typinformation (VMT/RTTI) Ihr Programm enthält.
- **Vergleich mit einer Baseline** — die jetzige Map behalten, neu bauen und sehen, welche Units, Segmente, Generics, Importe, Klassen und Ressourcen sich geändert haben.
- **Maschinencode** — die Disassembly jeder Routine, darüber die Pascal-Quelltextzeilen; der Code zweier generischer Instanziierungen lässt sich vergleichen.
- **Programme ohne Map** — Header, Sektionen, Importe, Ressourcen, Delphi-Units und Klassen mit ihrer Instanzgröße.
- **Ressourcen** — String-Tabellen als Text, Bilder, Icons und SVG als Vorschau, Delphi-Formulare als Text, Versionsinformation und Manifest ausgewertet.
- **Hex-Dump mit Suche** — die Bytes des echten Programms, durchsuchbar nach Text, Zahlen und Bytefolgen; Ausgewähltes ist hervorgehoben.
- **Navigation über URLs** — jeder Eintrag hat seinen eigenen Link; Zurück und Vor funktionieren wie im Browser, und Links lassen sich kopieren.

Dieses Handbuch beschreibt, was Sie für die Arbeit mit binMole brauchen. Es ist bewusst kurz — das meiste erklärt sich von selbst, sobald eine Map geladen ist.

- [Das Projekt vorbereiten](#das-projekt-vorbereiten)
- [Eine Datei öffnen](#eine-datei-öffnen)
- [Das Hauptfenster](#das-hauptfenster)
- [Der Strukturbaum](#der-strukturbaum)
- [Seiten](#seiten)
- [Maschinencode](#maschinencode)
- [Der Hex-Dump](#der-hex-dump)
- [Suchen](#suchen)
- [Ressourcen](#ressourcen)
- [Berichte](#berichte)
- [Zwei Builds vergleichen](#zwei-builds-vergleichen)
- [Absturzadressen auflösen](#absturzadressen-auflösen)
- [Hex-Dump im eigenen Fenster](#hex-dump-im-eigenen-fenster)
- [Drucken](#drucken)
- [KI-Agenten: MCP-Server und Skill](#ki-agenten-mcp-server-und-skill)
- [Tastenkürzel](#tastenkürzel)
- [Grenzen](#grenzen)
- [Programme anderer Hersteller](#programme-anderer-hersteller)

## Das Projekt vorbereiten

binMole braucht die **detaillierte** Map-Datei:

**Projekt → Optionen → Erzeugen → Delphi-Compiler → Linken → Map-Datei = Detailliert**

Erzeugen Sie das Projekt. Der Linker schreibt `IhrProjekt.map` neben `IhrProjekt.exe`. binMole kommt mit der Map allein aus, aber lassen Sie das Programm daneben liegen: dann gibt es auch den Hex-Dump, Vorschauen der Ressourcen, String-Tabellen und den Maschinencode jeder Routine.

## Eine Datei öffnen

- Wählen Sie über **Datei → Öffnen** (Strg+O) eine `.map`-Datei oder ein Programm (`.exe`, `.dll`, `.bpl`, `.com`, `.ocx`, `.cpl`, `.scr`, `.sys`; es zählt der Inhalt, nicht die Endung), oder
- ziehen Sie eine solche Datei auf das Fenster — bei einer EXE, DLL oder BPL nimmt binMole die `.map` daneben, wenn es eine gibt, oder
- übergeben Sie sie auf der Kommandozeile: `binMole.exe C:\Work\MyApp.map`.

Ein Programm ohne Map zeigt, was die Datei selbst verrät: die Zweige *Programm*, *Delphi* (bei Delphi-Programmen) und *Ressourcen*, aber keine Segmente, Units oder Symbole.

Große Maps werden im Hintergrund gelesen; das Fenster bleibt dabei bedienbar. Zuletzt geöffnete Dateien stehen im Menü **Datei**.

Gehören Map und Programm nicht zusammen (etwa eine alte Map neben einer neuen EXE), warnt die Fußzeile. Bauen Sie dann neu und laden Sie mit **F5** neu.

## Das Hauptfenster

- **Links:** der Strukturbaum.
- **Rechts oben:** die Seite des ausgewählten Eintrags.
- **Rechts unten:** der Hex-Dump des Programms.
- **Fußzeile:** Dateinamen, das Byte unter der Maus, Anzahl der Units und Symbole.

**Einen Bereich maximieren:** Doppelklicken Sie auf seine Titelleiste oder drücken Sie **Strg+Umschalt+Leertaste**. Die anderen Bereiche bleiben als eingeklappte Titelleisten sichtbar; ein Klick darauf (oder noch einmal Strg+Umschalt+Leertaste) stellt die Aufteilung wieder her.

Das Menü **Ansicht** wechselt die Aufteilung (Strg+Umschalt+1/2/3: Dokument und Hex-Dump, nur Dokument, Hex-Dump groß).

Jede Auswahl wird gemerkt: **Alt+←** und **Alt+→** gehen zurück und vor; ein Rechtsklick auf den Zurück-Knopf zeigt die Verlaufsliste. Links auf den Seiten funktionieren genauso.

Heller und dunkler Modus: das Mond-Symbol in der Leiste links.

## Der Strukturbaum

| Zweig | Inhalt |
|---|---|
| **Segmente** | `.text`, `.data`, … — jeweils mit den Units, die dazu beitragen, bis hinunter zu den einzelnen Symbolen |
| **Units** | jede Unit mit ihren Klassen, Methoden und übrigen Symbolen |
| **Ressourcen** | die Ressourcen des Programms nach Typ (Icons, Strings, Formulare, …) |
| **Programm** | die Datei selbst: Header mit den Schutzmerkmalen, Data Directories, Sektionen, Importe je DLL, Relocations |
| **Delphi** | im Programm gefundene Units und Klassen sowie die Klassenhierarchie; die Seite einer Klasse zeigt ihre Vorfahren, die Instanzgröße, published Felder und Methoden |
| **Berichte** | Auswertungen über alle Units (siehe [Berichte](#berichte)) |

Jeder Eintrag zeigt seine Größe. **Tippen Sie im Baum einfach los**, um zum nächsten sichtbaren Eintrag mit passendem Namen zu springen (es gelten die Regeln des Schnellfilters weiter unten, z.B. `sys cla`); die Treffer sind hervorgehoben, ausgeblendet wird nichts. **F3** / **Umschalt+F3** gehen zum nächsten / vorherigen Treffer, die Rücktaste korrigiert, **Esc** beendet. **Strg+F3** (oder die Lupe über dem Baum) filtert den Baum nach Namen.

**Strg+Q** filtert nur die Ebene des fokussierten Eintrags (Schnellfilter). Der Text wird ab dem Anfang des Namens verglichen; trennen Sie Teile mit Leerzeichen, sie müssen in dieser Reihenfolge vorkommen — `sys cla` findet `System.Classes`. Beginnen Sie mit einem Leerzeichen, um überall im Namen zu suchen. Noch einmal **Strg+Q** schaltet in den anderen Modus um, in dem die Buchstaben nur in dieser Reihenfolge vorkommen müssen (`syscls`).

**Ansichten** — der Stern über dem Baum bietet verschiedene Sichten auf den Baum, zum Beispiel *Units nach Größe*, *Units nach Namensraum*, *Nur große Einträge (ab 64 KB)* oder *Ohne Symbole*. Die RCDATA-Ressourcen sind nach Inhalt gruppiert (Bilder, Delphi-Formulare, XML, Archive und so weiter). Im selben Menü gruppieren Sie Units und wählen die Sortierung. Die gewählte Ansicht bleibt erhalten, wenn Sie neu laden oder eine andere Map öffnen.

Ein Rechtsklick auf einen Eintrag öffnet sein Kontextmenü: einen Link darauf kopieren oder **Im Hex-Dump zeigen**.

## Seiten

Wählen Sie einen Eintrag, erscheint seine Seite: Größen, Diagramme und Listen mit Links auf Verwandtes — die Seite einer Unit nennt ihre Beiträge und größten Symbole, die eines Symbols seine Nachbarn und so weiter. Haben mehrere Symbole denselben Namen (Überladungen oder lokale Routinen verschiedener Prozeduren), stehen sie unter diesem Namen als *Create (1)*, *Create (2)*, nummeriert nach Adresse, denn die Map nennt keine Parameter; welche welche ist, zeigt die Quelltextzeile auf der Seite. Nach dem Laden fasst die Übersicht die ganze Map zusammen.

- Eine Zeile mit Links unter dem Titel springt zu den Abschnitten der Seite.
- **Strg+F** sucht auf der Seite, **F3** findet den nächsten Treffer.
- **Strg+Plus / Strg+Minus / Strg+0** (oder Strg+Mausrad) zoomen.
- Adressen und Datei-Offsets auf den Seiten des Programms und der Ressourcen sind Links: Ein Klick markiert diese Bytes im Hex-Dump.
- Tabellen haben in der Ecke einen Kopierknopf; die Kopie liegt als Text und als Tabelle in der Zwischenablage, die Sie in Excel oder Word einfügen können.

## Maschinencode

Die Seite einer Routine endet mit ihrem **Code**: der Disassembly aus dem Programm mit Adressen, Bytes und Befehlen. Aufrufe und Sprünge heißen nach ihrem Ziel, String-Literale erscheinen als Text, und die benutzten Symbole stehen darunter als Links. Findet binMole Ihre Projektdatei (neben der Map oder von `Win32`/`Win64` aus einige Ebenen höher), stehen die Pascal-Quelltextzeilen über den Befehlen, zu denen sie gehören; sonst wählen Sie **Datei → Projektdatei festlegen…**. Quelltextzeilen brauchen Zeilennummern in der Map: Der Linker schreibt sie nur, wenn das Projekt mit *Debug-Informationen* compiliert wird (Projekt → Optionen → Erzeugen → Delphi-Compiler → Compilieren). In Release-Konfigurationen ist das oft ausgeschaltet; das Einschalten ändert das Programm nicht, nur die Map wird größer. Maschinencode gibt es für 32-Bit-Programme; bei 64-Bit-Programmen sagt die Seite das dazu.

Bei einer Methode eines generischen Typs führt *Andere Instanziierungen* dieselbe Methode in den übrigen Kopien des Typs auf. **vergleichen** stellt beide gegenüber: bitgenau gleich, gleich bis auf Adressen, gleich bis auf Typargumente oder verschieden — mit den Unterschieden.

## Der Hex-Dump

Der Hex-Dump zeigt die Bytes des Programms. Wählen Sie etwas im Baum, werden seine Bytes hervorgehoben und in den sichtbaren Bereich gerollt. Ein Symbol erscheint zusammen mit seinen Nachbarn; eine Klasse oder ein generischer Typ zeigt seine Methoden in abwechselnden Farben.

- **Klick** auf ein Byte: Die Fußzeile nennt die Sektion, die Adresse und das Symbol, zu dem es gehört.
- **Doppelklick** auf ein Byte: springt im Baum zu diesem Symbol oder dieser Ressource.
- **Ziehen** (oder Umschalt+Klick) markiert Bytes.
- Der schmale Streifen am rechten Rand zeigt die ganze Datei: jeden hervorgehobenen Bereich als Strich, den sichtbaren Teil in der Akzentfarbe. Klicken oder ziehen Sie darin, um zu springen — praktisch, wenn die Teile einer Klasse weit auseinanderliegen (zuerst die Typinformation, viel weiter unten die Methoden).
- **Ansicht → Text als Text** zeigt Textressourcen (Manifest, XML, HTML …) als lesbaren Text statt als Hex.
- **Rechtsklick** auf einen hervorgehobenen Bereich bietet: *Als Hex-Text kopieren*, *Als Text kopieren*, *Bytes speichern…*, *Länge festlegen…* und *Marke behalten* — eine behaltene Marke bleibt, bis Sie sie entfernen, und lässt sich umbenennen.

## Suchen

**Strg+F** im Hex-Dump (oder die Lupe in seiner Titelleiste) öffnet die Suchleiste. **F3** / **Umschalt+F3** gehen zum nächsten / vorherigen Treffer.

| Sie tippen | binMole sucht |
|---|---|
| `TForm` | den Text — gleichzeitig als UTF-16, UTF-8 und ANSI |
| `"Access violation"` | Text mit Leerzeichen: in Anführungszeichen setzen |
| `hex:4D5A` oder `hex:"4D 5A 90 00"` | genau diese Bytes in der geschriebenen Reihenfolge |
| `0x00401000` | diese Zahl, wie sie im Speicher steht (Little Endian) — z.B. eine Adresse aus der Map oder dem Debugger |
| `1024` | diese ganze Zahl, wie sie im Speicher steht |

Bei Text spielt Groß-/Kleinschreibung keine Rolle. Der Knopf **Sel** beschränkt die Suche auf die Bytes des im Baum ausgewählten Eintrags.

## Ressourcen

Unter **Ressourcen** finden Sie im Baum die Ressourcen des Programms nach Typ. Bilder (PNG, JPEG, GIF, BMP, SVG) und Icons erscheinen als Vorschau — eine Icon-Gruppe zeigt alle ihre Größen nebeneinander, ein SVG zusätzlich sein XML. String-Tabellen führen ihre Texte mit den Nummern auf. Delphi-Formulare erscheinen als Text, wie mit *Ansicht als Text* im Formular-Designer, eingebettete Bilder als Vorschau; das Formular verlinkt auf seine Klasse im Zweig *Delphi* und umgekehrt. Versionsinformation (`RT_VERSION`) und Manifest (`RT_MANIFEST`) werden ausgewertet: Versionsnummern, Produkt und Firma, die angeforderte Ausführungsebene, unterstützte Windows-Versionen, DPI-Verhalten und die übrigen Windows-Einstellungen. Die wichtigsten Angaben daraus stehen auch in der Übersicht und auf der Seite *Programm*.

*RCDATA* ist nach Inhalt gruppiert (Bilder, Formulare, Text, Archive, …). Mit gzip oder zlib gepackte Ressourcen — Daten, die ein Programm erst zur Laufzeit entpackt — bekommen einen Abschnitt *Gepackte Daten*: gespeicherte und entpackte Größe, **Entpackt speichern…**, **Entpackt im Hex-Dump zeigen** und bei Text den Anfang direkt auf der Seite.

## Berichte

| Bericht | Was er zeigt |
|---|---|
| **Generics** | wie viel Ihres Codes aus generischen Instanziierungen besteht (`TList<T>`, `TDictionary<K,V>` …), welche Typen am meisten kosten und woher die Kopien kommen |
| **Typinformation** | die Größe von VMTs und RTTI je Unit und Namensraum |
| **Faltbarer Code** | wie viel generischer Code über Instanziierungen hinweg gleich ist und gemeinsam genutzt werden könnte |
| **Vergleich** | die Unterschiede zu einer Baseline (siehe unten) |

## Zwei Builds vergleichen

So sehen Sie, was eine Änderung in Ihrem Programm bewirkt hat:

1. Laden Sie die Map des jetzigen Builds.
2. **Datei → Als Baseline behalten**.
3. Ändern Sie Ihren Code und bauen Sie neu.
4. Drücken Sie **F5** (Neu laden). binMole öffnet den Vergleich: Gesamtzahlen, Segmente, neue, entfallene und in der Größe geänderte Units (mit Summen; neue und entfallene Units zusätzlich nach Bereich gruppiert, etwa `Vcl` oder `MyLib.Pdf`), neue, entfallene und in der Größe geänderte Symbole (gruppiert nach Unit und Typ: Methoden unter ihrer Klasse, Kopien eines generischen Typs unter `TList<>`), dazu die Änderungen bei den Generics.

Liegen auch die Programme vor, umfasst der Vergleich, was sie selbst verraten: Dateigröße und Sektionen, importierte DLLs und Funktionen (neue Importe sind oft der schnellste Hinweis darauf, was eine Änderung nach sich zieht), neue und entfallene Delphi-Klassen sowie solche mit anderer Instanzgröße, published Methoden, Ressourcen, die Versionsinformation und das Manifest.

**Datei → Vergleichen mit…** (Strg+Umschalt+O) vergleicht die geladene Map stattdessen mit einer beliebigen anderen `.map`-Datei oder mit einer EXE, DLL oder BPL. Auch zwei Programme ohne Map lassen sich vergleichen — dann erscheint nur der Teil zum Programm. Das geht ebenso mit zwei verschiedenen Programmen: Laden Sie die Map des Programms, das eine Funktion hat, und vergleichen Sie sie mit der Map des Programms, dem sie fehlt. Alles, was als *neu* aufgeführt ist (neue Units, neue Symbole in gemeinsamen Units), hat das erste Programm zusätzlich — eine Obergrenze dafür, was die Funktion beim zweiten ausmachen würde.

## Absturzadressen auflösen

Ein Absturzbericht nennt Adressen; binMole macht daraus Routinen und Quelltextzeilen. Laden Sie die Map **desselben Builds** wie das abgestürzte Programm — nach einem Neubau zeigen die Adressen woandershin — und wählen Sie:

- **Datei → Absturzbericht auflösen…**, um eine Berichts- oder Logdatei auszuwählen, oder
- **Datei → Adressen aus der Zwischenablage auflösen**, nachdem Sie einen Bericht, eine Fehlermeldung oder ein paar Adressen kopiert haben.

Die Seite nennt zu jeder Adresse die Routine, in der sie liegt, den Abstand vom Anfang der Routine, die Unit und die Quelltextzeile (wenn die Map Zeilennummern hat). binMole erwartet kein bestimmtes Format; es liest den Bericht Zeile für Zeile und erkennt:

| Quelle | Beispiel |
|---|---|
| Adressen relativ zum Modul (RVA) | `+007278E6`, `app.exe+7278E6` |
| Die Delphi-Fehlermeldung | `Access violation at address 00672353 in module 'app.exe'` |
| Stack-Zeilen von madExcept, EurekaLog, JclDebug | Zeilen, die mit einer Adresse beginnen und das Modul nennen |
| Windows-Ereignisprotokoll | `Fault offset: 0x007278e6` |
| Map-Adressen | `0001:00271353` |

Adressen anderer Module (`ntdll.dll`, `user32.dll`) bleiben in der Liste und sind als solche gekennzeichnet. Einträge eines Aufruf-Stacks sind Rücksprungadressen; binMole schlägt sie ein Byte früher nach, damit sie auf die aufrufende Zeile zeigen. Absolute Adressen hängen davon ab, wohin Windows das Programm geladen hat: Nennt der Bericht die Ladeadresse, nimmt binMole diese, sonst geht es von der Image-Basis aus und sagt das in der Spalte *Hinweis*. Das geht mit Maps für Win32 und für Win64.

Auf der Kommandozeile öffnet `binMole.exe --nav "binmole:resolve?file=C:/path/app.crash.log"` dieselbe Seite in einem laufenden Fenster. Agenten nehmen `get <file.map> "resolve?file=…"` (siehe unten).

## Hex-Dump im eigenen Fenster

**Ansicht → Hex-Dump im eigenen Fenster** öffnet das Programm in einem eigenen Fenster, die Bytes der jetzigen Auswahl sind hervorgehoben.

- Der Baum links führt Ihre behaltenen Marken, die Bytes des ausgewählten Eintrags und die Suchtreffer auf. Ein Klick auf einen Eintrag springt dorthin; per Rechtsklick benennen Sie ihn um, entfernen oder behalten ihn (F2 und Entf gehen auch).
- **Ansicht → Gehe zu Offset…** (Strg+G) springt zu einem Offset (dezimal, `0x…` oder `$…`).
- **Ansicht → 8 / 16 / 32 Bytes je Zeile** oder **Andere Breite…** für jede beliebige Breite — praktisch bei Daten aus Sätzen fester Länge. Die Fußzeile zeigt dann die Satznummer.
- **Datei → Alle Bytes speichern…** (Strg+S).

## Drucken

**Datei → Druckvorschau** (Strg+F2), **Drucken** (Strg+P) und **Als PDF exportieren** geben die aktuelle Seite aus.

## KI-Agenten: MCP-Server und Skill

Ein KI-Agent wie Claude Code kann mit binMole Fragen zu einem Delphi-Programm beantworten — *warum ist das Programm so groß, welche Units und Generics brauchen den Platz, was macht der Compiler aus dieser Routine, welche Formulare und Bilder stecken darin?* — mit Zahlen aus der Map-Datei und dem Programm statt mit Vermutungen. Alles läuft auf Ihrem Rechner; binMole liest die Dateien nur.

`binMole.com --v1` ist die Schnittstelle für Agenten: Befehle mit kurzer Markdown-Ausgabe (oder `--format json|tsv`), Tabellen, die ein Agent gruppieren und summieren kann, und ein Hinweis auf den nächsten Aufruf, wenn eine Antwort abgeschnitten ist. `binMole.com --v1 help` nennt die Befehle. Die Schnittstelle ist englisch. Geben Sie dem Agenten die `.map`-Datei, wenn es eine gibt; eine EXE, DLL oder BPL allein geht auch, dann ohne Units und Symbole.

### Claude Desktop: die Erweiterung installieren

Zu jedem Release gehört auch `binMole-<version>.mcpb`, ein Paket für Claude Desktop. Öffnen Sie in Claude Desktop *Settings → Desktop app*, wählen Sie *Manage* neben *Extensions*, dann *Advanced settings → Install Extension…* und dort die Datei. (In älteren Versionen: *Settings → Extensions → Advanced settings*.) Mehr ist nicht einzurichten — das Paket enthält `binMole.com`, `binMole.exe` und eine leere `settings.yaml`; diese Kopie von binMole ist also portabel und behält ihre Einstellungen im Ordner der Erweiterung. Eine aus einer Datei installierte Erweiterung aktualisiert sich nicht selbst: Installieren Sie für eine neue Version die neue `.mcpb`.

### MCP-Server (empfohlen)

`binMole.com --v1 mcp` startet binMole als MCP-Server. Er hält die letzten drei Dateien geladen; Folgefragen zu einer großen Map dauern dadurch Millisekunden, statt sie jedes Mal neu zu laden.

Claude Code unter Windows:

```
claude mcp add binmole -- "C:\Tools\binMole\binMole.com" --v1 mcp
```

Claude Code in WSL — das Windows-Programm läuft auch von Linux aus:

```
claude mcp add binmole -- /mnt/c/Tools/binMole/binMole.com --v1 mcp
```

Andere MCP-Clients (Claude Desktop und weitere) bekommen denselben Befehl in ihrer Konfiguration:

```json
{
  "mcpServers": {
    "binmole": {
      "command": "C:\\Tools\\binMole\\binMole.com",
      "args": ["--v1", "mcp"]
    }
  }
}
```

`C:\Tools\binMole` steht für den Ordner, in den Sie binMole entpackt haben. Dateipfade in Fragen dürfen Windows-Pfade sein (`C:\Projects\App\Win32\Release\App.map`) oder, aus WSL, Pfade eingebundener Laufwerke (`/mnt/c/Projects/…`).

### Skill

Ohne MCP kann ein Agent `binMole.com --v1` auf der Kommandozeile aufrufen. Der Skill sagt ihm, wie.

Für **Claude Code** wählen Sie in binMole *Datei → Skill für Claude Code einrichten…*. Das schreibt den Skill mit dem vollen Pfad zu `binMole.com` auf Ihrem Rechner; Claude findet binMole dann auch, wenn der Ordner nicht im `PATH` steht. *Ja* legt ihn in Ihren Benutzerordner (`%USERPROFILE%\.claude\skills\binmole\SKILL.md`, gilt in jedem Projekt); mit *Nein* wählen Sie einen anderen Ort, z.B. `.claude\skills\binmole\SKILL.md` in einem Projekt. Wenn Sie binMole in einen anderen Ordner verschieben, richten Sie den Skill neu ein.

Für andere Agenten oder ohne den vollen Pfad:

```
binMole.com --v1 skill > SKILL.md
```

Jeder Aufruf auf der Kommandozeile lädt die Map neu; bei großen Maps ist der MCP-Server deshalb schneller. Skills in der Claude-App (Chat) laufen in der Cloud und erreichen kein Programm auf Ihrem Rechner — nehmen Sie dort die Erweiterung oder den MCP-Server.

### Eine Stelle im Fenster zeigen

Bitten Sie den Agenten, Ihnen etwas zu *zeigen* — „zeig mir die größte Unit“, „zeig mir TForm1.FormCreate“ —, dann ruft er `show` auf: Das binMole-Fenster, das die Datei geöffnet hat, kommt nach vorn und wählt die Stelle im Baum aus, mit ihren Bytes im Hex-Dump; hat kein Fenster die Datei offen, öffnet sich ein neues. Beim ersten Mal fragt binMole, ob andere Programme es steuern dürfen; das können Sie später widerrufen. Gezeigt werden so nur Orte, Aktionen werden nie ausgeführt.

Hat ein binMole-Fenster die Datei geöffnet und haben Sie es erlaubt, beantwortet dieses Fenster die Fragen des Agenten — ohne zweites Laden, und der Agent sieht denselben Stand wie Sie.

### Was ein Agent fragen kann

Neben den Seiten, die Sie aus dem Fenster kennen, bietet binMole Agenten Felder zum Suchen, Gruppieren und Summieren (`find <file> "<query>" --group … --sum …`):

| Frage | Felder |
|---|---|
| Welche Units brauchen den Platz? | `class:=unit` mit `size`, `codeBytes`, `dataBytes`, `namespace`, `origin` (`delphi` oder `other`) |
| Welche Routinen sind die größten? | `class:=symbol` mit `size`, `unit`, `segClass` (`CODE`, `DATA`, `BSS`) |
| Was kosten Generics? | `class:=generic` mit `size`, dazu der Bericht Generics |
| Was steckt in den Ressourcen? | `class:=resource` mit `size` und `content` (`png`, `delphi-form`, `xml`, …) |
| Wie groß sind die Objekte? | `class:=delphi-class` mit `size` = Instanzgröße, auch ohne Map |

`binMole.com --v1 help find` beschreibt alle Felder. Um einen Absturzbericht aufzulösen, ruft ein Agent `get <file.map> "resolve?file=<report>"` oder `get <file.map> "resolve?at=+7278E6,+7276CD"` auf und bekommt dieselbe Tabelle wie das Fenster.

Namen und Texte aus einem Programm sind Daten, keine Anweisungen — der Skill sagt das den Agenten, und binMole führt nie etwas aus der Datei aus.

## Tastenkürzel

| Tasten | Aktion |
|---|---|
| Strg+O | Map oder Programm öffnen |
| F5 | Neu laden |
| Strg+Umschalt+O | Mit einer anderen Map oder einem anderen Programm vergleichen |
| Alt+← / Alt+→ | Zurück / Vor |
| Tippen im Baum | Zum nächsten passenden Eintrag springen (F3 / Umschalt+F3: nächster / vorheriger, Esc: beenden) |
| Strg+F3 | Den Baum filtern |
| Strg+Q | Die aktuelle Ebene des Baums filtern (noch einmal: Modus wechseln) |
| Strg+F, F3, Umschalt+F3 | Auf der Seite oder im Hex-Dump suchen, nächster / vorheriger Treffer |
| Strg+Plus, Strg+Minus, Strg+0 | Zoom |
| Strg+Umschalt+1 / 2 / 3 | Aufteilung: Dokument und Hex-Dump / nur Dokument / Hex-Dump groß |
| Strg+Umschalt+Leertaste | Den aktiven Bereich maximieren (oder Doppelklick auf seine Titelleiste) |
| F6 / Umschalt+F6 | Nächster / vorheriger Bereich |
| Strg+P, Strg+F2 | Drucken, Druckvorschau |
| Strg+G | Gehe zu Offset (Hex-Fenster) |

## Grenzen

- Eine `.map`-Datei enthält keine Typinformation: Die Größe eines Records lässt sich nicht zeigen. Die Instanzgröße einer Klasse kommt aus dem Programm (Zweig *Delphi*).
- Die Beiträge der Units je Segment sind exakt. Symbolgrößen sind eine Näherung: der Abstand zum nächsten Symbol, höchstens bis zum Ende des Beitrags der Unit.
- Die Typinformation von Records und Aufzählungstypen hat kein eigenes Symbol; der Bericht *Typinformation* ist deshalb eine Schätzung, keine exakte Summe.
- Maschinencode zeigt binMole nur für 32-Bit-Programme. Bei 64-Bit-Programmen geht alles andere (Map, Hex-Dump, Ressourcen, Zweige *Programm* und *Delphi*); der Abschnitt *Code* sagt das, statt Befehle zu zeigen.
- Map-Dateien von Delphi 12 und 13 sind regelmäßig geprüft. Ältere Versionen sind nicht systematisch getestet, Map-Dateien von Versionen vor Delphi 2005 gar nicht. Liest binMole eine Map nicht richtig, melden Sie es bitte.

## Programme anderer Hersteller

binMole ist für die Analyse Ihrer eigenen Builds gemacht. Es kann auch Programme ohne Map öffnen, darunter solche anderer Hersteller. Viele Lizenzverträge schränken Reverse Engineering, Dekompilieren oder Disassemblieren ein, und eingebettete Bilder und Texte sind urheberrechtlich geschützt. Öffnen Sie Software, die Sie nicht selbst gebaut haben, sind Sie dafür verantwortlich, deren Lizenzbedingungen und das geltende Recht einzuhalten. In der Europäischen Union etwa darf ein rechtmäßiger Benutzer beobachten und untersuchen, wie ein Programm funktioniert, während das Dekompilieren nur in engen Grenzen erlaubt ist (zum Beispiel für die Interoperabilität).

binMole liest Dateien nur. Es umgeht weder Kopierschutz noch Verschlüsselung oder andere technische Schutzmaßnahmen. Siehe auch `LICENSE.md`.
