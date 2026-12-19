# AetherHub 1.5.0

![AetherHub](icon.png)

Eine gemeinsame Startseite für installierte Dalamud-Plugins, Favoriten und Aktionen. Deutsch und Englisch. **Zielversion ist Dalamud API 15.** Build und Logiktests sind lokal geprüft. Das Verhalten in FFXIV und die Anbindungen an laufende Plugins sind noch nicht im Spiel bestätigt.

## Installation und Update

1. Deaktiviere eine eventuell vorhandene lokale Entwicklerversion. Sichere vor dem Update bei Bedarf dein Profil unter System.
2. Füge unter Experimental → Custom Plugin Repositories die folgende Adresse einmal hinzu und speichere sie.

   `https://raw.githubusercontent.com/rappersupper-eng/AetherHub/main/repo.json`

3. Öffne `/xlplugins`, suche AetherHub und installiere oder aktualisiere das Plugin. Unter `/ahub` → System siehst du die Version 1.5.0.

## Neu in 1.5.0

### Startseite in 1.5.0

- Abhängig von Fensterbreite und Schriftgröße stehen bis zu fünf Favoriten in einer Reihe. Bei sechs Favoriten und Platz für fünf erscheinen zwei Dreierreihen.
- Kacheln zeigen bis zu zwei Textzeilen. Mit der Maus über einer Kachel siehst du den ganzen Namen und den Ladestatus.
- Bei fehlenden Original-Icons zeigen ausgewählte Plugins ein passendes Symbol. Andere verwenden weiterhin Kürzel.
- Die Suche lässt sich über das Kreuz leeren. Schnellaktionen stehen bei genügend Platz zu zweit nebeneinander.
- Prüfe im Spiel auch die Reihenfolge per Drag-and-drop, Rechtsklick, Designauswahl und UI-Skalierung.

### Oberfläche aus 1.4.0

- Start, Plugins und Aktionen sind über die obere Leiste erreichbar. Das Zahnrad öffnet die Einstellungen.
- Kacheln zeigen den Ladestatus. Der Stern markiert Favoriten.
- Die Direktsteuerung gruppiert die verfügbaren Funktionen. Bei Auto FATE Grind stehen Start, Pause und Stopp oben. Für eine begrenzte Runde trägst du die gewünschte Anzahl ein und klickst auf „Mit Limit starten“.
- Die Button-Reihen passen sich der Fensterbreite an. Prüfe im Spiel auch deine UI-Skalierung und die Bestätigungsdialoge.

### Enthaltene Optimierungen aus der Testfassung 1.3.1

- Die Startseite verwendet die letzte Ansicht und die Reihenfolge erneut. Suche, Sprachwechsel, gespeicherte Änderungen und die Aktualisierung der Plugin-Liste lösen bei Bedarf einen Neuaufbau aus.
- Die Steuerungsseite sortiert nur passende Befehle. Bei unveränderter Befehlshilfe und Verfügbarkeit bleiben die erzeugten Buttons erhalten. Statuswerte werden weiter aktualisiert.
- Zugeordnete Aktionen und Gruppen zeigen fehlende Plugins früher an. Unmittelbar vor Ausführung wird die aktuelle Liste erneut geprüft.
- Der Import erkennt doppelte Gruppenschritte, ungültige Profile und Selbstaufrufe. Die Befehlserkennung behandelt gemischte Alternativen vorsichtiger.

### Messung zur Version 1.3.1

.NET 10 Release, DOTNET_TieredCompilation=0. Je drei getrennte Durchläufe pro Version, Median aus je sieben Messreihen nach Aufwärmen. Zeiten je vollständigem Durchlauf der jeweiligen Aufgabe. Die Werte hängen vom Rechner ab. Kein FPS- oder Ingame-Test.

