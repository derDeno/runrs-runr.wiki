## GitHub-App im Controller verbinden

Öffne **Administration → Controller setup → GitHub Apps and organizations**. Die Auswahl der Organisationen, Repository-IDs und Runner-Gruppen erfolgt über die GitHub-API. Beginne mit einem privaten Test-Repository je Organisation.

### Neue App erstellen

1. Speichere unter **Network** die öffentliche HTTPS-Origin für den Webhook. Der HTTPS-Proxy leitet `POST /webhooks/github/*` an den HTTP-Port des Controllers. [Controller-Netzwerk](Controller-installieren#netzwerk-in-der-weboberfläche-einstellen)
2. Öffne **Create a GitHub App**. Gib einen App-Namen ein und wähle optional eine Organisation als Eigentümerin. Möchtest du dieselbe App außerhalb ihres Eigentümerkontos installieren, aktiviere **Allow installation in other organizations**. Mit **Prepare GitHub registration → Continue to GitHub** gelangst du zu GitHub.
3. Bestätige dort die Registrierung und kehre zum Controller zurück. Die Weboberfläche speichert die von GitHub erhaltene App-Konfiguration. Der Controller fordert **Actions: read**, **Self-hosted runners: write** für die Organisation und das Webhook-Ereignis **Workflow job** an.
4. Klicke neben der App auf **Install on GitHub**. Installiere und bestätige sie in jeder vorgesehenen Organisation und begrenze den Zugriff auf die gewünschten privaten Repositories. Eine App kann mehrere Installationen haben. Du kannst auch je Organisation eine eigene App verbinden. [GitHub-App aus einem Manifest erstellen](https://docs.github.com/en/apps/sharing-github-apps/registering-a-github-app-from-a-manifest)

### Bestehende App importieren

Öffne **Import an existing GitHub App** und gib den lokalen App-Namen, die **Client ID**, den privaten PEM-Schlüssel und das Webhook-Secret ein. Mit **Verify and save App** prüfst du den Schlüssel und speicherst die Verbindung. Verwende beim Ersetzen der Zugangsdaten denselben lokalen App-Namen.

Prüfe in GitHub **Actions: Read-only**, **Self-hosted runners: Read and write** auf Organisationsebene und die aktive **Workflow job**-Subscription. Setze dort auch die vom Controller angezeigte Webhook-URL und das gleiche Secret. Falls du einer bereits installierten App neue Rechte gibst, bestätige diese für die jeweilige Installation in GitHub. [GitHub-App-Einstellungen](https://docs.github.com/en/apps/maintaining-github-apps/modifying-a-github-app-registration) · [Webhook-Ereignis](https://docs.github.com/en/webhooks/webhook-events-and-payloads#workflow_job)

## Repositories und Runner-Gruppen auswählen

1. Klicke im Controller auf **Choose organization**, wähle die Installation und lade über **Load repositories and runner groups** ihre Repositories und Gruppen.
2. Markiere die privaten Repositories, die über runrs-runr bauen sollen. Wähle **Create a new private group** und gib einen Namen ein, zum Beispiel `runrs-runr`. Alternativ wähle eine bestehende Gruppe. Diese muss **Selected repositories** verwenden, öffentliche Repositories ausschließen und exakt zu der Auswahl im Controller passen.
3. Speichere mit **Save organization and runner group**. Wiederhole die Auswahl für jede Organisation. Prüfe in **Administration → Test connection** den API-Zugriff. Unter **Advanced → Recent deliveries** in der GitHub-App kannst du Webhook-Zustellungen prüfen. [Runner-Gruppen auf GitHub](https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/manage-access)

## Einen Job manuell ausprobieren

1. Stelle sicher, dass ein privates Repository ausgewählt ist und ein genehmigter Host das gewünschte Profil meldet. Klicke in **Administration** auf **Resume starts**, wenn du Jobs freigeben willst.
2. Kopiere unter **Controller setup → Run a test job** das Workflow-Beispiel für deine Organisation oder verwende den Ausschnitt unten. Speichere ihn als `.github/workflows/runrs-runr-smoke.yml` auf dem Default-Branch des ausgewählten privaten Repositories. Verwende den **Namen** der Runner-Gruppe und **ein** Profil-Label. Zusätzliche Labels wie `self-hosted`, `Linux` oder `ARM64` passen nicht zur JIT-Bereitstellung durch runrs-runr.

```yaml
name: runrs-runr Smoke Test
on:
  workflow_dispatch:
permissions: {}
jobs:
  smoke:
    runs-on:
      group: runrs-runr
      labels: rr-general
    timeout-minutes: 5
    steps:
      - name: Show runner platform
        run: uname -sm
```

3. Starte den Job über **Actions → Run workflow**. Prüfe in **Job queue** den Eintrag, die Reservierung und nach dem Job die Bereinigung. Für andere Profile nutze `rr-linux`, `rr-android` oder `rr-macos` und aktiviere das jeweilige Profil vorher auf einem geeigneten Host. [Manueller Start in GitHub Actions](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

**Zwei Organisationen auf einem Host prüfen.** Nutze je Organisation ihre eigene freigegebene Gruppe und für dieselbe Toolchain dasselbe Profil-Label. Begrenze den Host auf einen Slot. Starte zwei Jobs in der ersten Organisation und anschließend einen in der zweiten. Vergleiche die Reservierungen nach Jobzeit und prüfe, ob jede neue Reservierung erst nach der vorigen Bereinigung folgt. GitHub zeigt, welcher Job tatsächlich angenommen wurde. [Jobablauf und FIFO](Architektur-und-Jobablauf)

**Bestehende Workflows umstellen.** Wähle für den kompletten Job das benötigte Profil. Ein General-Job kann Node-Build, Playwright und Docker in derselben Umgebung ausführen. Android- und iOS-Jobs erhalten ihr eigenes `runs-on`. Entferne Tool-Setup-Schritte erst nach dem Abgleich deiner im Repository gepinnten Versionen mit dem [Runner-Inventar](Runner-Profile).
