# Network Security Blueprint — Bezpieczna architektura aplikacji WWW (P02)

**Autorzy:** Michał Sokół, Marek Zawadzki, Bartosz Paszkiewicz, Mikołaj Rogulski

**Repozytorium projektu:** <https://github.com/Montjoje/network-security-p02>

## 1. Cel projektu i wymagania bezpieczeństwa

Celem projektu jest zaprojektowanie i wdrożenie bezpiecznej, segmentowanej architektury dwuwarstwowej aplikacji WWW, odpornej na typowe ataki sieciowe i aplikacyjne (m.in. z listy OWASP Top 10) oraz minimalizującej skutki ewentualnego naruszenia pojedynczej warstwy.

| Obszar | Wymaganie projektowe | Sposób realizacji w architekturze |
|---|---|---|
| **Separacja warstw** | Aplikacja WWW i baza danych działają na dwóch odrębnych hostach | Oddzielne węzły `APP-SRV` (`192.168.20.10`, DMZ) i `DB-SRV` (`192.168.30.10`, `DB-NET`) |
| **Segmentacja sieci** | Izolacja klientów od warstwy danych i kontrola przepływów | Trzy podsieci (`CLIENT-NET`, `DMZ`, `DB-NET`) połączone routerem z polityką `forward = drop` |
| **Szyfrowanie dostępu** | Komunikacja klienta z aplikacją wyłącznie po HTTPS / **TLS 1.3** | Nginx na `TCP/443` z `ssl_protocols TLSv1.3;`, wyłączone `TCP/80` i odrzucane `TLS 1.2` |
| **Ochrona SSH (`APP-SRV`)** | Całkowita blokada zdalnego dostępu SSH do serwera aplikacyjnego | Brak usługi `sshd` na `APP-SRV`, reguła `tcp dport 22 drop` w `nftables` na hoście oraz na routerze |
| **WAF (`APP-SRV`)** | Blokowanie SQL Injection (`POST`) i Path Traversal (`GET`) kodem 403; logowanie Command Injection (`GET`) bez wykonania | Host-based WAF: ModSecurity v3 + OWASP CRS + reguły dedykowane `100001–100003`; bezpieczna implementacja aplikacji |
| **Hardening (`DB-SRV`)** | Kompleksowe utwardzenie wyłącznie serwera bazy danych | Ograniczenie nasłuchu, `pg_hba.conf`, `SCRAM-SHA-256`, zasada *least privilege*, firewall `nftables`, logowanie PostgreSQL, `auditd`, `unattended-upgrades`, utwardzone SSH |

---

## 2. Założenia architektoniczne i zasady projektowe

Architektura opiera się na czterech fundamentalnych zasadach inżynierii bezpieczeństwa:

1. **Obrona w głąb (*Defense in Depth*):** Każde krytyczne zagrożenie jest zatrzymywane przez co najmniej dwie niezależne warstwy ochrony (np. bezpośredni dostęp klienta do bazy blokuje router, firewall hostowy `nftables` na `DB-SRV` oraz `pg_hba.conf`; SQL Injection zatrzymuje WAF, parametryzowane zapytania w aplikacji oraz brak uprawnień administracyjnych roli bazodanowej).
2. **Domyślna odmowa (*Default Deny*):** Zarówno router segmentujący (`forward = drop`), firewall hostowy na `DB-SRV` (`input = drop`), jak i kontrola dostępu w PostgreSQL (`pg_hba.conf`) odrzucają każdy ruch, który nie został jawnie dozwolony.
3. **Zasada najmniejszych uprawnień (*Least Privilege*):** Proces aplikacji działa jako nieuprzywilejowany użytkownik systemowy, a konto bazodanowe `webapp_user` ma wyłącznie uprawnienia `SELECT` i `INSERT` do jednej tabeli (`messages`), bez możliwości modyfikacji schematu ani usuwania danych.
4. **Minimalizacja powierzchni ataku:** Na serwerach nie uruchamia się zbędnych usług sieciowych, aplikacja Flask nie ma otwartego portu sieciowego (działa wyłącznie za reverse proxy), a na `APP-SRV` w strefie DMZ całkowicie wyeliminowano dostęp SSH.

**Środowisko realizacyjne:**
Architektura jest zaimplementowana w dwóch spójnych wariantach wykorzystujących te same pliki konfiguracyjne (`waf/`, `database/`, `app/`):
- **Zintegrowane laboratorium PoC w GNS3 (węzły Docker w GNS3 VM):** umożliwia pełną emulację trzech segmentów sieci, routera i wszystkich testów end-to-end bez wymagania zagnieżdżonej wirtualizacji KVM.
- **Referencyjne wdrożenie na maszynach wirtualnych Debian 13 (`scripts/configure-db.sh`, `waf/setup-app-srv.sh`, `app/compose.lab.yaml`):** demonstruje dodatkowo mechanizmy poziomu systemu operacyjnego i jądra (`systemd`, `auditd`, `unattended-upgrades`, utwardzenie `sshd`, twarde ograniczenia kontenera Docker Compose).

