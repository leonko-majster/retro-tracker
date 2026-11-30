# Retro Tracker

Retro-wojskowy celownik w przeglądarce: kamera wykrywa i śledzi ludzi, odróżnia ich od zwierząt. Zielony fosforowy ekran CRT, radar, dziennik zdarzeń, liczniki i dźwięki.

Wszystko działa lokalnie w przeglądarce (TensorFlow.js + COCO-SSD) - obraz z kamery nigdzie nie jest wysyłany.

## Uruchomienie
Otwórz stronę w Chrome lub Safari na telefonie (wymagane https) i zezwól na kamerę.

## Klawisze
M dźwięk · O obiekty · T paleta zielona/bursztyn · S zrzut PNG · C kamera przód/tył · G siatka · L ślady · F pełny ekran

## Na iPhonie
Otwórz link w Safari (nie w przeglądarce wbudowanej w aplikację typu X/Facebook/Messenger - takie blokują kamerę). Trzymaj telefon poziomo i dotknij „URUCHOM KAMERĘ”.

## Jedna strona, bez przewijania
Układ zawsze mieści się na jednym ekranie (pionowo i poziomo). Przy włączonej blokadzie obrotu użyj przycisku „Obróć HUD” ([H]) - cały interfejs obróci się o 90°. Jeśli obraz z kamery jest wtedy bokiem, dotknij „Obróć obraz” ([V]).

Model COCO-SSD (lite_mobilenet_v2, wagi float16) jest w katalogu `model/` - działa z tego samego serwera, a inferencja idzie w Web Workerze (wasm), więc obraz z kamery nie zacina się.


## v4

- Kamera zawsze na cały ekran, cała reszta to półprzezroczyste nakładki. Dolny pasek: zdjęcie, nagrywanie, zmiana kamery, paleta, dźwięk, menu (ustawienia).
- Dotknij osobę lub zwierzę, żeby je wybrać. Człowiek: „Skanuj twarz” zapisuje twarz pod nazwą, kolejne spotkanie pokazuje `ZNANY: Imię (xx%)` albo `NOWA OSOBA`. Zwierzę: „Skanuj” zapisuje zdjęcie i nazwę (bez rozpoznawania).
- Baza twarzy (przycisk BAZA): podgląd, zmiana nazwy, usuwanie, czyszczenie. Dane są w IndexedDB tej przeglądarki i nigdy nie są wysyłane. Biblioteka: face-api.js (`lib/`, `facemodel/`), ładowana dopiero przy pierwszym skanie, w osobnym workerze (wasm).
- Radar i odległość to **szacunek** (kierunek z położenia w kadrze i przybliżonego FOV ~65°, dystans z wysokości ramki: człowiek ≈ 1,7 m, zwierzęta wg typowych rozmiarów).
- Nagrywanie: MediaRecorder z kompozytu obraz + HUD (mp4 jeśli przeglądarka je wspiera, inaczej webm), maks. 3 min, bez dźwięku. Zapis przez arkusz udostępniania lub pobranie.
- Usunięto: sztuczne AZ/EL, CPU/MEM, BIOS, pasek „zagrożenia”, losowe animacje.

## v5

- Tożsamość celu jest trzymana na śladzie i przenoszona po krótkiej utracie celu (ten sam numer i imię).
- Etykiety osoby: `SKANUJĘ TWARZ…`, `BRAK TWARZY (odwróć się)`, `ZNANY: Imię (xx%)`, `PODOBNY DO: Imię? (xx%)`, `NOWA OSOBA`. Próg twarzy 0.52; pewne dopasowania dodają kolejne wektory do profilu.
- Moduł twarzy ładuje się sam, gdy są zapisane twarze; jeśli worker zawiedzie, wraca na główny wątek (wasm/cpu) z widocznym błędem po polsku i ponawianiem.
- Zwierzęta (oraz ubranie człowieka, gdy nie widać twarzy) rozpoznawane po wyglądzie: MobileNetV2 (`emodel/`, f16, ~4 MB, ładowany leniwie) + podobieństwo kosinusowe. To podobieństwo wyglądu, nie pewna identyfikacja.
- Menu → „Diagnostyka”: status silników, ostatni dystans/podobieństwo, liczba prób, stan pamięci (`navigator.storage.persist()`).

