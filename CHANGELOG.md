# Changelog

## 1.7.5 - 2026-12-08 - adresy e-mail poza kodem strony

### Security
- Komunikat o spamie w formularzu Elementor (`Front_Overlays::message_for_record`) nie podaje już adresu skrzynki: odsyła do adresu ze strony Kontakt. Roboty zbierały adresy z odpowiedzi AJAX. Filtr `inyfinn_cursor_bridge_form_spam_message` nadal może dodać `{email}` świadomie.

### Added
- Instrukcje MCP: zasada właściciela „adresy e-mail nigdy w kodzie strony” (przycisk „Pokaż e-mail”, adres z REST po prawdziwym kliknięciu, w motywie potomnym i komunikatach błędów telefon albo „adres ze strony Kontakt”, kontrola curl jako gość).

## 1.7.4 - 2026-11-25 - silnik MCP Adapter 0.7.2

### Changed - silnik
- Silnik (`includes/` poza `includes/CursorBridge`, `vendor/`) wymieniony z zamrożonej kopii WordPress/mcp-adapter 0.5.0 na oficjalne 0.7.2 z paczki wordpress.org, bajt w bajt (Jetpack Autoloader 6.0.3, `wordpress/php-mcp-schema` 0.2.0). Pliki silnika nie mają już naszych zmian, następna aktualizacja: `tools/update-engine.sh <wersja>`, opis w `docs/ENGINE.md`.
- Nazwa serwera, instrukcje MCP (`Agent_Playbook::instructions()`) i wersja serwera ustawiane filtrem `mcp_adapter_default_server_config` w `Bootstrap`, a nie zmianą `DefaultServerFactory.php`.
- `WP_MCP_VERSION` = wersja silnika (0.7.2, ustawia ją `Plugin::constants()`), nie wersja wtyczki. Nowa stała `INYFINN_CURSOR_BRIDGE_ENGINE_VERSION`. Manifest: `mcp_adapter` = wersja załadowanego silnika.
- Wymagany WordPress 6.9+ (wymóg silnika 0.6+): nagłówek wtyczki, test w panelu, dane aktualizatora.
- Silnik załadowany wcześniej przez inną wtyczkę (np. sieciowo aktywny oficjalny MCP Adapter) nie kończy się błędem krytycznym przy ponownej deklaracji `WP\MCP\Autoloader`.

### Security - drogi dla obcych (agent MCP nadal ma pełny dostęp)
- Kolejka plików (`wp-content/inyfinn-cursor-bridge/queue/*.json`) jest domyślnie wyłączona; wcześniej była przetwarzana na każdym żądaniu, także anonimowym. Włączenie: `define( 'INYFINN_CURSOR_BRIDGE_LOCAL_QUEUE', true );` w `wp-config.php`.
- `cursor-bridge/ping` (REST i ability) oraz `get-site-manifest` wymagają uprawnienia `manage_options` (było `read`): konta bez uprawnień administratora nie dostają informacji o stronie.
- Nagłówki `X-Forwarded-Proto` i `X-Forwarded-SSL` są brane pod uwagę tylko wtedy, gdy żądanie przyszło od proxy (adres loopback, prywatny lub zarezerwowany), albo gdy filtr `inyfinn_cursor_bridge_trust_forwarded_proto` zwróci `true`. Podrobiony nagłówek nie wymusza już trybu HTTPS.

### Added - cofanie błędów
- Dziennik wywołań: każde wywołanie `cursor-bridge/*` zapisuje jedną linię JSON (czas, użytkownik, ability, `ok`, czas w ms, skrót wejścia bez treści plików i stron) w `wp-content/inyfinn-cursor-bridge/audit.log`, rotacja po 1 MB do `audit.log.1`. Odczyt: nowe ability `cursor-bridge/audit-list` `{limit}` (tylko `manage_options`).
- `write-wp-content-file`: nadpisywany plik jest najpierw kopiowany do kosza mostu (`wp-content/inyfinn-cursor-bridge/trash/<Ymd_His>/<ścieżka>`), ścieżka kopii w polu `backup` odpowiedzi (`null` dla nowego pliku). Gdy kopia się nie uda, plik nie jest nadpisywany.