---

## 3. Diagram architektury sieci i opis komponentów

![Diagram architektury sieci](architecture.png)

### Opis komponentów
- **`CLIENT` (`192.168.10.10`):** Host testowy w podsieci użytkowników końcowych (`CLIENT-NET`). Służy do weryfikacji poprawnej pracy usługi WWW oraz symulowania prób naruszenia polityk bezpieczeństwa (TLS 1.2, SSH, SQLi, Path Traversal, Command Injection, bezpośredni skan portu bazy).
- **`Router` (`.10.1`, `.20.1`, `.30.1`):** Centralny punkt routingu i filtracji międzystrefowej. Rozdziela ruch między trzema segmentami na podstawie `nftables` z domyślną polityką `drop` na łańcuchu `forward`.
- **`APP-SRV` (`192.168.20.10`):** Serwer warstwy aplikacyjnej w strefie zdemilitaryzowanej (`DMZ`). Terminuje szyfrowanie TLS 1.3 na Nginx, analizuje ruch HTTP za pomocą ModSecurity + OWASP CRS i przekazuje zweryfikowane żądania do lokalnej aplikacji Flask/Gunicorn.
- **`DB-SRV` (`192.168.30.10`):** Utwardzony serwer relacyjnej bazy danych PostgreSQL w najbardziej odizolowanej podsieci wewnętrznej (`DB-NET`), dostępny wyłącznie dla serwera `APP-SRV` na porcie `TCP/5432`.

---

## 4. Segmentacja sieci, adresacja i macierz dozwolonego ruchu

### Adresacja podsieci i hostów

| Nazwa sieci | Adres podsieci | Maska | Brama domyślna (Router) | Host docelowy |
|---|---|---|---|---|
| **CLIENT-NET** | `192.168.10.0` | `/24` (`255.255.255.0`) | `192.168.10.1` (`eth0`) | `CLIENT` (`192.168.10.10`) |
| **DMZ** | `192.168.20.0` | `/24` (`255.255.255.0`) | `192.168.20.1` (`eth1`) | `APP-SRV` (`192.168.20.10`) |
| **DB-NET** | `192.168.30.0` | `/24` (`255.255.255.0`) | `192.168.30.1` (`eth2`) | `DB-SRV` (`192.168.30.10`) |

### Macierz dozwolonego ruchu (`lab/router/nftables.conf`)

Wszystkie przepływy międzystrefowe podlegają domyślnej polityce **`DROP`** (z zachowaniem ruchu zwrotnego `ct state established,related accept` oraz diagnostyki ICMP):

| Źródło | Cel | Protokół / Port | Decyzja | Uzasadnienie |
|---|---|---|---|---|
| `CLIENT` (`192.168.10.10`) | `APP-SRV` (`192.168.20.10`) | `TCP/443` | **ZEZWÓL** | Jedyna dozwolona ścieżka komunikacji użytkownika z aplikacją (szyfrowane HTTPS / TLS 1.3) |
| `CLIENT` (`192.168.10.10`) | `APP-SRV` (`192.168.20.10`) | `TCP/80` | **ZABLOKUJ** | Eliminacja nieszyfrowanego ruchu HTTP (ochrona przed podsłuchem i atakami downgrade) |
| `CLIENT` (`192.168.10.10`) | `APP-SRV` (`192.168.20.10`) | `TCP/22` | **ZABLOKUJ** | Zdalny dostęp SSH do serwera w strefie DMZ jest zabroniony |
| `CLIENT` (`192.168.10.10`) | `DB-SRV` (`192.168.30.10`) | wszystkie | **ZABLOKUJ** | Całkowita izolacja warstwy danych od sieci użytkowników końcowych |
| `APP-SRV` (`192.168.20.10`) | `DB-SRV` (`192.168.30.10`) | `TCP/5432` | **ZEZWÓL** | Niezbędny kanał komunikacji aplikacji z bazą PostgreSQL |
| `APP-SRV` (`192.168.20.10`) | `DB-SRV` (`192.168.30.10`) | pozostałe | **ZABLOKUJ** | Ograniczenie ruchu bocznego (*lateral movement*) w razie przejęcia `APP-SRV` |

**Uzasadnienie segmentacji:** Rozdzielenie aplikacji i bazy na dwie różne podsieci z filtrowaniem stanowym na routerze sprawia, że nawet całkowite przejęcie stacji w `CLIENT-NET` nie daje możliwości skanowania ani atakowania `DB-SRV`. Z kolei w przypadku kompromitacji `APP-SRV` atakujący nie ma dostępu do portu administracyjnego `DB-SRV` ani innych usług — jedyny otwarty kanał to `TCP/5432`.

---

## 5. Warstwa aplikacyjna i konteneryzacja (`APP-SRV`)

