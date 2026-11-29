# BlackIce Core

[English](README.md) · **Deutsch**

**Professionelle Datenträger-, Partitions- und Image-Verwaltung für den privaten Gebrauch.**

![Version](https://img.shields.io/badge/Version-1.10.80-087BC1)
![Technologie](https://img.shields.io/badge/.NET-10-512BD4)
![Oberfläche](https://img.shields.io/badge/UI-Avalonia%2012-7251BA)
![Lizenz](https://img.shields.io/badge/Lizenz-Nur%20Privatnutzung-B42339)
![Quellcode](https://img.shields.io/badge/Source-Closed%20Source-142C42)

BlackIce Core vereint grafische Datenträgerverwaltung, Partitionsbearbeitung, Laufwerksdiagnose, Startmedien und sektorbasierte Images in einer Desktop-Anwendung. Die deutsch- und englischsprachige Benutzeroberfläche stellt erkannte Laufwerke und Partitionen übersichtlich dar und bietet zentrale Sicherheitsprüfungen vor Änderungen.

**Copyright © 2026 Malte Speck. Alle Rechte vorbehalten.**

> [!CAUTION]
> **Benutzung auf eigene Gefahr!** Datenträgeroperationen können Daten unwiederbringlich zerstören oder ein Betriebssystem unbrauchbar machen. Sichere wichtige Daten vor Änderungen auf einem anderen physischen Datenträger. Prüfe jedes Ziel sorgfältig. Nicht abbrechbare Vorgänge dürfen nicht durch Ausschalten oder Entfernen des Mediums unterbrochen werden.

## Screenshots

[![Laufwerksübersicht](docs/screenshots/drive-overview.png)](docs/screenshots/README.md)

Alle 16 Bilder findest du in der [Screenshot-Galerie](docs/screenshots/README.md).

## Neu in 1.10.80 (Release Candidate)

- Modernisierter zweisprachiger Aktivitätshinweis mit eigenem Aktualisierungsmodus, animierter Aktivitätsleiste, Entwicklerfoto, Privatlizenzhinweis und GitHub-Adresse. Die Animation zeigt Aktivität statt gemessenen Fortschritts. Visueller Windows-Test steht aus.
- Überarbeiteter sicherer Auswurf: Bei PnP-Sperrgrund 8 ist ein erneuter Versuch über ein eindeutig zugeordnetes USB-Elterngerät mit einem Kind möglich. Zugriffssperren und Systemschutz bleiben aktiv. Praktischer Windows-Test steht aus.
- Installer-Build erzeugt zusätzlich ein portables Windows-x64-ZIP mit derselben Single-File-EXE, Icon und Drittanbieterhinweisen.
- Windows-x64-Installer mit frameworkabhängigem Single-File-Publishing: verwaltete Abhängigkeiten in BlackIceCore.exe gebündelt, native Bibliotheken bei Bedarf extrahiert.
- Separate Drittanbieter-Lizenz- und Urheberrechtshinweise in ThirdPartyNotices; die Installer-Erstellung wird bei fehlenden erforderlichen Lizenztexten gesperrt.
- Abruf der Avalonia-12.0.0-Originaldateien licence.md und NOTICE.md korrigiert; Inter-Schriftlizenz separat berücksichtigt.
- Inno-Setup-Architekturkennung auf x64os aktualisiert.

### Frühere Verbesserungen (1.10.48–1.10.77)

- Syntaxfehler CS1003 im integrierten Handbuch aus Version 1.10.76 korrigiert. Keine weiteren Funktionsänderungen.
- Oberer Button zum sicheren Auswerfen geeigneter Wechseldatenträger; Start- und Systemdatenträger bleiben gesperrt. Bestätigung, Identitätsprüfung und Aktualisierung.
- Einklappbare farbige Navigation und moderne Register Parameter, BlackIce Media und BIC Images.
- Versteckte Volumes ohne Formatierung wieder einblenden. BOOT-/EFI-/OS-Kennzeichnungen zeigen erkannte Startdateien oder Systemrollen, keine garantierte Bootfähigkeit.
- Grafische Größenänderung mit Live-Zielgröße, automatischer Vormerkung und exakten Bytegrenzen für maximale Windows-Erweiterung. Verschieben des Partitionsanfangs nicht implementiert.
- Kostenlose Privatlizenz: sieben Tage Testphase, .bicreq-E-Mail-Anhang, signierte .biclic-Datei, lokale Aktivierung/Deaktivierung und eingebetteter RSA-Prüfschlüssel. Keine Kaufoption.
- BIC-Gesamtdatenträgerimages erhalten Bootsektoren, MBR/GPT und EFI-/Systempartitionen. Neue Images dokumentieren logische Sektorgröße und lehnen inkompatible Ziele ab. Firmware-NVRAM wird nicht erfasst.
- Breiteres zweisprachiges Offline-Handbuch mit 31 Kapiteln und Suche.

**Prüfstatus:** 1.10.78 wurde erfolgreich als Windows-x64-Single-File-EXE und Installer kompiliert; der eingebettete Lizenzprüfschlüssel wurde verifiziert. 1.10.79 kompilierte, die Installer-Erstellung wurde jedoch wegen fehlender Lizenztexte gesperrt. 1.10.80 ist ein Release Candidate. Erfolgreicher Installer-Build, Vollständigkeitsprüfung der Lizenzhinweise sowie Installations- und Aktivierungstest stehen aus. Keine umfassende Regressionsprüfung oder rechtliche Freigabe zugesichert. Downloads siehe [Releases](../../releases).

## Inhaltsverzeichnis

- [Funktionsübersicht](#funktionsübersicht)
- [Benutzeroberfläche](#benutzeroberfläche)
- [Erste Schritte](#erste-schritte)
- [Partitionen und Dateisysteme](#partitionen-und-dateisysteme)
- [Laufwerksdiagnose](#laufwerksdiagnose)
- [BlackIce Media](#blackice-media)
- [BlackIce Image Container (BIC)](#blackice-image-container-bic)
- [Warteschlange und Verlauf](#warteschlange-und-verlauf)
- [Handbuch und Einstellungen](#handbuch-und-einstellungen)
- [Systemanforderungen](#systemanforderungen)
- [Technische Grundlage](#technische-grundlage)
- [Fehlerbehebung](#fehlerbehebung)
- [Sicherheit und Datenschutz](#sicherheit-und-datenschutz)
- [Lizenz und Nutzungsbedingungen](#lizenz-und-nutzungsbedingungen)

## Funktionsübersicht

| Bereich | Funktion |
| --- | --- |
| Laufwerksübersicht | Live-Erkennung physischer Datenträger, Partitionen und Volumes |
| Laufwerksinformationen | Modell, Anschluss, Kapazität, Dateisystem, Partitionsschema und gemeldeter Zustand |
| Partitionierung | Partitionen erstellen, Größe ändern, zusammenführen und verwalten |
| Formatierung | Unterstützte Dateisysteme, Schnellformatierung und vollständige Datenträgerformatierung |
| Löschen | Quick Erase, Partitionslöschung und getrennte Löschoptionen |
| Diagnose | Schreibgeschützter Oberflächentest mit 128 grafischen Prüfbereichen |
| Wartung | Dateisystemprüfung und plattformabhängige Optimierung |
| BlackIce Media | Offizielle Image-Quellen, Downloads und Erstellung bootfähiger USB-Medien |
| BIC Images | Sektorbasierte Sicherung, ZIP-Archiv mit Informationsdatei und Wiederherstellung |
| Organisation | Aktionswarteschlange, lokaler Vorgangsverlauf und Suchfilter |
| Hilfe | Integriertes, durchsuchbares Offline-Handbuch auf Deutsch und Englisch |

Die tatsächliche Verfügbarkeit hängt vom Betriebssystem, dem Dateisystem, dem erkannten Ziel und dessen Schutzstatus ab. Nicht jede dargestellte Option ist auf jeder Plattform ausführbar.

## Benutzeroberfläche

- **Linke Navigation:** sieben farbige aufklappbare Kategorien und einklappbare Symbolleiste.
- **Obere Symbolleiste:** Laufwerksinformationen, Gesundheit, Schnellformatierung, Schnell löschen, Sicher auswerfen, Funktionen und Aktualisieren.
- **Datenträgerkarten:** Farbige Kennzeichnung der Laufwerke, Kapazitätsangaben und gemeldeter Gesundheitszustand.
- **Partitionsgrafik:** Proportionale Darstellung der Partitionen; die Flächenfüllung visualisiert bekannte Speicherbelegung. Kleine Partitionen können zur Lesbarkeit vergrößert dargestellt werden.
- **Rechter Funktionsbereich:** Register für Aktionen, BlackIce Media und BIC Images; über einen farbigen Ziehgriff horizontal verstellbar.
- **Unterer Volumebereich:** Ein- und ausklappbare Tabelle für Volumes und Dateisysteme mit verstellbarer Höhe.
- **Dialoge:** Grafische Zielinformationen, Sicherheitswarnungen, animierte Aktivitätsanzeigen und Ergebnisdarstellung.

Fensterpositionen, Fenstergrößen und Bereichsmaße werden lokal gespeichert. Dialoge berücksichtigen den verfügbaren Bildschirmbereich. Seit Version 1.10.39 werden das vergrößerte Fortschrittsfenster und der Start-Sicherheitshinweis stets auf dem Monitor des Hauptfensters zentriert; ihre gespeicherten Positionen werden ignoriert. Die linke Navigation passt ihre Schriftgröße an die Fenstergröße an. Die Aktivitätsanimation ist von der Fortschrittsmessung getrennt und zeigt allein nicht an, wie viele Daten bereits verarbeitet wurden. Während aktiver Vorgänge wird das Hauptfenster gesperrt, weichgezeichnet und abgedunkelt. Das reguläre Schließen bleibt bis zum Abschluss oder Fehler gesperrt; unterstützte Abbruchfunktionen bleiben erreichbar. Der Sperrhinweis wird separat von der Weichzeichnung dargestellt und bleibt dadurch lesbar.

## Erste Schritte

1. Lade eine bereitgestellte Programmversion aus dem Bereich [Releases](../../releases) herunter, sofern dort eine Veröffentlichung verfügbar ist.
2. Starte die installierte oder entpackte Anwendung. Beachte gegebenenfalls die Hinweise des jeweiligen Release-Pakets zur benötigten .NET-Laufzeit.
3. Lies die Sicherheitsbestätigung. Ohne Zustimmung wird das Programm beendet.
4. Wähle Deutsch oder Englisch und prüfe die erkannten Datenträger in der Übersicht.
5. Markiere das gewünschte Laufwerk oder eine Partition. Eine Auswahl allein verändert keine Daten.

Mit **Neu laden** wird die Bestandsaufnahme aktualisiert. Unter Windows wird die Laufwerksübersicht auch beim Ein- und Ausstecken automatisch aktualisiert. Bei laufenden Aktionen wird die Aktualisierung bis zu deren Abschluss verschoben. Nach einem Gerätewechsel wird die Zielauswahl zurückgesetzt; das gewünschte Laufwerk muss erneut geprüft und ausgewählt werden. Bei eingeschränkter Erkennung kann die Anwendung nur eingebundene Volumes anzeigen; physische Schreibaktionen können dann nicht verfügbar sein.

## Partitionen und Dateisysteme

### Partition erstellen und Größe ändern

BlackIce Core zeigt geeigneten nicht zugewiesenen Speicher, unterstützt eine Größenangabe in GB und bietet eine grafische Vorschau bei Größenänderungen. Der Maximum-Button übernimmt die ermittelte Grenze. Nicht zugewiesener Speicher außerhalb einer Partition ist nicht mit freiem Speicher innerhalb eines Dateisystems gleichzusetzen.

Bei der Größenänderung bezeichnet die Eingabe die **Änderung** in GB, nicht die endgültige Kapazität. Geeignete Partitionen zeigen Ziehgriffe mit Live-Zielgröße; Loslassen oder Maximum merkt die Änderung vor. Die Grafik zeigt bestätigte Größen. Windows nutzt unterstützte Bytegrenzen und angrenzenden freien Speicher. FAT/FAT32/exFAT werden von der Windows-Engine nicht skaliert. Linux/macOS nutzen vorhandene native Funktionen.

### Formatierung

Die Formatierungsfunktion legt ein neues Dateisystem an. Vorhandene Dateien gehen dabei verloren. Die Schnellformatierung unter Windows verwendet bei geeigneten eingebundenen Nicht-Systempartitionen das bestehende Dateisystem. Die Standardbezeichnung lautet `BlackIce Core`; bei kürzeren zulässigen Bezeichnungen wird `BLACKICE` verwendet. Leere RAW-Datenträger können ohne unnötige vorherige Partitionslöschung initialisiert werden.

### Zusammenführen und Volume-Verwaltung

Die Partitionszusammenführung ist für geeignete benachbarte Partitionen vorgesehen. Der Dienst prüft die Voraussetzungen und verifiziert kopierte Dateiinhalte mit SHA-256. Die Anwendung unterstützt außerdem je nach Plattform das Ändern von Volume-Bezeichnungen, Laufwerksbuchstaben, das Ein- und Aushängen und das sichere Auswerfen geeigneter Wechselmedien.

Die Konvertierung von FAT/FAT32 zu NTFS ist unter Windows für geeignete Volumes verfügbar. Sie ist nicht mit Formatierung gleichzusetzen und bietet keine automatische Rückkonvertierung.

### Löschfunktionen

Quick Erase bietet eine Auswahl von 1, 3 oder 7 Überschreibdurchgängen für die vorhandene Partitionslöschfunktion. Partitionslöschung, vollständige Datenträgerformatierung und das Entfernen einer Partitionstabelle sind unterschiedliche Operationen mit unterschiedlichen Auswirkungen. Diese Funktionen sind irreversibel; Schutzprüfungen und ausdrückliche Bestätigungen bleiben maßgeblich. Bei SSDs und Flash-Medien besteht aufgrund von Wear-Leveling keine Garantie für eine vollständige physische Löschung. Mehr Überschreibdurchgänge bedeuten nicht automatisch eine höhere Sicherheit auf solchen Medien.

### Dateisysteme und Partitionsschemata

| Dateisystem | Typischer Einsatz |
| --- | --- |
| NTFS | Windows, große Dateien und Windows-Dateiberechtigungen |
| FAT (FAT16) | Geeignete kleine Windows-Volumes, in BlackIce Core bis 2 GiB |
| FAT32 | Hohe Gerätekompatibilität; einzelne Dateien kleiner als 4 GiB |
| exFAT | Austausch großer Dateien zwischen verschiedenen Betriebssystemen |
| ext2/ext3/ext4, Btrfs, XFS | Linux-Dateisysteme, abhängig von verfügbaren nativen Werkzeugen |
| APFS, HFS+ | macOS-Dateisysteme, abhängig vom jeweiligen Vorgang |

GPT ist das moderne Partitionsschema, MBR dient insbesondere der Kompatibilität mit älteren Systemen. Die Auswahl eines Zielbetriebssystems beeinflusst die angebotenen Optionen, führt aber keine fremden Betriebssystembefehle aus. Die Tabelle ist keine Zusicherung, dass alle Operationen für jedes Dateisystem unterstützt werden.

## Laufwerksdiagnose

Der Oberflächentest liest den ausgewählten physischen Datenträger, ohne dessen Daten zu verändern. Die grafische Karte besteht aus **128 proportionalen Prüfbereichen**.

| Farbe | Bedeutung |
| --- | --- |
| Grün | Bereich erfolgreich gelesen |
| Violett | Bereich wird gelesen |
| Rot | Lesefehler |
| Grau | Prüfung ausstehend |

Neben dem Fortschritt werden gelesene Bytes sowie eine Hex-/ASCII-Stichprobe eines Sektors angezeigt. Der Test kann über die Oberfläche abgebrochen werden; der erreichte Prozentsatz wird im Vorgangsverlauf dokumentiert.

Die gemeldete Laufwerksgesundheit stammt aus der Datenträgerinventarisierung. Ein erfolgreicher Lesetest ist kein vollständiger SMART-Selbsttest und keine Garantie für zukünftige Zuverlässigkeit. Die Dateisystemprüfung und Optimierung verwenden die verfügbaren Werkzeuge des jeweiligen Betriebssystems; sie sind keine Datenrettungsfunktionen.

## BlackIce Media

BlackIce Media bündelt die Verwaltung von Installations- und Startimages. Der Katalog enthält offizielle Bezugsquellen für Ubuntu, Debian, Fedora und Raspberry Pi OS. Windows-ISOs werden über die offizielle Microsoft-Quelle bezogen. Lokale Images können ebenfalls ausgewählt werden.

Unterstützte Downloads zeigen Fortschritt und Datenmenge und lassen sich abbrechen. Unvollständige Downloads dürfen nicht als fertige Images verwendet werden. Komprimierte Raspberry-Pi-Images können ein zusätzliches Entpackwerkzeug wie xz oder 7-Zip benötigen.

Die Anwendung unterscheidet Rohimages mit eigenem Partitionslayout und geeignete Windows-Installations-ISOs. Nur für letztere stehen die entsprechenden Optionen für GPT/UEFI oder MBR/BIOS, Dateisystem, Volume-Bezeichnung und Zuordnungseinheit zur Verfügung. Die tatsächliche Bootfähigkeit hängt auch von der Firmware und dem Zielgerät ab.

> [!WARNING]
> Beim Erstellen eines Startmediums werden vorhandene Daten auf dem ausgewählten USB-Ziel ersetzt. Verwende ausschließlich eigene, geeignete Medien und sichere deren Daten zuvor. Der laufende Schreibvorgang ist derzeit nicht sicher über die Oberfläche abbrechbar.

## BlackIce Image Container (BIC)

**BIC** steht für **BlackIce Image Container**. Es ist ein proprietäres, sektorbasiertes Abbildformat von BlackIce Core. Die Funktion ist derzeit unter Windows verfügbar.

### Sicherungsumfang

| Image-Typ | Inhalt |
| --- | --- |
| Datenträgerimage | Vollständiger ausgewählter Datenträger einschließlich Partitionslayout und Sektoren außerhalb der Partitionen |
| Partitionsimage | Sektoren der ausgewählten Partition; nicht die gesamte Partitionstabelle des Datenträgers |

Ein BIC enthält den gesamten gesicherten Sektorbereich und nicht nur belegte Dateien. Auch freie Speicherbereiche und möglicherweise darin verbliebene Daten können enthalten sein. Ein BIC ist weder ein ISO-Installationsmedium noch ein gewöhnliches Dateiarchiv. Bei einer laufenden Anwendung können sich Quelldaten während der Sicherung ändern; ein konsistenter Anwendungssnapshot wird nicht erstellt.

Gesamtdatenträgerimages enthalten auch Bootsektoren und EFI-/Systempartitionen. Neue Images dokumentieren logische Sektorgröße und Startmerkmale; abweichende logische Sektorgrößen werden abgelehnt. Firmware-NVRAM ist nicht enthalten. Startfähigkeit separat prüfen.

### ZIP-Archiv und Informationsdatei

Neue BIC-Sicherungen werden als ZIP-Archiv ausgegeben:

```text
Meine-Sicherung.zip
├── image.bic
├── info.json
└── info.txt
```

`image.bic` enthält das Originalabbild mit Metadaten und SHA-256-Prüfsumme. `info.json` dokumentiert den vor der Sicherung erkannten Zustand, unter anderem:

- Erfassungszeit in UTC und Image-Manifest
- Datenträgermodell, Anschluss, Kapazität und Partitionsschema
- Partitionsreferenzen, Größen und Offsets
- Dateisysteme, Laufwerksbuchstaben und Volume-Bezeichnungen
- Belegte und freie Bytes sowie Belegungsprozente, sofern bekannt
- SHA-256-Prüfsumme der Image-Nutzdaten

`info.txt` enthält eine kompakte, menschenlesbare Zusammenfassung der Sicherung. Unbekannte Belegungswerte werden als `null` gespeichert. Der Bericht dient der Dokumentation; für die Wiederherstellung ist der BIC-Header maßgeblich. ZIP-Archive sind nicht verschlüsselt und können vertrauliche Informationen enthalten.

### Dateiformat und Integrität

Formatversion 1 verwendet die Kennung `BICORE01`, einen JSON-Header und die unveränderten Sektordaten. SHA-256 dient der Prüfung der Nutzdaten. Seit 1.10.40 werden diese zusätzlich vor der ZIP-Erstellung verifiziert. Version 1.10.43 überarbeitet den Rohdaten-Lesevorgang und leert regelmäßig den Schreibpuffer. Fehlgeschlagene Lesevorgänge dürfen nicht als erfolgreiche Sicherung gewertet werden. Vor der Wiederherstellung wird der Nutzdatenhash erneut berechnet; nach dem Schreiben werden die geschriebenen Daten zur Verifizierung zurückgelesen. Die Prüfsumme ist keine digitale Signatur und belegt nicht die Herkunft eines Archivs.

### Speicherbedarf

Die unkomprimierte Nutzdatengröße entspricht der Größe des gesicherten Sektorbereichs. Die ZIP-Kompressionsrate hängt vom Inhalt ab; verschlüsselte und bereits komprimierte Daten lassen sich häufig kaum verkleinern. Seit 1.10.40 wird das BIC direkt am Sicherungsziel in einem Arbeitsverzeichnis erstellt; eine separate temporäre Rohdatendatei entfällt. BIC und ZIP können weiterhin gleichzeitig Speicherplatz beanspruchen. Bei der ZIP-Erstellung wird der verfügbare Speicher vorab geprüft, sofern er ermittelt werden kann. Vorhandene ZIP-Dateien werden nicht überschrieben. Bei der Wiederherstellung aus ZIP wird das BIC vorübergehend entpackt.

### Wiederherstellung und Kompatibilität

Das BIC-Register unterstützt neue ZIP-Archive und ältere `.bic`-Dateien. Ganze Datenträgerabbilder können auf kompatible Ziele mit mindestens der ursprünglichen Imagekapazität in Byte zurückgeschrieben werden. Kleinere Ziele werden abgelehnt. Der Bestätigungsdialog stellt Imagegröße, Zielkapazität und Größendifferenz grafisch dar. Ursprüngliche Sektorinhalte, Partitionslayout und Dateisysteme werden direkt wiederhergestellt; eine separate Formatierung ist nicht erforderlich. Bei größeren GPT-Datenträgern werden GPT-Metadaten an das neue Datenträgerende angepasst. Vorhandene Partitionen werden nicht automatisch vergrößert; zusätzlicher Speicher bleibt nicht zugewiesen. Für Partitionsabbilder gelten weiterhin eigene Größen- und Geometrieanforderungen. Schutzprüfungen gelten weiterhin. Die Wiederherstellung kann vorhandene Daten vollständig ersetzen und ist derzeit nicht sicher über die Oberfläche abbrechbar.

Bewahre wichtige Sicherungen zusätzlich unabhängig auf. Eine erfolgreiche Erstellung ist kein Ersatz für eine überprüfte Backup-Strategie. Bei einer fehlgeschlagenen ZIP-Erstellung kann ein erhaltenes Original-BIC gemeldet werden.

## Warteschlange und Verlauf

Der Aktionsbereich erfasst Ziel und Parameter vorgemerkter Aktionen. Die Warteschlange verarbeitet die Einträge nacheinander, prüft deren Zielidentität erneut und verlangt die erforderlichen Bestätigungen. Bei Fehlern oder Abbruch wird die weitere Verarbeitung gestoppt. **Nach aktuellem Vorgang stoppen** lässt ausstehende Aktionen bestehen, ohne den laufenden Vorgang zu unterbrechen.

Der lokale Vorgangsverlauf enthält bis zu 100 Einträge mit Zeit, Ziel, Aktion und Ergebnis. Eine Suche sowie Filter für erfolgreiche und fehlgeschlagene Vorgänge erleichtern die Diagnose.

## Handbuch und Einstellungen

Über **Handbuch & Hilfe** in der linken Navigation steht ein integriertes Offline-Handbuch mit 31 Kapiteln in deutscher und englischer Sprache zur Verfügung. Es enthält Funktionsbeschreibungen, Bedienhinweise, Sicherheitsinformationen, Fehlerbehebung und acht ausführliche BIC-Kapitel.

Die Einstellungen verwalten unter anderem das Schließverhalten: Das Hauptfenster kann beim Schließen vollständig beendet oder in den Infobereich minimiert werden. Laufende Vorgänge können das Beenden vorübergehend sperren. Sprache, Fensterpositionen und Fenstergrößen werden lokal gespeichert.

### Kostenlose Privatlizenz

Der Lizenzmanager befindet sich unter Verwaltung & Hilfe. Nach sieben Testtagen bleiben Übersicht, Aktualisierung und Lizenzmanager verfügbar. Vorname, Nachname, E-Mail und Hardware-ID werden in einer .bicreq-Anfrage erfasst. Die Datei ist einem EML-Entwurf angehängt; diesen selbst prüfen und versenden. Bei fehlender EML-Unterstützung manuell anhängen. Die signierte .biclic importieren und lokal aktivieren. Kundenversionen enthalten den öffentlichen Prüfschlüssel. Deaktivierung ist lokal, kein zentraler Offline-Widerruf. Anfrage und Lizenz enthalten unverschlüsselte personenbezogene Daten.

## Systemanforderungen

| Komponente | Voraussetzung |
| --- | --- |
| Betriebssystem | Windows; native Teilfunktionen für Linux und macOS sind implementiert. Beachte die tatsächlich bereitgestellten Release-Pakete. |
| Laufzeit | .NET 10 Runtime (für den frameworkabhängigen Windows-x64-Single-File-Installer erforderlich) |
| Berechtigungen | Administrator- oder Root-Freigabe für erforderliche Datenträgeroperationen |
| Speicher | Ausreichend freier Platz für Downloads, Images, Sicherungen und temporäre Dateien |
| Zusätzliche Werkzeuge | Je nach Betriebssystem und Funktion native Speicher- oder Dateisystemwerkzeuge sowie gegebenenfalls Entpackprogramme |

BIC und die obere Schnellformatierung sind derzeit Windows-spezifisch. Die Implementierung nativer Linux- und macOS-Funktionen ist keine Zusicherung, dass für diese Plattformen bereits fertige, getestete Installationspakete veröffentlicht wurden.

## Technische Grundlage

BlackIce Core wurde als native Desktop-Anwendung mit **C# und .NET 10** entwickelt. Die Benutzeroberfläche basiert auf **Avalonia UI 12**, dem Fluent-Theme und der Schriftfamilie Inter.

Die Anwendung kombiniert eine grafische Präsentationsschicht mit getrennten Diensten für Datenträgerinventarisierung, Speicheroperationen, Image-Transfer, BIC-Sicherung und lokale Einstellungen. Unter Windows werden native Speicherwerkzeuge und PowerShell-basierte Schnittstellen verwendet. Linux verwendet unter anderem `lsblk` und GNU Parted; macOS verwendet `diskutil`. Die Verfügbarkeit der Werkzeuge bestimmt die unterstützten Funktionen.

SHA-256 wird für ausgewählte Integritätsprüfungen eingesetzt. Zielidentitätsprüfungen, Operationssperren und Bestätigungen sollen unbeabsichtigte oder konkurrierende Änderungen verhindern. BlackIce Core ist **Closed Source**. Der Quellcode wird nicht öffentlich zur Verfügung gestellt.

## Fehlerbehebung

| Problem | Empfohlene Prüfung |
| --- | --- |
| Laufwerk fehlt | Inventarmeldung prüfen und Übersicht aktualisieren |
| Aktion nicht verfügbar | Zielauswahl, Schutzstatus, Betriebssystem und angezeigte Begründung prüfen |
| Zugriff verweigert | Erforderliche Berechtigungen und laufende Vorgänge prüfen |
| BIC-E/A-Fehler | Verarbeitungsschritt, Byteposition und Fehlercode dokumentieren; Quelle, Anschluss und Sicherungsziel prüfen. Fehlgeschlagene Sicherung nicht als gültig behandeln. |
| BIC- oder SHA-256-Fehler | Archiv nicht als verifiziert verwenden; unabhängige Sicherung prüfen |
| Zielgröße stimmt nicht | Image-Umfang, tatsächliche Kapazität in Byte und Zielkompatibilität prüfen; kleinere Ziele werden bei vollständigen Datenträgerabbildern nicht unterstützt |
| ZIP-Erstellung fehlgeschlagen | Freien Speicher und gegebenenfalls den gemeldeten Original-BIC-Pfad prüfen |
| Programm startet nicht | Release-Hinweise zur Laufzeit beachten und Programmversion sowie Fehlermeldung dokumentieren |

Fehler können über die [GitHub Issues](../../issues) gemeldet werden, sofern der Bereich aktiviert ist. Hilfreich sind Programmversion, Betriebssystem, betroffene Funktion, genaue Fehlermeldung und reproduzierbare Beobachtungen. Bitte keine privaten Dateien, Rohsektordaten, vertraulichen Pfade oder Seriennummern öffentlich posten.

## Sicherheit und Datenschutz

Start-, System-, EFI-, Wiederherstellungs- und schreibgeschützte Bereiche unterliegen besonderen Schutzprüfungen. Ein Warnhinweis ist keine Freigabe, diese Prüfungen zu umgehen. Die Anwendung prüft bei unterstützten Schreibvorgängen das Ziel erneut. Kein Schutzmechanismus kann sämtliche Ursachen von Datenverlust ausschließen.

Einstellungen und Vorgangsverlauf werden lokal gespeichert. Unter Windows befinden sie sich im Benutzerprofil unter `%LOCALAPPDATA%/BlackIceCore`. Image-Downloads greifen auf externe Anbieter zu. BIC-Archive und Informationsdateien können sensible Daten enthalten; sie müssen entsprechend geschützt aufbewahrt werden.

## Lizenz und Nutzungsbedingungen

Die vollständigen [proprietären Lizenzbedingungen](LICENSE) stehen auf Deutsch und Englisch zur Verfügung.

**Copyright © 2026 Malte Speck. Alle Rechte vorbehalten.**

BlackIce Core ist proprietäre Software. Die Bereitstellung einer Programmversion auf GitHub macht die Software nicht zu Open Source und räumt keine Rechte am Quellcode ein.

Die Nutzung der vom Urheber bereitgestellten Programmversion ist ausschließlich für persönliche, private und nichtkommerzielle Zwecke gestattet. Eine Weitergabe des offiziellen GitHub-Links ist zulässig. Geschäftliche, gewerbliche oder institutionelle Nutzung sowie Verkauf, Vermietung, Weiterverbreitung der Programmdateien und Veröffentlichung veränderter Fassungen bedürfen der vorherigen ausdrücklichen Zustimmung des Urhebers. Zwingende gesetzliche Rechte bleiben unberührt.

Der Quellcode ist nicht öffentlich verfügbar. Für eingebundene Drittanbieterkomponenten gelten deren jeweilige Lizenzbedingungen unabhängig von diesen Nutzungsbedingungen. Der Installer enthält Drittanbieterhinweise im Ordner ThirdPartyNotices. Diese gelten auch für gebündelte Abhängigkeiten und werden nicht durch die eigene Anwendungslizenz ersetzt.

Die Software wird ohne Zusicherung einer bestimmten Eignung, Fehlerfreiheit oder ununterbrochenen Verfügbarkeit bereitgestellt. **Die Benutzung erfolgt auf eigene Gefahr.** Gesetzlich zwingende Gewährleistungs- und Haftungsansprüche bleiben unberührt.

---

**BlackIce Core** · Datenträgerverwaltung · BlackIce Media · BIC Images

© 2026 Malte Speck