## v6

**Klawisze (v6):** I źródło obrazu · N imię · X celownik · A auto-imiona · +/- zoom (oraz S zdjęcie, R nagrywanie, C kamera, T paleta, M dźwięk, O obiekty, G siatka, L ślady, D radar, B baza, F pełny ekran, H obróć HUD, V obróć obraz).

- **ŹRÓDŁO OBRAZU** (przycisk ŹRÓDŁO / klawisz I):
  - *Kamery* – lista wszystkich `videoinput` (kamery USB, karty HDMI), wybór po `deviceId`, zapamiętany w localStorage, odświeżanie przy `devicechange`; przycisk KAMERA przełącza przód/tył na telefonie, a gdzie indziej przełącza kolejne kamery.
  - *Strumień* – adres HLS (Safari natywnie, gdzie indziej `lib/hls.min.js` – hls.js 1.5.17), WebRTC/WHEP (POST oferty SDP, np. MediaMTX `https://host:8889/ścieżka/whep`) albo plik mp4/webm. Serwer musi wysyłać CORS (`video.crossOrigin='anonymous'`); bez CORS obraz jest widoczny, ale analiza/zdjęcia/nagrywanie są wyłączone (komunikat po polsku). `http://` na stronie https jest blokowane (mixed content; wyjątek: localhost).
  - *Bluetooth* – tylko sterowanie (Web Bluetooth: połącz, bateria, usługi, odczyt/zapis hex/tekst, powiadomienia). Obraz nie przechodzi przez BLE. W Safari/iPhonie niedostępne (Bluefy, iOSWebBLE albo Chrome na Androidzie/komputerze).
