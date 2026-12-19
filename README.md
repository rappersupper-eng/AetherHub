# AetherHub

Deine zentrale Plugin-Liste für FFXIV mit Suche, Favoriten, Verlauf und eigenen Schnellaktionen.

## Installation über Dalamud

1. Eine eventuell eingerichtete Dev-Version deaktivieren und den Dev-Pfad entfernen.
2. In den Dalamud-Einstellungen unter **Experimental → Custom Plugin Repositories** diese URL hinzufügen und speichern.

   `https://raw.githubusercontent.com/rappersupper-eng/AetherHub/main/repo.json`

3. Im Plugin-Installer nach **AetherHub** suchen und installieren.
4. Mit `/ahub` oder `/aetherhub` öffnen.

**Testversion 0.7.0 für Dalamud API 15.** Kompiliert und lokal auf Logikebene getestet. Der Ingame-Test steht aus.

## Startseite · 0.7.0

- **Suche** findet Plugins und Aktionen im aktiven Profil. Auch Plugins ohne Favoritenstern erscheinen in den Treffern. Leere die Suche für die Startansicht.
- **Favoriten** öffnest du per Linksklick. Ein Rechtsklick zeigt verfügbare Fenster und die Favoritenverwaltung. Ziehe eine Kachel auf eine andere, um die Reihenfolge zu ändern.
- **Schnellaktionen** starten per Klick. Die Bestätigung gespeicherter Aktionen bleibt erhalten. Per Rechtsklick kannst du Aktionen bearbeiten und ans Dock heften. Sortiere gespeicherte Aktionen durch Ziehen mit leerem Suchfeld. Die Reihenfolge wird mit dem Dock geteilt.
- **Design wechseln** erscheint bei verfügbarer Glamourer-Schnittstelle. Wähle ein Design und bestätige es. **Charakter neu laden** erscheint bei verfügbarem Penumbra-Redraw, sofern du diese Funktion noch nicht selbst gespeichert hast.
- Oben kannst du das Profil wechseln. Über das **Zahnrad** erreichst du Design, Dock, Aktionseditor, Profile und Kategorien. **Alle Plugins anzeigen** öffnet die vollständige Liste mit Favoriten, Verlauf und Kategorie-Filter. Über **Start** kommst du zurück.

## Profile und Aktionseditor · 0.6.0

- Deine bisherigen Daten erscheinen im Profil **Standard**. Unter **Profile** kannst du ein leeres Profil anlegen, eine Kopie erstellen oder das aktive Profil umbenennen. Inaktive Profile lassen sich nach Bestätigung löschen.
- Mit `/ahub profil Raid` wechselst du zu einem vorhandenen Profil. Favoriten, Verlauf, Kategorien, Dock-Reihenfolge, Aktionen, Ansicht und Farben sind getrennt. Die Freigabe für Online-Icons gilt global. Ein Profilwechsel verändert keine anderen Plugins und führt keine Schnellaktion aus.
- Unter **Aktionen** wählst du einen Befehl oder eine Plugin-Funktion. Gib einen Namen und bei Bedarf ein kurzes Dock-Kürzel ein. Über **Kopie** lässt sich eine Variante erstellen. Prüfe die Vorschau, bevor du speicherst.

## Direkte Plugin-Funktionen · 0.5.0

