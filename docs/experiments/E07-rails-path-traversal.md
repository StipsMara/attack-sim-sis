# E07 - Čitanje datoteka preko Rails path traversal (CVE-2018-3760)

**Cilj:** ručno potvrditi i iskoristiti ranjivost otkrivenu automatski u E02 (Nuclei) - čitanje proizvoljnih datoteka na serveru preko Sprockets/Rails aplikacije.

**Preduvjeti:** WEBrick/Rails aplikacija na portu 3500 (iz E01), konkretan ranjiv URL identificiran u E02.

**Alat:** curl (ručna provjera, bez automatiziranog alata)

**Postupak:**

    curl "http://10.10.10.100:3500/assets/file:%2f%2f/opt/readme_app/app/assets/images/%252e%252e/%252e%252e/%252e%252e/%252e%252e/%252e%252e/%252e%252e/etc/passwd"

**Ishod:** potpuno pročitan /etc/passwd s udaljenog servera, bez autentikacije. Datoteka uključuje i niz dodatnih korisničkih računa (leia_organa, luke_skywalker, han_solo, itd.) - namjerno ugrađeni "flag" računi u Metasploitable3, vjerojatan trag za SSH brute-force vježbu.

**Dokazi:** evidence/E07/passwd_leak2.txt, evidence/E07/capture.pcap

**Napomena:** prvi pokušaj s jednostavnijom putanjom (direktan "../" niz) je blokiran od strane aplikacije (Sprockets::FileOutsidePaths), dok je složenija, dvostruko URL-encodana putanja identificirana u Nuclei skeniranju (E02) uspješno zaobišla zaštitu. Dobar primjer zašto je vrijedno ponoviti nalaz automatskog alata ručno - točan payload je presudan.

**Ograničenja:** ograničeno na čitanje datoteka (information disclosure), bez izravnog izvršavanja koda.
