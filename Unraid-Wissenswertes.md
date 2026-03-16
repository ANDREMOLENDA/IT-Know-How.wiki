<html>
<body>
<!--StartFragment--><html><head></head><body><p data-path-to-node="1" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Hier ist die Faustregel für alles, was <b data-path-to-node="1" data-index-in-node="39" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">unbedingt</b> auf den Cache (SSD/NVMe) gehört, um dein System flüssig zu halten:</p><h3 data-path-to-node="2" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Diese Shares gehören auf den Cache:</h3>
Share | Warum? | Einstellung (Primary Storage)
-- | -- | --
appdata | Hier liegen die Datenbanken und Konfigurationen deiner Docker. Wenn die auf dem Array liegen, ist dein Plex-Menü träge oder deine Nextcloud langsam. | Cache
system | Enthält das docker.img und die Libvirt-Daten (für VMs). Wenn das auf dem Array liegt, bremst es das gesamte System aus. | Cache
domains | Das sind die virtuellen Festplatten deiner VMs (Windows, Linux etc.). Eine VM von einer HDD zu starten, fühlt sich an wie Computer-Steinzeit. | Cache

</body></html><!--EndFragment-->
</body>
</html>