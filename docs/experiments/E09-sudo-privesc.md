# E09 - Eskalacija privilegija preko sudo NOPASSWD misconfiguracije

**Cilj:** nakon dobivanja pristupa kao korisnik vagrant (E08), provjeriti sudo ovlasti i eskalirati na root, te usporediti ovaj put eskalacije s PwnKit exploitom iz E04.

**Preduvjeti:** validni SSH pristup kao vagrant (lozinka vagrant, otkriveno u E08).

**Alat:** sudo (ugrađen alat operacijskog sustava), bez potrebe za dodatnim exploit frameworkom.

**Postupak:**

    ssh vagrant@10.10.10.100
    sudo -l
    sudo whoami
    sudo id
    sudo cat /etc/shadow | head -5

**Ishod:** `sudo -l` pokazuje da vagrant ima pravo `(ALL : ALL) NOPASSWD: ALL` - odnosno smije izvršiti bilo koju naredbu kao root, bez unosa lozinke. Ovo je izravna, trivijalna eskalacija privilegija - nema potrebe za exploit kodom, CVE-om ili memory corruption tehnikom poput PwnKit-a (E04). `sudo whoami` i `sudo id` potvrđuju root pristup, a `sudo cat /etc/shadow` dokazuje čitanje zaštićene datoteke dostupne samo rootu.

Usporedba s E04 (PwnKit): PwnKit je zahtijevao poznavanje specifične CVE ranjivosti (CVE-2021-4034) u polkit/pkexec binary-ju i njegovo ručno iskorištavanje, dok je ovaj put eskalacije posljedica loše sigurnosne konfiguracije (prekomjerna sudo prava dodijeljena standardnom korisniku) - čest i realan nalaz u penetracijskim testovima, often važniji od tehnički kompleksnijih exploita jer se događa zbog ljudske pogreške u konfiguraciji, ne softverskog bug-a.

**Dokazi:** evidence/E09/capture.pcap, evidence/E09/sudo_privesc.txt

**Ograničenja:** ovisi isključivo o konfiguraciji /etc/sudoers na cilju - nije prenosivo na sustave gdje korisnici nemaju proširena sudo prava. Ne predstavlja ranjivost softvera nego propust u konfiguraciji odgovornosti (misconfiguration), pa ga neki vulnerability scanneri (poput Nuclei u E02) ne bi niti otkrili jer ne traže takve propuste - dodatan argument da automatski alati ne pokrivaju sve klase ranjivosti.