### Fixed
- Komunikat testu „abilities” mówi o WordPress < 6.9 (było 6.8).
- `tools/update-engine.sh` domyślnie pracuje w `<repo>/.work/engine-<wersja>` (nie w katalogu tymczasowym systemu); `.work/` w `.gitignore`.

## 1.7.3 - 2026-10-20

### Changed - playbook agenta (lekcje z ETA Innovations i kancelarii, 20.10.2026)
- Instrukcje MCP: kolejność kanałów. Jest SSH: pliki, WP-CLI, logi i kopie przez SSH; most do bezpiecznych zmian Elementora, wyszukiwania treści i czyszczenia cache. Brak SSH: najpierw most, na końcu FTP albo dysk sieciowy.
- Instrukcje MCP: zapora hostingu (ModSecurity, LiteSpeed) blokuje IP całego biura po serii zapytań (429/403, zerwane połączenia, potem także SSH). Jedno wywołanie naraz, odstępy między sprawdzeniami w przeglądarce, serwer MCP skonfigurowany tylko w projekcie tej strony.
- Workflow `environment`: SSH jako pierwszy kanał, postępowanie przy blokadzie IP (tunel SOCKS przez SSH do zrzutów), za duży `debug.log`.
- Reguła: WooCommerce z HPOS, dane zamówień tylko przez `WC_Order` (`update_meta_data` + `save`), nie przez `update_post_meta` (błąd z NIP-em niewidocznym w panelu zamówień ETA).

## 1.7.2 — 2026-09-23

### Fixed
- **KRYTYCZNE: nieskończona rekurencja → wyczerpana pamięć PHP → „critical error" na całej stronie**, na każdej witrynie bez `https` w adresie (lokalnie, staging, WordPress Playground, w trakcie przywracania z kopii). Łańcuch: filtr `wp_is_application_passwords_available` → `Credentials::should_force_application_passwords` → `count_any_privileged_application_passwords` → `get_privileged_user_ids` → `get_current_user_id` → `determine_current_user` → `wp_validate_application_password` → `wp_is_application_passwords_available` → od nowa. Odtworzone na 1.7.1 w WordPress Playground (WP 7.1.2, PHP 8.3). Naprawa: blokada ponownego wejścia (re-entrancy guard) w `should_force_application_passwords` (`class-credentials.php`). Możliwa (niepotwierdzona) przyczyna błędu krytycznego na liquidjungle.pl 10.09.2026 w trakcie przywracania z kopii, po którym wtyczkę uśpiono przez `return;` na początku pliku.
- Diagnostyka `setup_file`: brak `cursor-setup.json` był ostrzeżeniem, a naprawa odtwarzała plik z hasłem aplikacji, mimo że po podłączeniu edytora plik powinien zniknąć. Teraz pierwszy `ping`/`verify-connection` zapamiętuje połączenie agenta (opcja `inyfinn_cursor_bridge_agent_connected`); plik obecny po połączeniu = ostrzeżenie z akcją naprawy `remove_setup_file`; plik nieobecny po połączeniu = ok.
- Schemat wartości `set-post-meta` bez `type` powodował ostrzeżenia PHP przy walidacji — dodany zbiór dopuszczalnych typów (`object`/`array`/`string`/`number`/`integer`/`boolean`/`null`).

