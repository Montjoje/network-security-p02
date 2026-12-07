# Raport z wdrożenia PoC — Projekt P02: Bezpieczna aplikacja WWW

## 1. Cel wdrożenia PoC

Celem wdrożenia Proof of Concept (PoC) było uruchomienie i zweryfikowanie w działającym środowisku laboratoryjnym **GNS3** bezpiecznej architektury dwuwarstwowej aplikacji WWW, spełniającej wszystkie wymagania projektu P02 (`docs/requirements.md`):
- rozdzielenie warstwy aplikacyjnej (`APP-SRV`) i bazodanowej (`DB-SRV`) na osobne hosty w odizolowanych segmentach sieci,
- wymuszenie komunikacji HTTPS z klientem wyłącznie w wersji **TLS 1.3** (z odrzuceniem TLS 1.2),
- zablokowanie dostępu **SSH** na serwerze `APP-SRV`,
- wdrożenie **WAF (ModSecurity + OWASP CRS)** blokującego SQL Injection i Path Traversal (HTTP 403) oraz logującego Command Injection,
- pełne **utwardzenie (hardening)** serwera bazy danych `DB-SRV` (PostgreSQL, `nftables`, `auditd`, aktualizacje bezpieczeństwa, ograniczenie SSH),
- potwierdzenie trwałości konfiguracji i danych po restarcie środowiska za pomocą powtarzalnych testów automatycznych.

---

## 2. Topologia sieci i segmentacja

Środowisko zostało wdrożone w **GNS3 2.2.54** z wykorzystaniem 4 węzłów Docker uruchamianych w maszynie **GNS3 VM** (szczegółowy opis: `docs/lab-gns3-docker.md`). Zastosowano trzy odizolowane segmenty sieciowe połączone jednym centralnym routerem.

```mermaid
flowchart LR
    C["CLIENT<br/>192.168.10.10"] ---|"CLIENT-NET<br/>192.168.10.0/24"| R(("Router<br/>.10.1 / .20.1 / .30.1"))
    R ---|"DMZ<br/>192.168.20.0/24"| A["APP-SRV<br/>192.168.20.10<br/>Nginx + WAF + Flask"]
    R ---|"DB-NET<br/>192.168.30.0/24"| D["DB-SRV<br/>192.168.30.10<br/>PostgreSQL + nftables"]
```

### Adresacja

| Węzeł | Segment | Adres IP | Brama | Rola |
|---|---|---|---|---|
| **CLIENT** | `CLIENT-NET` (`192.168.10.0/24`) | `192.168.10.10` | `192.168.10.1` | Klient testowy (`curl`, `openssl`, `tests/poc-tests.sh`) |
| **Router** | wszystkie 3 segmenty | `192.168.10.1` (`eth0`), `192.168.20.1` (`eth1`), `192.168.30.1` (`eth2`) | — | Routing i filtrowanie ruchu (`nftables`, `forward = drop`) |
| **APP-SRV** | `DMZ` (`192.168.20.0/24`) | `192.168.20.10` | `192.168.20.1` | Nginx (TLS 1.3) + ModSecurity/OWASP CRS + aplikacja Flask |
| **DB-SRV** | `DB-NET` (`192.168.30.0/24`) | `192.168.30.10` | `192.168.30.1` | Utwardzony PostgreSQL + firewall hostowy `nftables` |

### Macierz ruchu egzekwowana na Routerze (`lab/router/nftables.conf`)

Domyślna polityka łańcucha `forward` to **`drop`**. Przepuszczany jest wyłącznie ruch nawiązany (`established,related`), diagnostyczny ICMP oraz jawnie zdefiniowane przepływy:

| Źródło | Cel | Port | Decyzja |
|---|---|---:|---|
| `CLIENT` (`192.168.10.10`) | `APP-SRV` (`192.168.20.10`) | TCP/443 | **ZEZWÓL** |
| `CLIENT` (`192.168.10.10`) | `APP-SRV` (`192.168.20.10`) | TCP/80, TCP/22 | **ZABLOKUJ** (licznik + log) |
| `CLIENT` (`192.168.10.10`) | `DB-SRV` (`192.168.30.10`) | wszystkie | **ZABLOKUJ** (licznik + log) |
| `APP-SRV` (`192.168.20.10`) | `DB-SRV` (`192.168.30.10`) | TCP/5432 | **ZEZWÓL** |
| `APP-SRV` (`192.168.20.10`) | `DB-SRV` (`192.168.30.10`) | pozostałe | **ZABLOKUJ** |

