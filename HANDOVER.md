# Instrukcja przejęcia projektu (HANDOVER) — P02: Bezpieczna aplikacja WWW

Dokument umożliwia dowolnemu członkowi zespołu lub osobie przejmującej projekt szybkie uruchomienie, weryfikację i dalszy rozwój środowiska laboratoryjnego projektu **P02**.

---

## 1. Stan projektu

### Co działa i zostało przetestowane
- **Pełne laboratorium PoC w GNS3 (węzły Docker w GNS3 VM):** 4 węzły (`Router`, `CLIENT`, `APP-SRV`, `DB-SRV`) w 3 odizolowanych podsieciach (`CLIENT-NET`, `DMZ`, `DB-NET`).
- **Router (`p02/router`):** polityka domyślna `forward = drop`, przepuszcza wyłącznie `CLIENT → APP-SRV` (TCP/443) oraz `APP-SRV → DB-SRV` (TCP/5432); blokuje i zlicza TCP/80, TCP/22 oraz bezpośredni ruch `CLIENT → DB-SRV`.
- **APP-SRV (`p02/app-srv`):** Nginx wymuszający wyłącznie **TLS 1.3** (odrzuca TLS 1.2), WAF (**ModSecurity v3 + OWASP CRS** z regułami własnymi `100001–100003`: blokada SQLi i Path Traversal z HTTP 403, logowanie Command Injection), aplikacja Flask (zapytania parametryzowane), wyłączony serwer SSH + blokada TCP/22 w `nftables`.
- **DB-SRV (`p02/db-srv` oraz pełna VM Debian 13):** PostgreSQL 17 nasłuchujący wyłącznie na `192.168.30.10` i `127.0.0.1` (brak `0.0.0.0`), `pg_hba.conf` ograniczony do `webapp_user` z `192.168.20.10/32` metodą **SCRAM-SHA-256**, zasada *least privilege* (`SELECT`, `INSERT` na tabeli `messages`, brak praw `superuser`), logowanie połączeń/rozłączeń, hostowy firewall `nftables` (`policy drop`, TCP/5432 tylko z `192.168.20.10`).
- **Pełny hardening systemu na VM `DB-SRV` (`scripts/configure-db.sh`):** dodatkowo skonfigurowane utwardzenie SSH (`PermitRootLogin no`, `AllowUsers`, `MaxAuthTries 3`), podsystem audytu jądra **`auditd`** oraz automatyczne aktualizacje bezpieczeństwa **`unattended-upgrades`** (dowody w `database/hardening-checklist.md`).
- **Testy automatyczne:**
  - 11 testów PoC (`tests/poc-tests.sh`) zaliczone przed i po restarcie wszystkich węzłów (szczegóły w `docs/poc-results.md`),
  - 14 testów bazy danych (`tests/database-tests.sh`) zaliczone (`PASS=14, FAIL=0, SKIP=0`).

---

## 2. Architektura i adresacja

| Węzeł | Sieć | Adres IP | Brama | Rola |
|---|---|---|---|---|
| **CLIENT** | `CLIENT-NET` (`192.168.10.0/24`) | `192.168.10.10` | `192.168.10.1` | Klient testowy (`curl`, `openssl`, `poc-tests.sh`) |
| **Router** | wszystkie 3 podsieci | `.10.1` / `.20.1` / `.30.1` | — | Segmentacja i filtrowanie `nftables` |
| **APP-SRV** | `DMZ` (`192.168.20.0/24`) | `192.168.20.10` | `192.168.20.1` | Nginx TLS 1.3 + ModSecurity/CRS + Flask |
| **DB-SRV** | `DB-NET` (`192.168.30.0/24`) | `192.168.30.10` | `192.168.30.1` | Utwardzony PostgreSQL + `nftables` |

---

## 3. Uruchomienie środowiska

### 3.1. Zintegrowane laboratorium w GNS3

Szczegółowy opis znajduje się w `docs/lab-gns3-docker.md` oraz `lab/README.md`.

