# runrs-runr

runrs-runr betreibt GitHub-Actions-Runner auf eigenen Linux- und macOS-Hosts. Ein Controller kann mehrere GitHub-Organisationen bedienen und startet Runner nur, wenn passende Jobs warten und ein Host Kapazität hat.

## Inbetriebnahme

1. [Controller installieren](Controller-installieren). Starte das veröffentlichte Image mit einem Port und einem persistenten Volume. Öffne innerhalb von 15 Minuten den Einrichtungsassistenten und lege das Admin-Konto an.
2. [GitHub verbinden](GitHub-App-und-Workflows). Wähle im Controller die Organisationen, privaten Repositories und Runner-Gruppen aus.
3. [Runner-Profil wählen](Runner-Profile) und in der Weboberfläche einen Host anlegen. Installiere den [Linux-Agent](Linux-Agent-installieren) oder [macOS-Agent](macOS-Agent-installieren) mit dem heruntergeladenen Paket.
4. Bestätige den Host, aktiviere die Jobstarts und führe einen [manuellen Test-Workflow](GitHub-App-und-Workflows#einen-job-manuell-ausprobieren) aus.

## Nachschlagen

| Thema | Seite |
| --- | --- |
| Aufgaben der Komponenten, FIFO und JIT | [Architektur und Jobablauf](Architektur-und-Jobablauf) |
| Welche Tools und Plattformen ein Runner mitbringt | [Runner-Profile](Runner-Profile) |
| Slots, Ressourcen und Cache-Grenzen | [Caches und Ressourcen](Caches-und-Ressourcen) |
| Updates, Backup und Wiederherstellung | [Betrieb und Updates](Betrieb-und-Updates) |
| Ersteinrichtung geschlossen, Agent offline oder Job wartet | [Fehlerbehebung](Fehlerbehebung) |

Docker-Images liegen in [GitHub Packages](https://github.com/users/derDeno/packages?repo_name=runrs-runr). Native Agenten, Controller-Werkzeuge und die originalen GitHub-Actions-Runner-Archive findest du unter [Releases → Assets](https://github.com/derDeno/runrs-runr/releases). Die Web-Einrichtung ist im veröffentlichten Dev-Build `0.1.0-dev-gb677df48cb9f` enthalten. [Zugehöriges Release](https://github.com/derDeno/runrs-runr/releases/tag/runrs-runr-0.1.0-dev-gb677df48cb9f)