- **IMIĘ** (klawisz N): rozpoznawanie człowiek/zwierzę jest automatyczne, ale imię nadajesz przyciskiem na wybranym (albo największym) celu: karta `TO JEST: Imię (xx%)?` → POTWIERDŹ / TO KTOŚ INNY (wpisz imię albo wybierz z listy), lub wpisanie imienia nowej osoby/zwierzęcia. Imię zostaje na celu i wraca po krótkiej utracie. Dawne auto-podpisywanie to opcja „Auto-rozpoznawanie imion” (domyślnie wyłączona).
- **Zapis twarzy z kilku ujęć**: skan z podpowiedziami (PATRZ PROSTO / LEKKO W LEWO / W PRAWO / W GÓRĘ / W DÓŁ), `SKAN i/5`, min. 3 ujęcia (potem ostrzeżenie), tylko ostre i dość duże twarze (score ≥ 0.6, ≥ 48 px), bez prawie identycznych ujęć (odległość ≥ 0.10). Rozpoznanie: próg `KNOWN_D` **0.45** (było 0.52), margines ≥ **0.06** nad drugim profilem, zgodność w **2** kolejnych klatkach; inaczej `NIEZNANY`. Twarz jest przypisywana celowi tylko jeśli jej środek leży w ramce tego celu.
- **Celownik** (Menu → Celownik, klawisz X; domyślnie włączony): Klasyczny (jak w v1: ramiona 22–44 px), Krzyż, Kropka, Pierścień z podziałką, Nawiasy. SVG, działa z obróconym HUD, jest na zdjęciach i nagraniach.
- **Gładkie śledzenie**: render co klatkę ekranu z interpolacją między detekcjami, filtr One Euro + predykcja prędkości, zanikanie/pojawianie się, animacja „lock-on”, linia skanująca na wybranym celu, opcjonalny ślad. W testach drgania drugiej różnicy położenia ramki spadły ok. 9–12× względem v5.
- **Zoom 1×–10×** (suwak z boku, skala logarytmiczna, płynne dochodzenie): najpierw zoom sprzętowy kamery (do jej maksimum), potem cyfrowy; podwójne stuknięcie w wartość = 1×. Detekcja działa na przybliżonym wycinku.
- **Jakość obrazu**: `<video>` wyświetlany bezpośrednio pod przezroczystym HUD (pełna rozdzielczość), zielony filtr przez CSS; strumień bazowy 1920×1080 (fallback 1280×720); przy zoomie cyfrowym > ~2× (z opóźnieniem 0,7 s) prosi o 4K, wraca do 1080p po ~3 s poniżej 1,5×. Rozdzielczość widać w Menu → Diagnostyka.
- **Ikona i PWA**: `icons/` (SVG z animowaną linią skanującą + PNG 16/32/180/192/512/maskable), `manifest.webmanifest`.
- **Offline**: `sw.js` (Service Worker) przechowuje całą aplikację (HTML, ikony, czcionka VT323, TF.js + WASM, hls.js, face-api – wszystko hostowane lokalnie w `lib/`, `fonts/`). Modele (`model/`, `emodel/`, `facemodel/`) trafiają do osobnej pamięci `rt-models-v1` przy pierwszym udanym pobraniu albo przyciskiem Menu → **POBIERZ MODELE OFFLINE** (z paskiem postępu). Po pobraniu modeli cała analiza (wykrywanie, twarze, wygląd) działa bez internetu. Bez sieci i bez modelu kamera, HUD, radar, zoom, celownik, menu źródeł i diagnostyka działają, a AI pokazuje `AI: WYMAGA SIECI (MODEL NIE POBRANY)` (IMIĘ wyjaśnia dlaczego); po powrocie sieci model ładuje się sam. Wskaźnik ONLINE/OFFLINE jest u góry, a Diagnostyka pokazuje stan Service Workera, wersję pamięci i które modele są pobrane. Strumienie HLS/WHEP z internetu naturalnie potrzebują sieci. Nowa wersja instaluje się w tle i czeka: pojawia się pasek `NOWA WERSJA — DOTKNIJ, BY ODŚWIEŻYĆ`. Nazwa pamięci aplikacji (`rt-shell-v6-<hash>`) zmienia się automatycznie z każdą zmianą `index.html` (skrypt budujący); stare pamięci są usuwane, pamięć modeli zostaje.

## v6.1-safearea
Poprawka ucinania góry interfejsu na iPhonie (wyspa / pasek stanu w trybie PWA, notch w poziomie).
- Przyczyna: na telefonach (tryb `compact`) późniejsze reguły CSS nadpisywały odstępy od paska stanu (`top:38px`, `padding:8px 12px`), a w trybie „Obróć ekran” i w poziomie marginesów bezpiecznych nie było w ogóle; suwak zoomu miał stałe `top`.
- Teraz cały HUD używa zmiennych `--sat/--sar/--sab/--sal` (bezpieczne marginesy w układzie samego HUD-a, w tym po obróceniu o ±90°) – dotyczy paska górnego, radaru, dziennika, zoomu, banerów, kart, arkuszy, ekranu startowego i dolnego paska. Etykiety celów na obrazie też nie wchodzą pod pasek stanu.
- Test: `v61safe.cjs` (emulacja marginesów iPhone Air 420×912 / 912×420 w każdym trybie).

