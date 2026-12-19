# Instalare pentru ședința 3

**Începe azi.** E cea mai lungă instalare din curs: o descărcare de aproape 4 GB, apoi 30-60 de minute de pași. Dacă te blochezi, scrie-i instructorului azi, nu mâine la ședință.

De la ședința asta lucrezi într-un **Kali Linux**, un sistem de operare făcut pentru securitate, care rulează ca **mașină virtuală** (VM) în **VirtualBox**. Adică un calculator simulat, în interiorul laptopului tău. Ce faci în el nu atinge Windows-ul tău.

## Video, dacă preferi să vezi pașii

- [How to Install Kali Linux 2026 on VirtualBox (Techy Druid)](https://www.youtube.com/watch?v=3v1zsAMTz5Q): Windows, imaginea gata făcută a Kali, setarea RAM-ului. Urmează aceiași pași ca ghidul de mai jos.
- [Install Kali Linux in VirtualBox, 2026 Step-by-Step + Fixes (Cybersecurity Red Team)](https://www.youtube.com/watch?v=uut_Yf_KqhI): aceeași instalare, plus rezolvarea erorilor frecvente.

Videoclipurile sunt în engleză și pot avea altă versiune de Kali sau VirtualBox decât cea pe care o descarci tu: e normal. Dacă video-ul și ghidul spun lucruri diferite, urmezi ghidul. Pasul 5 (Docker) și Pasul 6 (ținta) nu apar în video: le faci din ghid.

## Ce îți trebuie

| Ce | Cât |
| --- | --- |
| RAM | minimum 8 GB pe laptop |
| Spațiu liber pe disc | minimum **30 GB** |
| Internet | ~4 GB de descărcat |
| Drepturi de administrator | da (sau un părinte lângă tine) |

## Pasul 1: verifică virtualizarea (2 minute, doar Windows)

1. Deschide **Task Manager** (Ctrl+Shift+Esc) > tabul **Performance** (Performanță) > **CPU**.
2. Jos în dreapta caută **Virtualization** (Virtualizare).
   - **Enabled** (Activată): mergi mai departe.
   - **Disabled** (Dezactivată): vezi „Probleme frecvente”, primul rând. Fără asta, VirtualBox nu merge.

## Pasul 2: descarcă (pornește acum, durează)

Pornește toate trei descărcările odată:

| Ce | De unde | Ce alegi |
| --- | --- | --- |
| **Kali Linux pentru VirtualBox** | https://www.kali.org/get-kali/#kali-virtual-machines | la **VirtualBox**, săgeata de download, 64-bit. Fișierul are cam 3,9 GB și se numește de tipul `kali-linux-2026.3-virtualbox-amd64.7z` |
| **VirtualBox** | https://www.virtualbox.org/wiki/Downloads | **Windows hosts** (macOS: **macOS / Intel hosts**; Linux: vezi mai jos) |
| **7-Zip** (doar Windows) | https://www.7-zip.org/ | varianta **64-bit x64** |

## Pasul 3: instalează VirtualBox

### Windows

1. Instalează 7-Zip (Next, Install).
2. Rulează installerul VirtualBox și lasă opțiunile implicite. Pe parcurs:
   - avertismentul despre **Network Interfaces** (rețeaua se întrerupe pentru câteva secunde): **Yes**
   - dacă întreabă de **Python** sau **win32api**: Next, nu ai nevoie
   - dacă cere permisiunea să instaleze drivere de la Oracle: **Install**
3. Dacă installerul spune că lipsește **Microsoft Visual C++ 2019 Redistributable**: îl descarci de la https://aka.ms/vs/17/release/vc_redist.x64.exe, îl instalezi, apoi rulezi din nou installerul VirtualBox.

### macOS

- **Mac cu Intel:** installerul `.dmg`, cu dublu click pe `VirtualBox.pkg`. Dacă macOS blochează extensia Oracle: System Settings > Privacy & Security > **Allow**, apoi repornești.
- **Mac cu Apple Silicon (M1-M4):** Kali pentru VirtualBox nu rulează pe acest procesor. Spune-i instructorului înainte de ședință.

### Linux

| Distribuție | Comandă |
| --- | --- |
| Ubuntu, Debian | `sudo apt install virtualbox`, sau pachetul `.deb` de pe site |
| Fedora | pachetul `.rpm` de pe https://www.virtualbox.org/wiki/Linux_Downloads |
| Arch | `sudo pacman -S virtualbox virtualbox-host-modules-arch` |

Apoi `sudo usermod -aG vboxusers $USER` și repornești.

## Pasul 4: pornește Kali

1. **Dezarhivează** fișierul Kali `.7z`:
   - **Windows:** click dreapta > **7-Zip** > **Extract Here** (Extrage aici). Durează câteva minute și rezultă un folder `kali-linux-...-virtualbox-amd64`.
   - **macOS, Linux:** `7z x kali-linux-*.7z` (pe macOS: `brew install sevenzip`; pe Linux, pachetul `7zip` sau `p7zip`).
2. Mută folderul unde vrei să stea definitiv (de exemplu `Documente\VM`). Nu-l lăsa în Descărcări, ca să nu-l ștergi din greșeală.
3. În VirtualBox: **Machine** > **Add** (în versiunile noi butonul se numește **Open**), intri în folder și alegi fișierul **`.vbox`**. Kali apare în lista din stânga ([pașii oficiali](https://www.kali.org/docs/virtualization/import-premade-virtualbox/)).
4. Selectează Kali > **Settings** (Setări) > **System**: la **Base Memory** pune **3072 MB** dacă laptopul are 8 GB, sau **4096 MB** dacă are 16 GB. OK.
5. **Start**. Prima pornire durează 1-2 minute.
6. Te autentifici cu utilizatorul **`kali`** și parola **`kali`** ([documentația Kali](https://www.kali.org/docs/introduction/default-credentials/)).

## Pasul 5: pregătește Kali

În Kali, deschide **Terminal** (iconița neagră din bara de sus) și rulează pe rând. La `sudo` îți cere parola: e `kali`, iar în timp ce o scrii nu apare nimic pe ecran, e normal.

```bash
# 1. Verifici că ai internet în Kali
ping -c 3 kali.org

# 2. Actualizezi lista de pachete și instalezi Docker
sudo apt update
sudo apt install -y docker.io

# 3. Îți dai voie să folosești Docker fără sudo
sudo usermod -aG docker $USER
```

Apoi **te deconectezi și te reconectezi** în Kali: iconița din dreapta sus > **Log Out**, apoi din nou `kali` / `kali`. Verifici:

```bash
docker run --rm hello-world
```

Trebuie să apară `Hello from Docker!` ([documentația Kali pentru Docker](https://www.kali.org/docs/containers/installing-docker-on-kali/)).

`sudo apt update` poate dura câteva minute. Nu rula `sudo apt upgrade` acum: ar actualiza tot sistemul și durează mult.

## Pasul 6: descarcă ținta laboratorului

Tot în terminalul din Kali:

```bash
cd ~
curl -LO https://github.com/Sol111-Afk/curs-securitate/releases/download/lab03/lab03-tinta.tar.gz
docker load -i lab03-tinta.tar.gz
```

Trebuie să apară la final `Loaded image: lab03-tinta:latest`. **Nu o porni încă**: o pornim împreună la ședință.

## Verificarea finală

- [ ] Kali pornește și te autentifici cu `kali` / `kali`.
- [ ] `ping -c 3 kali.org` primește răspunsuri.
- [ ] `docker run --rm hello-world` afișează `Hello from Docker!`.
- [ ] `docker images` arată `lab03-tinta`.
- [ ] `nmap --version` afișează o versiune (nmap vine deja cu Kali).

---

## Probleme frecvente

### Windows

| Ce vezi | De ce | Ce faci |
| --- | --- | --- |
| Task Manager arată **Virtualization: Disabled**, sau VirtualBox spune „VT-x is disabled in the BIOS” | virtualizarea e oprită din BIOS | Repornești laptopul și intri în BIOS/UEFI: de obicei apeși **F2**, **F10**, **Del** sau **Esc** imediat după pornire (depinde de producător). Cauți **Intel Virtualization Technology** (sau **VT-x**, sau **SVM** la AMD) și o pui pe **Enabled**. Salvezi (de obicei F10). Dacă nu te descurci, cu un părinte lângă tine |
| Kali merge foarte încet, apare o **broască țestoasă verde** jos în fereastra VM-ului | Windows folosește Hyper-V (de exemplu pentru WSL2 sau pentru „Memory Integrity”), iar VirtualBox rulează peste el | Pentru laborator merge și așa, doar mai încet. Nu dezactiva setări de securitate din Windows fără să întrebi. Spune-i instructorului ([explicația Microsoft](https://learn.microsoft.com/en-us/troubleshoot/windows-client/application-management/virtualization-apps-not-work-with-hyper-v)) |
| „Microsoft Visual C++ 2019 Redistributable ... needs to be installed first” | lipsește o componentă Microsoft | https://aka.ms/vs/17/release/vc_redist.x64.exe, apoi din nou installerul VirtualBox |
| La **Add** nu găsești fișierul `.vbox` | nu ai dezarhivat, sau cauți în arhivă | Dezarhivează întâi cu 7-Zip. `.vbox` e în folderul nou creat |
| „Could not open the medium ... `AppData\Local\Temp` ... VERR_FILE_NOT_FOUND” | ai deschis `.vbox` direct din arhivă, iar Windows a șters fișierele temporare | Click dreapta pe VM > **Remove** > **Remove only**. Dezarhivezi cu **Extract**, apoi adaugi `.vbox` din folderul dezarhivat |
| „Cannot register the hard disk ... UUID already exists” | VirtualBox ține minte discul vechi | În secțiunea **Media** din VirtualBox, selectezi discul `.vdi` inaccesibil > **Remove**, apoi adaugi din nou `.vbox` |
| 7-Zip spune „Data error” sau „Unexpected end of archive” | descărcarea s-a întrerupt | Descarcă din nou fișierul Kali |
| „Not enough memory” sau laptopul se blochează când pornește Kali | i-ai dat prea mult RAM | Settings > System > Base Memory: **2048 MB** |
| „Failed to open a session for the virtual machine” | diverse | Repornești laptopul și încerci din nou. Dacă rămâne, trimite instructorului mesajul complet (butonul **Details**) |

### În Kali (orice sistem)

| Ce vezi | Ce faci |
| --- | --- |
| Fereastra e mică sau ecranul nu se mărește | În meniul VirtualBox: **View** > **Auto-resize Guest Display** |
| `ping` dă „Temporary failure in name resolution” | Kali nu are internet. VM oprit > Settings > **Network** > Adapter 1: **Attached to: NAT**. Pornești din nou |
| `sudo apt update` dă erori de tip „Release file ... is not valid yet” | ceasul din Kali e greșit. Repornește Kali; dacă rămâne, spune-i instructorului |
| `docker: permission denied` | nu te-ai reconectat după `usermod`. Log Out și din nou login, sau repornești Kali |
| Tastatura scrie alte caractere | Kali folosește tastatura US. Simbolurile `\|`, `/`, `-` sunt în locurile de pe o tastatură US |
| `curl` la Pasul 6 dă „404” | ținta încă nu e publicată. Spune-i instructorului |

### Linux (gazdă)

| Ce vezi | Ce faci |
| --- | --- |
| „VirtualBox can't operate in VMX root mode” | rulează deja KVM. `sudo modprobe -r kvm_intel kvm` (sau `kvm_amd`), apoi pornești din nou |
| „Kernel driver not installed (rc=-1908)” | lipsesc modulele de kernel. Pe Arch: `virtualbox-host-modules-arch` și repornești. Pe Ubuntu: `sudo apt install --reinstall virtualbox-dkms` |
