# 🛡️ Unraid Hier ist die Faustregel für alles, was unbedingt auf den Cache (SSD/NVMe) gehört, um dein System flüssig zu halten:

# Unraid: Cache-Optimierung (Appdata, System, Domains)

Um die Performance zu maximieren und das Hochfahren der HDDs (Spin-up) zu minimieren, sollten diese drei Shares komplett auf dem Cache liegen.

## 1. Schritt: Dienste deaktivieren
* **Docker:** `Settings` > `Docker` > `Enable Docker: No` > `Apply`
* **VMs:** `Settings` > `VM Manager` > `Enable VMs: No` > `Apply`

## 2. Schritt: Share-Konfiguration (Verschieben erzwingen)
Stelle für `appdata`, `system` und `domains` folgendes ein:

* **Primary storage:** `cache` (Dein SSD-Pool)
* **Secondary storage:** `Array`
* **Mover action:** `Array -> Cache` (oder `Secondary -> Primary`)

## 3. Schritt: Mover starten
* Gehe zu `Main` > `Mover` > `Move now`.
* Warten, bis der Prozess beendet ist.

## 4. Schritt: Dauerhafte Einstellung (Wichtig!)
Sobald alles auf dem Cache liegt, kannst du die Einstellung so lassen, damit neue Daten direkt auf dem Cache landen. Der Mover wird dann zukünftig versuchen, diese Shares immer auf dem Cache zu halten.

## 5. Schritt: Dienste wieder aktivieren
* Docker & VMs in den Settings wieder auf **Yes** stellen.