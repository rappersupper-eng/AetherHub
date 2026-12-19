# AetherHub

Deine zentrale Plugin-Liste für FFXIV mit Suche, Favoriten, Verlauf und eigenen Schnellaktionen.

## Installation über Dalamud

1. Eine eventuell eingerichtete Dev-Version deaktivieren und den Dev-Pfad entfernen.
2. In den Dalamud-Einstellungen unter **Experimental → Custom Plugin Repositories** diese URL hinzufügen und speichern.

   `https://raw.githubusercontent.com/rappersupper-eng/AetherHub/main/repo.json`

3. Im Plugin-Installer nach **AetherHub** suchen und installieren.
4. Mit `/ahub` oder `/aetherhub` öffnen.

**Testversion 0.3.0 für Dalamud API 15.** Kompiliert und lokal auf Logikebene getestet. Der Ingame-Test steht aus.

## Neu in 0.3.0

- Mit **Zu Kacheln** und **Zur Liste** die Ansicht wechseln. Die Einstellung bleibt gespeichert. Die Kacheln verwenden farbige Namenskürzel.
- Mit **Dock anzeigen** die Favoritenleiste öffnen. Am Griff links ziehen. **AH** schaltet das Hauptfenster um. Ab sieben Einträgen blättert der Seitenknopf durch das Dock.
- Linksklick auf ein Plugin-Kürzel öffnet das Hauptfenster oder, falls nur diese verfügbar sind, die Einstellungen. Rechtsklick zeigt weitere Optionen.
- Unter **Aktionen** mit **Dock +** einzelne gespeicherte Befehle anheften und mit **Dock -** lösen. Ein Klick auf das Kürzel führt den Befehl direkt aus. Beim Darüberfahren werden Name und Befehl angezeigt.

## Bedienung

- Unter Alle nach dem Namen eines installierten Plugins suchen. Öffnen und Einstellungen erscheinen nur, wenn das geladene Plugin diese Fenster anbietet. Ein entladenes Plugin kann hier nicht gestartet werden.
- Mit Fav + einen Favoriten anlegen. Über Favoriten prüfen und nach einem Neuladen erneut prüfen. Zuletzt enthält bis zu zehn aus AetherHub aufgerufene Plugins.
- Unter Aktionen einen Namen und einen bereits registrierten Dalamud-Befehl eintragen. Für den ersten Test einen bekannten Befehl wählen, der ein Fenster öffnet. Speichern führt ihn noch nicht aus. Auf Ausführen klicken und prüfen, ob das Fenster erscheint.
- Argumente sind möglich. AetherHub prüft den Befehlsnamen, nicht die Argumente oder die Wirkung. Nur bekannte Befehle speichern. Die Zuordnung erfolgt nach Befehlsnamen, nicht nach Plugin. Ein nicht registrierter Befehl bleibt deaktiviert. „Befehl übergeben“ bestätigt nur die Übergabe.
- Mit Bearbeiten oder Löschen eine Aktion ändern oder entfernen. Die Konfiguration wird lokal über Dalamud gespeichert. Keine Geheimnisse in Befehle eintragen.


## Entwicklung
 
Den Quellcode aus AetherHub-0.3.0-Source.zip entpacken.

Für den Build werden das .NET 10 SDK und Dalamud-Referenzen für API 15 benötigt. Bei Bedarf DALAMUD_HOME auf den Ordner mit Dalamud.dll setzen.

    dotnet build AetherHub/AetherHub.csproj -c Release
    dotnet run --project Tests/Tests.csproj

Neue Versionen als eigenes ZIP im Hauptordner ablegen und die Versionsnummer und Downloadlinks in repo.json aktualisieren.
