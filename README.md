# AetherHub 2.9.0

![AetherHub](icon.png)

Eine gemeinsame Startseite für installierte Dalamud-Plugins, Favoriten und Aktionen. Deutsch und Englisch. **Zielversion ist Dalamud API 15.** Build und Logiktests sind lokal geprüft. Das Verhalten in FFXIV und die Anbindungen an laufende Plugins sind noch nicht im Spiel bestätigt.

## Installation und Update

**Vor dem Update von 1.7** sichere deine Profile unter **System** und bewahre die Datei separat auf. Ältere Versionen kennen die neuen Menü- und Leistenoptionen nicht. Deaktiviere eine eventuell parallel installierte Entwicklerversion.

Falls AetherHub schon über das Repository installiert ist, aktualisiere das Plugin im Dalamud-Installer. Für eine Neuinstallation füge diese Adresse in den Dalamud-Einstellungen unter den benutzerdefinierten Plugin-Repositories hinzu, aktiviere den Eintrag und installiere anschließend AetherHub.

`https://raw.githubusercontent.com/rappersupper-eng/AetherHub/main/repo.json`

Seit 1.7 kamen unter anderem zusätzliche Spielleisten, verschachtelte Menüs, die Plugin-Diagnose und automatische Sicherungen hinzu. Prüfe nach dem Update zuerst mit `/ahub diag` die verfügbaren Anbindungen und kontrolliere unter `/ahub jobs` deine Jobbefehle.

### Neu in 2.9.0

Beim ersten Öffnen der Startseite mit `/ahub` erscheint einmalig der Einrichtungsassistent. Mit `/ahub setup` kannst du ihn jederzeit erneut aufrufen. **Überspringen** lässt dein Menü unverändert.

1. Wähle **Plugins**, **Quests und FATEs**, **Handwerk und Sammeln** oder **Kampf**. Bis zu acht passende geladene Plugins sind vorausgewählt, Favoriten und zuletzt verwendete zuerst. Mit **Neu erkennen** aktualisierst du die Liste.
2. Prüfe die **Vorschau** im aktuellen Profil. Gleiche Einträge im Zielordner bleiben erhalten. Wähle bei Bedarf Schnellaktionen und aktiviere **Spielmenü anzeigen**, um die Leiste einzublenden.
3. **Übernehmen** ergänzt die Auswahl, ohne Befehle auszuführen. Jede neue Schnellaktion verlangt bei der Ausführung eine Bestätigung. Vorschläge setzen einen zugeordneten Hauptbefehl voraus. Einzelne Unterbefehle können je nach Plugin-Version abweichen.

Der Standardmodus hält technische Details eingeklappt. Der Expertenmodus zeigt die Befehlsauswahl direkt und schaltet die Plugin-Verwaltung frei. Der Modus gilt profilübergreifend.

### Neu in 2.8.0

**Diagnose öffnen**. Gib `/ahub diag` ein oder wähle unter **System** die Diagnose. Das Fenster zeigt eine Momentaufnahme der geladenen und deaktivierten Plugins. Wähle **Nur Hinweise**, um fehlende Befehle, unklare Zuordnungen, nicht registrierte IPC-Schnittstellen und defekte Verweise des aktuellen Profils zu finden. Nach einem Profilwechsel oder Plugin-Update wähle **Neu prüfen**. Ein Hinweis kann auch eine optionale Funktion betreffen. Die Diagnose führt keine Pluginbefehle aus und prüft keine Unterbefehle durch Ausprobieren.

**Automatische Sicherungen**. Die Option ist unter **System** standardmäßig aktiv. AetherHub sichert nach dem Start und nach Änderungen alle Profile lokal unter `AutoBackups` im Plugin-Konfigurationsordner. Die Dateien enthalten auch Befehle und persönliche Hinweise. Die erste Sicherung ist nach fünf Sekunden vorgesehen. Weitere Änderungen werden gebündelt, im laufenden Betrieb höchstens einmal pro Minute gespeichert und beim regulären Entladen abschließend geschrieben. AetherHub prüft den Inhalt vor der Übernahme, überspringt identische Folgestände und behält die zehn neuesten automatischen Dateien. Globale Einstellungen wie Sprache, Online-Icons und die Sicherungsoption selbst gehören nicht zum Profilarchiv.

**Wiederherstellen**. Wähle unter **System → Stand** einen automatischen Stand mit UTC-Zeitstempel, die manuelle Sicherung, ihre Vorgängerversion oder den Stand vor der letzten Wiederherstellung. **Profile ersetzen** überschreibt nach Bestätigung alle Profile einschließlich Tastenkürzeln und Jobregeln. Vorher wird der aktuelle Stand in `profiles-before-restore.json` gesichert. Das Abschalten der automatischen Sicherung löscht vorhandene Dateien nicht.

