# 🛡️ Unraid Hier ist die Faustregel für alles, was unbedingt auf den Cache (SSD/NVMe) gehört, um dein System flüssig zu halten:

---

## 1. Was gehöhrt Wohin?
*Prüfung, ob die Hardware (Festplatten [Pool (Cache) = SSD ] Array = HDD)

| Share| Warum? | Einstellung (Primary Storage)
| :--- | :--- |:--- |
| `appdata` | Hier liegen die Datenbanken und Konfigurationen deiner Docker. Wenn die auf dem Array liegen, ist dein Plex-Menü träge oder deine Nextcloud langsam.` | Cache |
| `system` | Enthält das docker.img und die Libvirt-Daten (für VMs). Wenn das auf dem Array liegt, bremst es das gesamte System aus. | Cache
| `domains` | Das sind die virtuellen Festplatten deiner VMs (Windows, Linux etc.). Eine VM von einer HDD zu starten, fühlt sich an wie Computer-Steinzeit. | Cache

---