| Aufgabe | 1.3.0 | 1.3.1 | Allokation vorher / nachher |
|---|---:|---:|---:|
| 512 Aktionen sortieren, Index neu aufgebaut | 564,59 µs | 89,88 µs | 12.688 / 27.432 B |
| 512 Aktionen sortieren, Index wiederverwendet | 564,59 µs | 57,94 µs | 12.688 / 12.688 B |
| Suche in 63 Plugins und 512 Aktionen | 99,73 µs | 20,46 µs | 149.888 / 0 B |
| 512 Befehle gegen eine simulierte Registrierung prüfen | 105,27 µs | 24,66 µs | 77.744 / 20.480 B |

Der zusätzliche Speicher beim ersten Sortieren wird für den wiederverwendbaren Index benötigt. Die Messungen umfassen keine Grafik, Netzwerkanfragen oder externe Plugins. Den aktuellen Stand misst `dotnet run --project Tests -c Release -- --bench`. Für den alten Stand die Datei Tests/Benchmarks.cs ohne die beiden Zeilen zu OrderIndex und indexed512 übernehmen und den gleichen Aufruf in Tests/Program.cs ergänzen.

### Offene Prüfung im Spiel

1. Mit /ahub den Suchtext ändern, löschen und ein Profil wechseln. Die Ansicht soll unmittelbar die passenden Favoriten und Aktionen zeigen.
2. Reihenfolge verschieben, im Dock prüfen und Fenster erneut öffnen.
3. Ein verknüpftes Plugin temporär entladen. Nach der Aktualisierung sollen dessen Aktionen gesperrt sein. Nach erneutem Laden sollen sie wieder verfügbar sein.
4. Steuerungsseite bei aktiver IPC offen lassen. Statuswechsel und Befehlsänderungen kontrollieren.

## Neu in 1.3.0

- **FF Logs Viewer** bietet Gruppendaten, Ziel und Charaktersuche. **Item Vendor Location** sucht nach Gegenstandsnamen. **ICE** bietet Start, Stopp und Missionen nach ID. **CBT** verwendet die Tweak-ID.
- **Submarine Tracker Sync** bietet unter anderem Lager, Abrechnungen, Teamnotiz, Overlay und Reisestopp. Welche Schaltflächen erscheinen, hängt von den tatsächlich registrierten Befehlen ab.
- **Belegen** öffnet den Editor für eine benannte Aktion, wenn die Hilfe eines Plugins keine eindeutige Steuerung liefert. Wähle einen unterstützten Befehl und ergänze die Argumente. Erst nach dem Speichern kann AetherHub die Aktion ausführen. Eine Vorlage garantiert keine Unterstützung durch das Zielplugin.
- **ezFauxHollows** und **ezMiniCactpot** zeigen, ob das Spielfeld sichtbar ist. **vfallguy** erkennt das Eventgebiet. Die Anzeigen beschreiben den Spielkontext. **MappingTheRealm** meldet bei verfügbarer IPC eine aktive Route.
- **Plugin temporär laden oder entladen** ändert nach Bestätigung den Zustand des gesamten Plugins für die Sitzung. Die Änderung endet bei Neustart oder einer Änderung im Installer. Dalamud verlangt dafür genau eine Sammlung. Bei Problemen öffnet **In Dalamud verwalten** die gefilterte Pluginliste.

## Direktsteuerung seit 1.2.0

Öffne eine Plugin-Kachel. Unter **Direktsteuerung** erscheinen die verfügbaren Funktionen. Mit **+ Ins Dock** und anschließendem Klick auf eine Funktion oder per Rechtsklick bereitest du einen Dock-Eintrag vor. Speichere ihn im Aktionseditor. Die Befehlsdetails sind beim Öffnen ausgeblendet.