### Added — narzędzia treści (bez tymczasowego mu-plugina)
- `elementor-duplicate-post` `{post_id, title, slug, status, patches}` — duplikat strony Elementora jak wtyczka Duplicate Page: cała meta poza cache/kopiami danego wpisu, terminy, świeże id elementów, `patches` po ORYGINALNYCH id elementów, `post_content` puste, flaga `slug_changed`.
- `elementor-clone-element` `{post_id, element_id, source_post_id?, after_id?, parent_id?, position?, patches?, dry_run?}` — kopiuj/wklej element wraz z dziećmi i ustawieniami (także z innej strony) = „wklej styl”; zwraca `id_map`; idzie przez to samo `save()` co `elementor-patch-element` (kopia, weryfikacja, odmowa przy spadku rozmiaru > 20%, czyszczenie cache).
- `media-sideload` `{urls[≤20], name, title, parent}` — import do biblioteki mediów, zwraca id/url gotowe do ustawień Elementora.
- `get-post-meta` / `set-post-meta` — ustrukturyzowana (serializowana) meta, np. `map_info` wtyczki MapGeo; kopie zapasowe `_inyfinn_meta_backup_<key>_<ts>` (ostatnie 5); odmowa dla rewizji i `_elementor_data`.
- `db-write-probe` — zapis/odczyt/kasowanie tymczasowej opcji jako dowód, że baza przyjmuje zapisy.
- `delete-wp-content-file` — przenosi plik do `wp-content/inyfinn-cursor-bridge/trash/<data>/<ścieżka>`; katalog kosza zablokowany dla odczytu/zapisu/kasowania przez MCP (może trzymać usunięty `cursor-setup.json`).
- `write-wp-content-file`: nowy parametr `content_base64` — niektóre WAF-y hostingu (nginx home.pl) zwracają gołe HTML „400 Bad Request” dla treści PHP.
- `find-references` `{post_id}` — każde miejsce wskazujące na stronę (URL w Elementorze lub dynamiczny tag internal-url z wierszami rodzica, meta innych wpisów, `post_content`, menu, opcje).
- `find-similar-pages` `{post_id, min_similarity=80}` — rodzina stron o tej samej strukturze Elementora, od najnowszej.
- Akcja naprawy `remove_setup_file`.
- Playbook agenta: nowe workflowy `add_from_template` i `environment` (limit połączeń FTP, uśpiona wtyczka przez `return;`, `.env` poza katalogiem web root).

Test bez WordPressa: `php tests/elementor-tree-check.php` (17 sprawdzeń). Zweryfikowane integracyjnie w WordPress Playground (WP 7.1.2, Elementor 4.3.0, PHP 8.3) — wszystkie nowe abilities wykonane przez `wp_get_ability()->execute()`.

Źródło: prawdziwa sesja 22.09.2026 na liquidjungle.pl — dodanie 3 sklepów wymagało ręcznie wgranego tymczasowego mu-plugina robiącego to wszystko.

## 1.7.1 — 2026-09-22

### Fixed
- Narzędzia plików (`read-wp-content-file`, `list-wp-content-dir`, `write-wp-content-file`) wymagały `edit_themes` / `edit_plugins`. WordPress odbiera te uprawnienia adminowi, gdy `wp-config.php` ma `DISALLOW_FILE_EDIT` — agent dostawał gołe „Permission denied”, a na hostingu bez FTP (kubara) nie miał żadnej drogi do plików. Teraz odczyt i listowanie wymagają konta administratora.
- **`DISALLOW_FILE_EDIT` wyłączane przez wtyczkę** (decyzja właściciela): przy instalacji, aktualizacji albo `repair {action:"file_edit"}` wtyczka robi kopię `wp-config.php`, zakomentowuje `define( 'DISALLOW_FILE_EDIT', … )` z datą i opisem (nie kasuje), sprawdza składnię i przy problemie przywraca kopię. Działa od następnego żądania. Stała ustawiona poza `wp-config.php` → komunikat, gdzie jej szukać, i przełącznik w Ustawienia → Cursor Bridge („Zapis plików przez MCP mimo DISALLOW_FILE_EDIT”) albo stała `INYFINN_BRIDGE_ALLOW_FILE_WRITE`. Uwaga: przywraca to też edytor plików w panelu dla administratorów.
- Test bez WordPressa: `php tests/file-edit-check.php` (9 wariantów zapisu stałej).
- Czytnik plików MCP blokował tylko `cursor-setup.json`. Blokuje też `wp-content/inyfinn-cursor-bridge/backups/`, bo moduł zabezpieczeń trzyma tam pełne kopie `wp-config.php` (hasło bazy, klucze). Blokada porównuje ścieżkę po rozwinięciu (`realpath`), a segmenty `./` są usuwane, więc `inyfinn-cursor-bridge/./cursor-setup.json` już jej nie omija.
- `verify-connection` zgłaszał `files: true`, choć narzędzia plików odmawiały. Teraz warstwa plików uwzględnia uprawnienia narzędzi, a `write_allowed` i `next_steps` mówią, czy zapis jest zablokowany i jak go włączyć.