1. **Instalacja oprogramowania (Windows + VirtualBox):**
   - Zainstaluj **GNS3 2.2.54** (instalator dostępny w GitHub Releases pod tagiem `lab-gns3-v1`).
   - Pobierz i zaimportuj do VirtualBoxa **GNS3 VM 2.2.54** (`GNS3.VM.VirtualBox.2.2.54.zip`, wersja musi zgadzać się z GNS3).
   - Ustaw w VirtualBoxie dla `GNS3 VM`: **Karta 1 = Host-Only**, **Karta 2 = NAT** (wymagane przez GNS3).
2. **Budowa 4 obrazów Docker (w konsoli `Shell` maszyny `GNS3 VM`):**
   ```bash
   git clone https://github.com/Montjoje/network-security-p02.git
   cd network-security-p02
   bash lab/build.sh
   sudo docker images | grep p02/
   ```
   Po zbudowaniu obrazów wyłącz `GNS3 VM` (`sudo poweroff`).
3. **Podłączenie GNS3 VM i import projektu (w programie GNS3):**
   - `Edit → Preferences → GNS3 VM` → zaznacz `Enable the GNS3 VM`, silnik `VirtualBox`, maszyna `GNS3 VM`. Poczekaj na zieloną kropkę w panelu `Servers Summary`.
   - **Opcja A (gotowy projekt z Releases):** `File → Import portable project` → wybierz plik `.gns3project` z wydania `lab-gns3-v1`.
   - **Opcja B (skrypt Pythona w PowerShell):**
     ```powershell
     python lab\gns3\create-project.py --server http://127.0.0.1:3080 --user admin --password <HASLO_SERWERA_GNS3> --start
     ```
4. **Start węzłów:** kliknij zielony przycisk **Start/Resume all nodes** i odczekaj **1–2 minuty** na wygenerowanie certyfikatu RSA na `APP-SRV` i start PostgreSQL na `DB-SRV`.

### 3.2. Uruchomienie APP-SRV (osobna maszyna wirtualna / lokalny rozwój)

- **Lokalny tryb deweloperski aplikacji (Docker Compose):**
  ```bash
  cd app
  cp .env.example .env   # uzupełnij hasło lokalnie (nie commituj .env)
  docker compose -f compose.local.yaml up -d --build
  ```
- **Pełna konfiguracja APP-SRV (Nginx + TLS 1.3 + ModSecurity + blokada SSH na VM):**
  Użyj skryptu `waf/setup-app-srv.sh` (oraz `app/compose.lab.yaml` dla aplikacji łączącej się z `192.168.30.10`).

### 3.3. Uruchomienie DB-SRV (osobna maszyna wirtualna Debian 13)

Na świeżej maszynie wirtualnej Debian 13 z przypisanym adresem `192.168.30.10/24`:
```bash
sudo chmod +x scripts/configure-db.sh tests/database-tests.sh
DB_PASSWORD='<USTALONE_HASLO_BAZY>' sudo -E ./scripts/configure-db.sh
```
Skrypt automatycznie instaluje i konfiguruje: PostgreSQL 17, `postgresql.conf`, `pg_hba.conf`, bazę `webapp_db`, rolę `webapp_user`, tabelę `messages`, `nftables`, utwardzenie SSH, `auditd` oraz `unattended-upgrades`.

---

## 4. Lokalizacje plików konfiguracyjnych i logów

### W repozytorium Git

