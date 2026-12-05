# Instalare pentru ședința 1

Ce trebuie să ai pe laptop **înainte** de ședința 1. Durează cam 20-30 de minute. Dacă te blochezi, notează exact mesajul de eroare (sau fă o captură de ecran) și uită-te la secțiunea „Probleme frecvente” a sistemului tău.

## Ce îți trebuie

| Ce | La ce folosește | Windows | macOS | Linux |
| --- | --- | --- | --- | --- |
| **Wireshark** | vezi traficul de rețea | de instalat | de instalat | de instalat |
| **Git** | descarci și actualizezi repo-ul cursului | de instalat | de instalat | de obicei există |
| `nslookup`, `curl`, `traceroute` | comenzi de rețea din terminal | există deja | există deja | uneori lipsesc |
| **Chrome sau Firefox** | laboratorul web | probabil ai deja | probabil ai deja | probabil ai deja |
| **Cont TryHackMe** | tema de după ședință | https://tryhackme.com | | |
| **Cont PortSwigger Academy** | de la ședința 4, îl faci acum | https://portswigger.net/users/register | | |

Ai nevoie de drepturi de administrator pe laptop. Pe un laptop de la școală, de obicei nu le ai: spune-i instructorului înainte de ședință.

Părinții tăi trebuie să știe ce conturi îți faci.

---

## Windows

### Wireshark

1. Descarcă de pe https://www.wireshark.org/download.html varianta **Windows x64 Installer**. (Dacă laptopul are procesor ARM, de exemplu un Surface cu Snapdragon, alege **Windows Arm64 Installer**.)
2. Rulează installerul și lasă opțiunile implicite.
3. **Important:** când ajungi la ecranul **Packet Capture**, lasă bifat **Install Npcap**. Fără Npcap, Wireshark deschide fișiere, dar nu poate captura nimic.
4. Se deschide installerul Npcap. Lasă opțiunile implicite și dă Install.
5. Repornește laptopul.

Nu instala Wireshark cu `winget`: instalarea automată sare peste Npcap.

### Git

1. Descarcă de pe https://git-scm.com/download/win și rulează installerul cu opțiunile implicite.
2. Sau, din PowerShell: `winget install --id Git.Git -e`

### Comenzile de rețea

Există deja. Deschide **PowerShell** (Start, scrii „PowerShell”) și verifică:

```powershell
nslookup example.com
curl.exe -I http://neverssl.com
tracert -h 3 example.com
```

În PowerShell scrie întotdeauna `curl.exe`, nu `curl`. Fără `.exe`, PowerShell rulează altă comandă, cu alt rezultat.

### Probleme frecvente pe Windows

| Ce vezi | De ce | Ce faci |
| --- | --- | --- |
| Wireshark pornește, dar lista de interfețe e goală | Npcap nu e instalat | Descarci Npcap de pe https://npcap.com/#download, îl instalezi, repornești |
| „The NPF driver isn't running” | serviciul Npcap e oprit | Repornești laptopul. Dacă nu merge, reinstalezi Npcap |
| Vezi interfețe, dar nu știi pe care s-o alegi | | Alege-o pe cea cu graficul în mișcare, de obicei **Wi-Fi** sau **Ethernet** |
| Captura e goală, deși navighezi | ai ales interfața greșită, sau ai un VPN pornit | Alege altă interfață. Oprește VPN-ul pe durata laboratorului |
| „Windows protected your PC” la installer | SmartScreen, pentru fișiere descărcate | „More info” > „Run anyway”, doar dacă fișierul vine de pe wireshark.org |
| Antivirusul blochează Npcap | unele antivirusuri îl confundă cu ceva periculos | Spune-i instructorului. Nu dezactiva antivirusul fără să întrebi un părinte |
| „You need administrator rights” | contul tău nu e de administrator | Ceri unui părinte să introducă parola de administrator |
| `curl` afișează un tabel ciudat sau o eroare roșie | ai scris `curl` în loc de `curl.exe` | Scrie `curl.exe` |
| `nslookup` răspunde „Non-authoritative answer” | nu e o eroare | E normal: răspunsul vine din cache-ul unui server DNS |

---

## macOS

Întâi află ce procesor are Mac-ul: meniul  > **About This Mac**. Dacă scrie **Chip Apple M1/M2/M3/M4**, e **Apple Silicon**. Dacă scrie **Processor Intel**, e **Intel**.

### Wireshark

1. Descarcă de pe https://www.wireshark.org/download.html varianta potrivită: **macOS Arm Disk Image** pentru Apple Silicon, **macOS Intel Disk Image** pentru Intel. Dacă nu ești sigur, **macOS Universal Disk Image** merge pe amândouă.
2. Deschide fișierul `.dmg` și trage **Wireshark** în **Applications**.
3. **Important:** în aceeași fereastră `.dmg` există **Install ChmodBPF.pkg**. Rulează-l. Fără el, Wireshark nu are voie să captureze.
4. Tot acolo e și **Add Wireshark to the system path.pkg**. Rulează-l și pe el (opțional, dar util).
5. Deconectează-te din contul de utilizator și reconectează-te (sau repornește).

Varianta cu Homebrew, dacă îl ai deja instalat:

```bash
brew install --cask wireshark-app
brew install --cask wireshark-chmodbpf
```

### Git

Deschide **Terminal** (Cmd+Space, scrii „Terminal”) și rulează:

```bash
git --version
```

Dacă nu e instalat, macOS îți propune singur să instaleze **Command Line Tools**. Accepți și aștepți câteva minute.

### Comenzile de rețea

Există deja. Verifică în Terminal:

```bash
nslookup example.com
curl -I http://neverssl.com
traceroute -m 3 example.com
```