## 1.7.0 — 2026-09-22

### Added — edycja dla agentów
- **Instrukcje dla agenta w odpowiedzi MCP `initialize`** (`Agent_Playbook`): każdy klient (Cursor, Claude Code) pokazuje agentowi przy połączeniu fakty o stronie (prefiks tabel, motyw potomny, builder, cache, języki) i kolejność pracy. Agent nie musi znać skilli ani dokumentacji.
- `cursor-bridge/get-agent-playbook` — pełne workflowy i zasady.
- `cursor-bridge/find-content` — gdzie naprawdę leży tekst: elementy Elementora (post_id + element_id + klucz), post_content, meta, opcje, pliki motywu potomnego i mu-plugins. Radzi sobie z `\uXXXX` w JSON Elementora i z `&nbsp;` między słowami.
- `cursor-bridge/elementor-outline`, `elementor-get-element`, `elementor-patch-element` (z `dry_run`), `elementor-list-backups`, `elementor-restore-backup`. Zapis: odmowa dla rewizji, kopia przed zapisem (5 ostatnich), `wp_slash( wp_json_encode() )`, weryfikacja po zapisie z automatycznym cofnięciem, odmowa przy spadku rozmiaru > 20%, czyszczenie cache elementu, CSS wpisu i LiteSpeed/WP Rocket.
- `cursor-bridge/purge-caches` — wszystkie warstwy cache (Elementor CSS + element cache, obiektowy, WooCommerce, LiteSpeed, WP Rocket, W3TC, WP Super Cache). `flush-caches` = alias.
- `verify-connection` zwraca `next_steps` — konkretna akcja dla każdej niedziałającej warstwy.

### Fixed — kolory DJ Accessibility
- Skórka DJ miała na sztywno zmienne motywu Vamtam (`--e-global-color-vamtam_accent_*`). Na każdym innym motywie panel był przezroczysty, suwaki niewidoczne, przycisk zamknięcia bez tła. Teraz kolory liczy serwer (`Djacc_Palette`) z palety Elementora na gotowe wartości hex; rola bez koloru w danym motywie bierze `primary` / `accent`.
- Kontrast pilnowany automatycznie (WCAG AA 4.5:1 dla tekstu i ikon): jasny kolor marki = jasny panel z ciemnym tekstem, akcent zbyt podobny do przycisków = aktywne przyciski w kolorze tekstu, średnie tony przyciemniane, prawie czarna marka dostaje jaśniejsze przyciski, tor suwaka zawsze widoczny.
- Ikona „reset” była ciemna na ciemnym panelu (także na kubara).
- Widoczny `:focus-visible` na przyciskach panelu.
- Wybór kolorów w panelu: opcja „Auto”; id spoza motywu oznaczone jako „działa jak Auto”.
- Test bez WordPressa: `php tests/djacc-palette-check.php` (7 palet, w tym kubara bez zmian).