---

## 3. Konfiguracja aplikacji (`APP-SRV`)

Aplikacja WWW (`app/app.py`) napisana we Flasku i uruchamiana przez **gunicorn** nasłuchuje wyłącznie na `127.0.0.1:5000` za reverse proxy Nginx, dzięki czemu nie można ominąć warstwy TLS i WAF.

- **Endpointy:**
  - `GET /` — zwraca status usługi (`{"status": "ok", "service": "p02-webapp"}`),
  - `POST /message` — waliduje pole `content` (wymagane, maks. 1000 znaków) i zapisuje je w tabeli `messages` na `DB-SRV` za pomocą **zapytania parametryzowanego** (`psycopg`, `%s`), zwracając HTTP 201 i `id`,
  - `GET /file?name=` — serwuje pliki wyłącznie z katalogu `app/files/` poprzez `send_from_directory` (druga linia obrony przed Path Traversal za WAF),
  - `GET /command?cmd=` — endpoint testowy dla WAF; celowo **nie wykonuje** żadnego polecenia systemowego (zwraca `{"received": ..., "executed": false}`).
- **Zarządzanie sekretami:** parametry połączenia z bazą (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`) pobierane są ze zmiennych środowiskowych (w repozytorium znajduje się jedynie `app/.env.example` z wartością `CHANGE_ME`).
- **Warianty uruchomienia:** w środowisku VM aplikacja działa w utwardzonym kontenerze (`app/compose.lab.yaml`: użytkownik bez uprawnień `uid 10001`, `read_only`, `cap_drop: ALL`, `no-new-privileges`), natomiast w labie GNS3 działa w obrazie `p02/app-srv` jako nieuprzywilejowany użytkownik `appuser`.

---

## 4. TLS 1.3, WAF i blokada SSH (`APP-SRV`)

### 4.1. TLS 1.3 (`waf/nginx/secure-app.conf`)
- Nginx nasłuchuje na TCP/443 z dyrektywą `ssl_protocols TLSv1.3;`, wyłączając wszystkie starsze wersje (w tym TLS 1.2).
- Wykorzystywany jest laboratoryjny certyfikat samopodpisany X.509 (RSA 4096) z polem SAN (`secure-app.lab`, `192.168.20.10`).
- Negocjowany szyfr w testach `openssl s_client -tls1_3`: `TLS_AES_256_GCM_SHA384`. Próba połączenia z flagą `-tls1_2` jest natychmiast odrzucana podczas handshake'u.

### 4.2. WAF — ModSecurity v3 i OWASP CRS (`waf/modsecurity/`)
WAF działa jako moduł host-based w serwerze Nginx i filtruje ruch HTTP przed przekazaniem go do Flaska. Oprócz zestawu OWASP Core Rule Set wdrożono 3 reguły własne w `waf/modsecurity/custom-rules.conf`:
- **Reguła `100001` (SQL Injection w `POST`):** wykrywa ładunki SQLi (m.in. `'OR 2>1--`), blokuje żądanie kodem **HTTP 403** i zapisuje zdarzenie w `/var/log/modsec_audit.log`.
- **Reguła `100002` (Path Traversal w `GET`):** wykrywa próby wyjścia z katalogu (m.in. `../../../../../etc/passwd`), blokuje kodem **HTTP 403** i zapisuje w logu audytowym.
- **Reguła `100003` (Command Injection w `GET`):** wykrywa ładunki poleceń (nazwy typowych poleceń powłoki, m.in. `ls`, `cd`, `pwd`, `id`, `whoami`, `cat`, `curl`, `bash`, także w postaci `cd/`, oraz metaznaki `;`, `|`, `` ` ``, `$(`, `&&`; dodatkowo loguje każde żądanie `GET` do `/command`) i rejestruje je w `/var/log/modsec_audit.log` bez blokowania (zgodnie z wymaganiem; aplikacja i tak nie wykonuje polecenia).

### 4.3. Blokada SSH na `APP-SRV`
Zastosowano wielowarstwową blokadę dostępu SSH do serwera aplikacyjnego:
1. Na hoście `APP-SRV` usługa SSH jest zatrzymana i wyłączona (w kontenerze `p02/app-srv` serwer SSH nie jest w ogóle zainstalowany).
2. Hostowy firewall `nftables` (`waf/nftables.conf`, tabela `inet app_sec`) jawnie odrzuca pakiety `tcp dport 22 drop`.
3. Router dodatkowo blokuje ruch `CLIENT → APP-SRV` na TCP/22 (reguła z licznikiem).

---

## 5. Konfiguracja PostgreSQL i hardening `DB-SRV`

### 5.1. Zabezpieczenia PostgreSQL (`database/`)
- **Ograniczenie nasłuchu (`database/postgresql.conf.fragment`):** `listen_addresses = '127.0.0.1, 192.168.30.10'` (port `5432`) — baza nie nasłuchuje na `0.0.0.0`.
- **Uwierzytelnianie i kontrola dostępu (`database/pg_hba.conf.fragment`):**
  - wymuszono bezpieczny algorytm szyfrowania haseł `password_encryption = scram-sha-256` (hasło nie jest przesyłane w jawnej postaci),
  - zezwolono wyłącznie na połączenia do bazy `webapp_db` dla użytkownika `webapp_user` z pojedynczego adresu serwera aplikacyjnego `192.168.20.10/32` metodą `scram-sha-256`,
  - wszystkie pozostałe źródła są domyślnie odrzucane (*default deny*).
- **Zasada najmniejszych uprawnień (`database/init.sql`):**
  - dedykowana rola `webapp_user` utworzona z flagami `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT`,
  - odebrano domyślne prawa `PUBLIC` na schemacie `public` i tabeli `messages`,
  - nadano wyłącznie `SELECT` i `INSERT` na tabeli `messages` (`webapp_user=ar/postgres`) oraz `USAGE, SELECT` na sekwencji `messages_id_seq`,
  - próba utworzenia tabeli (`CREATE TABLE`) przez `webapp_user` kończy się błędem `permission denied for schema public`.
- **Logowanie audytowe:** włączono `log_connections = on`, `log_disconnections = on` oraz `log_line_prefix = '%m [%p] %q%u@%d '` (zapis do `/var/log/postgresql/postgresql-17-main.log`).

### 5.2. Firewall hostowy `nftables` (`database/nftables.conf`)
- Polityka domyślna: `input drop`, `forward drop`, `output accept`.
- Dozwolone są wyłącznie: ruch nawiązany (`established,related`), ruch pętli zwrotnej ograniczony do `127.0.0.0/8` i `::1`, diagnostyka ICMP, dostęp administracyjny SSH (na VM) oraz **TCP/5432 wyłącznie z adresu `192.168.20.10` (`APP-SRV`)**.
- Każdy inny ruch przychodzący jest logowany z prefiksem `[NFT-DROP]` (z limitem `10/minute`) i odrzucany.

### 5.3. Pełny hardening systemu operacyjnego — różnica między VM a kontenerem Docker
Zgodnie z wymaganiami projektu pełny hardening systemu operacyjnego (`DB-SRV`) został wdrożony, przetestowany i udokumentowany na pełnej maszynie wirtualnej **Debian 13** (skrypt automatyzujący `scripts/configure-db.sh`, dowody w `database/hardening-checklist.md`):
- **Automatyczne aktualizacje bezpieczeństwa:** `unattended-upgrades` (`/etc/apt/apt.conf.d/20auto-upgrades`, usługa aktywna).
- **Minimalizacja usług:** audyt `ss -tulpn` potwierdził obecność wyłącznie `sshd` (22) i `postgres` (5432).
- **Utwardzenie SSH (`/etc/ssh/sshd_config.d/p02-hardening.conf`):** `PermitRootLogin no`, `AllowUsers vboxuser`, `MaxAuthTries 3`, `LoginGraceTime 30`, `PermitEmptyPasswords no`, rozłączanie nieaktywnych sesji.
- **Podsystem audytu jądra (`auditd`):** reguły `/etc/audit/rules.d/p02-db-srv.rules` monitorujące modyfikacje (`-p wa`) w `/etc/postgresql/` (`db_config_change`), `/etc/nftables.conf` (`firewall_change`), `/etc/ssh/` (`ssh_config_change`) oraz `/etc/passwd` i `/etc/shadow` (`identity_change`). Działanie potwierdzono testem `ausearch -k db_config_change`.

> **Wyjaśnienie różnicy w labie GNS3 (kontener `p02/db-srv`):**  
> W zintegrowanym laboratorium GNS3 węzeł `DB-SRV` działa jako kontener Docker (`lab/db-srv/Dockerfile`), który współdzieli jądro z hostem `GNS3 VM` i nie uruchamia `systemd`. Z tego względu kontener stosuje **wszystkie zabezpieczenia bazodanowe i sieciowe** (te same pliki `database/*.fragment`, `init.sql`, `nftables.conf`), natomiast świadomie nie uruchamia `auditd` (podsystem audytu jest funkcją jądra hosta), `unattended-upgrades` (kontenery aktualizuje się przez przebudowę obrazu) ani serwera SSH (dostęp odbywa się przez konsolę GNS3, co dodatkowo zmniejsza powierzchnię ataku). Pełny hardening na poziomie OS jest udokumentowany i weryfikowalny w wariancie VM (`scripts/configure-db.sh` i `database/hardening-checklist.md`).

---

## 6. Wyniki testów

### 6.1. Komplet 11 testów PoC w GNS3 (`tests/poc-tests.sh`, `docs/poc-results.md`)

Testy przeprowadzono przed restartem i po restarcie wszystkich 4 węzłów w GNS3 (`CLIENT`: `PASS=9, FAIL=0`; `APP-SRV`: `PASS=11, FAIL=0`).

| Nr | Test | Wynik | Dowód |
|---:|---|---|---|
| 1 | Normalne HTTPS (`GET /`) działa | **PASS** (przed i po restarcie) | `gns3-poc-client-*.log` [1] (HTTP 200) |
| 2 | TLS 1.3 działa | **PASS** | `gns3-poc-client-*.log` [2] (`TLS_AES_256_GCM_SHA384`) |
| 3 | TLS 1.2 jest odrzucany | **PASS** | `gns3-poc-client-*.log` [3] (handshake odrzucony) |
| 4 | SSH do `APP-SRV` zablokowane | **PASS** | `gns3-poc-client-*.log` [4], `gns3-router-nft-*.log`, `gns3-app-srv-nft-ruleset.log` |
| 5 | Poprawny `POST /message` zapisuje w bazie | **PASS** | `gns3-poc-client-*.log` [5] (HTTP 201), `docs/screenshots/database/db_data_recieve.png` |
| 6 | SQL Injection (`'OR 2>1--`) zwraca 403 | **PASS** | `gns3-poc-client-*.log` [6] (HTTP 403) |
| 7 | Path Traversal (`../../../../../etc/passwd`) zwraca 403 | **PASS** | `gns3-poc-client-*.log` [7] (HTTP 403) |
| 8 | Command Injection (`ls -la`) zalogowany i niewykonany | **PASS** | `gns3-poc-app-*.log` [8] (reguła `100003` w `modsec_audit.log`, `executed: false`) |
| 9 | Klient nie łączy się z `DB-SRV:5432` | **PASS** | `gns3-poc-client-*.log` [9], `gns3-router-nft-*.log` (licznik drop > 0) |
| 10 | `APP-SRV` łączy się z `DB-SRV:5432` | **PASS** | `gns3-poc-app-*.log` [10], `docs/screenshots/database/db_logs.png` |
| 11 | Trwałość po restarcie wszystkich węzłów | **PASS** | `gns3-poc-*-po-restarcie.log` (wszystkie testy ponownie PASS, dane zachowane) |

### 6.2. Testy modułowe
- **Testy bazy danych (`tests/database-tests.sh` na VM `DB-SRV`):** `PASS=14, FAIL=0, SKIP=0` (status i autostart PostgreSQL, nasłuch `192.168.30.10:5432`, brak `0.0.0.0`, istnienie bazy/roli/tabeli, brak superusera, SCRAM-SHA-256, reguła `pg_hba.conf`, logowanie, `INSERT`, `SELECT`, odmowa `CREATE TABLE`).
- **Testy funkcjonalne aplikacji (`tests/app-tests.sh` w labie GNS3):** `PASS=13, FAIL=0, SKIP=5` (pominięto wyłącznie testy zależne od lokalnego Docker Compose; log: `docs/logs/app/app-tests-run.log`).

---

## 7. Zestawienie dowodów (logi i zrzuty ekranu)

| Obszar | Logi w repozytorium | Zrzuty ekranu w repozytorium |
|---|---|---|
| **Topologia i Router (GNS3)** | `docs/logs/poc/gns3-router-nft-przed-restartem.log`, `docs/logs/poc/gns3-router-nft-po-restarcie.log` | `docs/screenshots/poc/gns3-01-topologia.png`, `gns3-04-router-przed-restartem.png`, `gns3-06-router-po-restarcie.png` |
| **Klient i testy PoC** | `docs/logs/poc/gns3-poc-client-przed-restartem.log`, `docs/logs/poc/gns3-poc-client-po-restarcie.log` | `docs/screenshots/poc/gns3-02-klient-przed-restartem.png`, `gns3-05-klient-po-restarcie.png` |
| **APP-SRV (TLS, WAF, SSH, Flask)** | `docs/logs/poc/gns3-poc-app-przed-restartem.log`, `docs/logs/poc/gns3-poc-app-po-restarcie.log`, `docs/logs/poc/gns3-app-srv-nft-ruleset.log`, `docs/logs/tls-waf/modsec-audit-excerpt.log`, `docs/logs/app/app-tests-run.log` | `docs/screenshots/poc/gns3-03-app-srv-przed-restartem.png`, `gns3-07-app-srv-po-restarcie.png`, `gns3-08-app-srv-nft.png`, `docs/screenshots/tls-waf/01-tls-waf-tests.png`, `02-modsec-audit-and-nginx.png`, `docs/screenshots/app/app-tests-gns3.png` |
| **DB-SRV (PostgreSQL, `nftables`, logi)** | `docs/logs/poc/gns3-db-srv-listen.log`, `docs/logs/poc/gns3-db-srv-nft-ruleset.log` | `docs/screenshots/database/db_srv_nftables.png`, `postgre_listening.png`, `db_before_data.png`, `data_sent_from_client.png`, `db_data_recieve.png`, `db_logs.png`, `docs/screenshots/poc/gns3-09-db-srv-nft.png`, `gns3-10-db-srv-listen.png` |

---

## 8. Problemy napotkane podczas wdrożenia i ich rozwiązania

| Problem | Przyczyna | Zastosowane rozwiązanie |
|---|---|---|
| Brak KVM na Windows (włączona wirtualizacja) blokował węzły Qemu w GNS3 | Ograniczenie zagnieżdżonej wirtualizacji na systemach Windows | Zbudowanie topologii na 4 kontenerach Docker wewnątrz `GNS3 VM` (`lab/`) |
| Błąd `must have a NAT or NAT Network interface` w GNS3 | Brak drugiej karty sieciowej NAT w zaimportowanej `GNS3 VM` | Dodanie Karty 2 typu NAT w VirtualBoxie (przy zachowaniu Karty 1 jako Host-Only) |
| Błędy `$'\r': command not found` przy uruchamianiu skryptów | Końcówki linii CRLF zapisywane na Windowsie | Dodanie reguły `*.sh text eol=lf` w `.gitattributes` oraz `sed -i 's/\r$//'` w obrazach |
| Katalog `lab/lib/` nie trafiał do Git | Reguła `lib/` w `.gitignore` | Zmiana nazwy katalogu na `lab/common/` |
| `psql: error: .../init.sql: Permission denied` w `scripts/configure-db.sh` | Użytkownik `postgres` nie ma praw wejścia do `/home/vboxuser` (uprawnienia `700`) | Przekierowanie strumienia wejściowego z powłoki roota (`< init.sql`) zamiast flagi `-f` |
| Błąd w `tests/database-tests.sh` przy weryfikacji `pg_hba_file_rules` | PostgreSQL rozdziela CIDR na osobne kolumny `address` (`192.168.20.10`) i `netmask` (`255.255.255.255`) | Dopasowanie zapytania SQL w teście do `address='192.168.20.10'` |
| Reguła `iif "lo" accept` przepuszczała lokalny test spoofingowy w `nftables` | Komunikacja między lokalnymi aliasami IP na jednym hoście przechodzi przez `lo` | Zaostrzenie reguły do `iif "lo" ip saddr 127.0.0.0/8 accept` (oraz `::1`) |
| `HTTP 000` przy uruchomieniu testów tuż po starcie węzłów | Zimny start: generowanie certyfikatu RSA 4096 i start PostgreSQL trwa 1–2 min | Dodanie ponawiania `GET /` w `tests/poc-tests.sh` oraz zalecenie odczekania 1–2 min |

---

## 9. Ograniczenia PoC, wnioski i rekomendacje produkcyjne

### Świadome ograniczenia wersji PoC
1. **Szyfrowanie TLS na odcinku `APP-SRV → DB-SRV` jest oportunistyczne, a nie wymuszone:** PostgreSQL ma włączony SSL (domyślne ustawienie pakietu), a klient (`sslmode=prefer`) negocjuje TLS, więc połączenia są w praktyce szyfrowane (log bazy: `TLSv1.3`, `TLS_AES_256_GCM_SHA384`). Konfiguracja tego nie wymusza: `pg_hba.conf` używa reguł `host`, a nie `hostssl`, a certyfikat serwera nie jest weryfikowany. Ryzyko w laboratorium dodatkowo ogranicza izolacja segmentu `DB-NET`, polityka `drop` na routerze i `DB-SRV`, restrykcyjny `pg_hba.conf` oraz uwierzytelnianie `SCRAM-SHA-256` (hasło nie jest przesyłane jawnie).
2. **Certyfikat samopodpisany i hasło laboratoryjne:** na potrzeby testów użyto certyfikatu *self-signed* (stąd flaga `-k` w `curl`) oraz hasła przekazywanego przez zmienną `DB_PASSWORD`.
3. **Brak `auditd` i `unattended-upgrades` wewnątrz kontenera `p02/db-srv`:** opisano w sekcji 5.3; pełny zakres wdrożono i udokumentowano na maszynie wirtualnej Debian 13.
4. **Brak logów `log` routera wewnątrz kontenera:** komunikaty netfilter `log` trafiają do dziennika jądra hosta (`GNS3 VM`), dlatego dowodem filtrowania na routerze są liczniki reguł `nftables` (`counter`).
5. **Przeskok ID sekwencji w `messages` po restarcie kontenera:** wynik twardego zatrzymania kontenera bez czystego shutdownu PostgreSQL; same dane pozostają nienaruszone.

### Wnioski i rekomendacje na środowisko produkcyjne
Wdrożenie potwierdziło skuteczność podejścia **Defense in Depth (obrony warstwowej)**: każda kluczowa podatność (SQLi, Path Traversal, bezpośredni dostęp klienta do bazy, próba użycia SSH na APP-SRV) jest zatrzymywana przez co najmniej dwie niezależne warstwy ochrony. Aby przenieść architekturę na produkcję, należy dodatkowo:
- zastąpić certyfikat samopodpisany certyfikatem z zaufanego CA i włączyć HSTS,
- wymusić szyfrowanie transportowe połączenia `APP-SRV → DB-SRV` (`ssl = on`, `hostssl` w `pg_hba.conf`, `sslmode=verify-full` w aplikacji z wewnętrznym CA),
- przenieść zarządzanie sekretami do dedykowanego menedżera sekretów (np. HashiCorp Vault) i cyklicznie rotować hasła,
- podłączyć logi z Nginxa, ModSecurity, `nftables`, PostgreSQL i `auditd` do centralnego systemu SIEM/syslog (np. Wazuh / ELK),
- dodać mechanizmy uwierzytelniania użytkowników aplikacji oraz limitowania żądań (*rate limiting*).