**Kompatibilität und Tests**. Der Testdatensatz `Tests/profile-27.json` wurde mit dem Code aus 2.7 erstellt. Er enthält zwei Testprofile. Die Prüfung umfasst das Wiedereinlesen und erneute Schreiben einschließlich Jobfiltern, Beschriftungen, Tasten und Not-Stopp-Auswahl. `Plugincheck.md` zeigt die statische Zuordnung für alle 63 Plugin-Namen aus den Screenshots. Mit `dotnet run --project Tests -c Release -- --audit` kannst du die Übersicht erneut erzeugen.

**Lokaler Leistungsvergleich**. Die Gültigkeitsprüfung von 256 Menüeinträgen benötigte in 2.7 im Median 77,65 µs und in 2.8 21,27 µs. Die Speicherzuweisungen pro Durchlauf sanken von 57.640 auf 8.488 Byte. Gemessen wurden drei abwechselnde Release-Durchläufe je Version mit deaktivierter mehrstufiger Kompilierung und je sieben Messreihen. Diese Messung umfasst weder Grafik noch laufende Plugins.

**Prüfung im Spiel**. Prüfe in FFXIV die Diagnose nach einem Plugin-Neustart, sichere ein Testprofil und stelle es nach einer Änderung wieder her. Prüfe die Spielleisten und Jobwechsel zunächst ohne aktivierte Befehle. Teste danach die ausgewählten Plugin-Funktionen einzeln. 

### Neu in 2.7.0

**Startseite**. Oben siehst du die Zahl geladener Plugins und den Schalterzustand des Spielmenüs. Bei genügend Platz siehst du auch die Jobregeln. Klicke einen Bereich an, um die zugehörige Ansicht zu öffnen. Die Suche blendet diese Übersicht aus und zeigt die Treffer. Die dunkle Oberfläche verwendet die gewählte Akzentfarbe.

**Plugin-Karten**. Breite Karten zeigen Symbol, Name und Status nebeneinander. Schmale Karten zeigen den Status als Punkt. Bewege den Zeiger auf die Karte für den vollständigen Namen und Status. Die Farben haben dieselbe Bedeutung wie im Spielmenü. Die Anzeige „Geladen“ sagt nichts darüber aus, ob eine bestimmte Funktion läuft. Die Statusdaten werden für eine halbe Sekunde zwischengespeichert.

**Kurztexte und Hinweise**. Öffne `/ahub editor` und wähle unter **Buttons** einen Eintrag. Der **Name** bezeichnet den Eintrag im Editor. Der optionale **Kurztext** erscheint auf dem Button, etwa „TP“ für Teleport. Bei kleinen Buttons oder großer Schrift bleibt er im Tooltip lesbar. Das Feld **Hinweis** ergänzt die Bedienhinweise um einen persönlichen Text. Wähle **Speichern** und prüfe das Ergebnis unter **Layout → Buttonvorschau**. Eine vollständige Profilsicherung und interne Leistenkopien enthalten die Hinweise. Beim Teilen über **Vorlagen** werden die Hinweise ausgelassen, Namen und Kurztexte werden geteilt. Verwende für die Übernahme neuer Leisten über die Zwischenablage auf beiden Seiten 2.7.

**FFXIV-Symbole**. Öffne die Symbolauswahl und filtere nach Menü, Aktionen oder bereits verwendeten Spielsymbolen im aktiven Profil. Suche nach Name oder ID. Beim Überfahren zeigt ein Tooltip Name und ID. Die Ansicht lädt nur die sichtbaren Symbole.

**Hover-Effekte**. Unter **Zahnrad → Design → Sanfte Hover-Effekte** kannst du die Animation für Karten und Schnellaktionen ausschalten. Die Hervorhebung erfolgt dann sofort.

**Im Spiel prüfen**. Vergleiche die Darstellung bei breitem und schmalem Fenster. Prüfe lange Plugin-Namen, Symbole, die Reaktion auf Rechts- und Mittelklick sowie die Statusanzeige mit einem laufenden Plugin. Die Logiktests prüfen Daten und Größenberechnungen. Die Darstellung in Dalamud wurde noch nicht im laufenden Spiel geprüft.

### Neu in 2.6.0

**Spielleisten bearbeiten**. Öffne `/ahub editor` und schalte **Direkt bearbeiten** ein. Das Spielmenü wird bei Bedarf eingeblendet. Job-, Aktivitäts- und Kampffilter gelten weiter. Ein Klick öffnet den Button im Editor. Die Spielleiste führt dabei keine Buttonbefehle aus. Ziehe einen Button zum Sortieren oder halte Alt beim Ziehen, um die gesamte Hauptleiste oder eine eigenständige Leiste zu positionieren. Mit Rechtsklick öffnest du einen Ordner. Esc, Schließen des Fensters oder Verlassen des Spielmenü-Tabs beendet den Modus. Unter **Layout** kannst du auch die Symbole in der Buttonvorschau anklicken. Speichere oder verwirf Entwürfe vor dem Verschieben.

