# GodVeles (PSE-veles) — plan A (besplatni), B (plaćeni) i C (APK)

Datum: 15. 12. 2026.
Izvor: razgovor Andreja i agenta 15. 12. 2026. Sve odluke dole su zaključane.
Izmjena 15. 12. (prva): probni `.deb` ima mape **i za Toronto i za Calgary**; Calgary mapa se preuzima posebnim asset-om (`maps-calgary`), ne nosi se u instalaciji.
Izmjena 15. 12. (druga): u probni `.deb` uključeni su **SSH resursi — Acer i Dell** (dostupni samo večeras 15. 12.) za izradu mapa i testiranje.

---

## 0. Stanje i odluke

**Repo:** `andrejristic/PSE-veles` (privatni), GodVeles — Zerava Labs lokalna tržišna analiza, Kanada, besplatni nivo, PSE sistem.

**Gde se stvar nalazi:** faze 0–5 su lokalno gotove (tvrdnje A/B/C, registar, NAICS 20/20, podaci cele Kanade — 1.135.970 firmi, izveštaj + PDF, 5 zlatnih izveštaja, Physician 70 testova, Electron `.deb`/`.exe` sa oba engine-a, web + Worker lokalno). **Veles ipak još nije gotov:** današnji `.deb` je miljnik — fale interaktivna mapa (MapLibre + PMTiles), Vid, licenca i plaćeni Perun paket. Današnji poslednji commit (15. 12.) menja samo `PLAN.md`, ne kod.

**Zaključane odluke:**

1. **Probni `.deb` (put A):** korisnik upisuje *radnju/delatnost + poštanski broj*, radijus **2 km** je dovoljan; izveštaj se računa za **svaki poštanski broj u Kanadi** (podaci cele Kanade već postoje). Nema adrese ni Photona u ovoj iteraciji.
2. **Mapa u besplatnom:** interaktivna mapa za **Toronto + okolinu i Calgary + okolinu**. Torontska PMTiles ide u instalaciju; **kalgarinska se preuzima posebnim release asset-om `maps-calgary` (sha256, nastavak prekinutog downloada)** kada korisnik unese kalgarinski poštanski broj ili zatraži mapu u podešavanjima. Van ta dva područja piše **"Map coming soon"**, a izveštaj i dalje radi. SVG `miniMap` u PDF-u ostaje svuda.
3. **Fokus sada:** samo besplatni deo (put A). Plaćeni (put B) i APK sa Vidom u sebi (put C) se **upisuju u plan, ne implementiraju se sada**.
4. **Licenca:** GodVeles free ide pod **GPL-3.0** (kao `zeravatechnologies/vid`); plaćeni deo je **open-core** (kao `zeravatechnologies/perun`). U put A ulaze `LICENSE` i `NOTICE` u `PSE-veles`.
5. **Veb prijave** (Cloudflare, Resend, Turnstile) postoje, ali se implementiraju kasnije — ne u ovoj iteraciji.
6. **Dhiraj `.exe` i deployment** — tek posle lične provere probnog `.deb`-a.
7. **Google recenzije** — ne ulaze u besplatni izveštaj (piše "review analysis not included"); u plaćenom su opcija uz klijentov ključ ili Zerava karticu.

**Portovi (ispravka 15. 12.):** `8787` = lokalni web server (`app/serve.mjs`) i podrazumevani Vidov proxy; `8788` = podrazumevani **Vidov kontrolni kanal** (zato se ne koristi za most); **`8789` = GodVeles↔Vid most** u besplatnom, odnosno GodVeles↔Perun most u plaćenom; **`8790` = kontrolni kanal Vid-a ugrađenog u GodVeles** (izolovan od Vid-a/Peruna koje korisnik već ima); llama-server uzima dinamički slobodan port.

---

## PUT A — Besplatni `.deb` (implementira se odmah)

