# runrs-runr

runrs-runr betreibt GitHub-Actions-Runner auf eigenen Linux- und macOS-Hosts. Ein Controller kann mehrere GitHub-Organisationen bedienen und startet Runner nur, wenn passende Jobs warten und ein Host Kapazität hat.

## Inbetriebnahme

1. [GitHub-App und Runner-Gruppen vorbereiten](GitHub-App-und-Workflows). Beginne mit einem privaten Test-Repository pro Organisation.
2. [Controller installieren](Controller-installieren). Richte das Dashboard, die Webhook-Route und den privaten HTTPS-Zugang für Agenten ein.
3. [Linux-Agent](Linux-Agent-installieren) oder [macOS-Agent](macOS-Agent-installieren) installieren und den Host im Controller freigeben.
4. [Runner-Profil wählen](Runner-Profile) und den manuellen Test-Workflow aus der GitHub-Anleitung starten.
5. [Caches und Ressourcen](Caches-und-Ressourcen) einstellen. Für Wartung, Sicherung und Updates siehe [Betrieb und Updates](Betrieb-und-Updates).

## Nachschlagen

| Thema | Seite |
| --- | --- |
| Aufgaben der Komponenten, FIFO und JIT | [Architektur und Jobablauf](Architektur-und-Jobablauf) |
| Welche Tools und Plattformen ein Runner mitbringt | [Runner-Profile](Runner-Profile) |
| Job wartet, Agent ist offline oder Builds scheitern | [Fehlerbehebung](Fehlerbehebung) |

Docker-Images liegen in [GitHub Packages](https://github.com/users/derDeno/packages?repo_name=runrs-runr). Native Agenten, Controller-Werkzeuge und die originalen GitHub-Actions-Runner-Archive findest du unter [Releases → Assets](https://github.com/derDeno/runrs-runr/releases). Für die beschriebenen Beispiele verwende den veröffentlichten Entwicklungsstand aus [dev](https://github.com/derDeno/runrs-runr/tree/dev).