**Plugins hinzufügen**. Schalte die Spielleiste mit `/ahub menu` ein, falls sie ausgeblendet ist. Öffne **Plugins**. Ziehe einen Namen aus der Liste oder eine Kachel auf eine sichtbare Leiste. Die Linie zeigt die Einfügestelle. Die Ordnermitte legt den Button ins Untermenü, das Plus nimmt ihn auf einer leeren Leiste an. Ein neuer Button öffnet die Plugin-Steuerung. Um eine einzelne Funktion auszuführen, bearbeite den Button und wähle den passenden Typ.

**Leisten kopieren**. Wähle unter **Layout** die Hauptleiste oder eine eigenständige Leiste. **Leiste kopieren** speichert eine interne Kopie. **Als neue Leiste einfügen** erzeugt im selben Profil eine versetzte, eigenständige Leiste mit Untermenüs, Farben, Maustasten und Filtern. Gespeicherte Aktionen bleiben verknüpft. Tastenkürzel und automatische Ordnerzuweisungen bleiben beim Original. Bei der Hauptleiste werden bereits abgetrennte Leisten ausgelassen. Wenn der neue übergeordnete Ordner die Grenze von vier Ordnerebenen überschreiten würde oder mehr als 256 Einträge entstünden, wird die Kopie vollständig abgelehnt.

**Rückgängig und Wiederholen**. Bis zu 30 gespeicherte Menüänderungen bleiben in der Sitzung verfügbar. Ein neuer Bearbeitungsschritt verwirft den Wiederholen-Verlauf. Profilwechsel und Neuladen löschen Verlauf und interne Kopie. Offene Entwürfe müssen zuerst gespeichert oder verworfen werden. Bei einem Konflikt mit einer neu belegten Taste bleibt der aktuelle Stand erhalten. Änderungen an Jobbefehlen und Not-Stopp-Zielen bleiben bestehen. Bereits ausgeführte Spiel- und Pluginbefehle können nicht zurückgenommen werden.

**Test im Spiel**. Verschiebe zunächst eine Leiste mit Alt und überprüfe Rückgängig und Wiederholen. Ziehe ein Plugin auf eine leere Leiste. Prüfe, dass ein Klick im Bearbeitungsmodus nur den Editor öffnet. Teste danach das Kopieren und Löschen einer Leiste im Testprofil. Die automatisierten Tests decken die Menülogik ab. Mauseingaben und Darstellung in FFXIV sind noch zu prüfen.

### Neu in 2.5.0

**Sichere deine Profile vor dem Test.** Version 2.4 und ältere Versionen kennen die neuen Buttontypen nicht. Beim Zurückwechseln kann das Menü zurückgesetzt werden.

**Auto FATE Grind**. Öffne `/ahub editor` und gehe zu **Buttons → + Neuer Button → Typ → Start / Stopp**. Wähle **Auto FATE Grind** als Ziel, speichere und schalte **Spielmenü anzeigen** ein. Linksklick sendet `/afg start`, Rechtsklick `/afg stop`. Umschalt + Rechtsklick öffnet den Editor. Bestehende Buttons bleiben unverändert. Die neuen Steuerelemente reagieren direkt ohne Rückfrage.

| Ziel | Linksklick | Rechtsklick |
|---|---|---|
| Auto FATE Grind, Questionable, Ice's Cosmic Exploration | Start | Stopp |
| AutoHook, AutoRetainer | Einschalten | Ausschalten |
| Rotation Solver Reborn | Automatik | Aus |
| TextAdvance | Nach gemeldetem Status ein- oder ausschalten | Ausschalten |
| Artisan | Laufende Liste pausieren oder pausierte Liste fortsetzen | Liste pausieren |

**Status**. Grün steht für eine gemeldete Aktivität, Violett für pausiert oder unterdrückt. Blau bedeutet geladen oder Status unbekannt, Grau inaktiv und Rot nicht verfügbar. Der Tooltip beschreibt die abgefragte Funktion. Bei Auto FATE Grind liegt keine Statusabfrage vor. Bei AutoRetainer bezieht sich die Anzeige auf Multi-Modus und Unterdrückung. Für TextAdvance und Artisan prüft AetherHub den Status vor jedem Umschalten erneut. Ohne eindeutige Rückmeldung bleibt der Linksklick dort ohne Wirkung. Ein Rechtsklick fordert weiterhin Ausschalten oder Pausieren an.

**Not-Stopp**. Lege unter **Layout → Not-Stopp** pro Profil fest, welche Plugins einbezogen werden. Zusätzlich zu den oben genannten Zielen stehen AutoDuty, Lifestream, vnavmesh, visland und Saucy zur Auswahl, sofern installiert. Starte den Not-Stopp mit `/ahub panic`, **Jetzt stoppen** oder einem Button vom Typ **Not-Stopp**. Die automatischen Jobbefehle werden deaktiviert. Ohne Auswahl endet die Wirkung hier. Artisan wird nur pausiert. Das Ergebnis meldet die Übergabe pro Plugin. Prüfe im Spiel, ob das Ziel tatsächlich aufgehört hat. Beim externen Profilimport wird die Auswahl geleert. `/ahub stop` bleibt auf AetherHubs Jobbefehle beschränkt.