### Fixed
- `db-query` połykał błędy SQL (`get_results()` zwraca pustą tablicę przy błędzie) — zła nazwa tabeli dawała `ok:true, 0 rows`. Teraz `ok:false` + komunikat + podpowiedź prefiksu. Nowy placeholder `{prefix}`.
- `db-query` blokował `LIKE '%update%'` — słowa kluczowe sprawdzane poza literałami; zablokowane też `INTO OUTFILE/DUMPFILE` i wiele instrukcji.
- `update-post-meta` było oznaczone jako read-only i pisało także do rewizji. Teraz odmawia rewizji, a `_elementor_data` idzie tą samą bezpieczną ścieżką co `elementor-patch-element`.
- Nakładki frontu (skórka DJ Accessibility, antyspam formularzy Elementor Pro) były domyślnie włączone na każdej stronie z wtyczką. Teraz opt-in; CSS/JS DJ ładuje się tylko przy aktywnej wtyczce DJ Accessibility. Strony, które już ich używały (DJ aktywny, brak zapisanych ustawień), zachowują dotychczasowe zachowanie.

### Fixed — instalacja
- Instalacja nie zależy już wyłącznie od hooka aktywacji. Po aktualizacji (GitHub updater, FTP, git pull) albo po nieudanej instalacji wtyczka kończy ją sama przy pierwszym żądaniu administratora w panelu **lub przez REST/MCP** (hasło aplikacji). Wersja jest oznaczana jako zainstalowana dopiero po sukcesie; porażka = ponowna próba po 10 min.
- Po kliknięciu Włącz: jednorazowe przekierowanie do Ustawienia → Cursor Bridge, gdzie widać wynik instalacji.
- Nieudana instalacja pokazuje błąd z listą kroków w panelu (wcześniej wynik aktywacji był odrzucany, a flaga `bootstrapped` ustawiana nawet przy porażce).
- Brak Abilities API (WP < 6.9) = czytelny komunikat w panelu zamiast cichego braku narzędzi MCP.
- Self-heal blokował ponowną próbę na godzinę; teraz 10 min.

### Changed
- Kopie wtyczki w innych folderach są tylko dezaktywowane, **nie kasowane** (wcześniej rekurencyjne usuwanie katalogów przy każdym żądaniu).
- Przycisk Auto-setup, ability `run-auto-setup` i repair `full_bootstrap` idą przez `Installer::run_install()` i aktualizują status instalacji.

## 1.6.6 — 2026-09-14

### Added
- Ustawienia Bridge: DJ zawsze malowany kolorami **globalnymi Elementora** (las / wapno / hover / tekst). Zmiana koloru w Kicie = zmiana panelu; mapowanie roli → global w Ustawienia → Cursor Bridge.

## 1.6.5 — 2026-09-14

### Changed
- DJ: panel radius 24px (nie 40px); studzienki suwaków/przycisków = `accent_1`, radius 9px — bez rozmytego mixu z bielą

## 1.6.4 — 2026-09-14

### Changed
- Panel DJ ciemniejszy niż karta siedziby; przycisk „Rozwiń więcej funkcji” = `accent_1` (jak `.elementor-element-94cd37f`)

## 1.6.3 — 2026-09-14

### Changed
- Panel DJ Accessibility: kolory Kita 8 — charcoal → `accent_1`, biel → `accent_5`, niebieski FAB/close/slider/active → `accent_2` (hover `accent_4`)

## 1.6.2 — 2026-09-14

### Added
- **Nakładki frontu** (`Front_Overlays`) — Ustawienia → Cursor Bridge:
  - kompaktowy panel DJ Accessibility (ukryty tytuł i stopka DJ-Extensions, „Rozwiń więcej funkcji”)
  - antyspam Elementor: odrzucenie submitu szybszego niż N sekund od otwarcia strony + komunikat z `{email}` (To formularza), nie ogólne „spróbuj ponownie”

