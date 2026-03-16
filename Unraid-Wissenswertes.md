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

Warum gerade diese drei?
Performance: SSDs haben fast keine Zugriffszeiten. Datenbanken (wie in Plex oder MariaDB) machen tausende kleine Schreib-/Lesevorgänge pro Sekunde. Eine HDD schafft das schlicht nicht flüssig.

Lautstärke & Strom: Wenn appdata auf dem Array liegt, gehen deine Festplatten nie in den Standby (Spin-down), weil ständig irgendein Docker-Container im Hintergrund loggt oder prüft. Das frisst Strom und nervt durch ständiges Rattern.

Verschleiß: HDDs mögen keine permanenten kleinen Schreibzugriffe. SSDs stecken das locker weg.
