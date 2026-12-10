# Instalare pentru ședința 2

Pentru ședința 2 îți trebuie aceleași lucruri ca la ședința 1, dar de data asta **Wireshark trebuie să captureze pe laptopul tău**. Tot laboratorul se face pe traficul tău.

## Ce îți trebuie

| Ce | Ai deja? |
| --- | --- |
| Wireshark care **capturează** (nu doar se deschide) | vezi mai jos |
| Un browser (Chrome, Edge sau Firefox) | da |
| `curl` în terminal | da (Windows: `curl.exe`) |
| Fișierele din repo, cu folderul `lectii/02-fisiere/` | `git pull` sau ZIP nou |

## 1. Fișierele din repo

**Cu Git** (dacă ai clonat repo-ul la ședința 1):

```
cd curs-securitate
git pull
```

**Fără Git:** pe https://github.com/Sol111-Afk/curs-securitate, butonul verde **Code > Download ZIP**, apoi dezarhivezi. Descarcă din nou, nu folosi ZIP-ul vechi.

Verificare: în folderul `lectii/02-fisiere/` ai trei fișiere: `login-http.html`, `login-https.html`, `login-get.html`. Dublu click pe `login-http.html`: se deschide o pagină de login cu o bandă galbenă sus.

## 2. Wireshark

Pașii de instalare sunt în [lab-01.md](lab-01.md). Mai jos sunt problemele care apar cel mai des când **Npcap** nu se instalează pe Windows.

### Pe Windows: dacă Npcap nu se instalează

Notează mesajul exact de eroare înainte să încerci ceva.

| Ce vezi | De ce | Ce faci |
| --- | --- | --- |
| Installerul nu pornește deloc: „Windows protejează PC-ul” sau „Această aplicație nu poate rula” și nu ai opțiunea „Rulează oricum” | laptopul e în **Windows S mode**, care permite doar aplicații din Microsoft Store | Verifici: Setări > Sistem > Despre, la „Ediție” scrie „în modul S”. Ieșirea din S mode e gratuită, dar **definitivă**: o faci doar cu acordul părinților ([detalii Microsoft](https://support.microsoft.com/en-us/windows/windows-10-and-windows-11-in-s-mode-faq-851057d6-1ee9-b9e5-c30b-93baebeebc85)). Altfel, folosești Planul B de mai jos |
| „Smart App Control blocked an app” | Smart App Control din Windows 11 | Nu îl dezactiva singur. Spune-i instructorului și folosește Planul B |
| „Npcap installation failed” sau „driver installation failed” | o instalare veche, ruptă, de Npcap sau WinPcap | Panou de control > Programe > dezinstalezi **Npcap** și **WinPcap**, dacă apar. Repornești. Instalezi din nou Npcap de pe https://npcap.com/#download, cu click dreapta > **Executare ca administrator** |
| „A reboot is required” și după repornire tot nu merge | instalarea nu s-a terminat | Repornești încă o dată, apoi reinstalezi Npcap ca administrator |
| Antivirusul (altul decât Windows Defender) blochează Npcap | | Nu dezactiva antivirusul fără acordul unui părinte. Spune-i instructorului |
| „You need administrator rights” | contul tău nu e de administrator | Un părinte introduce parola de administrator |
| Wireshark pornește, dar lista de interfețe e goală | Npcap lipsește | Instalezi Npcap separat, de pe https://npcap.com/#download, apoi repornești |

Ghidul oficial Npcap: https://npcap.com/guide/npcap-users-guide.html

### Planul B pe Windows: capturezi cu `pktmon`, deschizi în Wireshark

Dacă Npcap nu se poate instala deloc, Windows are o unealtă proprie de captură: **pktmon** ([documentația Microsoft](https://learn.microsoft.com/en-us/windows-server/networking/technologies/pktmon/pktmon)). Ea capturează, iar Wireshark doar deschide fișierul, ceea ce merge și fără Npcap.

1. Deschide **PowerShell ca administrator**: Start, scrii „PowerShell”, click dreapta > **Executare ca administrator**.
2. Creezi un folder pentru capturi:
   ```
   mkdir C:\capturi
   ```
3. Pornești captura:
   ```
   pktmon start --capture --comp nics --pkt-size 0 --file-name C:\capturi\lab.etl
   ```
4. Faci ce scrie în pasul de laborator (deschizi pagina, trimiți formularul).
5. Oprești captura:
   ```
   pktmon stop
   ```
6. O transformi în format Wireshark ([documentația](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/pktmon-etl2pcap)):
   ```
   pktmon etl2pcap C:\capturi\lab.etl --out C:\capturi\lab.pcapng
   ```
7. În Wireshark: **File > Open** > `C:\capturi\lab.pcapng`.

Diferența față de Wireshark normal: nu vezi pachetele în timp real, ci doar după oprire. Pentru fiecare parte a laboratorului repeți pașii 3-7, cu alt nume de fișier (`lab1.etl`, `lab2.etl` și așa mai departe).

### Pe macOS și Linux

Pașii și problemele frecvente sunt în [lab-01.md](lab-01.md).

## 3. Verificarea finală

Înainte de ședință, bifează:

- [ ] Ai folderul `lectii/02-fisiere/` cu cele trei fișiere HTML.
- [ ] Wireshark (sau pktmon) capturează: pornești o captură, deschizi http://neverssl.com, oprești, pui filtrul `http` și vezi cererea `GET`.
- [ ] `curl.exe -I http://httpbin.org/get` (pe Windows) sau `curl -I http://httpbin.org/get` afișează `HTTP/1.1 200 OK`.

Dacă un punct nu merge, scrie-i instructorului **înainte** de ședință, cu mesajul exact de eroare (vezi regulamentul, secțiunea 8).