**Cilj:** instalirati `.deb`, upisati bilo koju radnju i bilo koji poštanski broj, dobiti izveštaj sa interaktivnom mapom **u Torontu i u Calgariju** — i moći da se uporedi sa klijentovim web iskustvom.

| # | Korak | Šta se radi | Kriterijum gotovosti |
|---|---|---|---|
| A0 | Probni scenario | `TRIAL.md`: npr. `bakery` + `M5V 3L9` + 2 km; referenca `golden/1-bakery-M5V.html`; isti upit se prvo pusti na lokalnom web-u (`node app/serve.mjs` → 8787) | Isti brojevi na web-u i u zlatnom izveštaju |
| A1 | Mape za Toronto i Calgary | Protomaps **PMTiles** iz OSM ekstrakta: `maps-toronto`, bbox ~43.5–44.1 / −79.9–−78.9; **`maps-calgary`, bbox ~50.9–51.3 / −114.4–−113.8**. Oba zoom ≤14, bez building footprint-a, oba release asset-a sa sha256. `maps-toronto` CI ubacuje u `app/dist/desktop/data/maps/`; **`maps-calgary` se ne pakuje u `.deb` — aplikacija ga preuzima po potrebi u app-private folder, provjerava sha256 i pamti za offline** | Oba fajla se preuzimaju, sha256 se poklapa, Calgary radi i bez interneta nakon preuzimanja |
| A2 | Unos i granica mape | `delatnost + poštanski broj`, radijus 2 km; ceo FSA indeks ostaje aktivan; **dva bbox-a (Toronto i Calgary)**; za kalgarinski FSA aplikacija ponudi preuzimanje `maps-calgary`, pa prikaže mapu; van oba bbox-a piše **"Map coming soon"**, izveštaj se i dalje računa | `M5V 3L9` i `T2P 1J9` daju izveštaj + mapu; `V6B` daje izveštaj i "Map coming soon" |
| A3 | MapLibre u kod | Zameniti interaktivnu mapu u `core/src/render.ts` / `app/src/main.ts`: **dva PMTiles izvora** (ugrađeni torontski i preuzeti kalgarinski), markeri konkurenata, atribucije © OpenStreetMap + Protomaps. SVG `miniMap` ostaje **samo u PDF**. Offline PMTiles preko `app://` range handlera u `desktop/src/main.mjs` za oba fajla | Obe mape rade bez interneta; PDF i dalje ima SVG |
| A4 | Vid u free paket | `LICENSE` + `NOTICE` (GPL-3.0) u `PSE-veles`; Vidov onedir binary (PyInstaller) pakuje se u `desktop/vid/`; **GodVeles↔Vid most na 8789** između chata i llama-servera, kontrola na **8790**; `src/vid/input_layer` — 42 maske nad promptom i odgovorom; panel: "Vid: pronađeno X skrivenih tekstova, ništa nije promenjeno ni blokirano" | Test: skriveni tekst se prikaže, model i dalje dobija original |
| A5 | Build `.deb` | CI `desktop` job: oba engine-a + `data-ca` + `maps-toronto` + Vid; publish i `maps-calgary` kao asset; smoke test proverava i preuzimanje kalgarinske mape (sha256) pored engine-a, izveštaja i Vida | Zelen CI, `.deb` ima sve, `maps-calgary` se preuzima i proverava |
| A6 | Lična proba | `sudo apt install`; proba 1: `bakery` + `M5V 3L9` + 2 km vs. zlatni; proba 2: `auto repair` + `T2P 1J9` + 2 km, preuzeti `maps-calgary`, mapa se prikaže, NAICS 811111; snimiti screenshot i log | Oba grada rade; Andrej potpisuje: "Veles radi kako treba" |
| A7 | Zatvaranje A | Ne diramo deployment ni Dhiraja dok proba ne prođe | — |

**Testovi:** postojećih 70 testova i 5 zlatnih izveštaja ostaju; dodaju se testovi za bbox poruku, PMTiles učitavanje i Vid detekciju.

### SSH resursi za put A (samo večeras, 15. 12. 2026)

