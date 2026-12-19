# AetherHub 2.9.0 · Plugin-Anbindungen

Statische Prüfung der 63 eindeutigen Plugin-Namen aus den Screenshots. Die Tabelle zeigt, welche Schnittstellen AetherHub erwartet. Ob sie in deiner installierten Version verfügbar sind, zeigt `/ahub diag`. Ein registrierter Hauptbefehl bestätigt noch keine einzelnen Unterbefehle. Es wurden keine Plugins im Spiel ausgeführt.

Die IPC-Spalte zählt die vorgesehenen Schnittstellen. „Dynamisch“ bedeutet, dass die Zuordnung von den im Spiel angebotenen Befehlen oder Fenstern abhängt. Bei „Links / rechts“ startet ein Linksklick und ein Rechtsklick stoppt. Bei „Status“ wird für das Umschalten der aktuelle Zustand abgefragt. Für Artisan gelten Pause und Fortsetzen. Der Not-Stopp wirkt nur auf vorher ausgewählte Ziele.

| Plugin | Hauptbefehle oder Oberfläche | IPC | Kombibutton | Not-Stopp |
|---|---|---:|---|---|
| A Realm Recorded | Inhaltsaufzeichnung öffnen | 0 | – | – |
| Aetherment | `/aetherment`, `/texfinder` | 0 | – | – |
| Artisan | Dynamisch | 3 | Status | Pause |
| Auto FATE Grind | `/afg` | 0 | Links / rechts | `/afg stop` |
| Auto House Lottery | Hauslotterie öffnen | 0 | – | – |
| Auto Hunt Train | Jagdzüge öffnen | 0 | – | – |
| Auto Keybound Brawler | `/akb` | 0 | – | – |
| Auto Mahjong Solver | Mahjong-Hilfe öffnen | 0 | – | – |
| Auto Shopper | Einkaufsliste öffnen | 0 | – | – |
| Auto Sightseeing Log | Aussichtspunkte öffnen | 0 | – | – |
| AutoDuty | `/autoduty` | 2 | – | `/autoduty stop` |
| AutoHook | `/ahon`, `/ahoff` | 0 | Links / rechts | `/ahoff` |
| AutoRetainer | `/autoretainer` | 2 | Links / rechts | `/autoretainer disable` |
| Better Occult Crescent & Chest Helper Interface | `/bocchi`, `/bocchicfg`, `/bocchibuff` | 0 | – | – |
| Better Party Finder | `/betterpartyfinder` | 0 | – | – |
| BossMod Reborn | `/bmrai` | 0 | – | – |
| CBT | `/cbt` | 0 | – | – |
| Chill Frames | `/chillframes` | 0 | – | – |
| Chocoholic | `/chocoholic` | 0 | – | – |
| Dagobert | `/dagobert` | 0 | – | – |
| Death Recap | `/deathrecap` | 0 | – | – |
| Eureka Helper | `/erelic`, `/ealarms`, `/etrackers` | 0 | – | – |
| ezFauxHollows | Feldhinweise einstellen | 0 | – | – |
| ezMiniCactpot | Zahlenhinweise einstellen | 0 | – | – |
| FF Logs Viewer | `/fflogs`, `/fflogsconfig` | 0 | – | – |
| GatherBuddy | `/gbc` | 0 | – | – |
| GatherBuddy Reborn | `/gbc` | 0 | – | – |
| Glamourer | Dynamisch | 5 | – | – |
| Globetrotter | `/tmap` | 0 | – | – |
| HuntAlerts | `/huntalerts` | 0 | – | – |
| Ice's Cosmic Exploration | `/ice` | 0 | Links / rechts | `/ice stop` |
| Item Vendor Location | `/pvendor` | 0 | – | – |
| Lifestream | `/li` | 1 | – | `/li stop` |
| Lightless Sync | `/lightless` | 0 | – | – |
| MappingTheRealm | `/mtr` | 1 | – | – |
| Market board | `/pmb` | 0 | – | – |
| Marketbuddy | `/mbuddy` | 0 | – | – |
| Mini-Mappingway | `/mmway` | 0 | – | – |
| NecroLens | `/necrolens`, `/necrolenscfg`, `/openchest` | 0 | – | – |
| Pandora's Box | `/pandora` | 0 | – | – |
| Party Icons | `/ppi` | 0 | – | – |
| Penumbra | Dynamisch | 8 | – | – |
| PFRadar | Gruppenradar öffnen | 0 | – | – |
| Pixel Perfect | `/pp` | 0 | – | – |
| Price Insight | `/priceinsight` | 0 | – | – |
| Questionable | `/qst` | 0 | Links / rechts | `/qst stop` |
| Ready Check Helper | `/pready` | 0 | – | – |
| ReMakePlace Plugin | `/remakeplace` | 0 | – | – |
| Rotation Solver Reborn | `/rotation` | 0 | Links / rechts | `/rotation Off` |
| Saucy | `/saucy` | 0 | – | `/saucy stop` |
| Simple Tweaks Plugin | `/tweaks` | 0 | – | – |
| Splatoon | `/splatoon` | 0 | – | – |
| Submarine Tracker | `/stracker`, `/sbuilder`, `/sloot`, `/soverlay` | 0 | – | – |
| Submarine Tracker Sync | `/stsync`, `/sauto`, `/slager`, `/spay`, `/sn`, `/stteam` | 0 | – | – |
| TextAdvance | `/at` | 3 | Status | `/at disable` |
| TriadBuddy | `/triadbuddy` | 0 | – | – |
| vfallguy | Event-Hilfe einstellen | 0 | – | – |
| visland | `/visland` | 0 | – | `/visland stop` |
| vnavmesh | `/vnav` | 2 | – | `/vnav stop` |
| Waymark Preset Plugin | `/pwaymark` | 0 | – | – |
| Who's Talking | `/whostalking` | 0 | – | – |
| Workshop Optimizer Plugin | `/wso` | 0 | – | – |
| XIV Instant Messenger | `/xim` | 0 | – | – |