- **Auto FATE Grind** bietet Start, Pause, Stopp, Stopp nach dem aktuellen FATE, Statistik und Einstellungen, wenn `/afg` registriert ist. Trage für einen begrenzten Lauf eine positive ganze Zahl ein und wähle **Mit Limit starten**. Bestätige den angezeigten Befehl.
- **GatherBuddy** und **GatherBuddy Reborn** bieten unter anderem Alarme und Angeltimer. **Splatoon** benötigt einen Vorlagennamen. **Party Icons** kann die Rollenzuweisungen zurücksetzen.
- Die Oberfläche kombiniert feste Zuordnungen mit erkannten Funktionen aus der Befehlshilfe. Die automatische Erkennung versteht nur bestimmte Formate und kann unvollständig sein. Prüfe vor dem Bestätigen den Befehl. Die Registrierung eines Hauptbefehls garantiert keine bestimmte Unterfunktion.
- Unter **Verwaltung und Details → Befehlsdetails** kannst du weitere erkannte Befehle mit optionalen Argumenten ausführen oder als Aktion speichern. Plugins ohne geeignete Befehle oder IPC bieten je nach Ausstattung nur ihr Fenster und die Einstellungen an.

## Steuerungsseiten seit 1.1.0

Klicke auf eine Kachel oder den Namen in der Liste. Mit **+ Ins Dock** übernimmst du eine Funktion in den Editor. Dort kannst du die Aktion benennen, eine Bestätigung verlangen und sie im Dock anheften.

Die automatische Zuordnung sichtbarer Befehle vergleicht den Assemblynamen der Handler mit dem internen Plugin-Namen. Bei gemeinsam genutzten Bibliotheken kann sie unvollständig sein. Prüfe bei eigenen Aktionen die Zuordnung und die Argumente. Der Editor listet auch Befehle anderer Plugins. Beim Ausführen prüft AetherHub den Ladestatus des verknüpften Plugins und die Registrierung des Befehls. Eine Übergabe bestätigt keine Wirkung im Spiel.

## Schnellzugriff

| Bedienung | Ergebnis |
| --- | --- |
| Suche | Plugins und gespeicherte Aktionen finden |
| Linksklick auf eine Kachel | Steuerungsseite öffnen |
| Rechtsklick auf ein Plugin | Fenster, verfügbare Funktionen und Favoriten |
| Rechtsklick auf eine Direktfunktion | Aktion im Editor vorbereiten, dann benennen und speichern |
| Ziehen bei leerer Suche | Reihenfolge ändern |
| Zahnrad → Auswahl oben | Design, Aktionen, Profile, Kategorien, Gruppen oder System öffnen |
| /ahub profil Raid | Zum vorhandenen Profil Raid wechseln |
| /ahub rad | Radialmenü mit Dock-Einträgen öffnen, mit Esc schließen |

## Neue Funktionen seit 0.7

### Plugin-Funktionen und Status

- **Penumbra** zeigt beim Öffnen des Kontextmenüs den Mod-Status und die wirksame Collection an, soweit abrufbar. Du kannst dein Charaktermodell neu laden, eine persönliche Collection zuweisen oder im Untermenü Mods zuerst eine Collection und dann eine Mod auswählen. Die Suche zeigt bis zu 100 Treffer. Mod-Änderungen gelten für die gesamte gewählte Collection und können mehrere Charaktere betreffen. Sie erfordern eine Bestätigung.
- **Glamourer** bietet Designwahl, Zurücksetzen des eigenen Aussehens, Ein- und Ausblenden der Designleiste sowie den abrufbaren Auto-Reload-Status.
- **DelvUI** unterstützt HUD anzeigen, HUD ausblenden und den Profilwechsel über `/delvui`. **Simple Tweaks** verwendet `/tweaks enable` und `/tweaks disable` mit der eingegebenen Tweak-ID. Beide Anbindungen setzen die entsprechenden Befehle voraus. Eine Übergabe bestätigt keine Zustandsänderung.
- Die Empfänger sind optional. **System** zeigt erkannte Schnittstellen und Probleme mit gespeicherten Aktionen. Der Strich beim Status bedeutet unbekannt. Die Anzeigen werden beim erneuten Öffnen aktualisiert.
- Für andere Plugins kannst du registrierte Slash-Befehle auswählen und selbst Argumente ergänzen. Speichere nur Befehle, deren Wirkung du kennst.

### Radialmenü, Gruppen und Dock