### Probleme frecvente pe macOS

| Ce vezi | De ce | Ce faci |
| --- | --- | --- |
| „You don't have permission to capture on that device” | ChmodBPF nu e instalat sau nu s-a aplicat | Rulezi **Install ChmodBPF.pkg** din `.dmg`, apoi te deconectezi și te reconectezi. Dacă nu mai ai `.dmg`-ul: Wireshark > **About Wireshark** > tabul **Folders** > dublu click pe **macOS Extras**, acolo e pachetul |
| „Wireshark is damaged and can't be opened” sau „can't be opened” | ai descărcat varianta greșită (Intel/Arm) sau descărcarea s-a întrerupt | Descarci din nou varianta corectă |
| „Wireshark can't be opened because Apple cannot check it” | Gatekeeper | Click dreapta pe Wireshark > **Open** > **Open** |
| Nu vezi interfața Wi-Fi | | Pe Mac, Wi-Fi-ul e de obicei **en0** |
| macOS cere permisiune pentru „Local Network” | | Accepți |
| Captura e goală, deși navighezi | VPN pornit, sau ai ales `lo0` | Oprești VPN-ul și alegi `en0` |
| `xcrun: error: invalid active developer path` la `git` | Command Line Tools lipsesc (des după un update de macOS) | `xcode-select --install` |

---

## Linux

Comenzile de mai jos sunt pentru cele mai comune distribuții. Dacă nu știi pe care o ai: `cat /etc/os-release`.

### Wireshark

**Ubuntu, Debian, Linux Mint:**

```bash
sudo apt update
sudo apt install wireshark
```

În timpul instalării apare întrebarea **„Should non-superusers be able to capture packets?”**. Alege **Yes**.

**Fedora:**

```bash
sudo dnf install wireshark
```

**Arch, Manjaro:**

```bash
sudo pacman -S wireshark-qt
```

**Pe toate:** te adaugi în grupul `wireshark`, apoi te **deconectezi și te reconectezi** (sau repornești):

```bash
sudo usermod -aG wireshark $USER
```

Verifici după reconectare:

```bash
groups
```

În listă trebuie să apară `wireshark`.

Nu porni Wireshark cu `sudo`. Merge, dar e o practică proastă: rulezi ca root un program care citește date venite din rețea.

### Git și comenzile de rețea

| Distribuție | Comandă |
| --- | --- |
| Ubuntu, Debian, Mint | `sudo apt install git curl bind9-dnsutils traceroute` |
| Fedora | `sudo dnf install git curl bind-utils traceroute` |
| Arch, Manjaro | `sudo pacman -S git curl bind traceroute` |

Verifici:

```bash
nslookup example.com
curl -I http://neverssl.com
traceroute -m 3 example.com
```

### Probleme frecvente pe Linux

| Ce vezi | De ce | Ce faci |
| --- | --- | --- |
| „Couldn't run dumpcap in child process: Permission denied” sau „You don't have permission to capture” | nu ești în grupul `wireshark` sau nu te-ai reconectat | `sudo usermod -aG wireshark $USER`, apoi deconectare și reconectare. Verifici cu `groups` |
| Pe Ubuntu ai ales „No” la întrebarea despre non-superusers | | `sudo dpkg-reconfigure wireshark-common`, alegi **Yes**, apoi comanda `usermod` de mai sus și reconectare |
| `groups` nu arată `wireshark` nici după reconectare | sesiunea grafică e încă cea veche | Repornește laptopul |
| Grupul `wireshark` nu există | pachetul nu l-a creat (rar) | `sudo groupadd wireshark`, apoi `sudo chgrp wireshark /usr/bin/dumpcap` și `sudo chmod 750 /usr/bin/dumpcap` și `sudo setcap cap_net_raw,cap_net_admin+eip /usr/bin/dumpcap` |
| `nslookup: command not found` | pachetul cu uneltele DNS lipsește | Instalezi pachetul din tabelul de mai sus |
| `traceroute: command not found` | | Instalezi `traceroute`, sau folosești `tracepath`, care e de obicei deja instalat |
| Nu știi ce interfață să alegi | | Wi-Fi-ul începe de obicei cu `wl` (de exemplu `wlp2s0`), cablul cu `en` sau `eth`. Alege-o pe cea cu grafic în mișcare. Nu alege `docker0`, `lo` sau `any` |
| Wireshark pornește foarte încet | caută interfețe externe (Bluetooth, USB) | E normal la prima pornire, aștepți |

---

## În browser (orice sistem)

La laborator vom opri temporar **DNS-ul securizat**, ca să vedem interogările DNS în Wireshark. Uită-te acum unde e setarea, ca să n-o cauți la ședință:

- **Chrome:** Setări > Confidențialitate și securitate > Securitate > **Folosește DNS securizat**
- **Firefox:** Setări > Confidențialitate și securitate > **DNS over HTTPS**

Nu o schimba acum. O oprim împreună la laborator și o pornești la loc după.

---

## Verificarea finală

Înainte de ședință, bifează:

- [ ] Wireshark pornește și vede interfața Wi-Fi (sau Ethernet).
- [ ] Ai pornit o captură de 10 secunde și au apărut pachete. Apoi ai oprit-o (pătratul roșu).
- [ ] `nslookup example.com` afișează o adresă IP.
- [ ] `curl -I http://neverssl.com` (pe Windows `curl.exe -I http://neverssl.com`) afișează `HTTP/1.1 200 OK`.
- [ ] `git --version` afișează o versiune.
- [ ] Ai cont pe TryHackMe și pe PortSwigger Academy.

Dacă un punct nu merge și nu găsești soluția mai sus, scrie-i instructorului cu: sistemul de operare, ce ai rulat și mesajul exact de eroare.
