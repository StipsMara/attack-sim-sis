# E06 - Samba usermap_script (negativan rezultat)

**Cilj:** iskoristiti poznatu CVE-2007-2447 ranjivost (Samba "usermap_script" backdoor/command injection) na cilju 10.10.10.100 i dobiti remote shell.

**Preduvjeti:** Kali (10.10.10.10) i Metasploitable3 (10.10.10.100) na istoj internoj mreži (labnet), Samba servis dostupan i vidljiv preko porta 139/445 (potvrđeno u E01 nmap skeniranju).

**Alat:** Metasploit Framework (exploit/multi/samba/usermap_script), smbclient (ručna provjera).

**Postupak:**

    search samba usermap
    use exploit/multi/samba/usermap_script
    set RHOSTS 10.10.10.100
    show options
    set VERBOSE true
    run

Modul je prijavio da pokušava iskoristiti cilj, no sesija nije otvorena ni uz uključen verbose ispis. Ručno je zatim provjerena dostupnost Samba servisa:

    smbclient -L //10.10.10.100 -N

Ispis je pokazao listu dijeljenih resursa (shares), uključujući i neobičan "VulnPrinter" share. Pokušaj spajanja na njega je odbijen (tree connect failed / access denied), što ukazuje da share postoji kao mamac/dekoracija, ali bez stvarno iskoristive ranjivosti iza njega.

**Ishod:** exploit nije uspio - modul ne otvara sesiju protiv ove instalacije Samba servisa. Ručna provjera potvrđuje da je servis dostupan i da share-ovi postoje, ali "usermap_script" mehanizam (ranjivi smb.conf config koji omogućuje command injection kroz username polje) očito nije prisutan ili je drugačije konfiguriran u ovoj verziji Metasploitable3 builda.

**Dokazi:** evidence/E06/capture.pcap (snimljen promet tijekom pokušaja exploita i smbclient provjere).

**Ograničenja:** negativan rezultat - exploit je specifičan za točnu rastavu smb.conf datoteke na starijim Samba verzijama, koja u ovom targetu očito nije identično replicirana unatoč dostupnosti servisa. Ovo je dobar primjer zašto je bitno razlikovati "servis je prisutan i ima otvoren port" od "specifična ranjiva konfiguracija je prisutna" - verzija/banner sam po sebi nije dovoljan dokaz iskoristivosti, slično kao kod E05.
