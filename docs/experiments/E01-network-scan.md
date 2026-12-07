# E01 - Skeniranje mreže i servisa

Prvi korak u labu - pogledati što uopće radi na meti prije nego išta pokušamo.

**Cilj:** otkriti koji servisi rade na meti i koje verzije koriste, da znamo gdje dalje kopati.

**Preduvjeti:** izolirana mreža labnet (10.10.10.0/24), Kali na 10.10.10.10, meta (Metasploitable3) na 10.10.10.100, bez izlaza prema internetu.

**Alat:** Nmap

**Postupak:**

    sudo tcpdump -i eth1 -w capture.pcap
    time sudo nmap -sS -sV -p- -T4 10.10.10.100 -oA nmap_full

**Ishod:** 14 otvorenih portova, dosta njih sa starim i poznato ranjivim verzijama:
- ProFTPD 1.3.5 (21)
- OpenSSH 6.6.1p1 (22)
- Apache 2.4.7 (80)
- Samba 3.X-4.X (139, 445)
- MySQL bez autentikacije (3306)
- UnrealIRCd (6667, 6697, 8067)
- Jetty 8.1.7 (8080)
- WEBrick/Ruby 2.3.8 (3500)

**Dokazi:** evidence/E01/nmap_full.nmap, .xml, .gnmap, capture.pcap

**Ograničenja:** sken traje oko pola minute do minutu, ovisno o opterećenju; UDP portovi nisu skenirani; verzije servisa su samo "banner" otisak, ne garantirano točna build verzija.