**Aktivitätsfilter**. Wähle unter **Layout** eine Leiste und markiere Kampf, Handwerk oder Sammeln einschließlich Angeln. Eine der gewählten Aktivitäten genügt. Ohne Auswahl gilt der Filter immer als erfüllt. Die Jobauswahl und der globale Schalter **Im Kampf ausblenden** gelten zusätzlich. Um die Buttons auch außerhalb der Aktivität zu erreichen, lege sie auf eine ungefilterte Leiste.

**Prüfung im Spiel**. Teste zunächst eine einzelne Funktion, vergleiche Status und Tooltip mit dem Plugin und prüfe den Rechtsklick. Wähle anschließend nur dieses Plugin für den Not-Stopp aus und kontrolliere das Ergebnis. Die lokalen Tests prüfen Befehlsauswahl, Filter, Fehlerbehandlung und Profilübernahme. Sie ersetzen keinen Test mit den installierten Pluginversionen.

### Neu in 2.4.0

**Vor dem Test die Profile sichern.** Ältere Versionen können verschachtelte Ordner beim Laden als ungültig behandeln und das Menü zurücksetzen. Bewahre die alte Sicherung für eine Rückkehr auf.

Öffne `/ahub editor` und wähle unter **Layout** die Hauptleiste oder eine eigenständige Leiste aus.

- **Automatisch einklappen**. Unter **Einklappen (s)** sind 1 bis 120 Sekunden möglich. Mit 0 bleibt die Leiste offen. Bewege den Zeiger auf den verbleibenden Griff, um sie wieder zu öffnen. Ein angeheftetes offenes Untermenü hält die Leiste ausgeklappt.
- **Tastenkürzel**. Weise einer Leiste eine freie Kombination aus Strg + Umschalt + F1 bis F12 zu. Ein Druck schaltet **Einblenden** um. Der globale Schalter, Jobfilter und das Ausblenden im Kampf gelten weiterhin. Die Tasten erreichen auch FFXIV. Beim externen Profilimport werden Kürzel zurückgesetzt.
- **Aussehen und Vorschau**. Wähle Hintergrund, Rahmenfarbe und Rahmenbreite von 0 bis 5. 0 entfernt den Rahmen. Die Buttonvorschau zeigt die konfigurierte Reihenfolge mit Symbolen und Farben. Sie löst keine Aktionen aus. Aktive Zustände und Plugin-Status siehst du auf der Spielleiste.
- **Untermenüs**. Wähle unter **Buttons** einen Ordner aus und erstelle darin einen neuen Button vom Typ **Untermenü**. Bis zu vier Ordnerebenen sind möglich. Mit **Nach…** verschiebst du einen Ordner samt Inhalt. Nur Ordner der obersten Ebene lassen sich als eigenständige Leisten abtrennen. Über **Vorlagen** kannst du einen ganzen Zweig exportieren.

Prüfe im Spiel zunächst die Mausbedienung mit einer kurzen Wartezeit und das gewählte Kürzel. Öffne anschließend mehrere Untermenüs am rechten und unteren Bildschirmrand. Teste die Rückkehr zum übergeordneten Ordner sowie den Profilwechsel.

### Neu in 2.3.0

Öffne `/ahub editor` und wähle **Layout**. Aktiviere **Spielmenü anzeigen**, damit die Leisten im Spiel sichtbar sind.

1. Wähle **+ Neue Leiste** oder ein vorhandenes Untermenü wie **Reisen** und aktiviere dort **Eigenständige Leiste**. Der Ordner verschwindet aus der sichtbaren Hauptleiste. Die Buttons bleiben erhalten. Um das Untermenü zurückzuholen, schalte **Eigenständige Leiste** wieder aus. Dabei werden Position und Jobfilter dieser Zusatzleiste zurückgesetzt. Zum vorübergehenden Verstecken genügt **Einblenden**.
2. Mit **Buttons bearbeiten** füllst du die Leiste. Um sie umzubenennen, bearbeite unter **Buttons → Hauptleiste** den Eintrag mit dem Zusatz **Eigene Leiste**.
3. Unter **Layout** kannst du die ausgewählte Leiste in der Vorschau mit der Maus positionieren oder X und Y in Prozent einstellen. Die farbige Fläche markiert die Auswahl. Andere aktivierte Leisten erscheinen unabhängig vom Jobfilter als Orientierung. Wähle **Horizontal** für eine Reihe oder deaktiviere es für eine Spalte. Größe, Abstand und Deckkraft gelten je Leiste. Normale Untermenüs übernehmen die Darstellung der Hauptleiste.
4. Über **Jobs** kannst du mehrere Klassen oder Jobs markieren. Ohne Auswahl gilt **Alle Jobs**. Eine Leiste für Fischer lässt sich so nur beim Angeln einblenden. Der Filter funktioniert auch mit deaktivierten Jobbefehlen. War ein Untermenü einem Job zum automatischen Öffnen zugewiesen, ruht diese Zuweisung, solange es eine eigenständige Leiste ist.

