## GitHub-App konfigurieren

1. Erstelle eine GitHub-App. Eine installierbare App kann mehrere Organisationen bedienen, oder du konfigurierst je Organisation eine eigene App. Für den Pilotmodus ist je Organisation eine Installation vorgesehen.
2. Aktiviere Webhooks und setze als URL `https://ci-webhooks.example.net/webhooks/github/<app-name>`. `<app-name>` entspricht exakt `apps[].name` in `config/github.json`. Setze ein eigenes Webhook-Secret pro App und hinterlege denselben Wert in der dafür referenzierten Datei auf dem Controller.
3. Vergib unter **Repository permissions** `Actions: Read-only` und abonniere **Workflow job**. Für tatsächliche JIT-Starts vergib zusätzlich unter **Organization permissions** `Self-hosted runners: Read and write`. Installiere die App in jeder vorgesehenen Organisation. Wähle die erlaubten privaten Test-Repositories aus. Wenn du einer schon installierten App neue Berechtigungen gibst, bestätige diese für die jeweilige Installation in GitHub.
4. Generiere und lade den privaten App-Schlüssel herunter. Hinterlege ihn auf dem Controller als separate PEM-Datei. Verwende die **Client ID**, nicht die Installations-ID, für `apps[].client_id`.
5. Lege unter **Organization Settings → Actions → Runner groups** in jeder Organisation eine eigene Pilotgruppe an, zum Beispiel `runrs-runr-pilot`. Stelle den Repository-Zugang auf **Selected repositories**, wähle genau die für diese Installation vorgesehenen privaten Repositories und lass den Zugang für öffentliche Repositories deaktiviert. Verwende die Gruppe für runrs-runr.

[GitHub-App-Konfiguration](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/registering-a-github-app) · [Webhook-Ereignis](https://docs.github.com/en/webhooks/webhook-events-and-payloads#workflow_job) · [Runner-Gruppen](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access) · [JIT-API](https://docs.github.com/en/rest/actions/self-hosted-runners#create-configuration-for-a-just-in-time-runner-for-an-organization)

## Einstellungen am Controller

Kopiere [examples/github.json](https://github.com/derDeno/runrs-runr/blob/dev/examples/github.json) nach `config/github.json`. Ersetze sämtliche Beispielwerte.

| Feld | Inhalt |
| --- | --- |
| `profiles` | Abbildung von Profilname auf GitHub-Label, etwa `"general": "rr-general"`. Jedes aktivierte Pilotprofil braucht ein eigenes `rr-`-Label. |
| `apps[].name` | Eindeutiger Bezeichner in der Webhook-URL und in der Konfiguration. |
| `client_id`, `private_key_file`, `webhook_secret_file` | Client-ID und Dateipfade des App-Schlüssels und Webhook-Secrets. |
| `installations[].id`, `organization` | Numerische GitHub-App-Installations-ID und GitHub-Login der Organisation. Die ID findest du in der URL der Installationsverwaltung. |
| `runner_group_id` | Numerische ID der Pilotgruppe dieser Organisation. Der Workflow verwendet dagegen den **Namen** der Gruppe. |
| `repositories[]` | Numerische ID und kurzer Repository-Name je erlaubtem Repo. Die Repository-Auswahl der GitHub-Gruppe und die effektive Freigabe am Controller müssen zusammenpassen. |
| `admin_password_file`, `sync_interval` | Datei mit dem Passwort für das Dashboard-Konto `admin` und Abstand für REST-Abgleiche. Ohne Angabe beträgt das Intervall eine Minute. |

Dazu kommen die Installations-IDs, Hostnamen und Planungsbudgets in `config/pilot.json`. Die CLI kann die numerischen IDs anzeigen, wenn dein GitHub-Konto die Abfragen ausführen darf:

```sh
gh api repos/ORG/REPO --jq '.id'
gh api orgs/ORG/actions/runner-groups --paginate --jq '.runner_groups[] | [.id, .name] | @tsv'
```

Nach Änderungen an den JSON-Dateien starte den Controller neu. Prüfe in **Administration** den Zugriff und die Repository-Auswahl je Installation. Unter **Advanced → Recent deliveries** in der App kannst du GitHubs Webhook-Antworten prüfen. [Controller installieren](Controller-installieren)

## Einen Job manuell ausprobieren

Lege in einem freigegebenen privaten Repository `.github/workflows/runrs-runr-smoke.yml` an. Für den manuellen Start muss der Workflow auf dem Default-Branch verfügbar sein. Passe den Gruppennamen an das jeweilige Repository an. Bei `labels` steht genau das eine Profil-Label. Zusätzliche Labels wie `self-hosted`, `Linux` oder `ARM64` machen den Job für die JIT-Bereitstellung durch runrs-runr ungeeignet.

```yaml
name: runrs-runr Smoke Test
on:
  workflow_dispatch:
permissions: {}
jobs:
  smoke:
    runs-on:
      group: runrs-runr-pilot
      labels: rr-general
    timeout-minutes: 5
    steps:
      - name: Show runner platform
        run: uname -sm
```

Prüfe in **Actions**, dass der Job auf dem neuen Runner startet. Kontrolliere in der Controller-Warteschlange die Job-ID, die Slot-Reservierung, den tatsächlichen Job und die abgeschlossene Bereinigung. Für den schlanken Linux-Runner nimm das konfigurierte Label, zum Beispiel `rr-linux`. Für Android und macOS verwende `rr-android` bzw. `rr-macos`, sobald die jeweiligen Hosts verfügbar sind.

**Zwei Organisationen auf einem Host prüfen.** Nutze in beiden Organisationen eine eigene passende Gruppe und dasselbe Label für dasselbe Profil. Begrenze den Host auf einen Slot. Starte zwei Jobs in der ersten Organisation und anschließend einen in der zweiten. Vergleiche die Reservierungen nach Jobzeit und prüfe, ob jede neue Reservierung erst nach der vorigen Bereinigung folgt. GitHub zeigt, welcher Job tatsächlich angenommen wurde. [Jobablauf und FIFO](Architektur-und-Jobablauf)

**Bestehende Workflows umstellen.** Wähle für den kompletten Job das benötigte Profil. Ein General-Job kann Node-Build, Playwright und Docker in derselben Umgebung ausführen. Android- und iOS-Jobs erhalten ihr eigenes `runs-on`. Entferne Tool-Setup-Schritte erst nach dem Abgleich deiner im Repository gepinnten Versionen mit dem [Runner-Inventar](Runner-Profile). [GitHub-Dokumentation zum manuellen Start](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)