Aplikacja WWW (`app/app.py`, Flask uruchamiany przez Gunicorn) działa na `APP-SRV` (`192.168.20.10`) i nie jest bezpośrednio osiągalna z sieci — nasłuchuje wyłącznie na `127.0.0.1:5000` za serwerem Nginx. Udostępnia endpointy: `GET /` (status), `POST /message` (zapis w bazie), `GET /file?name=` (bezpieczny odczyt plików) oraz `GET /command?cmd=` (endpoint testowy dla audytu WAF).

| Mechanizm | Implementacja | Przed czym chroni | Uzasadnienie |
|---|---|---|---|
| **Zapytania parametryzowane** | `psycopg` z placeholderami `%s` w `POST /message` | SQL Injection na poziomie aplikacji | Obrona warstwowa: WAF blokuje atak na brzegu, a parametryzacja neutralizuje go, gdyby ominął WAF |
| **Walidacja danych wejściowych** | Pole `content` wymagane, maks. 1000 znaków (błąd HTTP 400) | Puste i nadmiarowe ładunki | Zmniejsza powierzchnię ataku i chroni bazę przed nadmiernym obciążeniem |
| **Bezpieczny odczyt plików** | `send_from_directory` ograniczony do `app/files/` | Path Traversal | Druga warstwa ochrony za regułą WAF `100002` (próba wyjścia poza katalog daje HTTP 404) |
| **Bezpieczny endpoint `/command`** | Brak wywołań powłoki systemowej; zwrot `{"executed": false}` | Command Injection | Zapewnia gwarancję niewykonania polecenia podczas testów logowania WAF |
| **Ogólne komunikaty błędów** | Zwracanie ogólnego `500 database error`; szczegóły tylko w logu | Wyciek informacji (*Information Disclosure*) | Uniemożliwia poznanie struktury tabel, wersji silnika czy adresów bazy przez klienta |
| **Sekrety poza kodem** | Parametry `DB_*` ze zmiennych środowiskowych / pliku `.env` (poza Git) | Ujawnienie haseł w repozytorium | W repozytorium przechowywany jest wyłącznie szablon `app/.env.example` z wartością `CHANGE_ME` |
| **Nasłuch na `127.0.0.1:5000`** | Gunicorn związany wyłącznie z pętlą zwrotną | Ominięcie TLS i WAF | Gwarantuje, że cały ruch sieciowy musi przejść przez Nginx i ModSecurity |
| **Utwardzony kontener (`compose.lab.yaml`)** | Użytkownik nieuprzywilejowany (`uid 10001`), `read_only`, `tmpfs` na `/tmp`, `cap_drop: ALL`, `no-new-privileges` | Eskalacja uprawnień po przejęciu procesu | Ogranicza skutki potencjalnej podatności w warstwie aplikacji lub bibliotek Pythona |

---

## 6. Bezpieczeństwo warstwy dostępowej: TLS 1.3, WAF i blokada SSH (`APP-SRV`)

### 6.1. Reverse proxy i wymuszenie TLS 1.3 (`waf/nginx/secure-app.conf`)

