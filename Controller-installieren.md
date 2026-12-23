## Voraussetzungen

Ein Linux-Server mit Docker Engine und Compose v2, persistenter Speicher für SQLite und ausgehender HTTPS-Zugriff auf GitHub. Du brauchst außerdem eine von GitHub erreichbare HTTPS-Adresse für den Webhook. Die Hosts verbinden sich über eine separate private HTTPS-Adresse zum Controller.

| Schnittstelle | Compose-Vorgabe | Zugriff |
| --- | --- | --- |
| Dashboard und Administration | `127.0.0.1:8082`, intern Port `8080` | Lokal, per SSH-Tunnel oder über einen privaten HTTPS-Reverse-Proxy. |
| GitHub-Webhooks | `127.0.0.1:8081`, intern Port `8081` | Der öffentliche HTTPS-Proxy leitet nur `POST /webhooks/github/<app-name>` weiter. |
| Host-Agenten | `127.0.0.1:8443` im Pilot-Overlay | Private IP über `RUNRS_RUNR_HOST_BIND` setzen. Direktes TLS oder TLS-Passthrough für die Agent-Zertifikate. |

## Beobachtungsmodus starten

```sh
git clone --branch dev https://github.com/derDeno/runrs-runr.git
cd runrs-runr
mkdir -p config
cp examples/github.json config/github.json
```

1. Trage die GitHub-App, Installationen, Repositories, Runner-Gruppen-IDs und Profil-Labels in `config/github.json` ein. [GitHub-App und Workflows](GitHub-App-und-Workflows)
2. Lege für das mitgelieferte Beispiel `config/app.pem`, `config/webhook-secret` und `config/admin-password` an. Verwende den privaten App-Schlüssel aus GitHub, den zum Webhook passenden geheimen Wert und ein eigenes starkes Admin-Passwort. Relative Dateipfade in der JSON-Datei beziehen sich auf `config/`.
3. Speichere die Schlüssel und Passwörter außerhalb der Versionsverwaltung. Gib dem Container-Benutzer mit UID `10001` Lese- und Verzeichniszugriff auf seine Konfiguration. Auf einem Standard-Docker-Host ohne UID-Remapping kannst du das für das Beispiel mit `sudo chown -R 10001:10001 config`, `sudo chmod 0700 config` und `sudo chmod 0600 config/*` setzen. Bearbeite die Dateien danach mit den nötigen lokalen Rechten.
4. Starte Compose aus dem Checkout. Verwende für einen festgelegten Stand einen veröffentlichten Image-Tag in `RUNRS_RUNR_TAG` oder eine vollständige Image-Referenz in `RUNRS_RUNR_CONTROLLER_IMAGE`.

```sh
docker compose -f compose.controller.yaml up --pull always -d --wait
curl -fsS http://127.0.0.1:8082/readyz
docker compose -f compose.controller.yaml logs --tail=80 runrs-runr-controller
```

Öffne `http://127.0.0.1:8082/` und melde dich mit `admin` und dem Passwort aus der Datei an. Für Zugriff per SSH-Tunnel nutze `ssh -N -L 8082:127.0.0.1:8082 <benutzer>@<controller-host>`. Für einen privaten HTTPS-Reverse-Proxy setze `RUNRS_RUNR_ADMIN_ORIGIN` auf die genaue Browser-Origin, etwa `https://ci-admin.example.net`, und erhalte den ursprünglichen `Host`-Header. Der Webhook hat eine eigene Origin und bleibt vom Admin-Zugang getrennt. Teste in **Administration** den Zugriff auf jede GitHub-App-Installation.

## Pilot mit Host-Agenten aktivieren

1. Kopiere `examples/pilot.json` nach `config/pilot.json`. Trage in `installations` die freigegebenen Installations-IDs ein, in `hosts` die Namen der einzuladenden Hosts mit ihren Profilen und unter `profiles` die Jobbudgets. `parallel_per_host` begrenzt die Slots je Host und `profiles.<profil>.parallel` die parallelen Starts je Profil. Für den Einstieg verwende einen Slot. Für einen kombinierten Linux/macOS-Betrieb ergänze die Host- und Profil-Einträge in derselben Datei.
2. Lege `host-ca.crt` und `host-ca.key` sowie `controller.crt` und `controller.key` in `config/` ab. Verwende eine dedizierte CA für Agenten. Das Serverzertifikat muss von dieser CA signiert sein, für Server-TLS gelten und den privaten Controller-DNS-Namen aus der Agent-Konfiguration als SAN abdecken. Halte den CA-Signaturschlüssel und den Server-Schlüssel auf dem Controller. Auf die Agenten kommt nur `host-ca.crt`.
3. Achte erneut auf den Lesezugriff für UID `10001`. Setze `RUNRS_RUNR_HOST_BIND` auf die private IP des Controller-Hosts, sofern die Agenten von einem anderen Rechner zugreifen. Erlaube Port `8443` in der privaten Firewall für die Agent-Hosts.

