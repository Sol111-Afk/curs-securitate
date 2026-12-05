# Ședința 1: Cum circulă datele

## Ce înveți azi

- Ce se întâmplă de la momentul în care scrii un URL până apare pagina.
- Modelul TCP/IP: aplicație, transport, internet, legătură.
- Adrese IP, adrese MAC, porturi, DNS.
- Cum citești traficul în Wireshark.

## Laborator: Wireshark

Notează răspunsurile la întrebări în jurnal (`jurnal/01.md`), cu propriile cuvinte.

### Partea 0: datele rețelei tale

Rulează în terminal comanda pentru sistemul tău și notează în jurnal: IP-ul tău, adresa MAC, routerul (default gateway) și serverul DNS. Le cauți apoi în captură.

| Sistem | Comandă |
| --- | --- |
| Windows | `ipconfig /all` |
| macOS | `ifconfig en0`, `netstat -rn \| grep default`, `scutil --dns \| grep nameserver` |
| Linux | `ip a`, `ip route`, `resolvectl status` |

### Pregătire

1. Închide taburile și aplicațiile care folosesc internetul.
2. Dezactivează DNS-ul securizat din browser, ca să se vadă interogările DNS. Chrome: Setări > Confidențialitate și securitate > Securitate > „Folosește DNS securizat” pe off. Firefox: Setări > Confidențialitate > DNS over HTTPS pe Off. La final îl activezi la loc.
3. Deschide Wireshark, alege interfața prin care ești conectat (Wi-Fi sau Ethernet, cea care are graficul în mișcare) și pornește captura.

### Partea 1: DNS

1. Golește cache-ul DNS: `ipconfig /flushdns` (Windows), `sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder` (macOS), `resolvectl flush-caches` (Linux).
2. În terminal, rulează `nslookup example.com`.
3. În Wireshark, pune filtrul `dns`.
4. Găsește cererea și răspunsul pentru `example.com`.

Întrebări:

- Ce IP a primit `example.com`?
- Care e IP-ul serverului DNS întrebat? Al cui e, crezi?
- Ce protocol de transport și ce port folosește DNS? (te uiți în stratul de sub DNS)

### Partea 2: o pagină HTTP

1. Întâi din terminal: `curl -v http://neverssl.com` (pe Windows: `curl.exe -v http://neverssl.com`). Liniile cu `>` sunt ce trimiți, cele cu `<` sunt ce primești.
2. Apoi deschide în browser http://neverssl.com (o să te redirecționeze singur spre un subdomeniu, e normal).
3. Pune filtrul `http.host contains "neverssl"`.
4. Pe prima cerere `GET`: click dreapta > Follow > HTTP Stream.

Întrebări:

- Ce metodă și ce cale are cererea? Ce cod de răspuns a venit?
- Ce îi spune browserul serverului despre el (header-ul `User-Agent`)?
- Poți citi HTML-ul paginii direct în captură? Ce înseamnă asta pentru cineva aflat pe aceeași rețea Wi-Fi?
- Pe același pachet, desfă straturile din panoul din mijloc. Notează, pentru fiecare strat, protocolul și adresele: MAC sursă și destinație, IP sursă și destinație, port sursă și destinație.
- MAC-ul destinație e al serverului neverssl? Dacă nu, al cui e? Indiciu: `arp -a` (Windows, macOS) sau `ip neigh` (Linux).

### Partea 3: aceeași idee prin HTTPS

1. Deschide https://example.com.
2. Pune filtrul `tls.handshake.extensions_server_name contains "example"`.

Întrebări:

- Ce vezi despre cerere? Ce nu mai vezi față de partea 2?
- Totuși, din captură se poate afla ce site ai vizitat. De unde?

### Partea 4: desen

Desenează drumul complet, de la Enter până la pagina afișată pentru http://neverssl.com: DNS, conexiunea TCP, cererea HTTP, răspunsul. Pune fiecare pas pe stratul lui din modelul TCP/IP. Fotografiezi desenul și îl pui în jurnal.

### Bonus

Rulează `tracert neverssl.com` (Windows) sau `traceroute neverssl.com` (Linux, macOS). Prin câte routere trece pachetul? Ce se schimbă la fiecare hop: IP-ul, MAC-ul sau amândouă?

## Temă (până la ședința 2)

1. Camerele „What is Networking?” și „Intro to LAN” din parcursul Pre Security de pe TryHackMe: https://tryhackme.com/path/outline/presecurity
2. În jurnal, scrie în cel mult 10 propoziții ce se întâmplă când scrii un URL și apeși Enter. Fără AI la redactare.
3. Notează în jurnal ce n-ai înțeles din camere. Începem cu asta ședința următoare.

## Reguli

- Captura de trafic o faci doar pe calculatorul tău și pe traficul tău.
- AI-ul îl poți folosi ca să-ți explice un termen. Nu îl folosești pentru răspunsuri, comenzi sau redactare.
