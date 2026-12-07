# E02 - Skeniranje ranjivosti

**Cilj:** otkriti poznate ranjivosti (CVE) u servisima identificiranim u E01, ne samo verzije nego konkretne propuste.

**Preduvjeti:** popis otvorenih portova iz E01.

**Alat:** Nuclei 3.11.1, predlošci v10.5.4 (11734 predloška)

**Postupak:**

    nuclei -u http://10.10.10.100:8080 -u http://10.10.10.100 -u http://10.10.10.100:3500 -o nuclei_results.txt

**Ishod:** 96-97 nalaza po pokretanju (konzistentno u dva zasebna pokretanja), uključujući:
- CVE-2015-3306 (critical) - ProFTPD mod_copy, iskorišteno u E03
- CVE-2018-3760 (high) - Rails path traversal, čitanje /etc/passwd preko porta 3500
- CVE-2023-48795 Terrapin (medium) - SSH slabost
- razni info/low nalazi: nedostaju sigurnosna zaglavlja, slabi SSH algoritmi, SMB signing

**Dokazi:** evidence/E02/nuclei_results.txt

**Ograničenja:** sken traje 29-33 minute naspram ~1 minute za Nmap (E01) - veliki trade-off brzina/dubina. Nuclei izravno imenuje CVE, dok Nmap daje samo otisak verzije - treba ručno povezati verziju s ranjivošću. Nije pokrio sve servise podjednako dobro (npr. port 3500 je često javljao "unresponsive" zbog brzine odgovora).