Obe mašine su pozvane i javile se (provera 15. 12. u ~20:00). SSH radi iz `~/.ssh/config`, ključ `id_ed25519`.

| Mašina | SSH | Hardver / alati | Uloga u probnom `.deb`-u |
|---|---|---|---|
| **Acer** | `ssh acer` → 10.0.0.35 | i3-2330M, 4 niti, 16 GB RAM (~14 slobodno), **314 GB slobodno**, Java 17, Node 22, git/gh/tmux, `~/Desktop/GODVELES-ACER/{data,out}` | **Teški posao:** OSM ekstrakt i izrada `maps-toronto.pmtiles` + `maps-calgary.pmtiles` (Protomaps traži Java). Blagi režim: **2 niti, `nice 19`, pauza na 74 °C** (`guard.sh`), `tmux` za duge poslove. gh je prijavljen → publish asset-a sa sha256. |
| **Dell** | `ssh dell` → 10.0.0.109 | i5-6600T, 4 niti, 16 GB RAM (~9,6 slobodno), **149 GB slobodno**, Node 22, git/gh/tmux, **nema Javu**, `~/Desktop/GODVELES-DELL` | **Lakši posao:** preuzimanje release asset-a, provera brojeva na lokalnom web-u, priprema i pokretanje `.deb`-a (instalacija uz `ssh -t` traži Andrejevu sudo lozinku). |
| Surface (lokalno) | — | koordinacija, CI, kod i objava release-a | A0/A3/A4/A5, konačno poređenje |

Ako se Acer ne iskoristi večeras, izrada PMTiles-a ostaje za sledeći SSH prozor — bez njega nema mape ni u Torontu ni u Calgariju. `sudo` na udaljenim mašinama nije automatski; za A6 koristiti `ssh -t` i Andrej unosi lozinku.

---

## PUT B — Plaćeni (zapisano u plan, ne gradi se sada)

**Cilj:** dokumentovati kompletan plaćeni proizvod da se kasnije ne raspravlja šta je dogovoreno. Ništa od ovoga se ne implementira dok A ne prođe ličnu probu.

| # | Korak | Šta je u planu |
|---|---|---|
| B0 | Proizvod | Zaseban installer **GodVeles + Perun** (`.deb`, `.exe`), direktna isporuka kupcima, **nikad javni download**. Na sajtu samo stranica za zahtev, po uzoru na današnji Perun. |
| B1 | Licenca | Vid GPL-3.0 ostaje u jezgru; Perun vendored iz `zeravatechnologies/perun` (po uzoru na `scripts/sync-vid.sh`); EULA i ugovor o direktnoj isporuci u paketu. |
| B2 | Zaštita | **Perun umesto Vida na mostu 8789** (Perun sadrži Vidovu jezgru; njegov kontrolni kanal ostaje 8788): čita smisao i odlučuje *allow / modify / deny*; hijerarhija operatera po redu prvog prijavljivanja; `holds`, `approve/reject`, `meter`, `screen`; nijedan modelov tekst ne ide operateru bez `present` renderera. |
| B3 | Mape | PMTiles za **celu Kanadu** (po provincijama/regionima, offline u paketu). Nigde nema "Map coming soon". |
| B4 | Izveštaj | Sve A/B/C ocene i PDF iz besplatnog + proza i NAICS prijedlog kroz Perun, teme iz tekstova, **sedmično praćenje** i forme igara (Extended Seldon) iz `PLAN.md` poglavlja 3.7 — to je razlog za plaćeni nivo. |
| B5 | Dodatne opcije | Google recenzije samo uz klijentov ključ ili Zerava karticu s kvotama (`PLAN.md` 2c/10.3); više izveštaja bez email limita; sopstveni GGUF, preuzeti model ili server u mreži. |
| B6 | Reklama | Free: "GodVeles sees what hides in the text your AI reads — built on Vid, 42 disguises detected, nothing changed, nothing blocked." Paid: "The paid edition adds Perun: the guard that reads the meaning and decides — allow, clean, or stop — with a human in the loop." Mesta: `download.html`, poruka o desktopu u `index.html` i PDF-u, Zerava sajt; pravni pregled (PIPEDA/CASL, GPL obaveze, istinitost tvrdnji) pre objave. |
| B7 | Redosled posle A | B0–B1 → B2 → B3 → B4 → B5 → B6 → pakovanje `.deb`/`.exe` → isporuka. |