| Obszar | Pliki konfiguracyjne i skrypty | Dowody (logi i zrzuty) |
|---|---|---|
| **Aplikacja** | `app/app.py`, `app/Dockerfile`, `app/compose.local.yaml`, `app/compose.lab.yaml`, `app/.env.example` | `docs/logs/app/`, `docs/screenshots/app/` |
| **TLS / WAF** | `waf/nginx/secure-app.conf`, `waf/modsecurity/custom-rules.conf`, `waf/nftables.conf`, `waf/setup-app-srv.sh` | `docs/logs/tls-waf/`, `docs/screenshots/tls-waf/` |
| **Sieć / GNS3** | `network/addressing.md`, `network/traffic-matrix.md`, `network/topology.md`, `lab/router/nftables.conf`, `lab/gns3/create-project.py` | `docs/blueprint/`, `docs/logs/poc/`, `docs/screenshots/poc/` |
| **Baza / Hardening** | `database/init.sql`, `database/postgresql.conf.fragment`, `database/pg_hba.conf.fragment`, `database/nftables.conf`, `database/hardening-checklist.md`, `scripts/configure-db.sh` | `docs/screenshots/database/`, `docs/logs/poc/gns3-db-srv-*.log` |
| **Testy** | `tests/poc-tests.sh`, `tests/database-tests.sh`, `tests/app-tests.sh`, `tests/tls-waf-tests.sh` | `docs/poc-results.md` |

### Na uruchomionych hostach / kontenerach

| Węzeł | Konfiguracja | Logi |
|---|---|---|
| **Router** | `/etc/nftables.conf` | liczniki `nft list ruleset` |
| **APP-SRV** | `/etc/nginx/sites-available/secure-app.conf`, `/etc/nginx/modsec/`, `/etc/nftables.conf` | `/var/log/modsec_audit.log`, `/var/log/nginx/error.log`, `/var/log/nginx/access.log` |
| **DB-SRV** | `/etc/postgresql/17/main/conf.d/p02-hardening.conf`, `/etc/postgresql/17/main/pg_hba.conf`, `/etc/nftables.conf`, (na VM także `/etc/ssh/sshd_config.d/p02-hardening.conf`, `/etc/audit/rules.d/p02-db-srv.rules`) | `/var/log/postgresql/postgresql-17-main.log`, `dmesg` / `journalctl -k` (`[NFT-DROP]`), (na VM także `/var/log/audit/audit.log`) |

---

## 5. Polecenia testowe

### Pełne testy bezpieczeństwa PoC (w konsolach GNS3)
1. **Na `CLIENT`:**
   ```bash
   bash /opt/p02/tests/poc-tests.sh client 2>&1 | tee /root/poc-client.log
   ```
   Oczekiwany wynik: `PASS=9 FAIL=0` oraz znacznik `MARKER=...`.
2. **Na `APP-SRV` (podmień `<MARKER>`):**
   ```bash
   bash /opt/p02/tests/poc-tests.sh app 192.168.20.10 192.168.30.10 <MARKER> 2>&1 | tee /root/poc-app.log
   ```
   Oczekiwany wynik: `PASS=11 FAIL=0`.
3. **Na `Router`:**
   ```bash
   nft list ruleset | grep -E "drop|accept"
   ```
   Oczekiwany wynik: niezerowe liczniki `packets` na regułach `accept` (443, 5432) i `drop` (22, 80, klient → DB).

### Testy jednostkowe bazy danych (na VM `DB-SRV`)
```bash
DB_PASSWORD='<HASLO_BAZY>' ./tests/database-tests.sh
```
Oczekiwany wynik: `Database tests summary: PASS=14, FAIL=0, SKIP=0`.

### Szybkie komendy diagnostyczne `DB-SRV` (GNS3 lub VM)
```bash
ss -lntp | grep 5432
nft list ruleset
su - postgres -c "psql -d webapp_db -c '\du webapp_user' -c '\dp messages' -c 'SELECT id, content, created_at FROM messages ORDER BY id DESC LIMIT 5;'"
tail -n 20 /var/log/postgresql/postgresql-*-main.log
```

---

## 6. Znane problemy i ograniczenia

