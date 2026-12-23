## Welche Daten bleiben

| Daten | Verhalten |
| --- | --- |
| Vorgezogene Linux-Runner-Images und das Hilfsimage | Liegen im Docker-Image-Store des Hosts. Der Agent nutzt die lokal gepullten Varianten, passend zur Host-Architektur. Alte ungenutzte Profile oder Versionstags können bei einer geplanten Wartung am Host entfernt werden. |
| General, Docker-Builds | Der eigene Job-Daemon räumt nach dem Auftrag Job-Container, -Netzwerke, -Volumes und -Images auf. Sein dedizierter Builder-Cache bleibt bestehen. Vor dem nächsten Einsatz pruned der Agent dort ungenutzte Build-Einträge ab 24 Stunden. |
| General, Pakete | npm und pip verwenden auf dem Host wiederverwendbare Download-Caches. `node_modules` und installierte Python-Umgebungen gehören in den Job-Workspace. |
| Android | Pub- und Gradle-Downloads werden lokal wiederverwendet. Gradle-/Pub-Home und Workspace sind pro Job getrennt. Flutter und Android SDK kommen aus dem Image. |
| macOS | Pub-Downloads und SwiftPM-Caches bleiben lokal. Job-Home, Derived Data und jobbezogene Schlüsseldateien werden bereinigt. Xcode bleibt auf dem Mac und Runner/Flutter kommen aus lokalen Vorlagen. |

Die verwalteten Cache-Bereiche sind nach GitHub-Installation, Profil, Architektur und `cache_version` getrennt. Der erste Job eines neuen Cache-Bereichs lädt seine Abhängigkeiten nach Bedarf. Es gibt keinen zentralen Paketserver zu befüllen. Downloads kommen weiterhin aus den im Projekt konfigurierten Repositories und Registries.

## Paket-Caches begrenzen

Unter **Administration → Resource policies** kannst du je Host oder Profil **Cache budget (bytes)** und **Cache age (hours)** setzen. Nutze zum Beispiel `24` Stunden, wenn inaktive Paket-Caches ungefähr einen Tag wiederverwendet werden sollen. Die Altersgrenze bezieht sich auf inaktive Cache-Bereiche. Aktive Bereiche bleiben erhalten. Bei Speicherknappheit räumt der Agent inaktive Bereiche nach letzter Nutzung auf und misst den freien Platz erneut. Die 24-Stunden-Regel des Docker-Build-Caches kommt separat aus dem General-Profil.

Wenn ein Toolchain-Update inkompatible Cache-Daten verursachen kann, ändere `cache_version` im Agent-Profil, etwa von `node24-py312-docker29` auf die passende neue Kennung. Alte inaktive Cache-Bereiche lassen sich weiterhin über die Limits abbauen. Nutze den Dashboard-Status für aktive Aufträge und vermeide globale Docker-Prunes als reguläre Cache-Wartung.

## Slots dimensionieren

| Ort | Einstellung |
| --- | --- |
| Agent unter Linux | `parallel` erlaubt einen oder zwei lokale Slots. `profiles.<profil>` definiert CPU, RAM und minimale freie Kapazität für den Runner. General mit Docker zieht die Daemon-Anteile für RAM und CPU aus diesem Budget ab. |
| Agent unter macOS | Ein lokaler Slot. `profile.cpus`, `memory_bytes` und `min_free_bytes` dienen der Zulassung anhand der freien Host-Ressourcen. |
| **Controller setup → Network** | **Parallel jobs per Linux host** begrenzt die Slots je Linux-Host. Der Mac meldet einen lokalen Slot. |
| **Controller setup → Resource budgets** | CPU, RAM und Mindestplattenspeicher je Profil. **Concurrent jobs for this profile** begrenzt die parallelen Slots dieses Profils. Lege die Werte vor dem Download eines Host-Bundles fest. |
| Administration | Reserven, Cache-Budgets und Altersgrenzen zusätzlich zur Grundkonfiguration. |

Für bereits installierte Hosts übernimmst du Änderungen an den lokalen Agent-Limits in einer Wartung in die Agent-Konfiguration. Der Controller berücksichtigt seine Planungsbudgets ebenfalls. Starte auf neuen Hosts mit einem Slot. Dimensioniere Gradle-Heap, Browser-Worker und Docker-Daemon innerhalb des jeweiligen Budgets. Beispiele für Umrechnung sind `1073741824` Byte für 1 GiB und `4294967296` Byte für 4 GiB. Freier SSD-Platz für Workspace und Docker ist ebenso relevant wie RAM. [Linux-Profile konfigurieren](Linux-Agent-installieren) · [Fehlerbehebung](Fehlerbehebung#der-runner-host-hat-zu-wenig-speicher)