**Sicherung**. Für Positionen und Jobfilter sichere das vollständige Profil. Die Zwischenablage unter Vorlagen überträgt Buttonlisten ohne diese Einstellungen. Alte Profile behalten Seite, Position und Größe der Hauptleiste. Lege vor dem Test eine Sicherung an, da frühere Versionen die neuen Einstellungen beim Speichern verlieren können.

**Im Spiel prüfen**. Platziere Reisen horizontal am unteren Rand und eine zweite Leiste vertikal rechts. Prüfe mit zwei Jobs die Sichtbarkeit. Teste anschließend das Verschieben zwischen Leisten, die Untermenüs am Rand und einen Neustart. Das globale Ausblenden im Kampf gilt für alle Leisten.

### Neu in 2.2.0

- **Sortieren**. Öffne `/ahub editor` und ziehe unter **Buttons** einen gespeicherten Eintrag mit der linken Maustaste an die gewünschte Stelle. Die Linie markiert die Einfügeposition. Auf der Mitte eines Ordners landet der Button in dessen Untermenü. Die Änderung wird sofort gespeichert. Mit Esc während des Ziehens brichst du ab. Über **Nach…** gelangt ein Button auch zurück in die Hauptleiste. Speichere oder verwirf offene Entwürfe vor dem Verschieben.
- **Spielleiste**. Unter **Layout** kannst du **Verschieben im Spielmenü erlauben** einschalten. Ziehe zwischen zwei sichtbaren Leisten oder direkt auf einen Ordner. Über **Nach…** kannst du auch Ordner verschieben.
- **Untermenüs**. Aktiviere unter **Layout** die Option **Untermenü bei Mauszeiger öffnen**. Die Wartezeit ist von 100 bis 1200 ms einstellbar. Voreingestellt sind 350 ms. Nur Ordner öffnen sich beim Verweilen. Du kannst den Zeiger über den Zwischenraum in die zweite Leiste bewegen. Beide Optionen für die Spielleiste sind standardmäßig aus.
- **Farben**. Wähle einen Button und passe **Buttonfarbe** an. **Standardfarbe** setzt die Auswahl zurück. Bestätige mit **Speichern**. Die farbige Markierung bleibt auch bei FFXIV- und Plugin-Bildern sichtbar. Dunkle Schriftzeichen und Symbole werden für die Lesbarkeit aufgehellt.

Prüfe im Spiel zunächst mit Teleport und Karte, ob Verschieben, Abbrechen und ein normaler Klick getrennt funktionieren. Teste danach das Öffnen per Mauszeiger, den Wechsel zwischen zwei Ordnern und einen Profilwechsel. Die automatisierten Tests decken die zugrunde liegende Logik ab. Die Mausbedienung in FFXIV steht noch zur Prüfung aus.

### Neu in 2.1.0

Öffne `/ahub editor` und wähle unter **Buttons** einen vorhandenen Button. **Duplizieren** erstellt einen Entwurf in derselben Leiste. Ziel, Symbol und beide zusätzlichen Maustasten werden übernommen. Ändere bei Bedarf die Beschriftung und wähle **Speichern**. Die Kopie erhält eine eigene ID und verweist bei gespeicherten Aktionen weiterhin auf dieselbe Aktion. Untermenüs lassen sich über **Vorlagen** übertragen. Die Grenze liegt bei 256 Einträgen pro Profil.

Bei Änderungen fragt der Editor vor dem Wechsel zu einem anderen Button, einer anderen Leiste oder zu den Vorlagen nach. **Speichern** übernimmt den Entwurf, **Verwerfen** verwirft ihn und **Abbrechen** setzt die Bearbeitung fort. Verschieben, Duplizieren und Entfernen erfordern einen gespeicherten Stand. Beim Löschen erscheint eine Rückfrage. **Vor Profilwechsel, Neuladen oder Beenden bitte speichern.** Entwürfe existieren nur im aktiven Editor.

Im Auswahlfeld für Rechts- und Mittelklick kannst du nach dem Titel, dem Plugin oder dem Befehl einer gespeicherten Aktion und nach Spielfenstern suchen. Zum Testen im Spiel einen Button duplizieren, eine andere Mittelklick-Belegung auswählen und vor dem Speichern auf einen anderen Button klicken. Prüfe alle drei Wechseloptionen und kontrolliere anschließend, dass die ursprüngliche Belegung erhalten geblieben ist.

### Neu in 2.0.0

Öffne `/ahub editor`. Über **Buttons** wählst du die Leiste aus. Klicke einen Eintrag an, um ihn zu bearbeiten. **Hoch** und **Runter** ändern die Reihenfolge direkt. Mit **Inhalt** öffnest du das ausgewählte Untermenü. In schmalen Fenstern erscheint das Formular unter der Liste. Speichere Änderungen am Formular, bevor du den Eintrag wechselst.

