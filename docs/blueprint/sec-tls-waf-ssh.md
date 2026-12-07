## Bezpieczeństwo warstwy aplikacyjnej i dostępowej (`APP-SRV`)

### 1. Architektura reverse proxy i szyfrowanie komunikacji (TLS 1.3)

**Implementacja:**
- Ruch zewnętrzny z segmentu `CLIENT-NET` (`192.168.10.0/24`) trafia wyłącznie na serwer **Nginx** nasłuchujący na porcie `TCP/443` na interfejsie `192.168.20.10` (`waf/nginx/secure-app.conf`). Port `TCP/80` (nieszyfrowany HTTP) został całkowicie wyłączony.
- Właściwa aplikacja webowa (**Flask / Gunicorn**) nasłuchuje wyłącznie na interfejsie pętli zwrotnej (`127.0.0.1:5000`) i nie jest bezpośrednio osiągalna z sieci.
- Wymuszono wyłącznie protokół **TLS 1.3** (`ssl_protocols TLSv1.3;`), odrzucając starsze wersje protokołu (`TLS 1.0`, `TLS 1.1`, `TLS 1.2`).
- Wygenerowano samopodpisany certyfikat X.509 z kluczem RSA 4096-bit i rozszerzeniem `subjectAltName` (`DNS:secure-app.lab`, `IP:192.168.20.10`). Klucz prywatny `/etc/nginx/ssl/secure-app.key` posiada restrykcyjne uprawnienia `600` (`root:root`).
- Włączono nagłówki utwardzające odpowiedzi HTTP (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`) oraz wyłączono ujawnianie wersji serwera (`server_tokens off;`).

**Uzasadnienie wyborów:**
- **Reverse proxy przed aplikacją:** Oddzielenie terminacji TLS i filtrowania ruchu od procesu aplikacji Python/Flask pozwala centralnie egzekwować polityki kryptograficzne i WAF przed przekazaniem żądania do logiki biznesowej, a brak nasłuchu Gunicorna na interfejsie sieciowym uniemożliwia ominięcie Nginx.
- **Wyłącznie TLS 1.3:** Eliminuje przestarzałe i podatne mechanizmy znane z TLS 1.2 (m.in. statyczną wymianę kluczy RSA bez Perfect Forward Secrecy, szyfry strumieniowe/CBC podatne na ataki typu BEAST/POODLE/ROBOT oraz renegocjację sesji). W TLS 1.3 wszystkie zestawy szyfrów (np. `TLS_AES_256_GCM_SHA384`) zapewniają uwierzytelnione szyfrowanie (AEAD) oraz Perfect Forward Secrecy (ECDHE), a skrócenie uzgadniania połączenia do 1-RTT zmniejsza opóźnienia.
- **Klucz RSA 4096 i SAN:** Długość 4096 bitów zapewnia wysoki margines bezpieczeństwa kryptograficznego, a pole `SAN` jest wymagane przez współczesne biblioteki klienckie (OpenSSL, cURL, przeglądarki) do poprawnej weryfikacji tożsamości serwera po nazwie DNS i adresie IP.

---

### 2. Web Application Firewall (ModSecurity v3 + OWASP CRS)

**Implementacja:**
- Na serwerze Nginx uruchomiono silnik **ModSecurity v3** (`libnginx-mod-http-modsecurity`) w trybie aktywnego blokowania (`SecRuleEngine On`, konfiguracja w `waf/modsecurity/main.conf`).
- Włączono pełną inspekcję ciała żądań (`SecRequestBodyAccess On`) dla formularzy (`application/x-www-form-urlencoded`), danych wieloczęściowych (`multipart/form-data`) oraz ładunków `JSON` (`application/json`).
- Wdrożono standardowy zestaw reguł **OWASP Core Rule Set (CRS)** działający w trybie *anomaly scoring* oraz trzy dedykowane reguły w pliku `waf/modsecurity/custom-rules.conf`, ładowanym **przed** regułami OWASP CRS:
  - **Reguła `100001` (SQL Injection — `POST`):** bada parametry ciała żądania `POST` (z dekodowaniem URL `t:urlDecodeUni`) pod kątem trzech wzorców SQLi: tautologii liczbowej z komentarzem (`'OR 2>1--`), `UNION SELECT` oraz `' OR '1'='1`. W przypadku dopasowania natychmiast odrzuca żądanie kodem `HTTP 403` (`deny`) i wymusza zapis w logu audytowym (`ctl:auditEngine=On`).
  - **Reguła `100002` (Path Traversal — `GET`):** analizuje parametry zapytania `GET` pod kątem sekwencji wychodzenia poza katalog roboczy (`../`, `..\`) oraz prób odczytu wrażliwych plików systemowych (`/etc/passwd`). W przypadku wykrycia zwraca `HTTP 403` (`deny`) i wymusza wpis audytowy.
  - **Reguła `100003` (Command Injection — `GET`):** wykrywa w parametrach `GET` próby wstrzyknięcia poleceń systemowych (nazwy typowych poleceń powłoki, m.in. `ls`, `cd`, `pwd`, `id`, `whoami`, `uname`, `cat`, `curl`, `bash`, oraz metaznaki powłoki `;`, `|`, `` ` ``, `$(`, `&&`; dodatkowo loguje każde żądanie `GET` do endpointu `/command`). Żądanie nie jest blokowane (`pass`), lecz wymusza zapis w dzienniku audytowym (`ctl:auditEngine=On`) oraz przełącza silnik reguł dla tego pojedynczego żądania w tryb `ctl:ruleEngine=DetectionOnly`, aby kolejne reguły OWASP CRS nie odrzuciły go kodem `403`. Sama aplikacja na endpoincie `/command` nie wykonuje poleceń powłoki (zwraca `HTTP 200` i `{"executed": false}`).

**Uzasadnienie wyborów:**
- **Host-based WAF na serwerze aplikacji:** Umieszczenie WAF bezpośrednio na `APP-SRV` pozwala na inspekcję odszyfrowanego ruchu HTTP już po terminacji TLS 1.3 na Nginx, bez konieczności utrzymywania dodatkowego węzła pośredniczącego (reverse proxy WAF) i duplikowania certyfikatów w strefie DMZ.
- **Połączenie OWASP CRS i reguł dedykowanych:** OWASP CRS zapewnia szeroką ochronę przed typowymi wektorami ataków (OWASP Top 10), natomiast reguły `100001–100003` gwarantują deterministyczną reakcję na konkretne scenariusze z wymagań projektu oraz jednoznaczną identyfikację zdarzeń w logach po numerze reguły.
- **Kolejność ładowania reguł (`custom-rules.conf` przed CRS):** Domyślne reguły OWASP CRS (grupa `REQUEST-932`) zablokowałyby próby Command Injection kodem `403`. Umieszczenie reguły `100003` przed CRS wraz z akcją `ctl:ruleEngine=DetectionOnly` pozwala spełnić wymaganie wyłącznego logowania Command Injection bez utraty blokowania pozostałych klas ataków (w tym żądań łączonych — reguła `100002` dla Path Traversal wykonuje się przed `100003` i natychmiast odrzuca żądanie).

---

### 3. Blokada dostępu administracyjnego SSH na `APP-SRV`

**Implementacja:**
- Zastosowano dwuwarstwową blokadę zdalnego dostępu po protokole SSH (`TCP/22`) do serwera `APP-SRV`:
  1. **Warstwa usług:** na hoście `APP-SRV` nie uruchomiono żadnego serwera SSH (brak procesu `sshd` nasłuchującego na porcie 22; w wariancie VM usługi `ssh.service` i `ssh.socket` zostały zatrzymane i wyłączone z autostartu).
  2. **Warstwa zapory hostowej (`nftables`):** plik `waf/nftables.conf` definiuje dedykowaną tabelę `inet app_sec`, w której łańcuch `input` odrzuca każdy pakiet skierowany na `tcp dport 22` oraz rejestruje zdarzenie z prefiksem `NFT-SSH-BLOCK: ` i licznikiem pakietów (`counter drop`). Dodatkową, trzecią barierę stanowi reguła na routerze segmentującym (`lab/router/nftables.conf`), która blokuje ruch `CLIENT -> APP-SRV` na porcie `TCP/22`.

**Uzasadnienie wyborów:**
- **Redukcja powierzchni ataku w strefie DMZ:** Serwer `APP-SRV` jest jedynym węzłem dostępnym dla użytkowników z sieci `CLIENT-NET`. Wyłączenie usługi SSH eliminuje ryzyko ataków siłowych (brute-force), wykorzystania podatności w demonie SSH lub przejęcia konta administracyjnego z poziomu strefy klienta, wymuszając administrację wyłącznie przez lokalną konsolę hypervisora/GNS3.
- **Obrona w głąb (*Defense in Depth*) i izolacja reguł Dockera:** Połączenie braku usługi z regułą `nftables` na hoście oraz filtrowaniem na routerze gwarantuje, że nawet w przypadku omyłkowego uruchomienia demona SSH lub błędu konfiguracji routera port 22 pozostaje niedostępny. Zastosowanie osobnej tabeli `inet app_sec` (bez globalnego `flush ruleset`) chroni reguły NAT/FORWARD tworzone dynamicznie przez silnik Docker.

---

### 4. Logowanie i audyt bezpieczeństwa (`APP-SRV`)

**Implementacja:**
- Zdarzenia WAF zapisywane są w dedykowanym pliku audytowym `/var/log/modsec_audit.log` (uprawnienia `640`, właściciel `www-data:adm`), z włączonym zapisem istotnych części transakcji (`SecAuditLogParts ABIJDEFHZ`, `SecAuditEngine RelevantOnly` wspierane przez jawne `ctl:auditEngine=On` w regułach `100001–100003`).
- Próby połączeń na zablokowany port `TCP/22` zliczane są przez liczniki `nftables` na hoście `APP-SRV` (oraz na routerze) i rejestrowane w dzienniku jądra systemu z prefiksem `NFT-SSH-BLOCK: `.

**Uzasadnienie wyborów:**
- **Rozliczalność i analiza powłamaniowa (forensics):** Zapis pełnego kontekstu zablokowanych oraz podejrzanych żądań HTTP (nagłówki, URI, dopasowany parametr, identyfikator reguły i sygnatura czasowa) umożliwia jednoznaczne odróżnienie realnych ataków od fałszywych alarmów oraz dostarcza dowodów naruszenia polityki bezpieczeństwa, bez zaśmiecania dysku logami poprawnego ruchu (`RelevantOnly`).

---

### 5. Powiązanie zabezpieczeń z modelem zagrożeń (`APP-SRV`)

| Zagrożenie | Wektor ataku | Zastosowany mechanizm obronny | Efekt i dowód weryfikacji |
| :--- | :--- | :--- | :--- |
| Podsłuch i modyfikacja ruchu w sieci (MITM / Sniffing) | Przechwycenie nieszyfrowanego HTTP lub wymuszenie słabego szyfru (downgrade) | Nginx na `TCP/443`, wymuszone `TLSv1.3`, wyłączone `TCP/80` | Połączenia `TLS 1.2` odrzucane (`alert protocol version`); ruch szyfrowany AEAD (`TLS_AES_256_GCM_SHA384`) |
| Nieautoryzowany dostęp administracyjny do serwera w DMZ | Skanowanie i próba logowania SSH z `CLIENT-NET` (`192.168.10.10 -> 192.168.20.10:22`) | Brak demona `sshd` + `nftables` (`inet app_sec`, `dport 22 drop`) + reguła na routerze | Port 22 niedostępny (timeout); rosnące liczniki odrzuconych pakietów w `nftables` |
| Wstrzyknięcie zapytań SQL (SQL Injection) | Złośliwy ładunek w formularzu `POST /message` (np. `'OR 2>1--`) | ModSecurity reguła `100001` (`deny`, HTTP 403) + zapytania parametryzowane w aplikacji | Żądanie odrzucone na poziomie WAF (`HTTP 403`) i zapisane w `/var/log/modsec_audit.log` |
| Odczyt nieuprawnionych plików serwera (Path Traversal) | Manipulacja parametrem `name` w `GET /file` (np. `../../../../../etc/passwd`) | ModSecurity reguła `100002` (`deny`, HTTP 403) + walidacja ścieżki w aplikacji | Żądanie odrzucone na poziomie WAF (`HTTP 403`) i zapisane w `/var/log/modsec_audit.log` |
| Wstrzyknięcie poleceń systemowych (Command Injection) | Parametr `cmd` w `GET /command` (np. `ls -la`) | ModSecurity reguła `100003` (`pass`, `DetectionOnly`, audyt) + brak wywołania powłoki w kodzie | Zdarzenie zarejestrowane w `/var/log/modsec_audit.log`, polecenie niewykonane (`"executed": false`) |
| Bezpośrednie ominięcie warstwy WAF | Próba połączenia z aplikacją Flask na porcie `5000` z sieci | Powiązanie Gunicorn wyłącznie z `127.0.0.1:5000` | Brak nasłuchu na adresie sieciowym `192.168.20.10:5000` (`ss -lntp`) |