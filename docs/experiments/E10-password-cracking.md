# E10 - Password cracking (John the Ripper vs Hashcat)

**Cilj:** nakon dobivanja root pristupa (E09), izvući hash-eve lozinki iz /etc/shadow i usporediti John the Ripper i Hashcat po pristupu i brzini probijanja.

**Preduvjeti:** root pristup na cilju (iz E09), dostupan rockyou.txt rječnik (/usr/share/wordlists/).

**Alat:** John the Ripper (--format=md5crypt), Hashcat (-m 500, CPU/OpenCL backend).

**Postupak:**

Izvučen je cijeli /etc/shadow preko ssh+sudo:

    ssh vagrant@10.10.10.100 'sudo cat /etc/shadow' > shadow_dump.txt

Pronađeno je 15 MD5-crypt ($1$) hash-eva vezanih uz "flag" korisničke račune (Star Wars imena) te jedan SHA512-crypt ($6$) hash za vagrant korisnika.

John the Ripper je pokrenut protiv svih 15 MD5-crypt hash-eva kroz cijeli rockyou.txt rječnik (14 milijuna lozinki):

    john --format=md5crypt shadow_dump.txt --wordlist=/usr/share/wordlists/rockyou.txt

Hashcat je pokrenut protiv istih hash-eva, ali s manjim, ciljano sastavljenim rječnikom od 20 Star Wars tematskih lozinki (starwars, theforce, skywalker, vader1, itd.):

    hashcat -m 500 --username -a 0 md5crypt_hashes.txt starwars_wordlist.txt

**Ishod:** niti jedan alat nije uspio probiti ijedan od 15 hash-eva. John je prošao cijeli rockyou.txt (26 min 24 sek, ~133.000 kombinacija/s) bez pogotka - lozinke korištene za ove račune očito nisu dio generičkog curry rječnika. Hashcat je kroz ciljani rječnik od 20 tematskih riječi također prošao bez pogotka, ali je zanimljivo da je radio samo ~431 H/s u "Pure Kernel" CPU modu (bez GPU akceleracije), dok je John na istom hardveru postizao znatno veću propusnost. Ovo je važna usporedba: Hashcat je prvenstveno dizajniran za GPU akceleraciju i gubi svoju glavnu prednost na sustavu bez grafičke kartice, dok je John-ova CPU-optimizirana implementacija (multi-threaded, SIMD) brža u ovom okruženju bez GPU-a.

**Dokazi:** evidence/E10/shadow_dump.txt, evidence/E10/md5crypt_hashes.txt, evidence/E10/starwars_wordlist.txt, evidence/E10/capture.pcap

**Ograničenja:** negativan rezultat za probijanje lozinki - stvarne lozinke "flag" računa nisu identificirane niti generičkim niti ciljanim malim rječnikom u raspoloživom vremenu. Veći/pametniji ciljani rječnik (npr. kombinacije imena lika + brojeva, ili mask napad) mogao bi dati rezultat uz više vremena. Usporedba Hashcat/John brzine vrijedi samo za CPU-only okruženje ovog laboratorija - na sustavu s GPU-om Hashcat bi vjerojatno znatno nadmašio John.