Für Teleport wähle **+ Neuer Button → Typ → Spielfenster → Ziel → Teleport** und speichere. Das Zielfeld bietet eine Suche. Über **Layout** prüfst du Größe und Position in einer schematischen Vorschau. Schalte **Spielmenü anzeigen** ein. Mit Umschalt und Rechtsklick auf einen Spielmenü-Button gelangst du direkt zur Bearbeitung.

Teste im Spiel auch ein langes, gescrolltes Menü, einen Profilwechsel und die eingestellten Maustasten. Die lokalen Tests prüfen die Menülogik und das Einlesen von Testprofilen. Der Benchmark mit 240 Einträgen und 512 Aktionen misst nur die Zuordnung der Leisten und Aktionen bei bereits aufgebautem Index, ohne Darstellung oder Spielbetrieb.

### Neu in 1.9.0

Öffne `/ahub editor` und wähle **Vorlagen**. Wähle eine Vorlage und dann **Vorschau**. Erst **Neue Buttons hinzufügen** ändert das aktive Profil. Schalte die Leiste bei Bedarf mit `/ahub menu` ein.

| Vorlage | Inhalt |
|---|---|
| Reisen | Teleport, Karte, Reittiere und Lifestream |
| Handwerk | Handwerker-Notizbuch, Inventar, Artisan und beide GatherBuddy-Varianten |
| Angeln | AutoHook, beide GatherBuddy-Varianten, Karte und Teleport |
| Kampf & Raid | Inhaltssuche, Timer, BossMod Reborn, Rotation Solver Reborn, Splatoon und FF Logs Viewer |
| Markt | Inventar, Market board, Marketbuddy, Price Insight und Item Vendor Location |
| Ausrüstungssets | Vorhandene Sets des angemeldeten Charakters im Untermenü Jobs |

Plugin-Buttons aus Vorlagen öffnen die Steuerung des jeweiligen Plugins. Die Vorschau zeigt fehlende Plugins und übersprungene Einträge. Gleiche Ordnernamen werden zusammengeführt. Pro Leiste bleiben vorhandene Buttons mit demselben Typ und Ziel unverändert. Später geladene Plugins kannst du durch erneutes Anwenden ergänzen. Das Limit von 256 Einträgen gilt für das gesamte Spielmenü. Bei Überschreitung wird nichts hinzugefügt.

**Menü kopieren** exportiert alle Leisten in die Zwischenablage. Für eine einzelne Leiste wähle unter **Buttons** ein Untermenü und anschließend unter **Vorlagen** **Untermenü kopieren**. Im Zielprofil öffnet **Zwischenablage prüfen** eine Vorschau. Die Übertragung enthält Bezeichnungen, Symbole, Zielkennungen und bei Sets die Setnummer mit Job. Prüfe die Zielbelegung vor allem bei einem anderen Charakter. Die Vorschau gleicht Sets nach Index und Job ab.

Befehle, Jobregeln, Tastenkürzel, Position und zusätzliche Maustasten werden nicht übertragen. Aktionen sind nur über ihre ID verknüpft. Im Zielprofil müssen sie bereits vorhanden sein. Beim Teilen können Beschriftungen persönliche Angaben enthalten. Für vollständige Sicherungen verwende weiterhin **System → Alle Profile sichern**.

**Letzte Ergänzung rückgängig** entfernt nur die zuletzt übernommenen Buttons im aktuellen Profil, solange die Liste unverändert ist und kein neuer Ordner einem Job zugewiesen wurde. Die Rücknahme ist bis zum Profilwechsel oder Neuladen verfügbar. Über **Nach…** verschiebst du einen einzelnen Button ans Ende der gewünschten Leiste. Symbol, Maustasten und Ziel bleiben erhalten.

Zum Testen im Spiel die Vorlage Angeln zweimal anwenden und die Vorschau vergleichen. Unter `/ahub jobs` kannst du das neue Untermenü dem Fischer zuweisen. Bei zugewiesenem Untermenü muss die Rücknahme gesperrt bleiben. Teste anschließend das Verschieben eines Buttons mit eigener Rechtsklick-Belegung. Lege vor dem Test eine Sicherung an. Eine spätere Rückkehr zu 1.7 kann die seit 1.8 ergänzten Icon- und Maustasteneinstellungen beim Speichern entfernen.

### Neu in 1.8.0

