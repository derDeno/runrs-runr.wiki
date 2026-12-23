## Aufgaben der Komponenten

| Komponente | Aufgabe | Wo läuft sie? |
| --- | --- | --- |
| **Controller** | Empfängt GitHub-Events, gleicht Jobs per REST ab, verwaltet Hosts, Kapazität und Reservierungen. Stellt Web-Einrichtung, Dashboard, Administration und die private Agent-Schnittstelle bereit. | Zentral als Container oder als natives Linux-Programm. |
| **Host-Agent** | Meldet Host, Profile, Kapazität und Versionen. Holt Aufträge ab, startet den Runner, meldet den Zustand und räumt nach dem Auftrag auf. Verwaltet lokale Caches. | Dauerhafter nativer Dienst auf jedem Linux- oder macOS-Host. |
| **GitHub Actions Runner** | Registriert sich mit kurzlebiger JIT-Konfiguration und führt den von GitHub zugewiesenen Workflow-Job aus. | Pro Auftrag in einem Linux-Container oder nativ auf einem Apple-Silicon-Mac. |
| **Runner-Profil** | Verbindet ein GitHub-Label mit Host, Toolchain und Ressourcenbudget. | GitHub-Konfiguration, Planer und Host müssen denselben Profilnamen verwenden. |

```mermaid
flowchart LR
  G[GitHub Actions] -->|Workflow-Job-Webhook| C[Controller und SQLite]
  C -->|REST-Abgleich und JIT-Konfiguration| G
  A[Host-Agent] -->|Privater HTTPS-Poll| C
  A -->|Start und Bereinigung| R[Kurzlebiger Runner]
  G -->|Passenden Job zuweisen| R
  R --> H[Lokaler Paket- und Build-Cache]
```

## Von der Warteschlange zum Job

1. GitHub meldet einen Job per `workflow_job`. Der Controller prüft die Webhook-Signatur und gleicht regelmäßig über REST ab. Jobs können im Dashboard sichtbar sein, bevor Host-Profile eingerichtet oder Starts freigegeben sind.
2. Bei freigegebenen Starts sucht der Planer unter den freigegebenen Organisationen und Repositories nach einem Job mit passendem Profil. Haben zwei Organisationen dieselbe freie Kapazität im Blick, zählt das Alter des Jobs. Verwendet wird der Erstellungszeitpunkt von GitHub, ersatzweise die erste Beobachtung. Kann ein älterer Job auf keinem freien Host laufen, darf ein passender jüngerer Job freie Kapazität nutzen.
3. Der Controller reserviert einen Slot, prüft den Zugang der Runner-Gruppe und fordert eine JIT-Konfiguration für die betreffende Organisation an. Der Agent startet den Runner mit dieser Konfiguration.
4. **GitHub weist den tatsächlichen Job zu.** Der Controller kann mit FIFO entscheiden, für welche Organisation und welches Profil ein Slot gestartet wird. Gibt es mehrere passende Jobs derselben Organisation und Gruppe, entscheidet GitHub, welchen Job der Runner erhält. Das Dashboard zeigt geplante und tatsächliche Zuordnungen.
5. Nach dem Job meldet der Agent das Ende und räumt die Arbeitsumgebung auf. Erst nach bestätigter Bereinigung wird der Slot erneut vergeben. Bei unklarem Start oder unklarer Bereinigung kann die Reservierung für die Überprüfung bestehen bleiben.

Die Agenten bleiben als Dienste registriert und halten ihre eigene Host-Identität im lokalen Zustandsverzeichnis. Die GitHub-Runner entstehen pro Auftrag neu. Ihr seht eine leere GitHub-Runner-Liste, wenn gerade keine Runner aktiv sind. [GitHub-Dokumentation zu kurzlebigen Runnern](https://docs.github.com/en/actions/reference/runners/self-hosted-runners#ephemeral-runners-for-autoscaling)
