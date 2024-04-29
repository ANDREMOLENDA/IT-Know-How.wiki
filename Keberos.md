# Allgemein
Die zur Authentifizierung genutzten Kerberos Tickets werden digital signiert und verschlüsselt. DES, RC4, AES sind übliche und unterschiedlich sichere Algorithmen. DES ist unsicher und auch RC4 darf wohl als geknackt gelten, so dass heute AES gesetzt sein sollte. Diese Seite begleitet den Wechsel von DES/RC4 zu AES.

Abb. Kerberos Ticket Ablauf
![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/98d9ab60-97b5-4ef9-b560-6b07c8931156)


## Fehlerursachen::
* Wenn Sie kein Kerberos-Ticket bekommen, dann hat der Service entweder gar nicht mitgeteilt, dass er "NEGOTIATE" anbietet
* Der Client konnte den KDC nicht fragen 
* Der KDC hat den SPN nicht gefunden. 

Wenn der Client aber ein Ticket hat, dann sind all diese Punkte erledigt und es stellt sich nur noch die Frage, warum der Service das Ticket nicht akzeptiert.

[KDC Eventlog](https://www.msxfaq.de/windows/kerberos/kerberos_rc4_abschaltung.htm#audit__kdc_eventlog)
Der zweite Ort ist das Eventlog, welches Sie auf dem DC, genauer dem KDC, erst noch aktivieren müssen. Ich nutze dazu gerne die "Default Domain Controller"-Policy, damit alle Server auch abgedeckt sind.
![image](https://github.com/ANDREMOLENDA/IT-Know-How/assets/61452775/d2d9865c-8ae2-4dcd-a34f-0aedecc414c6)


https://www.msxfaq.de/windows/kerberos/kerberos_rc4_abschaltung.htm