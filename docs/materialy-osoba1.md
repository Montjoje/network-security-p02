# Materiały Osoby 1 (APP i Docker): sekcje do Blueprintu, raportu i HANDOVER oraz scenariusz demo

Teksty poniżej są gotowe do wklejenia do dokumentów prowadzonych przez inne osoby: Blueprint (#24, Osoba 3), raport z wdrożenia (#25, Osoba 4) i `HANDOVER.md` (#23, Osoba 4). Wszystkie stwierdzenia pochodzą z kodu w repozytorium (`app/`, `lab/`, `tests/`) i z wyników w `docs/poc-results.md`.

---

## A. Sekcja do Blueprintu: aplikacja i kontener (APP-SRV)

**Rola w architekturze.** Aplikacja Flask działa na APP-SRV (192.168.20.10, strefa DMZ). Nie jest dostępna bezpośrednio z sieci: nasłuchuje na `127.0.0.1:5000`, a ruch z klienta przyjmuje Nginx (TCP/443, TLS 1.3, WAF) i przekazuje go do aplikacji. Aplikacja łączy się z bazą na DB-SRV (192.168.30.10:5432) przez router.

| Mechanizm | Co robi | Przed czym chroni | Uzasadnienie |
|---|---|---|---|
| Zapytania parametryzowane (`psycopg`, `%s`) | wartość z formularza nie jest sklejana z SQL | SQL Injection na poziomie aplikacji | obrona warstwowa: WAF blokuje atak wcześniej, a parametryzacja chroni, gdyby WAF został obejściem |
| Walidacja wejścia `POST /message` | pole `content` wymagane, maksymalnie 1000 znaków, błąd 400 | puste i nadmiernie duże dane | ogranicza powierzchnię ataku i obciążenie bazy |
| `send_from_directory` w `GET /file` | odczyt wyłącznie z `app/files/`, ścieżka spoza katalogu zwraca 404 | Path Traversal | druga warstwa za regułą WAF `100002` |
| `GET /command` nie wykonuje poleceń | endpoint tylko odnotowuje tekst i zwraca `executed: false` | Command Injection | wejście użytkownika nigdy nie trafia do powłoki; endpoint służy do testów logowania WAF |
| Ogólny błąd 500 `database error` | szczegóły wyjątku trafiają tylko do logu aplikacji | wyciek informacji o bazie | użytkownik nie widzi struktury ani adresów bazy |
| Konfiguracja ze zmiennych środowiskowych | `DB_HOST`, `DB_USER`, `DB_PASSWORD` w pliku `.env` poza Git; w repo tylko `.env.example` z `CHANGE_ME` | ujawnienie haseł w repozytorium | sekrety nie są częścią kodu |
| Gunicorn na `127.0.0.1:5000` za Nginx | aplikacja nie ma publicznego portu | ominięcie TLS i WAF | cały ruch przechodzi przez Nginx |
| Utwardzony kontener (`app/compose.lab.yaml`) | użytkownik bez uprawnień (uid 10001), `read_only`, `tmpfs` na `/tmp`, `cap_drop: ALL`, `no-new-privileges` | skutki przejęcia procesu aplikacji | najmniejsze uprawnienia procesu |

**Ograniczenia.** `GET /command` jest celowo testowy. Aplikacja nie ma uwierzytelniania użytkowników, ochrony CSRF ani ograniczania liczby żądań (nie są wymagane w temacie). Utwardzenie kontenera (`read_only`, `cap_drop`) dotyczy wariantu z Docker Compose na maszynie wirtualnej. W labie GNS3 kontener APP-SRV jest uruchamiany przez GNS3 w trybie uprzywilejowanym, a sama aplikacja działa tam jako użytkownik bez uprawnień (`appuser`). Połączenie APP-SRV → DB-SRV nie jest w tej chwili szyfrowane.

---

## B. Sekcja do raportu: wdrożenie aplikacji

**Cel.** Uruchomić na APP-SRV aplikację zapisującą dane w bazie na oddzielnym hoście DB-SRV i udowodnić, że działa za TLS 1.3 i WAF.

**Konfiguracja.**
- Endpointy: `GET /` (status), `POST /message` (zapis `content`, 201 z `id`), `GET /file?name=` (plik z `app/files/`), `GET /command?cmd=` (odnotowanie bez wykonania). Opis w `app/README.md`.
- Uruchomienie w wariancie maszyn wirtualnych: `app/compose.lab.yaml` (tylko aplikacja, baza na DB-SRV, adres w `.env`), Nginx i ModSecurity z `waf/`.
- Uruchomienie w labie GNS3: obraz `p02/app-srv` (Nginx + ModSecurity + Flask w gunicorn), opis w `docs/lab-gns3-docker.md`.

**Wyniki.** Testy 1, 5, 6, 7, 8 i 10 z `docs/poc-results.md` przeszły w obu środowiskach: normalne żądanie HTTPS zwraca 200, poprawny `POST` kończy się kodem 201 i zapisem rekordu na DB-SRV, a ataki z testów 6 i 7 zwracają 403. Integracja APP-SRV → DB-SRV w pierwszym środowisku: `docs/logs/app/integration-poc.log`. Testy funkcjonalne aplikacji (`tests/app-tests.sh`) w labie GNS3: PASS=13, FAIL=0, SKIP=5 (testy zależne od lokalnego Docker Compose są pomijane, bo w węźle APP-SRV nie ma Dockera); log `docs/logs/app/app-tests-run.log`, zrzut `docs/screenshots/app/app-tests-gns3.png`.

**Problemy i rozwiązania.**

| Problem | Rozwiązanie |
|---|---|
| `$'\r': command not found` przy uruchamianiu skryptów z Windowsa (końcówki CRLF) | `.gitattributes`: `*.sh text eol=lf`; doraźnie `sed -i 's/\r$//' plik` |
| Test wypisywał `HTTP 000000` i mógł dać fałszywe PASS przy niedziałającym HTTPS | kod odpowiedzi zbierany do zmiennej z wartością domyślną `000`; testy 4 i 9 kończą się FAIL („wynik niewiarygodny”), gdy HTTPS nie działa |
| Pierwsze żądanie tuż po starcie kończyło się błędem (zimny start usług) | ponawianie `GET /` do 3 razy co 5 s w `tests/poc-tests.sh` |
| Po zablokowaniu SSH (`--lock-ssh`) brak dostępu przez port 22 do APP-SRV | zamierzone zachowanie, dalsza praca przez konsolę VirtualBox |
| Pojedynczy kernel panic po restarcie maszyny wirtualnej | kolejny restart przebiegł poprawnie, zdarzenie opisane w `docs/poc-results.md` |
| Brak KVM (Windows z włączoną wirtualizacją) uniemożliwiał węzły Qemu w GNS3, a węzły VirtualBox gubiły ramki w kierunku APP-SRV | lab z węzłami Docker w GNS3 VM (`lab/`) |
| Katalog `lab/lib/` nie trafił do repozytorium, bo `.gitignore` ignoruje `lib/` | katalog przemianowany na `lab/common/` |

**Wnioski.** Aplikacja działa w obu środowiskach z tym samym kodem, a komplet testów `tests/poc-tests.sh` pozwala powtórzyć sprawdzenie jednym poleceniem. Warstwy zabezpieczeń się uzupełniają: WAF blokuje znane ataki, a aplikacja i baza ograniczają skutki, gdyby któryś został obejściem.

---

## C. Fragment do `HANDOVER.md`: uruchomienie labu APP-SRV w GNS3

- **Gdzie jest instrukcja:** `lab/README.md` (skrót) i `docs/lab-gns3-docker.md` (pełny opis, problemy).
- **Uruchomienie:** zbudować obrazy w GNS3 VM (`bash lab/build.sh`), utworzyć projekt (`python lab/gns3/create-project.py` albo import pliku `.gns3project` z wydania na GitHubie), poczekać 1–2 minuty od startu węzłów.
- **Konfiguracja APP-SRV (w kontenerze):** `/etc/nginx/sites-available/secure-app.conf`, `/etc/modsecurity/main.conf`, `/etc/modsecurity/custom-rules.conf`, `/etc/nftables.conf`, kod aplikacji w `/opt/app/`. Źródła w repozytorium: `waf/`, `app/`.
- **Logi APP-SRV:** `/var/log/modsec_audit.log` (WAF), `/var/log/nginx/` (Nginx), `/var/log/app/access.log` i `/var/log/app/error.log` (aplikacja).
- **Polecenia testowe:** na CLIENT `bash /opt/p02/tests/poc-tests.sh client`, na APP-SRV `bash /opt/p02/tests/poc-tests.sh app 192.168.20.10 192.168.30.10 MARKER`; testy funkcjonalne aplikacji: `bash /opt/p02/tests/app-tests.sh http://127.0.0.1:5000`.
- **Sekrety:** hasło konta bazy jest poza repozytorium (`.env` w wariancie VM). W labie Docker używane jest hasło laboratoryjne zapisane w obrazach i można je zmienić zmienną `DB_PASSWORD`.

---

## D. Scenariusz demo Osoby 1 (około 2 minut)

Powiedz: „Aplikacja Flask zapisuje wiadomości w bazie na oddzielnym serwerze. Jest dostępna wyłącznie przez Nginx z TLS 1.3. Zapytania są parametryzowane, a endpoint `/command` niczego nie wykonuje.”

Komendy z konsoli CLIENT, o ile nie napisano inaczej:

1. Aplikacja działa: `curl -k https://192.168.20.10/` (odpowiedź z `"status":"ok"`).
2. Zapis do bazy: `curl -k -X POST https://192.168.20.10/message -d "content=demo na obronie"` (kod 201 i `id`).
3. Dowód w bazie, na konsoli DB-SRV: `runuser -u postgres -- psql -d webapp_db -c "SELECT id, content FROM messages ORDER BY id DESC LIMIT 3;"`
4. Brak wykonania polecenia: `curl -k "https://192.168.20.10/command?cmd=ls%20-la"` (odpowiedź z `"executed":false`).
5. Pokaż w repozytorium `app/app.py`, fragment z `cur.execute("INSERT ... VALUES (%s)", (content,))`.

Przećwicz komendy 3 i 4 przed obroną: w labie nie były jeszcze uruchamiane w tej postaci. Awaryjnie użyj zrzutów z `docs/screenshots/poc/`.

Dodatkowe pytania, na które warto mieć odpowiedź:
- *Co się stanie, gdy baza jest niedostępna?* Aplikacja czeka maksymalnie 5 sekund (`connect_timeout`) i zwraca 500 z komunikatem `database error`, szczegóły są tylko w logu.
- *Skąd aplikacja ma hasło do bazy?* Ze zmiennej `DB_PASSWORD`, która jest ustawiana poza repozytorium.
- *Czy `/file` pozwala czytać dowolne pliki?* Nie, odczyt jest ograniczony do `app/files/`, a próba wyjścia z katalogu daje 404 (a wcześniej 403 z WAF).