## v6.2-ghosts-audio
- **Detektor duchów (TRYB ZABAWY – duchy są SYMULOWANE):** przycisk w Menu. Duchy (5–60 m, dryfują, pojawiają się i znikają) na osobnym „radarze duchów” i jako stylizowane widma na obrazie z kamery (chowają się za wykrytymi ludźmi/zwierzętami/dużymi przedmiotami). Osobny licznik „DUCHY: n”, nie mieszają się z licznikami ani z radarem szacowanych odległości. Brak rysowania ścian – duchy dryfują swobodnie.
- **Lokalizacja i kompas:** `watchPosition` + `DeviceOrientationEvent.requestPermission()` tylko po stuknięciu; bez zgody – komunikat po polsku i pozycje przybliżone / radar stały. Dane zostają na urządzeniu.
- **Nagrywanie z dźwiękiem:** mikrofon (`echoCancellation:false, noiseSuppression:false, autoGainControl:true`) pytany przy pierwszym nagraniu, otwarty tylko w trakcie nagrywania, przełącznik „Nagrywaj dźwięk” (domyślnie wł.), wskaźnik „REC + MIC”; bez zgody nagranie bez dźwięku + komunikat.
- **Poziomo:** duży spust dokładnie na środku prawej krawędzi, przycisk nagrywania tuż pod nim (jak w aparacie iOS); zoom przesunięty obok.
- Testy: `v62ghost.cjs`, `v62rec.cjs`.

## v6.3-ghosts-real
Bardziej realistyczne (nadal SYMULOWANE – etykieta „TRYB ZABAWY — DUCHY SĄ SYMULOWANE” bez zmian) duchy.
- **Wygląd na obrazie:** półprzezroczysta sylwetka człowieka (głowa, ramiona, tors blednący ku dołowi, bez nóg), miękka poświata, rozmycie zależne od odległości, smugi mgły dryfujące od krawędzi, ledwie widoczne zagłębienia twarzy zamiast „oczu”. Mieszanie `screen`, a krycie zależy od jasności sceny (próbka 8×8 z kamery): w jasnym świetle ledwo widać, w ciemności wyraźniej. Okresowe „materializowanie” z mgły (2,6 s) i rozpad na pasma i cząsteczki (ostatnie 2 s życia); aberracja chromatyczna i rozrywanie obrazu tylko podczas migotania. Skala ~1/odległość, stopy zakotwiczone w płaszczyźnie podłoża (horyzont w połowie kadru, telefon ~1,4 m, postać 1,7 m), wolne kołysanie i obrót głowy.
- **Ruch (`ghostMove`):** prędkość 0,3–1,2 m/s, płynne łuki (wygładzona prędkość kątowa, limit przyspieszenia 0,6 m/s²), postoje, czasem podejście lub odwrót, rzadki „blink” (teleport 3–8 m z zanikiem), kołysanie zsynchronizowane z krokiem; patrzy w stronę kamery, gdy jest blisko; ucieka, gdy użytkownik szybko się zbliża; nigdy nie przenika przez kamerę; znika poza zasięgiem. Radar: pulsujący znacznik, ślad zgodny ze ścieżką, kierunek twarzy. EMF zależy od odległości, z szumem i skokami.
- Wydajność: wstępnie renderowane sprite'y (bez `ctx.filter`), tanie obliczenia na klatkę.
- Testy: `v63ghost.cjs` (30 kontroli), `v63perf.cjs`, `v63shot.cjs`.

## v6.4-ghosts-catch
- **Wyraźniejsze duchy:** ostry, jasny kontur (cyjan-biel), wyraźny rdzeń (krycie ok. 0,55–0,85, w jasnym świetle nie spada poniżej ~0,55), poświata tylko przy krawędziach i ciemna obwódka dla kontrastu w jasnej scenie, widoczne twarze (ciemne oczy z iskierką, usta). Dalekie duchy są tylko mniejsze, nie bardziej rozmyte. Mgła zostaje, ale subtelna (tylko przy dwóch najbliższych duchach). Rozmyta „mgła” jest używana tylko przy materializacji. Etykieta „TRYB ZABAWY — DUCHY SĄ SYMULOWANE” bez zmian.
- **Łapanie:** przycisk **ŁAP** (tylko przy włączonym detektorze; w pionie na środku nad paskiem, w poziomie w kolumnie przy prawej krawędzi nad spustem). Przytrzymaj ŁAP, gdy duch (do 14 m) jest pod środkowym celownikiem (albo stuknij ducha, by go namierzyć). Pierścień łapania wypełnia się ok. 1,5–2,5 s, duch się szarpie (postęp zwalnia), a puszczenie za wcześnie = „UCIEKŁ!”. Sukces = duch wsysany w środek wirem cząsteczek, wibracja (jeśli dostępna), krótki dźwięk, licznik **ZŁAPANE: N** (localStorage `rt_caught`) i wpis w logu. Komunikaty: NAMIERZONO / ŁAPANIE… / ZŁAPANY! / UCIEKŁ!. Nowe duchy pojawiają się blisko, więc zawsze jest co łapać.
- Testy: `v64test.cjs` (53 kontrole: czytelność, przepływ łapania, układ w pionie/poziomie z marginesami), `v63ghost.cjs`, `v63perf.cjs`.