- Unter **Aktionen → Plugin-Funktion** zeigt AetherHub die verfügbaren Funktionen für den eigenen Charakter.
- **Glamourer** liest die gespeicherten Designs beim Öffnen der Auswahl ein. Wähle ein Design nach Namen. Die Aktion speichert seine ID. Das Zurücksetzen betrifft das aktuelle Aussehen des eigenen Charakters. Für beide Aktionen ist die Bestätigung bei der Auswahl voreingestellt.
- **Penumbra** kann das eigene Charaktermodell neu laden.
- Die jeweilige Gegenstelle muss geladen sein und die passende IPC-Schnittstelle anbieten. Bei fehlendem Anbieter bleiben gespeicherte Aktionen erhalten. Die IPC-Tests verwenden simulierte Antworten.
- Für die Schnittstellen siehe [Glamourer.Api](https://github.com/Ottermandias/Glamourer.Api) und [Penumbra.Api](https://github.com/Ottermandias/Penumbra.Api).

## Darstellung und Kategorien · 0.4.0

- Unter **Design** zwischen Cyan, Violett, Blau und Mint wechseln und die Deckkraft einstellen.
- Original-Icons sind optional. Nach dem Einschalten werden passende öffentliche PNGs aus den Plugin-Manifesten über raw.githubusercontent.com geladen. GitHub erhält dabei die jeweilige Anfrage. Unterstützt werden Bilder bis 512 × 512 Pixel und 1 MiB. Bei anderen Quellen oder fehlenden Bildern bleiben Kürzel in Kacheln und Dock sichtbar.
- Zum Sortieren einen Eintrag im Dock auf einen anderen ziehen. Unter **Design** lässt sich auch die Reihenfolge über mehrere Dock-Seiten hinweg ändern.
- Unter **Zahnrad → Kategorien** eine Kategorie eingeben und Plugins anklicken. Ein leeres Feld entfernt die Zuordnung. Der Filter gilt für alle drei Plugin-Ansichten.
- Im Aktionseditor einen registrierten Befehl suchen, Argumente ergänzen und bei Bedarf **Im Dock** oder **Vor Ausführung nachfragen** aktivieren. Vorhandene Aktionen behalten ihre bisherigen Einstellungen.

## Schnellzugriff

- Unter **Alle Plugins anzeigen** mit **Kacheln** und **Liste** die Ansicht wechseln. Die Einstellung bleibt gespeichert. Die Kacheln verwenden farbige Namenskürzel.
- Unter **Zahnrad → Design** mit **Dock anzeigen** die Favoritenleiste öffnen. Am Griff links ziehen. **AH** schaltet das Hauptfenster um. Ab sieben Einträgen blättert der Seitenknopf durch das Dock.
- Linksklick auf ein Plugin-Kürzel öffnet das Hauptfenster oder, falls nur diese verfügbar sind, die Einstellungen. Rechtsklick zeigt weitere Optionen.
- Unter **Aktionen** mit **Dock +** einzelne gespeicherte Befehle anheften und mit **Dock -** lösen. Ein Klick auf das Kürzel startet die Aktion, bei Bedarf nach Bestätigung. Beim Darüberfahren werden Name und Befehl angezeigt.

## Bedienung

- Unter Alle nach dem Namen eines installierten Plugins suchen. Öffnen und Einstellungen erscheinen nur, wenn das geladene Plugin diese Fenster anbietet. Ein entladenes Plugin kann hier nicht gestartet werden.
- Mit Fav + einen Favoriten anlegen. Über Favoriten prüfen und nach einem Neuladen erneut prüfen. Zuletzt enthält bis zu zehn aus AetherHub aufgerufene Plugins.
- Unter Aktionen einen Namen und einen bereits registrierten Dalamud-Befehl eintragen. Für den ersten Test einen bekannten Befehl wählen, der ein Fenster öffnet. Speichern führt ihn noch nicht aus. Auf Ausführen klicken und prüfen, ob das Fenster erscheint.
- Argumente sind möglich. AetherHub prüft den Befehlsnamen, nicht die Argumente oder die Wirkung. Nur bekannte Befehle speichern. Die Zuordnung erfolgt nach Befehlsnamen, nicht nach Plugin. Ein nicht registrierter Befehl bleibt deaktiviert. „Aktion übergeben“ bestätigt nur die Übergabe.
- Mit Bearbeiten oder Löschen eine Aktion ändern oder entfernen. Die Konfiguration wird lokal über Dalamud gespeichert. Keine Geheimnisse in Befehle eintragen.


## Entwicklung
 
Den Quellcode aus AetherHub-0.7.0-Source.zip entpacken.

Für den Build werden das .NET 10 SDK und Dalamud-Referenzen für API 15 benötigt. Bei Bedarf DALAMUD_HOME auf den Ordner mit Dalamud.dll setzen.

    dotnet build AetherHub/AetherHub.csproj -c Release
    dotnet run --project Tests/Tests.csproj

Neue Versionen als eigenes ZIP im Hauptordner ablegen und die Versionsnummer und Downloadlinks in repo.json aktualisieren.