**Implementacja:**
- Ruch z `CLIENT-NET` trafia wyłącznie na serwer **Nginx** nasłuchujący na `TCP/443` (`192.168.20.10`). Port `TCP/80` jest całkowicie wyłączony.
- Wymuszono wyłącznie protokół **TLS 1.3** (`ssl_protocols TLSv1.3;`), odrzucając `TLS 1.0`, `TLS 1.1` i `TLS 1.2`.
- Wygenerowano laboratoryjny certyfikat X.509 z kluczem **RSA 4096-bit** i rozszerzeniem `subjectAltName` (`DNS:secure-app.lab`, `IP:192.168.20.10`). Klucz prywatny `/etc/nginx/ssl/secure-app.key` ma uprawnienia `600` (`root:root`).
- Dodano nagłówki utwardzające odpowiedzi HTTP (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`) oraz ukryto wersję serwera (`server_tokens off;`).

**Uzasadnienie wyborów:**
- **Reverse proxy przed aplikacją:** Centralna terminacja TLS i inspekcja WAF przed logiką biznesową aplikacji Python/Flask.
- **Wyłącznie TLS 1.3:** Eliminuje przestarzałe mechanizmy z TLS 1.2 (statyczną wymianę kluczy RSA bez *Perfect Forward Secrecy*, szyfry CBC podatne na BEAST/POODLE/ROBOT oraz renegocjację sesji). Wszystkie szyfry TLS 1.3 (np. `TLS_AES_256_GCM_SHA384`) zapewniają uwierzytelnione szyfrowanie (AEAD), obowiązkowy PFS (ECDHE) oraz krótszy handshake (1-RTT).
- **RSA 4096 i SAN:** Zapewnia wysoki margines bezpieczeństwa kryptograficznego i poprawną weryfikację tożsamości serwera po nazwie DNS i IP w nowoczesnych klientach TLS.

### 6.2. Web Application Firewall — ModSecurity v3 i OWASP CRS (`waf/modsecurity/`)

**Implementacja:**
- W serwerze Nginx aktywowano silnik **ModSecurity v3** (`libnginx-mod-http-modsecurity`) w trybie blokowania (`SecRuleEngine On`, `waf/modsecurity/main.conf`) z inspekcją ciała żądań (`SecRequestBodyAccess On`) dla formularzy URL-encoded, multipart oraz JSON.
- Połączono zestaw reguł **OWASP Core Rule Set (CRS)** (działający w modelu *anomaly scoring*) z trzema dedykowanymi regułami w `waf/modsecurity/custom-rules.conf`, ładowanymi **przed** regułami OWASP CRS:
  - **Reguła `100001` (SQL Injection — `POST`):** bada parametry ciała `POST` (po dekodowaniu `t:urlDecodeUni`) pod kątem trzech wzorców SQLi: tautologii liczbowej z komentarzem (`'OR 2>1--`), `UNION SELECT` oraz `' OR '1'='1`. Natychmiast blokuje żądanie kodem **`HTTP 403`** (`deny`) i wymusza zapis w logu audytowym (`ctl:auditEngine=On`).
  - **Reguła `100002` (Path Traversal — `GET`):** analizuje parametry `GET` pod kątem sekwencji wyjścia z katalogu (`../`, `..\`) oraz wrażliwych ścieżek (`/etc/passwd`). Blokuje żądanie kodem **`HTTP 403`** (`deny`) i wymusza audyt.
  - **Reguła `100003` (Command Injection — `GET`):** wykrywa próby wstrzyknięcia poleceń (nazwy typowych poleceń powłoki, m.in. `ls`, `cd`, `pwd`, `id`, `whoami`, `uname`, `cat`, `curl`, `bash`, oraz metaznaki powłoki `;`, `|`, `` ` ``, `$(`, `&&`; dodatkowo loguje każde żądanie `GET` do endpointu `/command`). Nie blokuje żądania (`pass`), lecz wymusza wpis audytowy (`ctl:auditEngine=On`) oraz przełącza przetwarzanie tego pojedynczego żądania w tryb `ctl:ruleEngine=DetectionOnly`, aby kolejne reguły CRS nie zwróciły 403. Aplikacja na `/command` nie wykonuje polecenia (`HTTP 200`, `{"executed": false}`).

**Uzasadnienie wyborów:**
- **Host-based WAF na `APP-SRV`:** Inspekcja odszyfrowanego ruchu HTTP bezpośrednio po terminacji TLS 1.3 na Nginx bez konieczności dublowania certyfikatów i utrzymywania dodatkowego węzła w DMZ.
- **Kolejność ładowania (`custom-rules.conf` przed CRS):** Standardowe reguły CRS (grupa `REQUEST-932`) zablokowałyby Command Injection kodem 403. Ustawienie reguły `100003` przed CRS z `ctl:ruleEngine=DetectionOnly` realizuje precyzyjnie wymóg wyłącznego logowania Command Injection, przy jednoczesnym zachowaniu blokady Path Traversal (`100002` wykonuje się wcześniej) i pozostałych ataków.

### 6.3. Blokada dostępu administracyjnego SSH na `APP-SRV`

**Implementacja (trzy warstwy):**
1. **Warstwa usług:** na `APP-SRV` nie działa demon `sshd` (w wariancie VM `ssh.service` i `ssh.socket` są zatrzymane i wyłączone z autostartu; w obrazie kontenerowym SSH nie jest w ogóle instalowane).
2. **Warstwa zapory hostowej (`waf/nftables.conf`):** dedykowana tabela `inet app_sec` odrzuca `tcp dport 22` z logowaniem `NFT-SSH-BLOCK: ` i licznikiem pakietów (`counter drop`).
3. **Warstwa routera (`lab/router/nftables.conf`):** reguła blokująca `CLIENT → APP-SRV` na `TCP/22`.

**Uzasadnienie wyborów:** `APP-SRV` jest jedynym węzłem osiągalnym z sieci klienta. Całkowite wyłączenie i zablokowanie SSH eliminuje ryzyko ataków brute-force i wykorzystania podatności demona SSH z DMZ. Użycie osobnej tabeli `inet app_sec` (bez globalnego `flush ruleset`) zapobiega naruszeniu reguł sieciowych zarządzanych przez Docker.

---

## 7. Bezpieczeństwo warstwy danych i hardening systemu (`DB-SRV`)

Zgodnie z wymaganiami pełne utwardzenie systemu i usługi przeprowadzono wyłącznie na serwerze bazy danych `DB-SRV` (`192.168.30.10`), opierając konfigurację na zaleceniach **CIS PostgreSQL Benchmark** oraz **CIS Debian Linux Benchmark** w zakresie adekwatnym do jednowęzłowego środowiska PoC.

### 7.1. Utwardzenie PostgreSQL (`database/`)

| Mechanizm | Konfiguracja | Uzasadnienie |
|---|---|---|
| **Ograniczenie interfejsów nasłuchu** | `listen_addresses = '127.0.0.1, 192.168.30.10'` (`database/postgresql.conf.fragment`) | Wykluczenie nasłuchu na `0.0.0.0` minimalizuje powierzchnię ataku — baza jest widoczna wyłącznie w `DB-NET` i lokalnie |
| **Uwierzytelnianie `SCRAM-SHA-256`** | `password_encryption = scram-sha-256` | Mechanizm *challenge-response* z kryptograficzną solą i wielokrotnym hashowaniem SHA-256; hasło nie jest przesyłane w jawnej postaci i jest odporne na ataki słownikowe/tęczowe (w przeciwieństwie do MD5) |
| **Kontrola dostępu `pg_hba.conf`** | `host webapp_db webapp_user 192.168.20.10/32 scram-sha-256` (`database/pg_hba.conf.fragment`) | Polityka *default deny*: dostęp sieciowy wyłącznie dla jednej roli, jednej bazy i jednego hosta (`APP-SRV`) |
| **Zasada najmniejszych uprawnień** | `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`; `REVOKE ALL ON SCHEMA public FROM PUBLIC`; `GRANT SELECT, INSERT ON TABLE messages` oraz `USAGE, SELECT ON SEQUENCE messages_id_seq` (`database/init.sql`) | Nawet w przypadku pełnego przejęcia aplikacji atakujący nie może usunąć tabeli (`DROP`), zmodyfikować/usunąć wpisów (`UPDATE`/`DELETE`), tworzyć nowych obiektów ani wykonywać poleceń systemowych (`COPY ... PROGRAM`) |
| **Logowanie połączeń** | `log_connections = on`, `log_disconnections = on`, `log_line_prefix = '%m [%p] %q%u@%d '` | Zapewnia rozliczalność każdego udanego i odrzuconego połączenia wraz ze znacznikiem czasu, PID, użytkownikiem i adresem IP |

### 7.2. Firewall hostowy `nftables` (`database/nftables.conf`)

- Polityka domyślna: `input drop`, `forward drop`, `output accept`.
- Dozwolone przepływy: `ct state established,related accept`, odrzucanie `ct state invalid drop`, ruch pętli zwrotnej zawężony do `127.0.0.0/8` i `::1` (zapobiega obejściu filtracji przez lokalne aliasy), diagnostyka ICMP, administracyjny SSH (w wariancie VM) oraz **`ip saddr 192.168.20.10 tcp dport 5432 ct state new accept`**.
- Cały pozostały ruch jest logowany (`log prefix "[NFT-DROP] " limit rate 10/minute`) i odrzucany.

**Uzasadnienie:** Firewall jądra Linuksa (Netfilter) stanowi drugą linię obrony przed `pg_hba.conf` — odrzuca nieuprawnione pakiety SYN w mikrosekundach, zanim powstanie sesja TCP i zostanie uruchomiony podproces PostgreSQL (ochrona przed skanowaniem i wyczerpaniem zasobów). Ograniczenie częstotliwości logowania (`10/minute`) chroni dysk przed atakiem zapełnienia logów (*log exhaustion*).

### 7.3. Hardening systemu operacyjnego (`scripts/configure-db.sh`, `database/hardening-checklist.md`)

W referencyjnym wdrożeniu na maszynie wirtualnej Debian 13 wdrożono pełny pakiet utwardzania systemu operacyjnego:
- **Automatyczne aktualizacje bezpieczeństwa (`unattended-upgrades`):** codzienne pobieranie i instalacja poprawek bezpieczeństwa (`/etc/apt/apt.conf.d/20auto-upgrades`), minimalizujące okno podatności po publikacji CVE.
- **Minimalizacja działających usług:** weryfikacja `ss -tulpn` potwierdza brak zbędnych demonów (aktywne wyłącznie `sshd` i `postgres`).
- **Utwardzenie usługi OpenSSH (`/etc/ssh/sshd_config.d/p02-hardening.conf`):** `PermitRootLogin no` (wymuszenie rozliczalnego konta imiennego + `sudo`), `AllowUsers vboxuser` (biała lista), `MaxAuthTries 3` i `LoginGraceTime 30` (ochrona przed brute-force), `PermitEmptyPasswords no`, automatyczne zamykanie bezczynnych sesji (`ClientAliveInterval 300`, `ClientAliveCountMax 2`).
- **Audyt jądra (`auditd`, `/etc/audit/rules.d/p02-db-srv.rules`):** monitorowanie prób zapisu i zmian uprawnień (`-p wa`) dla `/etc/postgresql/` (`db_config_change`), `/etc/nftables.conf` (`firewall_change`), `/etc/ssh/` (`ssh_config_change`) oraz `/etc/passwd` i `/etc/shadow` (`identity_change`). Przechwytywanie wywołań systemowych w jądrze zapewnia niepodważalny ślad audytowy nawet przy użyciu uprawnień `root`.

### 7.4. Zgodność z CIS PostgreSQL Benchmark

| Sekcja CIS PostgreSQL | Status | Realizacja w projekcie |
|---|---|---|
| **1. Installation & Patches** | **Wdrożone** | Instalacja z oficjalnego repozytorium Debiana (`apt`), `systemd`, `unattended-upgrades` (VM) |
| **2. Directory & File Permissions** | **Wdrożone** | Dedykowane konto `postgres`, właściciel `postgres:postgres` i domyślne uprawnienia `0700` katalogu danych |
| **3. Logging, Monitoring & Auditing** | **Wdrożone (podst.)** | `log_connections`, `log_disconnections`, `log_line_prefix` (`%m [%p] %q%u@%d`), `auditd` (VM); brak `pgaudit` (wyjątek PoC) |
| **4. User Access & Authorization** | **Wdrożone** | `webapp_user` bez `SUPERUSER`/`CREATEDB`/`CREATEROLE`/`INHERIT`, `REVOKE` na `public`, wyłącznie `SELECT, INSERT` na `messages` |
| **5. Connection & Login** | **Wdrożone** | Brak `trust`, `md5` i `0.0.0.0/0`; lokalnie `peer`, sieciowo `scram-sha-256` wyłącznie dla `192.168.20.10/32` |
| **6. PostgreSQL Settings** | **Częściowo (wyjątek PoC)** | `listen_addresses` bez `*`/`0.0.0.0`, `password_encryption = scram-sha-256`; SSL aktywne oportunistycznie (`TLSv1.3`), bez wymuszenia `hostssl` i CA |
| **7. Replication** | **Nie dotyczy (N/A)** | Architektura jednowęzłowa bez replikacji |
| **8. Special Configuration** | **Wyjątek PoC** | Kopie zapasowe (`pgBackRest`) poza zakresem PoC — rekomendacja produkcyjna |

---

## 8. Architektura logowania i audytu

System zapewnia pełną widoczność zdarzeń bezpieczeństwa w każdej warstwie architektury:

| Warstwa / Komponent | Źródło / Plik logu | Co jest rejestrowane | Cel bezpieczeństwa |
|---|---|---|---|
| **Router (`nftables`)** | Liczniki `nft list ruleset` + kernel log hosta (`FW-DROP-CLIENT-DB`, `FW-DROP-CLIENT-APP`) | Liczba i wolumen pakietów przepuszczonych (`443`, `5432`) oraz odrzuconych (`22`, `80`, `CLIENT → DB`) | Dowód działania segmentacji i wykrywanie prób skanowania między strefami |
| **Nginx (`APP-SRV`)** | `/var/log/nginx/access.log`, `/var/log/nginx/error.log` | Żądania HTTP/HTTPS, kody odpowiedzi, błędy handshake TLS | Diagnostyka dostępności i wykrywanie anomalii ruchu |
| **ModSecurity WAF (`APP-SRV`)** | `/var/log/modsec_audit.log` (`640`, `www-data:adm`) | Pełny kontekst transakcji (`ABIJDEFHZ`) dla trafień reguł `100001–100003` i OWASP CRS (`RelevantOnly` + `ctl:auditEngine=On`) | Analiza powłamaniowa (*forensics*) i weryfikacja ataków SQLi, Path Traversal, Command Injection |
| **Aplikacja Flask (`APP-SRV`)** | `/var/log/app/access.log`, `/var/log/app/error.log` | Zdarzenia aplikacji i szczegóły wyjątków bazodanowych (ukryte przed użytkownikiem) | Diagnostyka bez ujawniania wrażliwych szczegółów w odpowiedziach HTTP |
| **Firewall `APP-SRV` i `DB-SRV`** | `dmesg` / `journalctl -k` (`NFT-SSH-BLOCK:`, `[NFT-DROP]`) | Zablokowane próby połączeń na port `22` (`APP-SRV`) oraz nieautoryzowany ruch na `DB-SRV` (z rate-limitingiem) | Wykrywanie prób ominięcia polityki sieciowej |
| **PostgreSQL (`DB-SRV`)** | `/var/log/postgresql/postgresql-17-main.log` | Każde połączenie, metoda uwierzytelniania (`scram-sha-256`), autoryzacja, rozłączenie oraz odmowy `FATAL: no pg_hba.conf entry` | Rozliczalność dostępu do danych i wykrywanie prób nieautoryzowanego logowania |
| **Audyt jądra (`DB-SRV` VM)** | `/var/log/audit/audit.log` (przeszukiwanie: `ausearch -k ...`) | Wywołania systemowe (`syscalls`) modyfikujące konfigurację bazy, firewalla, SSH i pliki kont użytkowników | Wykrywanie nieautoryzowanych zmian integralności systemu (*FIM*) |

---

## 9. Całościowy model zagrożeń

| Zagrożenie | Wektor ataku | Warstwa 1 (Prewencja) | Warstwa 2 (Ograniczenie skutków / Detekcja) |
|---|---|---|---|
| **Podsłuch i modyfikacja ruchu (MITM / Downgrade)** | Przechwycenie HTTP (`TCP/80`) lub wymuszenie `TLS 1.2` | Router blokuje `TCP/80`; Nginx wymusza wyłącznie `TLSv1.3` (`TCP/443`) | Szyfry AEAD z PFS (`TLS_AES_256_GCM_SHA384`); nagłówki `nosniff`, `DENY` |
| **Bezpośredni dostęp klienta do bazy danych** | Próba połączenia `192.168.10.10 → 192.168.30.10:5432` | Router (`forward = drop`, reguła `FW-DROP-CLIENT-DB`) | Firewall `nftables` na `DB-SRV` (`[NFT-DROP]`) oraz `pg_hba.conf` (`FATAL: no pg_hba.conf entry`) |
| **Nieautoryzowany dostęp SSH do DMZ (`APP-SRV`)** | Skanowanie / brute-force na `192.168.20.10:22` | Router blokuje `TCP/22`; brak demona `sshd` na `APP-SRV` | Hostowy `nftables` (`inet app_sec`, `NFT-SSH-BLOCK:`) |
| **SQL Injection** | Złośliwy ładunek w `POST /message` (np. `'OR 2>1--`) | ModSecurity reguła `100001` (`HTTP 403` + audyt) | Parametryzowane zapytania `psycopg` (`%s`) + minimalne uprawnienia `webapp_user` (brak `DROP`/`UPDATE`) |
| **Path Traversal** | Manipulacja parametrem `GET /file?name=../../../../../etc/passwd` | ModSecurity reguła `100002` (`HTTP 403` + audyt) | Funkcja `send_from_directory` w Flasku blokująca wyjście poza `app/files/` (`HTTP 404`) |
| **Command Injection** | Wstrzyknięcie poleceń w `GET /command?cmd=ls%20-la` | Aplikacja nie wywołuje powłoki systemowej (`executed: false`) | ModSecurity reguła `100003` loguje zdarzenie w `/var/log/modsec_audit.log` |
| **Ominięcie warstwy WAF** | Bezpośrednie wywołanie portu aplikacji `192.168.20.10:5000` | Gunicorn nasłuchuje wyłącznie na `127.0.0.1:5000`; router wpuszcza tylko `443` | Brak otwartego gniazda sieciowego na porcie `5000` |
| **Przejęcie bazy po kompromitacji aplikacji** | Wykorzystanie poświadczeń `webapp_user` do usunięcia lub modyfikacji danych | `webapp_user` ma wyłącznie `SELECT`/`INSERT` na tabeli `messages` (`NOSUPERUSER`) | Brak praw `CREATE TABLE`, `DROP`, `UPDATE`, `DELETE` i dostępu do innych baz; logowanie połączeń |
| **Przechwycenie lub wyciek hasła bazy** | Podsłuch uwierzytelniania lub analiza repozytorium Git | `SCRAM-SHA-256` (hasło nie leci jawnie); brak sekretów w Git (`.gitignore`, `.env.example`) | Dostęp ograniczony do pojedynczego IP `192.168.20.10/32` |
| **Brute-force / przejęcie SSH na `DB-SRV`** | Próba logowania na `root` lub zgadywanie haseł | Router blokuje `TCP/22` z `CLIENT-NET` i `DMZ` | `PermitRootLogin no`, `AllowUsers`, `MaxAuthTries 3`, `LoginGraceTime 30` |
| **Nieautoryzowana zmiana konfiguracji `DB-SRV`** | Edycja `pg_hba.conf`, `nftables.conf` lub `/etc/shadow` | Ograniczenie kont administracyjnych i uprawnień plików | `auditd` rejestruje każde wywołanie systemowe modyfikujące pliki (`db_config_change`, `firewall_change`, `identity_change`) |
| **Eksploatacja znanych luk CVE w systemie** | Wykorzystanie niezałatanych bibliotek na `DB-SRV` | `unattended-upgrades` instaluje automatycznie poprawki bezpieczeństwa | Minimalny zestaw zainstalowanych pakietów i wyłączone zbędne usługi |

---

## 10. Plan testów i kryteria weryfikacji

Weryfikacja architektury opiera się na powtarzalnym, zautomatyzowanym zestawie skryptów testowych pokrywających wszystkie warstwy systemu:

| Skrypt testowy | Zakres weryfikacji | Kryterium zaliczenia |
|---|---|---|
| **`tests/poc-tests.sh`** (tryby `client` i `app`) | Testy end-to-end w dwóch trybach (9 testów w trybie `client`, 11 w trybie `app`): HTTPS (`200`), TLS 1.3 (`TLS_AES_256_GCM_SHA384`), odrzucenie TLS 1.2, blokada SSH, poprawny `POST /message` (`201` + zapis w DB), SQLi (`403`), Path Traversal (`403`), log Command Injection (reguła `100003`, `executed: false`), blokada `CLIENT → DB`, łączność `APP → DB`, **trwałość po pełnym restarcie wszystkich węzłów** | `CLIENT`: `PASS=9, FAIL=0`; `APP-SRV`: `PASS=11, FAIL=0` (przed i po restarcie); niezerowe liczniki `accept` i `drop` na routerze |
| **`tests/database-tests.sh`** | 14 testów bezpieczeństwa `DB-SRV`: aktywność i autostart PostgreSQL, nasłuch `192.168.30.10:5432`, brak `0.0.0.0:5432`, istnienie `webapp_db`/`webapp_user`/`messages`, `rolsuper = false`, `scram-sha-256`, reguła `pg_hba.conf` dla `192.168.20.10`, `log_connections`/`log_disconnections`, operacje `INSERT`/`SELECT` oraz odmowa `CREATE TABLE` | `PASS=14, FAIL=0, SKIP=0` (hasło przekazywane wyłącznie zmienną `DB_PASSWORD`) |
| **`tests/tls-waf-tests.sh`** | Szczegółowa weryfikacja TLS 1.3 / 1.2, reguł ModSecurity (`100001–100003`), wpisów w `/var/log/modsec_audit.log` i blokady SSH | Wszystkie testy TLS, WAF i SSH zakończone `PASS` |
| **`tests/app-tests.sh`** | Testy funkcjonalne endpointów (`GET /`, `POST /message`, walidacja pustego `content` (HTTP 400), `GET /file`, `GET /command`) | `FAIL=0` (poprawne kody HTTP i format JSON) |
| **`network/network-tests.sh`** | Weryfikacja segmentacji sieci, routingu między podsieciami i blokad wynikających z macierzy ruchu | Dostęp wyłącznie na dozwolonych portach (`443`, `5432`), odmowa na portach zablokowanych |

---

## 11. Ograniczenia rozwiązania laboratoryjnego i rekomendacje produkcyjne

### Świadome ograniczenia wariantu PoC
1. **Szyfrowanie transportowe `APP-SRV → DB-SRV` jest oportunistyczne, a nie wymuszone:** PostgreSQL ma włączony SSL (domyślne ustawienie pakietu), a klient aplikacji (`libpq`, domyślne `sslmode=prefer`) negocjuje TLS, więc połączenia są w praktyce szyfrowane (log bazy: `SSL enabled (protocol=TLSv1.3, cipher=TLS_AES_256_GCM_SHA384)`). Konfiguracja tego nie wymusza: `pg_hba.conf` używa reguł `host`, a nie `hostssl`, więc połączenie bez szyfrowania również zostałoby przyjęte, a certyfikat serwera bazy nie jest weryfikowany (brak ochrony przed podstawieniem serwera). Temat nie wymaga TLS do bazy, więc wymuszenia nie dodawano. Ryzyko jest dodatkowo mitygowane przez izolację segmentu `DB-NET`, filtrowanie na routerze i `nftables`, restrykcyjny `pg_hba.conf` oraz uwierzytelnianie `SCRAM-SHA-256` (hasło nie jest przesyłane jawnie).
2. **Certyfikat samopodpisany i poświadczenia laboratoryjne:** Na potrzeby laboratorium zastosowano samopodpisany certyfikat X.509 (wymagający flagi `-k` w `curl`) oraz hasło bazy przekazywane zmienną środowiskową.
3. **Różnice wariantu kontenerowego w GNS3 względem pełnych maszyn wirtualnych:**
   - W kontenerze `p02/db-srv` nie działają `auditd` (współdzielone jądro hosta), `unattended-upgrades` (kontenery aktualizuje się przez przebudowę obrazu) ani serwer SSH. Pełny zakres tych mechanizmów został wdrożony i zweryfikowany w wariancie VM (`scripts/configure-db.sh`, `database/hardening-checklist.md`).
   - W kontenerze `p02/app-srv` Nginx i Flask/Gunicorn działają w jednym węźle (bez zagnieżdżonego Dockera), natomiast w wariancie VM aplikacja jest izolowana w osobnym, utwardzonym kontenerze (`app/compose.lab.yaml`).
   - Komunikaty `log` reguł `nftables` routera trafiają do jądra hosta `GNS3 VM`, dlatego dowodem filtracji wewnątrz kontenera routera są liczniki pakietów (`counter`).
4. **Brak uwierzytelniania użytkowników końcowych, ochrony CSRF i rate limitingu:** Zakres aplikacji został celowo uproszczony do wymagań testów bezpieczeństwa sieci i WAF.

### Rekomendacje dla środowiska produkcyjnego
- Wdrożenie certyfikatu z zaufanego urzędu certyfikacji (CA) oraz nagłówka `Strict-Transport-Security` (HSTS).
- Wymuszenie szyfrowania TLS na połączeniu `APP-SRV → DB-SRV` (`ssl = on` w `postgresql.conf`, reguły `hostssl` w `pg_hba.conf`, `sslmode=verify-full` w kliencie aplikacji z certyfikatem z wewnętrznego CA).
- Przeniesienie zarządzania sekretami i rotacji haseł do dedykowanego menedżera sekretów (np. HashiCorp Vault).
- Przesyłanie logów z routera, Nginx, ModSecurity, PostgreSQL i `auditd` do centralnego, odpornego na modyfikacje serwera SIEM/syslog (np. Wazuh / ELK).
- Dodanie uwierzytelniania użytkowników aplikacji, mechanizmów anty-CSRF oraz ograniczania liczby żądań (*rate limiting*) na warstwie reverse proxy.
