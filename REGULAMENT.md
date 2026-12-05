# Regulamentul cursului

Citește-l tot înainte de prima ședință. Regulile 1 și 2 nu sunt negociabile: încălcarea lor oprește cursul.

Părinții tăi știu ce se face la curs și ce conturi îți creezi.

---

## 1. Legalitate: ataci doar ce ai voie să ataci

Tehnicile din curs sunt aceleași pe care le folosesc atacatorii reali. Singura diferență dintre un pentester și un infractor e **permisiunea scrisă** a proprietarului sistemului.

### Ai voie să lucrezi doar pe

- TryHackMe (https://tryhackme.com), pe mașinile pornite din contul tău
- PortSwigger Web Security Academy (https://portswigger.net/web-security), pe laboratoarele pornite din contul tău
- Gandalf (https://gandalf.lakera.ai)
- mașinile primite de la instructor
- calculatorul tău, pe traficul tău

### Nu ai voie, sub nicio formă

| Exemplu | De ce e interzis |
| --- | --- |
| Rulezi `nmap` pe Wi-Fi-ul școlii sau de acasă „ca să vezi ce dispozitive sunt” | e scanare fără permisiune; rețeaua nu e a ta |
| Pui `' OR 1=1--` în login-ul unui site real „doar să vezi dacă merge” | e tentativă de acces ilegal, chiar dacă nu merge |
| Pornești Wireshark la școală sau la un prieten | capturezi traficul altora |
| Încerci parole pe contul unui coleg, chiar în glumă, chiar dacă îți dă voie verbal | e acces la un sistem care nu e al lui (contul e al platformei) |
| Faci ceva din curs pentru că ți-a cerut un prieten | răspunderea e a ta, nu a lui |
| Testezi un tool nou pe un site „mic, care oricum nu contează” | nu există site-uri care nu contează |

Dacă nu ești sigur că ai voie: **nu faci și întrebi înainte.**

### Ce spune legea

- România, Codul penal ([textul integral](https://legislatie.just.ro/Public/DetaliiDocument/109855)):
  - art. 360, accesul fără drept la un sistem informatic: închisoare de la 3 luni la 3 ani sau amendă
  - art. 361, interceptarea fără drept a datelor: închisoare de la 1 la 5 ani
  - art. 362, modificarea sau ștergerea datelor: închisoare de la 1 la 5 ani
- Marea Britanie: [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents)

Faptul că ești minor nu înseamnă că legea nu se aplică. O condamnare închide o carieră în securitate înainte să înceapă.

### Dacă dai din întâmplare peste o vulnerabilitate pe un site real

1. Te oprești imediat. Nu mai încerci nimic.
2. Nu o exploatezi, nu descarci date, nu faci capturi de ecran cu datele altcuiva.
3. Nu le spui prietenilor și nu postezi nimic.
4. Îi spui instructorului. Vedem împreună dacă și cum se raportează proprietarului.

---

## 2. Onestitate: tot ce prezinți ca al tău e făcut de tine

- **Jurnalul, temele, write-up-urile și rapoartele** le scrii tu, cu cuvintele tale.
- **Sursele:** dacă ai folosit un articol, un write-up sau o pagină de documentație, pui linkul imediat lângă ce ai preluat. Exemplu: „Filtrul `dns` arată doar interogările DNS ([documentația Wireshark](https://www.wireshark.org/docs/dfref/)).”
- **Soluțiile citite:** dacă te-ai blocat și te-ai uitat la o soluție, scrii în jurnal: „La pasul X m-am uitat la soluție, aici: [link]. Nu știam că...”. Nu e o problemă, e normal. Problemă e doar să ascunzi.
- **Copiat de la alții:** nu copiezi comenzi, cod sau text pe care nu le înțelegi. Dacă instructorul te întreabă ce face o comandă din jurnalul tău, trebuie să poți explica.
- **CV, scrisori, interviuri:** treci doar ce ai făcut efectiv în curs. Dacă un laborator nu l-ai terminat, nu scrii că l-ai terminat.

---

## 3. AI (ChatGPT, Claude, Gemini, Copilot și altele)

| Ai voie | Nu ai voie |
| --- | --- |
| „Ce e un cookie?” | „Ce comandă nmap folosesc ca să găsesc serviciile?” |
| „Care e diferența dintre TCP și UDP?” | „Cum rezolv laboratorul X de pe PortSwigger?” |
| „Ce înseamnă codul HTTP 403?” | „Dă-mi un payload de SQL injection pentru login” |
| „Explică-mi ce e un hash, cu un exemplu din viața reală” | „Rescrie-mi raportul să sune mai profesionist” |
| | „Corectează-mi jurnalul” |
| | Să-i lipești parole, loguri, e-mailuri sau capturi de trafic reale |

Regula pe scurt: AI-ul îți poate **explica un cuvânt**. Nu îți poate **da un răspuns** și nu poate **scrie în locul tău**.

Excepție: la ședințele 7, 10 și 12, AI-ul e chiar subiectul laboratorului. Acolo primești reguli separate, în fișierul ședinței.

De ce: dacă AI-ul găsește răspunsul, tu nu înveți să-l găsești. La interviu și la job nu ai AI-ul care să gândească în locul tău.

---

## 4. Ce publici

Repo-ul cursului e public. Tot ce urci în el poate fi văzut de oricine.

**Nu urci niciodată:**

| Ce | Unde apare de obicei | Ce faci |
| --- | --- | --- |
| IP-ul tău public | capturi Wireshark, `curl`, site-uri de tip „what is my IP” | îl acoperi în captura de ecran |
| Adresa MAC | Wireshark, `ipconfig /all` | o acoperi |
| Numele rețelei Wi-Fi de acasă | capturi de ecran ale desktopului | o acoperi |
| Numele tău complet, școala, adresa | | nu le scrii |
| Parole reale, chiar și vechi | | nu le scrii |
| Fișiere de captură (`.pcapng`) făcute acasă | | nu le urci deloc |
| Soluțiile la mașinile instructorului | | nu le publici nicăieri |

**Write-up-uri pentru TryHackMe și PortSwigger:** le scrii în repo, dar respecți regulile platformei. Unele camere TryHackMe nu permit write-up-uri publice: verifici în pagina camerei înainte.

Înainte de fiecare `git push`, te uiți încă o dată prin ce urci.

---

## 5. Pregătirea pentru ședință

Înainte de **fiecare** ședință:

1. `git pull` în repo, ca să ai ultimele fișiere.
2. Citești `instalare/lab-XX.md` pentru ședința respectivă și instalezi tot ce scrie acolo.
3. Bifezi lista de verificare de la finalul fișierului de instalare.
4. Ai laptopul încărcat și încărcătorul la tine.

Timpul de ședință nu se folosește pentru instalări. Dacă ceva nu merge, scrii **înainte** de ședință (vezi secțiunea 8).

---

## 6. Teme și jurnal

### Tema

- Tema fiecărei ședințe e la finalul fișierului din `lectii/`.
- Se face până la ședința următoare și se urcă în repo cu `git push`.
- Dacă tema nu e făcută, ședința începe cu tema, nu cu materia nouă. Asta înseamnă mai puțin timp pentru materia nouă.

### Jurnalul

- Un fișier pe ședință: `jurnal/01.md`, `jurnal/02.md` și așa mai departe.
- Îl scrii **în timpul** laboratorului, nu după. Formatul e în `jurnal/README.md`.
- Pentru fiecare pas scrii: ce ai făcut, ce ai văzut, ce înseamnă și ce n-ai înțeles.
- Întrebările din jurnal sunt primul lucru discutat la ședința următoare.

---

## 7. Livrabile

| Livrabil | Ședința | Unde îl pui |
| --- | --- | --- |
| Write-up de o pagină pentru un laborator web | 6 | `rapoarte/` |
| Raport capstone 1 (2-3 pagini) | 9 | `rapoarte/` |
| Script Python de detecție | 10 | `scripturi/` |
| Write-up capstone final | 12 | `rapoarte/` |
| Prezentare de 10 minute, pentru un om netehnic | 12 | la ședință |
| Jurnalul de laborator | pe tot parcursul | `jurnal/` |

Ce trebuie să conțină fiecare livrabil primești la ședința respectivă.

---

## 8. Cum ceri ajutor

### Înainte să scrii

1. Citești încă o dată pasul la care te-ai blocat, cuvânt cu cuvânt.
2. Te uiți în secțiunea „Probleme frecvente” din fișierul de instalare, dacă e o problemă de instalare.
3. Cauți mesajul de eroare exact pe internet (copiat între ghilimele).
4. Încerci cel puțin un lucru ca să rezolvi singur și notezi ce a ieșit.

Dacă după 15-20 de minute tot nu merge, scrii. Nu stai blocat o seară întreagă.

### Ce scrii, de fiecare dată

1. **Ce încercai să faci.** De exemplu: „laboratorul 1, partea 1, pornesc captura în Wireshark”.
2. **Sistemul de operare:** Windows, macOS sau Linux (și ce distribuție).
3. **Ce ai rulat, exact:** comanda copiată, nu povestită.
4. **Ce a ieșit, exact:** mesajul de eroare copiat sau o captură de ecran, cu datele personale acoperite (secțiunea 4).
5. **Ce ai încercat deja** și ce a ieșit.

### Exemplu

Așa nu:

> Nu-mi merge Wireshark.

Așa da:

> Laboratorul 1, pregătirea. Windows 11. Am instalat Wireshark de pe wireshark.org, am pornit programul, dar lista de interfețe e goală, nu apare nici Wi-Fi. Am căutat în `instalare/lab-01.md` și scrie că lipsește Npcap. Am descărcat Npcap de pe npcap.com, dar la instalare îmi zice „You need administrator rights”. Am atașat captura de ecran.

Primul mesaj nu se poate rezolva fără încă cinci întrebări. Al doilea se rezolvă dintr-un singur răspuns.

### Ce întrebi și ce nu

- Întrebi oricând despre: instalări, erori, termeni pe care nu-i înțelegi, ce se cere într-o temă.
- Nu primești soluția unui laborator. Primești un indiciu care te duce la pasul următor.
- Dacă ai găsit ceva pe un site real (secțiunea 1), scrii imediat, fără să mai încerci nimic.