1. Öffne mit `/ahub editor` einen Button. Der Linksklick behält das Hauptziel. Für Rechts- und Mittelklick stehen gespeicherte Aktionen, Spielfenster, Bearbeiten oder keine Aktion zur Wahl. Bei zugeordnetem Plugin kannst du auch die Steuerung, das Hauptfenster oder die Einstellungen wählen. Umschalt + Rechtsklick führt immer zum Editor.
2. Beispiel für Auto FATE Grind: Lege über „+ Ins Spielmenü“ den Start-Button an. Speichere „Stoppen“ als eigene Aktion. Öffne den Start-Button im Editor und wähle für den Rechtsklick die gespeicherte Stopp-Aktion. Für den Mittelklick wähle die Plugin-Steuerung. Speichere den Button. Vorhandene Bestätigungen bleiben wirksam.
3. „FFXIV-Symbole“ durchsucht die Hauptmenübefehle und allgemeinen Aktionen des Clients nach Namen oder Icon-ID. Weitere IDs kannst du direkt eintragen. 0 oder die Auswahl eines Standardsymbols setzt die Spielgrafik zurück. Wenn ein Bild fehlt oder noch lädt, erscheint das Ersatzsymbol.
4. Ein roter Punkt weist auf ein gesperrtes oder fehlendes Hauptziel hin. Cyan steht für geladen, Mint für einen gemeldeten positiven Status und Violett für gemeldete Pause oder Unterdrückung. Grau zeigt einen negativen Statuswert. Der Tooltip nennt den konkreten Messwert. Unterstützt werden die vorhandenen Statuskanäle für Artisan, AutoDuty, AutoRetainer, Lifestream, MappingTheRealm, TextAdvance und vnavmesh. Der Status wird pro sichtbarem Plugin höchstens einmal pro Sekunde neu abgefragt. Für andere Plugins ist „Geladen“ keine Aussage über laufende Aktionen.
5. Alte Buttons behalten Rechtsklick zum Bearbeiten und einen unbelegten Mittelklick. Lokale Sicherungen enthalten die neuen Belegungen. Ein Import aus der Zwischenablage setzt die beiden zusätzlichen Maustasten zurück. Prüfe vor dem Test im Spiel auch, ob deine vorhandenen Mausbelegungen in FFXIV kollidieren.

### Neu in 1.7.0

- Unter `/ahub jobs` kannst du pro Job ein vorhandenes Untermenü auswählen. Beispiel für Fischer: Lege mit `/ahub editor` ein Untermenü „Angeln“ an, füge dort AutoHook hinzu und wähle für den Fischer „Angeln“. Aktiviere „Jobprofile aktiv“ und blende mit `/ahub menu` bei Bedarf die Leiste ein. Beim nächsten Wechsel zum Fischer öffnet sich die Unterleiste. Das funktioniert auch ohne Befehle. Bei einem Wechsel zu einem Job ohne Zuordnung schließt sich eine automatisch geöffnete Leiste. Beim Login und beim Profilwechsel bleibt sie unverändert bzw. geschlossen.
- Verwende „Plugin-Aktion“ für eine gespeicherte Aktion oder Gruppe. Beispiel für einen Test mit Rückfrage: Speichere unter „Aktionen“ die Funktion „Charakter neu laden“ von Penumbra mit aktivierter Bestätigung. Wähle den Job und „Beim Betreten“, dann „Plugin-Aktion“, die gespeicherte Aktion und eine Wartezeit. Speichere den Schritt und setze das Häkchen links. Der Besitzer und der Befehl bleiben an die Aktion gebunden. Nach einer Änderung des Befehls oder der Plugin-Zuordnung musst du die Aktion neu auswählen und den Schritt erneut aktivieren.
- „Folge prüfen“ zeigt die Schritte des gewählten Jobs für Eintritt und Austritt, Verfügbarkeit, Wartezeiten und Rückfragen. Dabei wird nichts ausgeführt. Die Prüfung garantiert keine erfolgreiche Verarbeitung durch andere Plugins.
- Aktionen mit Rückfrage und Gruppen pausieren die Folge. Nach Abbruch, erneutem Wechsel oder 30 Sekunden ohne Bestätigung entfallen alle noch ausstehenden Schritte. Die Wartezeit des nächsten Schrittes beginnt nach Freigabe und Übergabe. Gruppen zeigen ihre Einzelaktionen. Wenn sich die Gruppe während der Rückfrage ändert, wird sie nicht ausgeführt.
- Bestehende Befehle aus 1.6 bleiben direkte Befehle. „Befehl“ führt registrierte Dalamud-Befehle oder ein lokales `/echo` ohne Rückfrage aus. „Vorlage“ kopiert nur den Befehlstext aus Aktionen ohne Rückfrage. Verwende „Plugin-Aktion“, wenn die Plugin-Zuordnung oder die Bestätigung erhalten bleiben soll.
- Aktiviere nur Schritte, die du geprüft hast. Ein Profil aus der Zwischenablage kommt mit ausgeschaltetem Menü, deaktivierten Jobprofilen und deaktivierten Schritten. Eine lokale Sicherung behält den Aktivierungszustand.

### Spielmenü und Jobprofile testen

AetherHub verwendet für die Spielfenster und Ausrüstungssets FFXIVClientStructs. Die Aufrufe sind versionsabhängig und im Spiel ungeprüft. Teste zunächst außerhalb von Inhalten. Behalte deine bisherigen Makros und Hotbars, bis du die Zuordnungen geprüft hast.