| Problem / Ograniczenie | Wyjaśnienie / Rozwiązanie |
|---|---|
| `must have a NAT or NAT Network interface` przy starcie GNS3 VM | Dodaj w VirtualBoxie Kartę 2 jako **NAT** (Karta 1 pozostaje **Host-Only**). |
| Brak internetu w GNS3 VM podczas `bash lab/build.sh` | Tymczasowo przełącz Kartę 2 na **Mostkowaną (Bridged)**, uruchom `sudo dhclient eth1`, zbuduj obrazy, a po wyłączeniu VM przywróć **NAT**. |
| `HTTP 000` na `CLIENT` tuż po starcie węzłów | Węzły jeszcze wstają (generowanie certyfikatu RSA 4096 i start PostgreSQL). Odczekaj 1–2 minuty i powtórz test. |
| Brak `auditd`, `unattended-upgrades` i SSH w kontenerze `p02/db-srv` | Kontener Docker współdzieli jądro z hostem (`GNS3 VM`) i nie uruchamia `systemd`. Te 3 elementy hardeningu są wdrożone i udokumentowane w pełnej wersji VM (`scripts/configure-db.sh`, `database/hardening-checklist.md`). |
| Szyfrowanie `APP-SRV → DB-SRV` oportunistyczne, nie wymuszone | PostgreSQL ma domyślnie włączony SSL, a klient (`sslmode=prefer`) negocjuje TLS, ale `pg_hba.conf` używa `host` (nie `hostssl`) i certyfikat nie jest weryfikowany; ścieżka jest izolowana sieciowo (router + `nftables` + `pg_hba.conf`). W produkcji należy wymusić szyfrowanie (`hostssl`, `sslmode=verify-full`). |
| Przeskok ID w tabeli `messages` po restarcie kontenera DB | Normalne zachowanie bufora sekwencji PostgreSQL przy zatrzymaniu kontenera bez czystego shutdownu; zapisane dane nie giną. |
| Komputery Apple Silicon (Mac ARM) | Obraz `GNS3 VM` (x86_64) nie działa na ARM — środowisko testowano na Windows x86_64 z VirtualBox. |

---

## 7. Ostatni działający commit i wydanie

- **Gałąź `main`:** `<DO_UZUPELNIENIA_PO_FINALNYM_MERGE>` *(sprawdź poleceniem `git log -n 1 --oneline main`)*
- **Wydanie GitHub Releases:** `lab-gns3-v1` (zawiera instalator `GNS3-2.2.54-all-in-one.exe` oraz eksport projektu `.gns3project`).

---

## 8. Sposób przekazywania sekretów

Do repozytorium Git **nie wolno** dodawać plików `.env`, kluczy prywatnych (`*.key`, `*.pem`), kluczy SSH ani prawdziwych haseł (zabezpieczone w `.gitignore`).

1. **W repozytorium** przechowywane są wyłącznie szablony z atrapą wartości, np. `app/.env.example`:
   ```dotenv
   DB_HOST=192.168.30.10
   DB_PORT=5432
   DB_NAME=webapp_db
   DB_USER=webapp_user
   DB_PASSWORD=CHANGE_ME
   ```
2. **Przekazywanie hasła w zespole:** hasło konta `webapp_user` oraz dane dostępowe VM przekazuje się wyłącznie **kanałem pozarepozytoryjnym** (np. szyfrowany komunikator / menedżer haseł / bezpośrednio na zajęciach).
3. **Wstrzykiwanie hasła w środowisku uruchomieniowym:**
   - na VM `DB-SRV`: przekazywane zmienną środowiskową `DB_PASSWORD` (lub wpisywane interaktywnie z ukryciem znaków w `scripts/configure-db.sh`),
   - na `APP-SRV`: zapisywane w lokalnym pliku `.env` (ignorowanym przez Git),
   - w labie Docker GNS3: przekazywane przez zmienną środowiskową `DB_PASSWORD` (wartość domyślna ma charakter wyłącznie laboratoryjny i przy wdrożeniu poza labem musi zostać zmieniona).
4. **Po przejęciu projektu** zaleca się zmianę hasła roli bazodanowej poleceniem:
   ```bash
   sudo -u postgres psql -c "ALTER ROLE webapp_user WITH PASSWORD '<NOWE_SILNE_HASLO>';"
   ```