```sh
export RUNRS_RUNR_HOST_BIND=192.0.2.10  # durch die private IP des Controller-Hosts ersetzen
docker compose -f compose.controller.yaml -f compose.pilot.yaml up --pull always -d --wait
```

Hinterlege die Bind-Adresse, den Image-Tag und bei Bedarf die Admin-Origin in der Deployment-Umgebung oder einer lokalen `.env`. Verwende bei Neustarts und Updates dieselbe Compose-Kombination. Die Updates behalten das Volume `observer-state` im Compose-Projekt `runrs-runr-github` bei.

### Optionales Beispiel für Host-Zertifikate

Falls du keine vorhandene PKI nutzt, kannst du mit OpenSSL eine eigene Host-CA und ein Serverzertifikat erstellen. Führe das einmal im Controller-Checkout mit Schreibzugriff auf `config/` aus. Ersetze den DNS-Namen durch den Namen, den die Agenten in ihrer `controller`-URL verwenden. Überschreibe bei einem Update keine bestehende Host-CA.

```sh
umask 077
HOST_DNS=runner-controller.example.net
TLS_WORK=$(mktemp -d)
openssl req -x509 -newkey rsa:3072 -nodes -days 1825 -sha256 \
  -subj '/CN=runrs-runr Host CA' \
  -addext 'basicConstraints=critical,CA:TRUE,pathlen:0' \
  -addext 'keyUsage=critical,keyCertSign,cRLSign' \
  -keyout config/host-ca.key -out config/host-ca.crt

openssl req -new -newkey rsa:3072 -nodes -sha256 \
  -subj "/CN=$HOST_DNS" \
  -keyout config/controller.key -out "$TLS_WORK/controller.csr"

printf '%s\n' 'basicConstraints=critical,CA:FALSE' \
  'keyUsage=critical,digitalSignature,keyEncipherment' \
  'extendedKeyUsage=serverAuth' "subjectAltName=DNS:$HOST_DNS" \
  > "$TLS_WORK/controller.ext"

openssl x509 -req -in "$TLS_WORK/controller.csr" \
  -CA config/host-ca.crt -CAkey config/host-ca.key \
  -CAserial "$TLS_WORK/host-ca.srl" -CAcreateserial \
  -extfile "$TLS_WORK/controller.ext" -days 365 -sha256 -out config/controller.crt

openssl verify -purpose sslserver -verify_hostname "$HOST_DNS" \
  -CAfile config/host-ca.crt config/controller.crt
```

Gib danach UID `10001` wieder Lesezugriff auf die vier Dateien. Verteile nur `host-ca.crt` an die Agenten. Die öffentliche GitHub-Webhook-Adresse verwendet das separate, von GitHub vertrauenswürdige Zertifikat deines HTTPS-Proxys.

### Host einladen und bestätigen

Auf dem Controller, im Checkout, mit den Compose-Dateien der laufenden Installation:

```sh
umask 077
docker compose -f compose.controller.yaml -f compose.pilot.yaml \
  exec -T runrs-runr-controller hostctl -data=/state invite linux-01 > enrollment.code
```

Die Einladung gilt 15 Minuten. Übertrage sie geschützt an den Agent-Host und hinterlege sie als `enrollment_file`. Nach dem Agent-Start vergleiche den Fingerprint im Agent-Log mit **Administration → Hosts** oder der Ausgabe von `hostctl -data=/state list` im Container. Bestätige erst nach dem Abgleich über **Approve** oder den folgenden Befehl.

```sh
docker compose -f compose.controller.yaml -f compose.pilot.yaml \
  exec -T runrs-runr-controller hostctl -data=/state approve linux-01 VERIFIED_FINGERPRINT
```

Entferne die Kopien der Einladung nach erfolgreicher Anmeldung. Prüfe, dass der Agent in **Administration → Hosts** regelmäßig neue Berichte liefert. Der Agent erneuert sein Zertifikat. Behalte sein Zustandsverzeichnis bei Dienstneustarts und Updates.

## Native Installation

Das `runrs-runr-controller-linux-*.tar.gz` aus dem gewünschten Release enthält `runrs-runr-controller`, `hostctl` und `statectl`. Wähle `amd64` oder `arm64`. Starte einen dauerhaften Dienst unter einem eigenen Dienstkonto mit einem persistenten Zustandsverzeichnis. Übernimm die Argumente und Listener aus den verlinkten Compose-Dateien und passe absolute Pfade, Bind-Adressen und Dateirechte an deine Installation an. Für Webhook-Trennung im Beobachtungsmodus und Host-TLS im Pilotmodus gelten dieselben Anforderungen. [Controller-Compose](https://github.com/derDeno/runrs-runr/blob/dev/compose.controller.yaml) · [Pilot-Overlay](https://github.com/derDeno/runrs-runr/blob/dev/compose.pilot.yaml) · [Downloads](https://github.com/derDeno/runrs-runr/releases)