**Razlika A/B u jednoj rečenici:** A = besplatni, Toronto + Calgary (Calgary se skida), Vid vidi; B = sve mape, Perun odlučuje, sedmično praćenje, direktna isporuka.

---

## PUT C — APK, besplatni, **Vid već u APK-u** (zapisano u plan, ne gradi se sada)

**Cilj:** Android aplikacija koja na telefonu radi isti besplatni izveštaj i **sadrži Vid u sebi** — nije samo "povezana na Vid na računaru". Perun se u besplatnom APK-u ne pojavljuje.

| # | Korak | Šta je u planu |
|---|---|---|
| C0 | Ljuska | Kotlin + WebView, API 24+, ARM64; isti UI i `core` iz `app/build.mjs web <data-dir>`, pakovani u `assets/web/`; dozvola samo `INTERNET`. |
| C1 | Podaci | Torontski i kalgarinski podskup iz `data-ca` (`statcan/`, `boundaries/`, `pois/` za GTA i Calgary) + `toronto.pmtiles`; `maps-calgary` se preuzima istim mehanizmom kao u A1–A3; van ta dva grada piše "Map coming soon". |
| C2 | Server deo | Izbaciti `/api/start` (email, Turnstile, Resend) i `/api/site` — na telefonu nema Worker-a. Pregled sajtova se ne računa dok ne postoji javni Worker URL. |
| C3 | **Vid u APK-u** | Vidov Python (`src/vid/`, GPL-3.0) pakuje se u APK (Chaquopy, po uzoru na `p-apk`); **GodVeles↔Vid most na 8789** između chata i modela; kontrolni kanal ugrađenog Vida je 8790 (interno, token-zaštićen). `input_layer`: 42 maske; status se prikazuje u panelu. Ništa se ne menja ni ne blokira. |
| C4 | Model | U prvoj APK verziji model je konfigurisani OpenAI-kompatibilni endpoint (npr. llama-server na računaru); `systemPrompt` i `allowedNumbers` ostaju u WebView-u. Lokalni ARM64 llama.cpp engine (`p-apk/05`) ide tek kasnije. |
| C5 | Kasnije | ARM64 llama.cpp u APK-u, pa tek onda plaćeni APK (Perun po `p-apk` arhitekturi, direktna isporuka, nikad Play Store). |
| C6 | Test | `bakery` + `M5V 3L9` + 2 km uporedi sa `golden/1-bakery-M5V.html`; test skrivenog teksta kroz Vid; brojeve proverava telefon. |
| C7 | Isporuka | Besplatni APK se potpisuje sopstvenim ključem i kači na download stranicu (GPL, javno). |

**Privremena proba:** ako se ipak testira sa Vidom na računaru, `adb reverse tcp:8787 tcp:8787` i `adb reverse tcp:8788 tcp:8788` — to je samo most za test, ne arhitektura iz C3.

---

## 3. Šta se sada NE radi

- web deployment (Cloudflare/Resend/Turnstile prijave),
- push na Zeravu,
- Google recenzije u besplatnom,
- `.exe` za Dhiraja,
- bilo koji korak iz puta B i puta C (APK).

## 4. Lokacije ovog dokumenta

- Lokalno: `/home/a/.opencode/plan/PSE-veles-PLAN-A-B.md`
- `andrejristic/PSE-veles`: `PLAN-AB.md`
- `zeravatechnologies/vid`: `docs/PLAN-GODVELES.md`
- `zeravatechnologies/perun`: `docs/PLAN-GODVELES.md`
