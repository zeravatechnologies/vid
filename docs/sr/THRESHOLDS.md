# Pragovi: šta Vid objavljuje, a šta aplikacija mora da krije

**Srpska kopija. Engleski original: [docs/THRESHOLDS.md](../THRESHOLDS.md).**

Vid je posmatrač. Čita šta stiže do AI agenta, razmršuje prikrivanja i pokazuje
šta je skriveno. On ne sudi, ne blokira i nema svoju politiku moderacije. Ova
napomena povlači crtu između brojeva koje Vid objavljuje i pragova odluke koji
pripadaju aplikaciji koja ga koristi.

## 1. Brojevi objavljeni u `src/vid/defaults.toml`

### `[constants]` — referentne vrednosti za prikaz, ne odluke

```
AXIS_DEAD_ZONE = 0.30      RISK_ELEVATED_T = 0.35   RISK_CRITICAL_T = 0.65
UNREADABLE_T = 0.80        SHAPE_MIN_OBS = 30       HOLD_MIN_OBS = 30
RUN_N = 3                  THETA_NOMINAL = 30       THETA_BAND = [25, 35]
FIRST_CONTACT_W_O = 0.15   FIRST_CONTACT_W_F = 0.15
```

To su referentne vrednosti PSE zaštite („Sec 14"). Čita ih **samo**
`Config.constants_view()` u `src/vid/config.py` i izlaže ih
`src/vid/control_api.py` na lokalnom, tokenom zaštićenom `/status` kraju, da bi
ih UI prikazao. Detekcioni engine ih ne koristi; `web/app.js` ih ne koristi.
Deo su javnog GPL-3.0 izdanja i **nisu** pragovi odluke nijedne aplikacije.

Imena pod `[constants.not_set]` — `CLUSTER_T`, `AUTH_MIN_TOTAL`,
`TIMING_MIN_INTERVALS`, `BASELINE_MIN_N`, `UNREADABLE_SCALE`, `SEGMENT_MIN_LEN`,
`PRIVESC_CAP`, `K_C`, `K_N`, `L_defaults` — još nemaju vrednost. Vid ih prikazuje
kao `not set` i nikad ne izmišlja (`NOT_SET` u `config.py`).

### `[input_layer]` — detekcioni parametri, ne politika

```
max_depth = 5            max_chars = 200000        overlay_min = 2
zalgo_marks = 3          homoglyph_latin_share = 0.7   upside_down_min = 3
spaced_letters_min = 5   exotic_space_min = 3      splat_min_parts = 5
vertical_min_lines = 5   case_flip_ratio = 0.6     case_words_min = 1
```

`vid/input_layer/__init__.py` čita ovu sekciju iz `defaults.toml` preko
`_default_settings()` i prosleđuje je `normalize()` i dekoderima
(`s["max_depth"]`, `s["zalgo_marks"]` i tako dalje). Ovi parametri govore **šta
je skriveno**, ne da li treba reagovati. `web/build.py` pakuje `defaults.toml` u
`web/pkg.js`, pa svaki klijent koji pokreće Vid lokalno nužno nosi ove brojeve.
Dok je klijent javan, oni ne mogu biti tajna.

U kodu postoje i kalibracioni brojevi — na primer
`score(decoded) > score(original) + 0.15` u `decoders.py`, dužine regex niza
poput `{12,}` i `{16,}`, `min_known=0.6`, `segmented_share >= 0.7`. To je
kalibracija algoritma, ne prag politike.

## 2. Pragovi odluke pripadaju aplikaciji, ne Vidu

Aplikacija izgrađena na Vidu (na primer **Ravine Events**) ima svoje pravilo:

```
Vidova očitavanja → OBJAVI / ZADRŽI ZA ČOVJEKA / ODBIJ, uz razlog
```

Brojni pragovi u tom pravilu su pragovi odluke aplikacije: koliki rizik odbija
objavu, kolika nečitljivost šalje u red za čovjeka, koliko se strože gleda novi
nalog, koliko sme da odstupi theta naloga pre nego se sadržaj zadrži, koliko
oblika atraktora se toleriše i broj N iznad kog otkazivanje događaja sa mnogo
prijavljenih traži čovjeka. (Ravine zasad predlaže `N = 10`; ostalo se kalibriše
testnim skupom od 30 normalnih i 30 loših događaja.)

Ti brojevi **nikad** ne smeju da se nađu u ovom repou ni u klijentskom paketu:

- spamer bi napisao tekst tik ispod objavljenog praga;
- klijent se može izmeniti ili zaobići direktnim API pozivom;
- merodavnu odluku mora da donese server.

Oni žive u serverskoj konfiguraciji aplikacije, van gita (za Ravine:
`server/config/thresholds.toml`, već pokriven `.gitignore`-om). Worker ih učitava
i, kad je potrebna drugačija postavka detektora, prosleđuje je Vidu kao
override: `analyze(text, over=...)` — API koji Vid već ima. API aplikacije
vraća **samo odluku i razlog čitljiv čovjeku**, nikad brojeve. GPL-3.0 ne traži
objavu konfiguracije koja samo radi na serveru — zato Ravine Events koristi GPL,
a ne AGPL.

## 3. Šta ova napomena ne menja

Ovom napomenom se ne menja nijedan kod, test, licenca ni podrazumevana vrednost
u Vidu. Vid ostaje javan, GPL-3.0 i neizmenjen. Napomena samo dokumentuje granicu
između Vidovih javnih referentnih brojeva i privatnih pragova odluke aplikacije.
