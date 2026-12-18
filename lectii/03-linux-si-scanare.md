# Ședința 3: Linux și scanare

## Ce înveți azi

- Să te descurci în terminalul Linux: foldere, fișiere, permisiuni.
- Să afli ce calculatoare sunt într-o rețea și ce servicii rulează pe ele, cu **nmap**.
- Să **enumerezi** fiecare serviciu găsit: să afli tot ce spune despre el însuși.

## Regula zilei

Azi trimiți pachete spre un alt calculator. Asta e **scanare**, iar fără permisiune e ilegală (regulamentul, secțiunea 1).

**Scanezi doar ținta laboratorului**, care rulează în Docker, în Kali-ul tău: adresele `172.17.0.x`. Nimic altceva: nu rețeaua de acasă, nu `192.168.x.x`, nu un site.

Notează în jurnal (`jurnal/03.md`) comenzile, ce ai găsit și fiecare cod de forma `LAB3{...}`. Sunt 7.

---

## Partea 0: pornește ținta

În Kali, în terminal:

```bash
docker run -d --name tinta lab03-tinta
docker ps
```

`docker ps` trebuie să arate un container numit `tinta`, cu status `Up`.

---

## Partea 1: terminalul Linux

Rulează fiecare comandă și scrie în jurnal ce face, cu cuvintele tale.

```bash
whoami              # cine sunt
pwd                 # în ce folder sunt
ls                  # ce e în folder
ls -la              # tot, inclusiv fișierele ascunse, cu detalii
mkdir lab3          # creez un folder
cd lab3             # intru în el
echo "salut" > test.txt   # creez un fișier cu un text
cat test.txt        # afișez fișierul
ls -l test.txt      # permisiunile fișierului
cd ..               # urc un folder
ip a                # interfețele de rețea și adresele mele
```

Întrebări:

- La `ls -l test.txt` apare ceva de tipul `-rw-r--r-- 1 kali kali 6 ...`. Ce crezi că înseamnă `rw-`, `r--`, `r--`? Cine e `kali` și de ce apare de două ori?
- La `ip a`, găsește interfața `docker0`. Ce adresă are? Ținta e în aceeași rețea.
- Ce face `>` în comanda cu `echo`? Ce crezi că ar face `>>`?

Ajutor pentru orice comandă: `man ls` (ieși cu `q`) sau `ls --help`.

---

## Partea 2: ce calculatoare sunt în rețea

```bash
nmap -sn 172.17.0.0/24
```

`-sn` = doar verifică cine răspunde, fără porturi. `172.17.0.0/24` = toate adresele de la `172.17.0.0` la `172.17.0.255`.

Întrebări:

- Câte adrese au răspuns? Care e Kali-ul tău (uită-te la `docker0` din Partea 1) și care e ținta?
- De acum, ținta e adresa găsită. În comenzile de mai jos o scriem `IP`: înlocuiește cu adresa ei.

---

## Partea 3: ce porturi sunt deschise

Rulează pe rând și compară rezultatele:

```bash
sudo nmap IP                   # scanarea implicită
sudo nmap -sV IP               # plus versiunile serviciilor
sudo nmap -p- IP               # TOATE cele 65535 de porturi
```

Apoi scanarea completă pe porturile găsite, salvată într-un fișier:

```bash
sudo nmap -sV -sC -p PORTURI IP -oN ~/lab3/scanare.txt
```

`PORTURI` = porturile găsite cu `-p-`, despărțite prin virgulă (de exemplu `21,22,80`).

Întrebări:

- Ce porturi a găsit prima scanare? Ce a găsit în plus `-p-`? De ce nu l-a găsit pe acela de prima dată?
- Pentru fiecare port: ce serviciu rulează și ce versiune?
- Ce a aflat în plus `-sC` (scripturile) despre FTP?

**Bonus**, dacă vrei să vezi scanarea „pe dinăuntru”: pornește Wireshark în Kali pe interfața `docker0`, rulează `sudo nmap -p 21,23 IP` și caută cu filtrul `tcp.port == 21 || tcp.port == 23` ce răspunde ținta pe un port deschis și ce pe unul închis. Leagă de handshake-ul de la ședința 2.

---

## Partea 4: enumerarea fiecărui serviciu

Pentru fiecare port deschis afli tot ce spune serviciul despre el însuși.

### FTP (portul 21)

```bash
curl ftp://IP/
curl ftp://IP/pub/
curl ftp://IP/pub/citeste-ma.txt
```

- Ce ai găsit? De ce ai putut intra fără parolă?
- Ce informații din fișier ți-ar folosi mai departe?

### Web (portul 80)

```bash
curl -i http://IP/
curl http://IP/robots.txt
```

`-i` arată și headerele răspunsului.

- Ce server web e (header-ul `Server`)?
- Ce e ascuns în codul paginii? Ce spune `robots.txt`? Intră acolo, cu `curl` sau din browserul din Kali (Firefox).

### Portul ciudat

Folosește ce ai învățat la web pentru portul găsit doar cu `-p-`.

### SSH (portul 22)

Ai găsit mai devreme un utilizator și o parolă. Folosește-le:

```bash
ssh dev@IP
```

La prima conectare întreabă `Are you sure you want to continue connecting?`: scrii `yes`. Apoi parola (nu se vede când o scrii).

---

## Partea 5: Linux, pe țintă

Acum ești în terminalul țintei, ca utilizatorul `dev`. Promptul arată altfel: `dev@...`.

1. Citește fișierul din folderul tău.
2. Găsește fișierul ascuns.
3. Există un script care nu poate fi rulat. Încearcă `./salut.sh`. Ce eroare primești? Uită-te la permisiunile lui cu `ls -l`, apoi:
   ```bash
   chmod +x salut.sh
   ./salut.sh
   ```
4. Încearcă să citești configurarea din `/opt/proiect`. Ce se întâmplă? Explică de ce, folosind `ls -l /opt/proiect` și `id`.
5. Notele de pe site pomeneau niște backup-uri. Caută fișierele `.bak` de pe tot sistemul:
   ```bash
   find / -name "*.bak" 2>/dev/null
   ```
   `2>/dev/null` ascunde erorile de tipul „Permission denied”. Încearcă și fără, ca să vezi diferența.

Ieși de pe țintă cu `exit`.

---

## Partea 6: mini-raport

În jurnal, un tabel cu tot ce ai găsit:

| Port | Serviciu și versiune | Ce ai găsit | Ce ar trebui reparat |
| --- | --- | --- | --- |
| 21 | | | |
| ... | | | |

Apoi o frază: care problemă ți se pare cea mai gravă și de ce.

---

## La final

```bash
docker stop tinta
docker rm tinta
```

Ținta poate fi pornită oricând din nou, de la zero, cu comanda din Partea 0.

## Temă (până la ședința 4)

1. O cameră introductivă de Linux de pe TryHackMe (de exemplu „Linux Fundamentals Part 1”).
2. Termină laboratorul, dacă n-ai apucat: toate cele 7 coduri `LAB3{...}` și mini-raportul.
3. În jurnal: pentru 3 dintre opțiunile nmap de azi (`-sn`, `-sV`, `-sC`, `-p-`, `-oN`), explică, cu cuvintele tale, ce fac și când le-ai folosi.
4. Instalează ce scrie în `instalare/lab-04.md`, când apare.
