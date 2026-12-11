# Ședința 2: TCP, HTTP și interceptarea

## Ce înveți azi

- Cum se deschide, se folosește și se închide o conexiune TCP.
- Diferența dintre `GET` și `POST` și unde ajung datele dintr-un formular.
- Ce poate vedea cineva aflat pe traseu, cu HTTP și cu HTTPS.

## Înainte să începi

- Wireshark funcționează (vezi `instalare/lab-02.md`).
- Ai ultimele fișiere din repo: `git pull` sau descarci din nou ZIP-ul.
- Formularele de azi sunt în folderul `lectii/02-fisiere/`. Le deschizi cu dublu click, se deschid în browser.

Formularele trimit datele la **httpbin.org**, un serviciu public făcut pentru teste: primește orice cerere și îți arată înapoi ce a primit. Folosești **doar** datele de test `rares` / `parola123`. Nu introduci nicio parolă reală, nicăieri, azi.

Răspunsul de la httpbin conține, la `origin`, IP-ul tău public. E normal, dar nu-l pune în capturile de ecran din jurnal.

Notează răspunsurile în jurnal (`jurnal/02.md`).

---

## Partea 1: viața unei conexiuni TCP

1. Pornește captura în Wireshark.
2. În terminal:
   - Windows (PowerShell): `curl.exe -v -d "username=rares&password=parola123" http://httpbin.org/post`
   - macOS, Linux: `curl -v -d "username=rares&password=parola123" http://httpbin.org/post`
3. Filtrul: `tcp.port == 80 && ip.addr == X`, unde X e IP-ul la care s-a conectat curl (îl vezi în terminal, pe rândul `Connected to httpbin.org (X)`).
4. **Statistics > Flow Graph**, bifează **Limit to display filter**. Vezi conexiunea desenată ca diagramă.

Întrebări:

- Care sunt primele trei pachete? Ce flag-uri au (coloana Info, între paranteze pătrate)?
- Cine trimite primul pachet: tu sau serverul?
- Câte milisecunde au trecut între `SYN` și `SYN, ACK`? (coloana Time) Ce îți spune asta despre distanța până la server?
- Care sunt ultimele pachete? Ce flag apare la închidere?
- La pachetul cu `POST`, uită-te la `Len` în stratul TCP. Apoi la pachetul următor de la server, la `Ack`. Ce legătură e între ele?

---

## Partea 2: o parolă prin HTTP

1. Repornește captura (aripioara verde).
2. Deschide `lectii/02-fisiere/login-http.html` și apasă **Intră în cont**.
   - Dacă browserul avertizează că formularul nu e securizat, alege să trimiți oricum. Avertismentul e exact subiectul laboratorului.
3. Filtrul: `http.request.method == "POST"`.
4. Selectează pachetul și desfă, în panoul din mijloc, **HTML Form URL Encoded**.
5. Click dreapta pe pachet > **Follow > HTTP Stream**.
6. Închide fereastra, șterge filtrul și caută parola ca un atacator care nu știe unde e: **Edit > Find Packet** (Ctrl+F), alege **String** și **Packet bytes**, scrie `parola123`, apasă **Find**. Apasă din nou Find ca să găsești următoarea apariție.
   - Atenție: prima listă din bara de căutare e implicit pe **Packet list**. Acolo nu găsește nimic, trebuie schimbată pe **Packet bytes**.
   - Altă variantă, în bara de filtre: `frame contains "parola123"` + Enter. Îți arată toate pachetele care conțin textul.

Întrebări:

- În ce parte a cererii e parola: în URL, în headere sau în corp (body)?
- Ce `Content-Type` are cererea? Cum arată datele trimise?
- În Follow HTTP Stream, de câte ori apare parola? Unde mai apare, în afară de cererea ta? De ce?
- Cine ar mai putea vedea exact ce vezi tu acum? Dă trei exemple concrete.

---

## Partea 3: aceeași parolă prin HTTPS

1. Repornește captura.
2. Deschide `lectii/02-fisiere/login-https.html` și apasă **Intră în cont**.
3. Filtrul: `tls.handshake.extensions_server_name contains "httpbin"`.
4. Click dreapta pe `Client Hello` > **Follow > TCP Stream**.
5. Caută din nou `parola123`: cu Ctrl+F, ca la Partea 2, sau cu filtrul `frame contains "parola123"`.

Întrebări:

- Ce găsește căutarea de data asta?
- Ce poate afla totuși cineva de pe traseu despre ce ai făcut? Fă o listă.
- În browser, pagina de răspuns arată la fel ca la HTTP. Deci pentru server nu s-a schimbat nimic. Ce s-a schimbat, de fapt, și pentru cine?

---

## Partea 4: de ce parolele nu se trimit prin GET

1. Deschide `lectii/02-fisiere/login-get.html` și apasă **Intră în cont**.
2. Uită-te la bara de adresă a browserului.
3. Filtrul: `http.request.method == "GET" && http.host contains "httpbin"`.

Întrebări:

- Unde e parola acum?
- Gândește-te la trei locuri, în afară de rețea, în care ar rămâne salvată o adresă ca asta. Ar ajuta HTTPS în cazurile astea?

---

## Partea 5: concluzii

Scrie în jurnal, în cel mult 8 propoziții:

1. Ce se întâmplă, pe rând, de la apăsarea butonului până la răspuns (DNS, TCP, HTTP).
2. Ce protejează HTTPS și ce nu protejează.
3. Ce i-ai spune unui prieten care se loghează pe un site prin Wi-Fi-ul deschis dintr-o cafenea.

---

## Temă (până la ședința 3)

1. Camerele „Packets & Frames” și „DNS in Detail” din parcursul Pre Security de pe TryHackMe: https://tryhackme.com/path/outline/presecurity
2. În jurnal: desenează handshake-ul TCP și închiderea conexiunii, cu flag-urile, din memorie. Apoi verifică-l pe Flow Graph-ul din Partea 1.
3. Instalează ce scrie în `instalare/lab-03.md`, când apare. E cea mai lungă instalare din curs, începe din timp.

## Reguli

- Capturi doar pe calculatorul tău, pe traficul tău.
- Doar datele de test. Fișierele de captură (`.pcapng`) nu le urci în repo.
