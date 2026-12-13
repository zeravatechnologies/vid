# Thresholds: what Vid publishes and what an application must keep secret

**English original. Serbian copy: [docs/sr/THRESHOLDS.md](sr/THRESHOLDS.md).**

Vid is a watcher. It reads what reaches an AI agent, undoes disguises and shows
what was hidden. It does not judge, it does not block, and it does not own a
moderation policy. This note draws the line between the numbers Vid publishes
and the decision thresholds that belong to the application using it.

## 1. The numbers published in `src/vid/defaults.toml`

### `[constants]` — reference values for the UI, not decisions

```
AXIS_DEAD_ZONE = 0.30      RISK_ELEVATED_T = 0.35   RISK_CRITICAL_T = 0.65
UNREADABLE_T = 0.80        SHAPE_MIN_OBS = 30       HOLD_MIN_OBS = 30
RUN_N = 3                  THETA_NOMINAL = 30       THETA_BAND = [25, 35]
FIRST_CONTACT_W_O = 0.15   FIRST_CONTACT_W_F = 0.15
```

These are the PSE guard reference values ("Sec 14"). They are read **only** by
`Config.constants_view()` in `src/vid/config.py` and exposed through
`src/vid/control_api.py` on the local, token-protected `/status` endpoint so
the UI can display them. The detection engine does not use them; `web/app.js`
does not use them. They are part of the public GPL-3.0 release and are **not**
decision thresholds of any application.

Names under `[constants.not_set]` — `CLUSTER_T`, `AUTH_MIN_TOTAL`,
`TIMING_MIN_INTERVALS`, `BASELINE_MIN_N`, `UNREADABLE_SCALE`, `SEGMENT_MIN_LEN`,
`PRIVESC_CAP`, `K_C`, `K_N`, `L_defaults` — have no value yet. Vid reports them
as `not set` and never invents one (`NOT_SET` in `config.py`).

### `[input_layer]` — detection parameters, not policy

```
max_depth = 5            max_chars = 200000        overlay_min = 2
zalgo_marks = 3          homoglyph_latin_share = 0.7   upside_down_min = 3
spaced_letters_min = 5   exotic_space_min = 3      splat_min_parts = 5
vertical_min_lines = 5   case_flip_ratio = 0.6     case_words_min = 1
```

`vid/input_layer/__init__.py` reads this section from `defaults.toml` through
`_default_settings()` and passes it to `normalize()` and the decoders
(`s["max_depth"]`, `s["zalgo_marks"]`, and so on). These parameters say **what
is hidden**, not whether to act on it. `web/build.py` packages `defaults.toml`
into `web/pkg.js`, so any client that runs Vid locally necessarily carries
them. They cannot be secret while the client is public.

There are also calibration numbers written directly in the code — for example
`score(decoded) > score(original) + 0.15` in `decoders.py`, regex run lengths
such as `{12,}` and `{16,}`, `min_known=0.6`, `segmented_share >= 0.7`. These
are algorithm calibration, not policy cutoffs.

## 2. Decision thresholds belong to the application, not to Vid

An application built on Vid (for example **Ravine Events**) has its own rule:

```
Vid readings -> PUBLISH / HOLD FOR A HUMAN / REJECT, with a reason
```

The numeric cutoffs in that rule are the application's decision thresholds:
how much risk rejects a post, how much unreadability sends it to the human
queue, how strictly a first-time account is treated, how far an account's
theta may drift before its content is held, how many attractor forms are
tolerated, and the number N above which cancelling an event with many RSVPs
requires a person. (Ravine currently proposes `N = 10`; the rest are calibrated
with a test set of 30 normal and 30 bad events.)

Those numbers must **never** appear in this repository or in any client bundle:

- a spammer would write text just below a published cutoff;
- a client can be modified, or bypassed with a direct API call;
- the authoritative decision must be made on the server.

They live in the application's server configuration, outside git (for Ravine:
`server/config/thresholds.toml`, already covered by `.gitignore`). The worker
loads them and, where a different detector setting is needed, passes it to Vid
as an override: `analyze(text, over=...)` — an API Vid already provides. The
application API returns **only the decision and a human-readable reason**, never
the numbers. GPL-3.0 does not require publishing configuration that only runs on
a server; that is why Ravine Events uses GPL and not AGPL.

## 3. What this note does not change

No code, test, licence or default value in Vid is modified by this note. Vid
stays public, GPL-3.0 and unchanged. The note only documents the boundary
between Vid's published reference numbers and an application's private
decision thresholds.
