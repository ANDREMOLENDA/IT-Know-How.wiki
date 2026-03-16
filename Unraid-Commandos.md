# 🛡️ Unraid Notfall-Cheat-Sheet: Hardware & GUI Recovery

Dieses Dokument enthält die wichtigsten Befehle zur Fehlerdiagnose bei Hardware-Hängern, Netzwerkproblemen und GUI-Abstürzen auf einem Unraid-Server.

---

## 1. Diagnose & Hardware-Check
*Prüfung, ob die Hardware (Festplatten, Netzwerkkarten) vom System erkannt wird.*

| Befehl | Bedeutung |
| :--- | :--- |
| `lspci | grep -i ether` | Prüft, ob der Netzwerk-Controller physisch am PCI-Bus erkannt wird. |
| `ls -l /sys/class/net` | Listet alle verfügbaren Netzwerkschnittstellen (physisch & virtuell) auf. |
| `time smartctl -i /dev/sdX` | Fragt die Identität einer Platte ab. Dauer > 1s deutet auf Hardware-Defekt hin. |
| `lsblk` | Listet alle Blockgeräte (HDDs/SSDs) und deren Partitionen auf. |
| `ls -l /dev/disk/by-id` | Ordnet Linux-Namen (z.B. `sda`) der physischen Seriennummer zu. |

---

## 2. Netzwerk-Management
*Wiederherstellung der IP-Verbindung und Erreichbarkeit.*

| Befehl | Bedeutung |
| :--- | :--- |
| `ifconfig -a` | Zeigt alle Netzwerkkarten an (auch inaktive). |
| `ip link show` | Moderne Anzeige des Status aller Netzwerkschnittstellen. |
| `ping -c 3 192.168.178.1` | Testet die Verbindung zum Router (z.B. FritzBox). |
| `ifconfig eth0 [IP] up` | Erzwingt manuell eine IP-Adresse für die Schnittstelle `eth0`. |
| `/etc/rc.d/rc.inet1 restart` | Startet den kompletten Netzwerk-Dienst von Unraid neu. |

---

## 3. System- & GUI-Reparatur
*Neustart hängender Dienste und Fehleranalyse.*

| Befehl | Bedeutung |
| :--- | :--- |
| `/etc/rc.d/rc.nginx restart` | Startet den Webserver (die GUI-Oberfläche) neu. |
| `/etc/rc.d/rc.php-fpm restart` | Startet den PHP-Dienst (die "Logik" hinter der GUI) neu. |
| `dmesg | tail -n 50` | Zeigt die letzten 50 System-Fehlermeldungen des Kernels an. |
| `htop` | Interaktive Prozessliste (CPU-Auslastung prüfen). |
| `ps aux | grep D` | Sucht nach Prozessen im "D-State" (warten blockiert auf Hardware). |

---

## 4. Dateisystem-Eingriffe (Flash-Drive)
*Manipulation der Konfigurationsdateien auf dem USB-Stick.*

| Befehl | Bedeutung |
| :--- | :--- |
| `mv [Quelle] [Ziel]` | Verschiebt oder benennt Dateien um (z.B. zum Deaktivieren von Plugins). |
| `rm /boot/config/network.cfg` | Löscht die Netzwerkkonfiguration (Reset auf Standardwerte). |
| `poweroff` | Fährt den Server sicher herunter. |
| `reboot` | Startet den Server neu. |

---

> **Wichtiger Hinweis:** Wenn die GUI nicht lädt, starte die Suche immer mit `dmesg | tail`. Achte auf rote Zeilen mit den Schlagworten "ATA", "timeout" oder "critical medium error".