## v6.5-ai-chat
Zakładka **CZAT AI** (Menu → „CZAT AI”). Model językowy działa w całości na telefonie — rozmowy nigdzie nie są wysyłane.
- **WebGPU** (iPhone/Safari 26, Chrome): [WebLLM](https://github.com/mlc-ai/web-llm) 0.2.88 (`lib/webllm/`) + Qwen2.5-0.5B-Instruct q4 (~290 MB; wariant f16, a gdy GPU nie ma `shader-f16` — f32).
- **Bez WebGPU**: [wllama](https://github.com/ngxson/wllama) 2.3.7 (`lib/wllama/`, llama.cpp → WebAssembly, 1 wątek) + Qwen2.5-0.5B-Instruct Q4_0 GGUF (~430 MB).
- Wagi są pobierane **jednorazowo** z Hugging Face po stuknięciu „POBIERZ MODEL AI (~X MB)” (pasek postępu), zapisywane na stałe (Cache API / OPFS, `navigator.storage.persist()`), potem czat działa offline. Service worker trzyma biblioteki w osobnym cache `rt-ai-v1` (przetrwa aktualizacje).
- Streaming tokenów z migającym kursorem, Stop, Wyczyść, historia w localStorage, system prompt po polsku z bieżącymi licznikami/imionami/duchami, obsługa klawiatury iOS (visualViewport), pauza detekcji kamery przy otwartym czacie, zwolnienie modelu 45 s po zamknięciu.
- Dźwięk „terminala” (pętla ~5,4 s, bez szwu), gra **tylko gdy na ekranie widać tokeny odpowiedzi** (start przy pierwszym widocznym tokenie, wyciszenie ~100 ms po końcu/stopie/błędzie), przełącznik „Dźwięk AI” (domyślnie wł., `rt_aisnd`). Brak dźwięku przy pisaniu wiadomości. Plik: `sounds/ai-terminal.wav` (w cache SW).
- Dźwięk: „Sci-Fi Computer Terminal” by unfa, freesound.org/s/543968, licencja CC0 (domena publiczna; przycięty do równej części, pętla z crossfade, normalizacja).
- Licencje: WebLLM Apache-2.0, wllama MIT, Qwen2.5-0.5B Apache-2.0.

## v6.6-games
Menu → **GRY**: Snake, Pong (vs AI, do 7 pkt), Breakout, Tetris, Space Invaders, Asteroids. Canvas 2D w stylu zielonego CRT (skanlinie), wybór gry na ekranie głównym zakładki, rekord każdej gry w `localStorage` (`rt_hi_<gra>`).
- Sterowanie dotykiem: Snake — gest przeciągnięcia (+ ◀▲▼▶); Pong i Breakout — przeciąganie paletki (+ ◀ ▶, stuknięcie = start); Tetris — stuknięcie obraca, przeciągnięcie w bok/w dół przesuwa, szybki ruch w dół = upuszczenie (+ przyciski); Space Invaders — przeciąganie statku, strzela przy dotyku (+ ◀ ▶ STRZEL); Asteroids — ⟲ ⟳ ▲ ● (stuknięcie w planszę = ogień). Na komputerze: strzałki/WASD, spacja, P = pauza, Enter = od nowa.
- Pauza / od nowa / powrót do listy gier; auto-pauza po zamknięciu panelu lub ukryciu karty. Kamera i detekcja są wstrzymane przy otwartym panelu GRY (jak przy czacie AI).
- Dźwięki WebAudio (beepy) z przełącznikiem „Dźwięk gier” (`rt_gsnd`, domyślnie wł.; respektuje też globalne wyciszenie).
- Pionowy i poziomy układ, safe areas, działa offline (kod jest w `index.html` w cache SW).

## v6.7-ai-polish
**AI chat: Polish fixed.** Root causes (measured on 10 Polish prompts, wllama CPU): (1) the 0.5B model (Qwen2.5-0.5B) cannot write Polish — garbled inflection and invented words with any prompt; (2) the long rule-style Polish system prompt with live stats was sent with *every* question, so the small model paraphrased it ("musi zawsze być zgodny z prawem…", feature lists mixed into a pancake recipe); (3) `frequency_penalty: .3` on WebGPU penalised Polish endings (inflected forms repeat) and replies were cut at 400 (WebGPU) / 320 (CPU) tokens with `finish_reason: length` ignored; (4) error/"[przerwano]" markers were fed back to the model as history; (5) wllama's streamed text can end with a half UTF-8 character (U+FFFD flicker).
**Fixes:** default model **Gemma-2-2B-it** (WebGPU q4f16 ≈ 1.4 GB, CPU Q4_K_M GGUF ≈ 1.6 GB); LITE Qwen2.5-0.5B (290/429 MB) stays as an option; model selector with sizes (✓ = downloaded), old LITE download is removed automatically once the new model is ready (unless chosen by hand), delete button per model. Short persona prompt with no rules; app facts + live counters only for app questions; boilerplate/echo guard with one regeneration; temp .4, top_p .9, repetition penalty 1.1, 700 tokens, 4096 ctx; `finish_reason=length` → reply cut to the last full sentence with a "napisz „dalej”" hint; history is sanitised, strictly alternating and trimmed to the context; Markdown/emoji stripped from bubbles; partial UTF-8 never shown.
**Menu:** the close button no longer overlaps CZAT AI / GRY (the v6.5 sticky header offset itself by the safe-area inset). **Rename:** "TARGETING SYSTEM" → "DATA CENTER" (page title, start screen, manifest).
Tests: `v67test.cjs` (menu overlap in 5 layouts, rename, prompt/guards, stub-engine plumbing, selector, real Polish generation).

## v6.8-ai-helpful
**AI chat actually helps, instead of refusing.** On a real iPhone the owner was on LITE (Qwen2.5-0.5B, CPU/WASM) and got refusals like "Przepraszam za niepokój, ale jako asystent, nie mogę robić anythinggo." for questions such as "Czy możesz mi pomóc z łapaniem duchów" and "Podaj mi przykłady rzeczy które możesz robić".
**Causes:** (1) the 0.5B model is over-aligned and the word "asystent" primed English/Polish safety refusals ("anythinggo"); (2) capability questions had no app keywords, so they never received the app-facts block; (3) the boilerplate guard only looks at the *opening* of a reply, so "Przepraszam… jako asystent, nie mogę…" slipped through; (4) an earlier "Tryb CPU" tap could stick in `rt_ai_engine`, hiding WebGPU even when Safari had an adapter (the "Użyj WebGPU" button was visible, which means CPU was a manual choice — the previous status line hid that reason).
**Fixes:** short positive persona ("rozmówca", no prohibition list). On-device intent detection (capabilities, ghosts, games, zoom, names, recording, radar) answers with curated Polish help — no model call, so LITE cannot refuse. Refusal guard (`nie mogę`, `jako asystent`, `anything`, mixed English) retries once with a stricter helpful prompt, then falls back to a useful reply. LITE-only few-shots when generating free chat. Banner on LITE: "LITE słabo zna polski — pobierz STANDARD (1,6 GB, Wi‑Fi)" (1,4 GB on WebGPU); tap it to switch. WebGPU is auto-preferred: a one-time v6.8 reprobe clears a stuck CPU preference; CPU is used only after a visible failure (reason shown) or a manual "Tryb CPU"; "Spróbuj ponownie WebGPU" stays available.
Tests: `v68test.cjs` (intents, curated answers to the owner's questions, refusal guard, banner, WebGPU preference) plus v67 A–E / v66 / v61safe / v6ui / v6offline regressions.

## v6.8.2-ios-oom
**iPhone crash when loading STANDARD.** Two recordings from a real iPhone Air (iOS 26 Safari, 12 GB RAM): (1) STANDARD in CPU/wllama mode (~1629 MB GGUF) jettisoned the tab immediately; (2) after switching to WebGPU, Gemma-2-2B-it q4f16 downloaded fine (`POBIERANIE 12% (~167 / 1403 MB)`), then Safari crashed during `ŁADOWANIE Z PAMIĘCI` and, after reload, auto-resumed the load at 61% and crashed again (`A problem repeatedly occurred`). So 1.4 GB Gemma + KV cache exceeds iOS Safari’s per-tab memory even on WebGPU.
**Causes:** (1) the v6.8 WebGPU reprobe was one-shot, so a later “Tryb CPU” tap could trap STANDARD on wllama; (2) no crash-loop guard, so a reload / a second tap could resume load-from-cache; (3) Gemma 2B itself is too big for a Safari tab that already holds the camera and the detection models.
**Fixes:** PLUS tier, **Qwen2.5-1.5B-Instruct q4f16** (~840 MB weights; picked over Llama-3.2-1B because a prior 10-prompt Polish bench of Qwen2.5-1.5B was usable, if imperfect, while 0.5B was not). PLUS is the default on iOS/iPadOS; existing iPhone users on STANDARD are migrated once. STANDARD stays available, but on iOS it is labelled “może nie zmieścić się w pamięci Safari” / “(ryzyko pamięci)” and is never auto-loaded. After a STANDARD crash the app switches to PLUS and will not resume loading by itself. On iOS, PLUS and STANDARD use WebGPU only (wllama is blocked), a 1024-token context and 256-token prefill chunks. Crash flag `rt_ai_crash` is written before download/load and, if still present on the next launch, blocks auto-start and shows a Polish explanation. Desktop default remains STANDARD (Gemma 2B). Curated app-help intents are unchanged, so PLUS still answers “co możesz robić” / “łapanie duchów” with the on-device help text. Unverified on a real iPhone: whether PLUS (840 MB) actually fits Safari’s limits with the camera running.
Tests: `v682test.cjs` (iOS default PLUS, blocked CPU path, crash→PLUS and no auto-load, STANDARD warning, desktop compat) plus `v68test.cjs` and earlier regressions.

## v6.8.3-engine-recover
**Real iPhone feedback on v6.8.2:** PLUS (Qwen2.5-1.5B q4f16, WebGPU) loaded and answered (e.g. “2+2 jest równą 4.”), header `STAN: GOTOWY`. Then, after the keyboard flashed the camera behind the chat, sending “Czy możesz zmieniać różne rzeczy w tej aplikacji?” showed `[BŁĄD: … Object has already been disposed – spróbuj trybu CPU]` while the header still said GOTOWY. “W czym możesz mi pomóc?” missed the on-device intent and got a garbled model reply.
**Fixes:** Track real engine health (`AI.dead`, WebGPU `device.lost`). A disposed / device-lost / GPU error reloads the engine from cache (crash-loop guard still blocks a silent auto-load after a tab-killing crash) and retries the message once. The 45 s unload timer uses a generation token so a reopen cannot be unloaded by a stale timeout; `chatOpened` recovers a dead “ready” engine; a leftover disposed instance is never kept with `STAN: GOTOWY`. Errors are toasted and are not written into the chat history. On iOS, error copy never suggests CPU (PLUS/STANDARD are WebGPU-only there) and offers LITE instead. Capability intents now catch “W czym możesz mi pomóc?” and “Czy możesz zmieniać różne rzeczy w tej aplikacji?” (and similar pomóc/pomoc/możesz/umiesz/potrafisz/zmieniać/ustawienia/aplikacja phrasing); the settings answer honestly says the AI cannot change options itself, then explains how to do things in the app.
Tests: `v683test.cjs` plus `v682test.cjs` and `v68test.cjs`.

## v6.9-face-enroll
**Multi-angle face enrollment from the camera tab.** Recognition already ran on-device (face-api + IndexedDB). This release adds a clear **SKANUJ TWARZ** button on the camera view. The user stays in the camera tab, taps it, types a new name or picks a saved person, then uses the normal shutter for each pose: NA WPROST, LEKKO W LEWO, LEKKO W PRAWO, LEKKO W GÓRĘ, LEKKO W DÓŁ. Each shot is checked (exactly one face, large enough, sharp, head angle from landmarks). Feedback: OK / BRAK TWARZY / ZA DALEKO / NIEWYRAŹNIE / OBRÓĆ GŁOWĘ BARDZIEJ / ZA DUŻO TWARZY. Progress like 2/5; POWTÓRZ and ANULUJ; ZAKOŃCZ after 3 of 5. Multiple descriptors are stored per person (min-distance match, % from the mean of the two nearest). The face box shows `ZNANY: Imię (xx%)` even when auto-names are off. BAZA has **Usuń skany**. The on-device AI chat explains the flow for questions like „jak zapisać twarz” and „rozpoznawanie twarzy”. No photos of real people are downloaded into the app.
Tests: `v69test.cjs` plus `v683test.cjs`, `v682test.cjs` and `v68test.cjs`.

## v6.9.1-face-pose
**Pose-gate fix after testing on synthetic (not real) faces.** ControlFace10k CC-BY-4.0 images of the same identity at left / front / right 3/4 views showed the yaw sign for LEKKO W LEWO / W PRAWO was reversed relative to the landmark formula, and the ±0.58 cap rejected typical 3/4 turns (yaw ≈ 0.60–0.76). Side ranges are now screen-left = positive yaw `[0.18, 0.88]` and screen-right = negative yaw `[-0.88, -0.18]`. Direction hints turn you back to centre when the head is already past the pose, and sharpness is measured on a fresh frame copy (the face worker was transferring away the ImageData buffer, which made sharpness `NaN`). Front/identity thresholds are unchanged (`KNOWN_D` 0.45).
Tests: `v69test.cjs` plus a realistic-face pass (`v69r-probe.cjs` / `v69rtest.cjs`) using ControlFace10k (synthetic, CC BY 4.0; not shipped in the app).

## v6.9.2-unstick
**Drop a stuck name when the face is clearly someone else.** After SKANUJ TWARZ / IMIĘ the current track was marked manual and kept that name even when a different face filled the box (descriptor distance to the saved person was ~1.0, well above the 0.45 / 0.58 thresholds). A clear mismatch (`d > MAYBE_D`) now unsets the manual name so the box can show NIEZNANY or another saved person. Ambiguous distances keep the confirmed name (avoids flicker).
Tests: `v69test.cjs`, `v69rtest.cjs` (ControlFace10k synthetic faces, CC BY 4.0, not shipped).

## v6.9.3-rematch
**Rematch a confirmed face about once a second.** v6.9.2 could drop a stuck name when the descriptor clearly belonged to someone else, but `matchTick` only re-checked a `known` track every 6 seconds. In that window the box kept the old name (and the old distance) even if a different face was already in frame. Confirmed faces are now re-checked every 1 s; unconfirmed stays at 0.6 s. Thresholds are unchanged (`KNOWN_D` 0.45, `MAYBE_D` 0.58).
Tests: `v69test.cjs`, `v69rtest.cjs` (ControlFace10k synthetic faces, CC BY 4.0, not shipped).
