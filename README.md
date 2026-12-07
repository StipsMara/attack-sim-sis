# Attack Sim - SiS

Projekt iz kolegija Sigurnost informacijskih sustava, FOI. Izolirani virtualni lab za analizu napadnih tehnika, usporedbu alata i povezivanje ranjivosti u napadne putove.

Tim: 3 studenta, podjela po domenama (mreža/servisi, identitet/AD, OS/endpoint, kontejneri/infrastruktura).

## Lab

- Kali Linux (napadač) - 10.10.10.10
- Metasploitable3 (meta) - 10.10.10.100
- Izolirana mreža labnet, bez izlaza prema van prema ciljevima

## Eksperimenti

Vidi docs/experiments/ za svaki eksperiment (cilj, postupak, ishod, dokazi, ograničenja).
Dokazi (pcap snimke, izvještaji alata) su u evidence/.

- E01 - skeniranje mreže i servisa
- E02 - skeniranje ranjivosti
- E03 - exploit ProFTPD (CVE-2015-3306)
- E04 - eskalacija privilegija (PwnKit, CVE-2021-4034)
- E05 - UnrealIRCd backdoor (negativan rezultat)
- E06 - Samba usermap_script (negativan rezultat)
- E07 - path traversal Rails aplikacije (CVE-2018-3760)
- E08 - SSH brute-force (Hydra vs Metasploit)
- E09 - eskalacija privilegija preko sudo misconfiguracije
- E10 - password cracking (John the Ripper vs Hashcat)
- E11 - Apache Continuum RCE (izravan root pristup)
- E12 - Drupalgeddon2 (negativan rezultat - PHP inkompatibilnost)
