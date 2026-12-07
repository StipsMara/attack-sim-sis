# E08 - SSH brute-force / password spray

**Cilj:** iskoristiti korisnička imena otkrivena u E07 (iz /etc/passwd leaka) za brute-force napad na SSH servis cilja, te usporediti Hydru i Metasploit modul po brzini i načinu rada.

**Preduvjeti:** SSH servis dostupan na 10.10.10.100:22 (potvrđeno u E01 nmap skeniranju), lista korisničkih imena iz E07 (leia_organa, luke_skywalker, han_solo) proširena standardnim Metasploitable3 računima (vagrant, msfadmin, root).

**Alat:** Hydra (thc-hydra) i Metasploit Framework (auxiliary/scanner/ssh/ssh_login), ssh klijent za ručnu potvrdu.

**Postupak:**

Pripremljena je lista od 6 korisničkih imena i 6 lozinki (36 kombinacija ukupno). Prvo Hydra:

    hydra -L userlist.txt -P passlist.txt ssh://10.10.10.100 -t 4 -o hydra_results.txt

Zatim identična kombinacija kroz Metasploit, mjereno naredbom `time`:

    use auxiliary/scanner/ssh/ssh_login
    set RHOSTS 10.10.10.100
    set USER_FILE userlist.txt
    set PASS_FILE passlist.txt
    set STOP_ON_SUCCESS true
    run

Na kraju ručna potvrda s otkrivenim kredencijalima:

    ssh vagrant@10.10.10.100

**Ishod:** oba alata su uspješno pronašla par `vagrant:vagrant`. Hydra je završila u ~18 sekundi, dok je Metasploit modul trebao ~65 sekundi za identičan skup kombinacija (36 pokušaja) - razlika dolazi iz Ruby/MSF frameworka koji uz svaki pokušaj radi dodatnu session-management logiku, dok je Hydra lagani C alat specijaliziran isključivo za brute-force. Metasploit je zauzvrat odmah otvorio interaktivnu sesiju (session 1) nakon uspjeha, dok Hydra samo prijavljuje pronađeni par i zahtijeva ručno spajanje. Ručna SSH prijava potvrđuje puni pristup (shell kao korisnik vagrant). Dodatno je uočeno da je `vagrant` član `sudo` grupe, što otvara alternativni put do root pristupa (uz lozinku) pored PwnKit eskalacije iz E04.

**Dokazi:** evidence/E08/capture.pcap, evidence/E08/hydra_results.txt, evidence/E08/userlist.txt, evidence/E08/passlist.txt

**Ograničenja:** testirano je samo 6x6 kombinacija s unaprijed poznatim/pogađanim lozinkama (slaba/default lozinka), ne stvarni rječnički napad (rockyou.txt) koji bi na produkcijskom sustavu s rate-limitingom ili fail2ban zaštitom vjerojatno bio blokiran ili znatno sporiji. Star Wars korisnički računi (leia_organa, luke_skywalker, han_solo) nisu probijeni ovim malim rječnikom lozinki - za njih bi trebao veći/ciljaniji password list.