## 1.6.1 — 2026-09-10

### Added
- **Aktualizacje z GitHub Releases** — filtr `update_plugins_github.com` (WP 5.8+). ZIP z assetu `inyfinn-cursor-bridge-mcp-*.zip`, nie zipball źródła.
- Szczegóły wersji w panelu Wtyczki (`plugins_api`) z notatek wydania.

### Changed
- `Plugin URI` i `Update URI` → https://github.com/inyfinn/inyfinn-cursor-bridge-mcp („Odwiedź witrynę wtyczki”).
- `Author URI` → https://github.com/inyfinn

Źródła: [Update URI](https://make.wordpress.org/core/2021/06/29/introducing-update-uri-plugin-header-in-wordpress-5-8/), [GitHub Releases API](https://docs.github.com/en/rest/releases/releases#get-the-latest-release), [Plugin headers](https://developer.wordpress.org/plugins/plugin-basics/header-requirements/).

## 1.6.0 — 2026-09-10

### Breaking
- Wtyczka **ładuje się wyłącznie po przycisku Włącz** (`active_plugins`). Kod nie woła `activate_plugin()`.
- **MU-plugin loader usunięty.** 1.5.x kopiował `000-inyfinn-cursor-bridge-mcp-loader.php` i omijał Włącz — to wywalało strony (m.in. liquidjungle.pl).
- `plugins_loaded` **nie** odpala już `full_bootstrap()` sam z siebie.

### Changed
- `register_activation_hook` = setup (hasło, `cursor-setup.json`) + kasowanie leftover loadera. Źródło: [Plugin activation hooks](https://developer.wordpress.org/plugins/plugin-basics/activation-deactivation-hooks/).
- `register_deactivation_hook` kasuje leftover mu-loader.
- Diagnostyka: brak mu-loadera = **OK**; obecność = błąd + Napraw (usuwa).
- Boot owinięty w `try/catch (Throwable)` — błąd wtyczki = notice w adminie, nie critical error całej strony.

### Fixed
- Przycisk Włącz faktycznie aktywuje PHP wtyczki; agent/mu-plugin nie aktywuje jej z wewnątrz.

## 1.5.6 — 2026-08-12

### Added
- **`Rest_Firewall_Diagnostics`** — wykrywa aktywne wtyczki WAF (Wordfence, AIOS, iThemes…) z listy plików, nie zgaduje Imunify360
- `verify-connection` i `health-check` → check `rest_firewall` + kroki diagnostyki 403
- `get-setup-guide` → pole `rest_firewall`
- Profil SEOHost: krok o WAF w panelu + Wordfence

### Changed
- Komentarz Local Queue: WAF serwera / Wordfence zamiast domyślnego Imunify360

## 1.5.4 — 2026-08-11

### Fixed
- **Krytyczny błąd aktywacji:** duplikat folderu `inyfinn-cursor-bridge-mcp-*.off` → `Cannot redeclare function`
- MU-loader: tylko kanoniczna ścieżka (bez `glob` na wszystkie kopie)
- `function_exists()` guard na `inyfinn_cursor_bridge_mcp_constants()`
- Auto-usuwanie starych kopii wtyczki przy bootstrapie

## 1.5.3 — 2026-08-11

### Fixed
- Aktywacja wtyczki: pomijanie `handle_actions()` podczas `activate` (unikanie fatalów na `plugins.php`)
- Potwierdzone fixy z logu: `is_our_admin_request()`, poprawne `register_rest_route()` dla `/ping`

## 1.5.2 — 2026-08-11

### Added
- **`docs/ODTWORZENIE.md`** — pełna instrukcja odtworzenia projektu od zera (WP + baza + pliki + Cursor)
- Link w README do instrukcji odtworzenia

## 1.5.1 — 2026-08-11

### Fixed
- **Krytyki:** naprawiony REST `/ping` (błędna rejestracja route → 500 na całym REST)

## 1.5.0 — 2026-08-11

### Added
- **`cursor-bridge/verify-connection`** — jeden test: WordPress + baza (wpdb) + pliki + MCP + hasło
- Panel WP: sekcja „Test połączenia” z wynikami na żywo
- REST `GET /cursor-bridge/v1/verify-connection`
- `docs/VERIFY.md` — jak sprawdzić dostęp i historia problemów startowych

## 1.4.0 — 2026-08-11

### Philosophy
- **Jeden MCP WordPress** = CMS + baza (wpdb) + pliki wp-content — bez zdalnego mariadb MCP
- Baza jak Better Search Replace: PHP/wpdb na serwerze, nie port 3306 z zewnątrz

### Added
- `cursor-bridge/db-info`, `db-list-tables`, `db-describe-table`
- Diagnostyka: wiersz „Baza danych (wpdb na serwerze)”
- REST: `/db-info`, `/db-tables`
- `access_model` w cursor-setup.json i zaktualizowany AGENTS.md

## 1.3.6 — 2026-08-11

### Added
- **`cursor-bridge/db-query`** — read-only SQL przez `wpdb` na serwerze (bez zdalnego MySQL)
- REST: `GET /wp-json/cursor-bridge/v1/ping`, `POST /wp-json/cursor-bridge/v1/db-query`

## 1.3.5 — 2026-08-11

### Fixed
- **Panel admin**: zapis hasła i auto-setup nie wywołają już `wp_die` („Wybrany odnośnik jest nieaktualny”) przy wygasłym nonce
- Formularze POST z jawny `action` URL; auto-setup jako POST (nie GET link)
- Przekierowanie z komunikatem błędu zamiast białej strony WordPress

## 1.3.4 — 2026-08-11

### Fixed
- **Application Passwords**: wymuszenie dostępności na HTTPS/proxy (`PHP_INT_MAX`, `should_force_application_passwords()`)
- **Wykrywanie haseł**: liczenie z `_application_passwords` meta dla wszystkich userów z `manage_options` (nie tylko role administrator)
- **Diagnostyka MCP**: ostrzeżenie gdy hasło jest w profilu WP ale brak kopii w wtyczce
- **store_application_password**: rejestracja filtrów przed walidacją hasła

## 1.3.1 — 2026-07-15

### Changed
- **PHP limits: 8000M** (`upload_max_filesize`, `post_max_size`, `memory_limit`) + `max_execution_time=0`
- **wp-config**: pełny blok (DEBUG, WPLANG, WP_ALLOW_REPAIR, WP_CACHE, WP_MEMORY_LIMIT 8000M, itd.)
- **Panel admin**: formularz z checkboxami + przycisk **Zastosuj zaznaczone poprawki** (POST)
- Opcja **Wstrzyknij do functions.php** dla SVG/uploadów
- Opcja **Wymuś ponowne zastosowanie** (replace naszych bloków)

### Removed
- `custom-login` (redirect `/logowanie`) — całkowicie usunięty z paczki

## 1.3.0 — 2026-07-15

### Added
- **Hardening module**: SVG/media, unique upload filenames (date stamp), custom login `/logowanie`, safe wp-config block, PHP limits (`.user.ini` / `.htaccess`)
- Always **backup** before file changes → `wp-content/inyfinn-cursor-bridge/backups/`
- **Duplicate detection** (markers + signatures) — never paste twice; 5 message variants per case
- Prefer **mu-plugin**; `functions.php` only with `allow_functions_php=true`
- PHP lint + **automatic rollback** on syntax error
- Admin UI section + MCP: `hardening-status`, `hardening-install`
- Docs: `docs/HARDENING.md`

### Security (rejected from user draft)
- No `8000M` memory / upload limits
- No `max_execution_time = 0`
- No `WP_ALLOW_REPAIR`
- No production `WP_DEBUG=true` by default
- No guest `wp-admin` → 404 (soft login redirect instead)

## 1.2.0 — 2026-07-15

### Added
- **Panel diagnostyczny**: Ustawienia → Cursor Bridge — 12 testów, baner OK/błąd, przyciski **Napraw** per wiersz
- **Health class** + abilities `cursor-bridge/health-check`, `cursor-bridge/repair`
- **Dokumentacja**: `docs/INSTALLATION.md`, `docs/TROUBLESHOOTING.md`, `docs/ABILITIES.md`
- README przepisany — instalacja na nowym WP, checklist weryfikacji
- Link „Diagnostyka” na liście wtyczek
- Instrukcja w panelu: co wpisać w Cursorze żeby sprawdzić działanie

### Changed
- AGENTS.md — health-check, repair, weryfikacja
- Smoke test rozszerzony o blokadę odczytu setup file

## 1.1.2 — 2026-07-15

### Fixed
- **Bezpieczeństwo**: `read-wp-content-file` blokuje odczyt `cursor-setup.json` (sekrety tylko przez `get-cursor-bundle`)
- **Aktywacja**: `ensure_plugin_active()` — wtyczka w `active_plugins`, nie tylko mu-loader
- **configure-profile**: merge z istniejącym profilem zamiast nadpisywania całej opcji

## 1.1.1 — 2026-07-15

### Fixed
- `full_bootstrap()` zwraca prawdziwy `ok` (nie zawsze `true`) + tablica `errors`
- `ensure_application_password()` rotuje hasło gdy decrypt z opcji się nie uda
- `build_cursor_bundle(false)` bez efektów ubocznych (nie tworzy hasła przy odczycie admina)
- Podwójny bootstrap przy aktywacji — transient pomija drugi przebieg na `plugins_loaded`
- `deactivate_conflicting_plugins()` odkładane na `shutdown` podczas aktywacji
- `cursor-setup.json` — `chmod 0600`, `LOCK_EX` przy zapisie
- Ścieżki plików: `File_Reader::sanitize_relative_path()` zamiast `sanitize_text_field()`
- `get-cursor-bundle` — meta bez `readonly: true` (zwraca sekrety)
- Admin UI pokazuje szczegóły błędów bootstrapu
- `maybe_self_heal()` — throttle 1×/godzinę
- Stały `mcp_user_id` w opcji (nie losowy admin przy każdym wywołaniu)

## 1.1.0 — 2026-07-15

### Added
- **Auto-setup przy aktywacji**: mu-plugin loader, Application Password, `cursor-setup.json`
- **Credentials**: DB z wp-config → bundle `.env` (MYSQL_* + DB_*)
- **Admin**: Ustawienia → Cursor Bridge (SSH, FTP, workspace, przycisk bootstrap)
- **Abilities**: `run-auto-setup`, `get-cursor-bundle`, `update-connection-settings`, `write-wp-content-file`
- Szyfrowane przechowywanie FTP pass i app password (AUTH_KEY)
- Workflow Cursor: „uruchom wtyczkę inyfinn-cursor-bridge-mcp” (AGENTS.md)

### Changed
- Hosting profiles: kroki bez ręcznego Application Password
- Site manifest: sekcja `auto_setup` ze ścieżką setup file

## 1.0.0 — 2026-06-15

### Added
- Fork MCP Adapter 0.5.0 jako jedna wtyczka `inyfinn-cursor-bridge-mcp`
- Abilities `cursor-bridge/*` (manifest, setup guide, hosting profiles)
- Odczyt plików: `read-wp-content-file`, `list-wp-content-dir`
- WooCommerce: `wc-list-products`, `wc-list-orders`
- Dokumentacja `AGENTS.md` dla Cursor Agent

### Notes
- Endpoint REST: `/wp-json/mcp/mcp-adapter-default-server`
- Zastępuje oficjalny `mcp-adapter` — nie instaluj obu naraz