- **Design** steuert die Ausrichtung, Symbolgröße und das automatische Einklappen des Docks. Bei geschlossenem Hauptfenster bleiben Griff und AH-Schaltfläche sichtbar. Bewege die Maus darüber, um das Dock zu öffnen. Die Leiste lässt sich am Griff verschieben. Im Radialmenü erscheinen maximal acht Einträge pro Seite.
- **Tastenkürzel** unter Design verbinden Strg + Umschalt + F1 bis F12 mit AetherHub, dem Radialmenü oder einer gespeicherten Aktion. Standardmäßig ist nichts belegt. Kürzel werden nicht für das Spiel gesperrt. Wähle freie Kombinationen.
- **Gruppen** fasst zwei bis zwölf verschiedene gespeicherte Einzelaktionen in der Reihenfolge deiner Auswahl zusammen. Die Gruppe erscheint danach unter Aktionen. Vor Ausführung prüft AetherHub die Verfügbarkeit und zeigt die Schritte zur Bestätigung. Sie werden direkt nacheinander übergeben. Erkennbare Fehler stoppen die weiteren Schritte. Bereits ausgeführte Änderungen bleiben bestehen. Auf asynchrone Ergebnisse anderer Plugins wird nicht gewartet.
- **Online-Icons** sind optional. AetherHub lädt passende öffentliche PNGs von raw.githubusercontent.com. Sonst bleiben Namenskürzel sichtbar.

### Profile und Sicherungen

- Unter **Profile** ein Profil leer oder als Kopie anlegen. Über das Auswahlfeld auf der Startseite wechseln. Ein Wechsel löst keine Plugin-Aktionen aus. Sprache und Freigabe für Online-Icons gelten global.
- Unter **System → Profil kopieren** wird das aktive Profil einschließlich seiner Befehle als JSON in die Zwischenablage gelegt. Keine Geheimnisse in Aktionen speichern. Für den Import einen neuen Namen eingeben und **Aus Zwischenablage importieren** wählen. Die Kopie bleibt zunächst inaktiv, hat keine Tastenbelegungen und verlangt eine Bestätigung für ihre Aktionen. Vor der ersten Verwendung alle Befehle prüfen.
- **System → Sicherung schreiben** speichert alle Profile in der angezeigten Datei `profiles-backup.json`. Die vorherige Sicherung erhält den Zusatz `.previous`. **Wiederherstellen** ersetzt nach Bestätigung alle Profile aus dieser lokalen Datei. Der vorherige Zustand bleibt in `profiles-before-restore.json` erhalten. Nur eigene vertrauenswürdige Sicherungen verwenden. Andere Plugins und deren Einstellungen werden nicht gesichert.

## English quick start

Open `/ahub`, click the gear and select **Language · English**. Right-click a plugin for available functions. Use **Appearance** for dock controls and hotkeys. Use `/ahub wheel` to open the action wheel and `/ahub profile Name` to switch profiles. **Groups** runs selected actions in order after confirmation. **System** shows availability, clipboard transfer and local backup controls. Imported profiles have no assigned hotkeys. Review the commands before use. Backups contain all profiles and their commands. Restoring replaces the current profiles.

## Build und Tests

Entpacke AetherHub-1.5.0-Source.zip. Für den Build werden das .NET 10 SDK und Referenzen von Dalamud API 15 benötigt. Bei Bedarf DALAMUD_HOME auf den Ordner mit Dalamud.dll setzen.

    dotnet build AetherHub/AetherHub.csproj -c Release -p:RestoreLockedMode=true
    dotnet run --project Tests/Tests.csproj

Das Plugin liegt in AetherHub/bin/Release. Die Tests laufen ohne Spiel und verwenden simulierte Antworten für externe Plugin-Funktionen. Der Quellcode für die Schnittstellen ist bei [Penumbra.Api](https://github.com/Ottermandias/Penumbra.Api), [Glamourer.Api](https://github.com/Ottermandias/Glamourer.Api), [Simple Tweaks](https://github.com/Caraxi/SimpleTweaksPlugin) und [DelvUI](https://github.com/DelvUI/DelvUI) einsehbar.