| Befehl | Funktion |
|---|---|
| /ahub menu | Separate Leiste ein- oder ausblenden |
| /ahub editor | Spielmenü bearbeiten |
| /ahub jobs | Jobprofile konfigurieren |
| /ahub panic | Jobbefehle deaktivieren und ausgewählte Stoppbefehle übergeben |
| /ahub stop | Laufende Jobfolge abbrechen und automatische Jobbefehle im aktiven Profil ausschalten |

1. Öffne das Spielmenü mit `/ahub menu`. Klicke den Kristall für das normale Teleportfenster an. Prüfe, dass nur das Fenster öffnet und keine Reise startet. Probiere Karte, Reittiere, Inventar, Journal und Timer. Zusätzlich stehen im Editor Arsenal, Handwerker-Notizbuch, Emotes, Freundesliste und Inhaltssuche zur Auswahl. Die Spielaufrufe sind unter anderem im Kampf gesperrt.
2. Links öffnet oder startet, Umschalt + Rechtsklick auf das Symbol führt zum Editor. Esc schließt die Unterleiste. Die Schaltfläche „+“ in einer leeren Leiste öffnet den Editor. Dort kannst du Position, Größe, Bildschirmseite, Anheften und Ausblenden im Kampf wählen. Die Pfeile verschieben Einträge innerhalb ihrer Leiste. Ein Untermenü vor dem Entfernen leeren.
3. Für einen Plugin-Button wähle unter „Leiste“ das Untermenü „Plugins“, dann „+ Neuer Button“, den Typ und das Ziel. Wähle zwischen Steuerung in AetherHub, Plugin-Hauptfenster, Einstellungen und gespeicherter Aktion. Speichern. Ein roter Punkt weist auf ein fehlendes Ziel oder eine aktuell gesperrte Funktion hin.
4. Eine einzelne Funktion kannst du direkt über „Plugins → Auto FATE Grind → + Ins Spielmenü → Starten“ zuweisen. Das Anheften startet die Aktion nicht. Der Button landet unter „Plugins“, ersatzweise in der Hauptleiste. AetherHub legt eine Aktion mit Bestätigung an oder verwendet eine gleichwertige bestätigungspflichtige Aktion wieder. Teste zunächst mit „Abbrechen“ im Bestätigungsdialog.
5. Lege unter „Jobs“ in der Leistenwahl einen Button vom Typ „Ausrüstungsset“ an. Wähle ein vorhandenes Set deines Charakters. Die Zuordnung prüft Set-Index und Job. Prüfe die Belegung nach Set-Änderungen und bei anderen Charakteren. Profile sind nicht an einen einzelnen Charakter gebunden.
6. Öffne `/ahub jobs`, wähle einen Zieljob und speichere z. B. `/echo Paladin geladen` mit 500 ms Verzögerung. Aktiviere den Schritt links und „Jobprofile aktiv“ oben. Wechsle von einem anderen Job zum Zieljob. Die Nachricht sollte einmal lokal im Chat erscheinen. Wiederhole den Wechsel über die normale Spieloberfläche.
7. Teste „Beim Verlassen“ separat. Beide Auslöser werden erst nach einem stabilen Wechsel verarbeitet, zuerst die Schritte des alten Jobs, dann die des neuen. 600 ms Stabilitätsprüfung, anschließend die Wartezeit pro Schritt (0 bis 30.000 ms, mindestens 100 ms Abstand). Ein identischer Job, ein Login oder ein Profilwechsel löst keine Folge aus. Neue Schritte und geänderte Befehle sind zunächst deaktiviert.
8. Teste `/ahub stop` während eines verzögerten Schritts. Ein neuer Jobwechsel, Ladebildschirm, Kampf oder ein gemeldeter Befehlsfehler verwirft ausstehende Schritte. Bereits gestartete externe Plugin-Funktionen laufen ggf. weiter. Das Spielmenü und die Jobbefehle sind je Profil getrennt. Beim Import aus der Zwischenablage werden beide deaktiviert.

AetherHub kann eine Übergabe prüfen, aber den Erfolg innerhalb anderer Plugins nicht allgemein feststellen. Native Chatmakros sind in diesem Stand nicht enthalten.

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

### Optimierungen aus 1.3.1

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

Entpacke AetherHub-2.9.0-Source.zip. Für den Build werden das .NET 10 SDK und Referenzen von Dalamud API 15 benötigt. Bei Bedarf DALAMUD_HOME auf den Ordner mit Dalamud.dll setzen.

    dotnet build AetherHub/AetherHub.csproj -c Release -p:RestoreLockedMode=true
    dotnet run --project Tests/Tests.csproj

Das Plugin liegt in AetherHub/bin/Release. Die Tests laufen ohne Spiel und verwenden simulierte Antworten für externe Plugin-Funktionen. Der Quellcode für die Schnittstellen ist bei [Penumbra.Api](https://github.com/Ottermandias/Penumbra.Api), [Glamourer.Api](https://github.com/Ottermandias/Glamourer.Api), [Simple Tweaks](https://github.com/Caraxi/SimpleTweaksPlugin) und [DelvUI](https://github.com/DelvUI/DelvUI) einsehbar.
