# 🛡️ Unraid Hier ist die Faustregel für alles, was unbedingt auf den Cache (SSD/NVMe) gehört, um dein System flüssig zu halten:

Dieser Guide beschreibt, wie du bestehende Daten (Docker-Configs, VM-Disks, System-Images) sicher vom langsamen HDD-Array auf einen schnellen SSD-Cache-Pool verschiebst.

---

## 1. Vorbereitung (Dienste stoppen)
Damit der Mover Dateien verschieben kann, dürfen diese nicht in Benutzung sein.
* **Docker:** `Settings` -> `Docker` -> `Enable Docker` auf **No** -> `Apply`.
* **VMs:** `Settings` -> `VM Manager` -> `Enable VMs` auf **No** -> `Apply`.

---

## 2. Share-Einstellungen anpassen
Stelle für die relevanten Shares die Speicherstrategie so ein, dass der Cache das primäre Ziel ist.

### Einstellungen für `appdata`, `system` und `domains`:
| Einstellung | Wert |
| :--- | :--- |
| **Primary storage** | `cache` (oder dein Pool-Name) |
| **Secondary storage** | `Array` |
| **Mover action** | **Secondary -> Primary** |

*Hinweis: Diese Einstellung bewirkt, dass der Mover alle bereits auf dem Array vorhandenen Daten dieser Shares zurück auf den Cache schiebt.*

---

## 3. Den Verschiebeprozess (Mover) starten
1.  Gehe zum Tab **Main**.
2.  Klicke im Bereich "Array Operation" auf die Schaltfläche **Move**.
3.  Warte, bis der Vorgang abgeschlossen ist (die Schaltfläche ist währenddessen ausgegraut).

---

## 4. Erfolgskontrolle (Dynamix File Manager)
Um sicherzustellen, dass keine Reste auf dem Array verblieben sind:
1.  Klicke oben rechts auf das **Ordner-Symbol** (File Manager).
2.  Navigiere zu `/mnt/user/`.
3.  Klicke beim jeweiligen Share (z.B. `appdata`) auf das **Auge-Symbol** (Compute Share Size).
4.  **Ziel