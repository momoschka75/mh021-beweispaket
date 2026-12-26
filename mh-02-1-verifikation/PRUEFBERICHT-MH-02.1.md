# MH-02.1 – Vollständiger Reproduktions- und Verifikationsbericht

Auftrag: Gesamtauftrag MH-02.1. Ausführung: Freebuff, frischer Lauf in getrennter, netzwerkisolierter Umgebung. Berichtsstand: 2026-12-25 (UTC).

## 1. Executive Summary

| Prüfpunkt | Status | Nachweis |
|---|---|---|
| Dateiintegrität (27 Dateien, 2 Manifeste) | **PASS** | 27/27 SHA-256 PASS; `manifest-mh02.sha256` 13/13 OK; `SHA256SUMS.txt` 10/10 OK; `file-inventory.json`, `manifest-checks.json` |
| Sicherheitsprüfung und Isolation | **PASS** | keine Netzwerk-/Shell-/Env-/Dynamic-Code-/destruktiven Aufrufe in 8 Python-Dateien; Lauf in `unshare -Un`, UID `nobody`, Netz nicht erreichbar; `security-review.json` |
| Tests frisch ausgeführt | **PASS** | 13/13 OK, 0 failed/skipped/errors, Exit 0, Laufzeit 0.476 s; `console/test-run.log` |
| Analyse reproduziert | **PASS** | Exit 0; `vergleich.csv` byteidentisch; `ergebnis.json` und `raw/lauf.txt` nur Zeitstempel verschieden, semantisch identisch; `comparison.json` |
| Fachliche Methodik der Zeitgrenze | **PASS** | 5/5 Grenzfälle PASS; 3000/3000 Trades gegen unabhängige Brute-Force-Formel PASS; Regel im Ausführungspfad `lauf.py:57`; `boundary-check.json` |
| Ergebnisqualität und Grenzen | **PASS** | Zukunftskerzen-Test bestanden; fehlende Preise/Zeitstempel/Status korrekt; 424-Mint-, 18-Sekunden-Grenze im Bericht offengelegt; Aussage zu 92 Tagen **NOT_VERIFIED** (nicht Gegenstand des Samples) |
| Unabhängige Prüfung durch Dritte | **NOT_VERIFIED** | Freebuff hat das Repository/die Übergabe bereitgestellt; dieser Lauf ist ein frischer Ausführungslauf, keine unabhängige Drittprüfung |

Kernzahlen des frischen Laufs: 3011 Events, 3000 Trades, 424 Mints, 11 Kerzen; Status alt/neu jeweils `NOT_VERIFIED: 417`, `NO_HIT: 7`, `HIT: 0`, Kandidaten `0`; Replikation MH-02: 424 Mints, 7632 Felder, 0 Abweichungen; 212 Mints mit korrigierten USD-Werten (+0.1757 %).

## 2. Eingefrorener Commit und Ausführungsumgebung

- Repository: https://github.com/momoschka75/mh021-originale
- Commit: `466ccb48071f3ce64e4e49a33f01ba811b740169` (vollständiger SHA; `git checkout` auf diesen Commit, detached HEAD)
- Python: 3.12.3; OS/Architektur: Linux x86_64, Kernel 7.0.0-38-generic
- UTC-Start: 2026-12-25T20:36:37Z; Bericht erzeugt: 2026-12-25T20:40:54Z
- Arbeitsverzeichnisse: `verify-work/frozen` (unveränderlicher Klon), `verify-work/test-copy` (Tests), `verify-work/run-copy` (Lauf); Arbeitskopien getrennt vom Original.
- Git-Status vor Ausführung: `clean (detached HEAD)`
- Geprüfte Dateien: 27 (`files/mh02`: 16, `files/mh-02-1`: 11); im Repository zusätzlich `README.md` und `.github/workflows/fetch.yml` (nicht Teil der 27).
- Ausgeführte Skripte: `files/mh-02-1/tests/test_mh021.py`, `files/mh-02-1/scripts/lauf.py`. Keine Änderungen am GitHub-Original, keine Commits, keine Änderungen an den Originaldateien.

Isolation: `unshare -Un` (neuer User- und Netzwerk-Namespace) je Lauf, `env -i`, `PYTHONDONTWRITEBYTECODE=1`, getrennte Kopien. Im Namespace: UID `65534(nobody)`, `connect_ex(1.1.1.1:443)=101`, DNS `gaierror -3`; Host-Prozess als unprivilegierter Benutzer. `unshare -n` allein war nicht erlaubt (EPERM), `unshare -Un` war erlaubt; siehe `console/isolation-check.log`.

## 3. Sicherheitsprüfung vor Ausführung

- Alle 8 Python-Dateien statisch per AST und Quelltextprüfung geprüft. Ergebnis: **keine** Netzwerkaufrufe, **keine** Shell-/Subprozessaufrufe, **kein** Zugriff auf Umgebungsvariablen/Zugangsdaten, **keine** dynamische Codeausführung (`exec`/`eval`/`compile`/`__import__`), **keine** destruktiven Dateioperationen (`remove`/`unlink`/`rename`/`chmod`/`shutil`).
- Schreiboperationen sind lokale Dateien innerhalb des jeweiligen Projektordners: `lauf.py` schreibt `vergleich.csv` (L143), `ergebnis.json` (L276), `raw/lauf.txt` (L315) und legt `raw/` an (L47). `test_mh021.py` und `mh021_auswertung.py` schreiben nichts. Die übrigen Skripte (`bericht.py`, `build_pdf.py`, `mh02_auswertung.py`, `mh02_sol_usd.py`, `mh02_tests.py`) wurden nicht ausgeführt; ihre Schreibziele sind lokale Projektdateien. `build_pdf.py` importiert das Drittmodul `markdown` (nicht für Tests/Lauf erforderlich).
- Keine `coinbase.headers`, `.env`, API-Key-, Passwort-, Token- oder privaten Schlüsseldateien ausgeführt oder in das Transferpaket aufgenommen. Keine Secrets im Code gefunden; `token` in Daten/Text meint Krypto-Token. `coinbase.headers` enthält weiterhin einen Cloudflare-Header/Cookie (`__cf_bm`) und `mh02-lauf.txt` ist weiterhin ein Laufprotokoll/Log; beide Ausschlussgründe treffen weiter zu, beide wurden im 27-Datei-Inventar erfasst und nicht ausgeführt. Details: `security-review.json`.

## 4. Vollständiges Datei-Inventar (27 Dateien)

| Pfad | Bytes | SHA-256 (frisch berechnet) | Vergleich |
|---|---:|---|---|
| `files/mh-02-1/REPORT.md` | 15254 | `34104497d379ba9df2f06511b3ecc57b976e5c914ae4a50c586b7aba1ea435c3` | PASS |
| `files/mh-02-1/REPORT.pdf` | 40122 | `90ae09315a858b5a5f77abc5f5d4508c5ae810e1616c5f794e2dc331d05880b6` | PASS |
| `files/mh-02-1/SHA256SUMS.txt` | 848 | `7d570cf8d9531bb3e09c7a6fb4ed7107251dfecacd79e912c121463133407c3b` | PASS |
| `files/mh-02-1/ergebnis.json` | 5165 | `ee3d3b2aabe3ef9dbd4156b94ad124e0a8dfc0950576bdc4aec4a919c46e20b6` | PASS |
| `files/mh-02-1/raw/lauf.txt` | 2185 | `d190627d9a9035054c15e1891b218342dbba8c8544eec1df001e5eef5a42e2b3` | PASS |
| `files/mh-02-1/scripts/bericht.py` | 26604 | `c657e0d8b4feb086f048349cd506c122c40798e3f98265cef8ef2418d272948a` | PASS |
| `files/mh-02-1/scripts/lauf.py` | 17821 | `1f785f9432690a3517a0f7950f17f2cebce027f18ed42999f4bc90b35d38577c` | PASS |
| `files/mh-02-1/scripts/mh021_auswertung.py` | 10276 | `f1059772ea682b8e5287bbef02aaca14dfadc7f81eb87af6c7b1f1fed6165631` | PASS |
| `files/mh-02-1/tests/test_mh021.py` | 14682 | `3debd7326285abb7c79637e1a817951de46c2b3a72d766d6d1acfacaa66ae048` | PASS |
| `files/mh-02-1/tests/testergebnis.txt` | 1801 | `1e5cf0c1fbbffc0e757d09fdb8c4035a7a3933c68beab20bc63632fe937b2743` | PASS |
| `files/mh-02-1/vergleich.csv` | 120437 | `0fa846919aaa0ad835a2837898ea2ee23e4dfff03c64d96d38432f6ce5ec6fa2` | PASS |
| `files/mh02/MH-02-PRUEFBERICHT.html` | 118559 | `10e79986dd8037e956433d1b938b95ff87c33d7ce79cede27059c57104f77055` | PASS |
| `files/mh02/MH-02-PRUEFBERICHT.md` | 11121 | `042a11385f45223aca88806ae67aca8281805d9bef96614481b19dc8e80692a6` | PASS |
| `files/mh02/MH-02-PRUEFBERICHT.pdf` | 289833 | `b7c5384847757c444fbd23640521f9855de7c6908d784ecde040d37d7d989f8b` | PASS |
| `files/mh02/build_pdf.py` | 3061 | `a0da423dc0adf82ab7895487d38f869be21a85b99fcac8b00d768f9802735bbb` | PASS |
| `files/mh02/coinbase-solusd-1m.json` | 540 | `fb939b11c116e29d1cee4e020cc0c50e4176aafa4555ae1e11d5bcbf79337fe4` | PASS |
| `files/mh02/coinbase.headers` | 1453 | `823835a7c14c1f7ac31229b0481f78ab25e264aed607b8484514b899a9e71bc3` | PASS |
| `files/mh02/manifest-mh02.sha256` | 1106 | `4c7fac0226f5159b417404965bedc38ab8ecb60eafa74a574acfb36c97447079` | PASS |
| `files/mh02/mh02-ergebnis.json` | 293261 | `9ebe9a59137d0c8f30aec36e5a0b9fc78d130cf52095c38c4f0ab1df71a6c714` | PASS |
| `files/mh02/mh02-lauf.txt` | 4072 | `36a4128666022d223c43042cfca486843c9a3cc27acb209913141332945986e8` | PASS |
| `files/mh02/mh02-mints.csv` | 80795 | `440fbeeb494ba7f6ae1f7f90177b4af14b0948e131c612e789b1d44ec7956215` | PASS |
| `files/mh02/mh02_auswertung.py` | 15073 | `bb1e9ca47257e933e8ce56784d48aa35d0d68dbf795d831f4a1b13d736fb2acf` | PASS |
| `files/mh02/mh02_sol_usd.py` | 2360 | `73f1a83da60d79dd09973b39cd064881951e1a065a556de5902823e3e8abaf66` | PASS |
| `files/mh02/mh02_tests.py` | 9616 | `7a8ff1099d175f886a914ca7b111ad449839a61bb3ae7e0c69bcdb84bc164e82` | PASS |
| `files/mh02/okx-solusdt-1m.json` | 4028 | `48bfdb36bf9b6ac330f7e965d629b235c1d760ba3832906fa902b8bddfe857fb` | PASS |
| `files/mh02/sol-usd-kurse.json` | 3342 | `b6ff7288a1449df154d6f1b12207211e393db5d887411df4d77a601ae952a90b` | PASS |
| `files/mh02/solana-sample.jsonl` | 1717656 | `c86c137ead1dfb0c3dbee02d7a2024151790db19a8c3000da2157d6159fdc0aa` | PASS |

Ausgelassen aus dem Transferpaket, aber im Inventar geprüft: `files/mh02/coinbase.headers` (HTTP-Header mit Cloudflare-Cookie; nicht ausgeführt) und `files/mh02/mh02-lauf.txt` (Laufprotokoll/Log; nicht ausgeführt). `files/mh-02-1/scripts/__pycache__` ist kein Bestandteil des Commits/der 27 Dateien. Keine Datei wurde stillschweigend weggelassen.

## 5. SHA-256-Prüfergebnisse

- Alle 27 Dateien im eingefrorenen Commit wurden frisch gehasht und mit dem festgelegten Originalstand (Transfermanifest mit 25 enthaltenen + 2 ausgeschlossenen Dateien) verglichen: **27/27 PASS**, 0 Abweichungen (`file-inventory.json`).
- Die 27 Hashes stehen in Abschnitt 4; die SHA-256-Werte wurden im Prüfprozess neu berechnet, nicht aus früheren Berichten übernommen.

## 6. Prüfung der beiden Originalmanifeste

| Manifest | Befehl | Erwartet | OK | Fehler | Exit | Status |
|---|---|---:|---:|---:|---:|---|
| `files/mh02/manifest-mh02.sha256` | `(cd files/mh02 && sha256sum -c manifest-mh02.sha256)` | 13 | 13 | 0 | 0 | **PASS** |
| `files/mh-02-1/SHA256SUMS.txt` | `(cd files/mh-02-1 && sha256sum -c SHA256SUMS.txt)` | 10 | 10 | 0 | 0 | **PASS** |

Vollständige Protokolle: `console/manifest-mh02-check.log`, `console/SHA256SUMS-check.log`; maschinenlesbar: `manifest-checks.json`. Keine Abweichungen.

## 7. Tatsächliches Testprotokoll (frisch)

- Befehl: `PYTHONDONTWRITEBYTECODE=1 python3 files/mh-02-1/tests/test_mh021.py -v` in `verify-work/test-copy` (isolierte Kopie, `unshare -Un`, `env -i`).
- Start/Ende UTC: 2026-12-25T20:37:40Z bis 2026-12-25T20:37:41Z; Exit-Code: 0; unittest-Laufzeit: 0.476s.
- Ergebnis: **13 Tests, 13 bestanden, 0 fehlgeschlagen, 0 Fehler, 0 übersprungen, 0 Warnungen; Statuszeile `OK` vorhanden: True**.
- Vollständige Ausgabe: `console/test-run.log` (d0c64cb93cf0efd797f39b40b61c011abed290bf90c2f7ea4c4ad1c0612e18b1); 13 Testnamen und Ergebnis `Ran 13 tests in 0.476s / OK` enthalten.
- Vergleich mit gelieferter `tests/testergebnis.txt`: inhaltlich gleich; einziger Unterschied ist die Laufzeitzeile `0.303s` → `0.476s` (normale Laufzeitschwankung). Die gelieferte Datei wurde nicht als Ersatz für den neuen Lauf verwendet.

## 8. Tatsächliches Reproduktionsprotokoll (`lauf.py`)

- Befehl: `PYTHONDONTWRITEBYTECODE=1 python3 files/mh-02-1/scripts/lauf.py` in `verify-work/run-copy` (separate isolierte Kopie; Originale nicht verändert).
- Isolierung: unshare -Un + env -i + PYTHONDONTWRITEBYTECODE=1; UID im Namespace nobody; Netzwerk nicht erreichbar.
- Start/Ende UTC: 2026-12-25T20:37:49Z bis 2026-12-25T20:37:49Z (Start und Ende in derselben UTC-Sekunde; Laufzeit unter 1 Sekunde); Exit-Code: 0; stderr: 0 Bytes.
- Vollständige Konsole: `console/lauf-run.log` (2186 Bytes, SHA-256 `95a0a8aac65f0c1d0e60c82228e47159ac7883551c05617ecfc95791508092e5`).
- Erzeugte/berührte Dateien und Hashes:
| Datei (im Laufkopie-Verzeichnis) | Bytes | SHA-256 |
|---|---:|---|
| `files/mh-02-1/ergebnis.json` | 5165 | `c8681bb2315e2ed7095c51cf09a6c2c12650d9a86eaf32056ef7df21abb18973` |
| `files/mh-02-1/vergleich.csv` | 120437 | `0fa846919aaa0ad835a2837898ea2ee23e4dfff03c64d96d38432f6ce5ec6fa2` |
| `files/mh-02-1/raw/lauf.txt` | 2185 | `27b96f55537381c9d47c4e13bde626d2a936d8473a77dbc90d42a1e6b7e3fd50` |
- `git status` nach dem Lauf: nur `files/mh-02-1/ergebnis.json` und `files/mh-02-1/raw/lauf.txt` geändert; `vergleich.csv` unverändert; keine weiteren Dateien erzeugt; `frozen` unverändert. Die erzeugten Dateien liegen zusätzlich unter `reproduced/` (ergebnis.json, vergleich.csv, lauf.txt).

Kernausgabe des Laufs:
```
Datenbasis: 3011 Events, 3000 Trades, 424 Mints, 11 Kerzen (Coinbase SOL-USD 1m)
Handelszeitraum: 2026-12-11T14:00:00Z bis 2026-12-11T14:00:17Z; alle Trades in Minute 14:00 UTC: 3000
Kurs alt (14:00): 56.92; Kurs neu (13:59): 57.02; Aenderung: 0.1757 %
Replikation MH-02 mit alter Fassung: 424 Mints, 7632 Felder verglichen, Abweichungen: 0 -> OK
alt: {"NOT_VERIFIED": 417, "NO_HIT": 7}; HIT: 0; Kandidaten: 0
neu: {"NOT_VERIFIED": 417, "NO_HIT": 7}; HIT: 0; Kandidaten: 0
Aenderungen: status_geaendert 0; reasons_geaendert 0; first_usd_geaendert 212; max_usd_geaendert 212; multiple_geaendert 0; betroffene_mints 212; nicht_betroffen 212
```

## 9. Vergleich der erzeugten Ergebnisse mit den gelieferten Ergebnissen

| Datei | Geliefert (SHA-256) | Reproduziert (SHA-256) | Byte-Gleichheit | Fachliche Gleichheit |
|---|---|---|---|---|
| `files/mh-02-1/ergebnis.json` | `ee3d3b2aabe3ef9dbd4156b94ad124e0a8dfc0950576bdc4aec4a919c46e20b6` | `c8681bb2315e2ed7095c51cf09a6c2c12650d9a86eaf32056ef7df21abb18973` | nein | ja, nur Zeitstempel verschieden |
| `files/mh-02-1/vergleich.csv` | `0fa846919aaa0ad835a2837898ea2ee23e4dfff03c64d96d38432f6ce5ec6fa2` | `0fa846919aaa0ad835a2837898ea2ee23e4dfff03c64d96d38432f6ce5ec6fa2` | ja | ja |
| `files/mh-02-1/raw/lauf.txt` | `d190627d9a9035054c15e1891b218342dbba8c8544eec1df001e5eef5a42e2b3` | `27b96f55537381c9d47c4e13bde626d2a936d8473a77dbc90d42a1e6b7e3fd50` | nein | ja, nur Zeitstempel verschieden |

- `vergleich.csv`: **byteidentisch** (120437 Bytes, Hash `0fa846919aaa0ad835a2837898ea2ee23e4dfff03c64d96d38432f6ce5ec6fa2`).
- `ergebnis.json`: einziger struktureller Unterschied ist `/erstellt_utc` (`2026-12-25T15:21:23Z` → `2026-12-25T20:37:49Z`); ohne dieses Feld semantisch gleich (kanonischer SHA-256 `38efde0b82340befe052b331ba710934ce9ad4c302b6e16565fa0210b4a3e677`).
- `raw/lauf.txt`: einziger Unterschied ist Zeile 2 `Zeit (UTC)` (`15:21:23Z` → `20:37:49Z`); normalisiert semantisch gleich (SHA-256 `5daf1f1d2048d1e0b203f69a8202426779761a24d1f86524e82788b1023644d2`).
- Bewertung: **Analyse reproduziert = PASS**; die Abweichungen sind ausschließlich Laufzeit-/Zeitstempel und keine fachlichen Abweichungen. Keine erfundene oder übernommene Erfolgsbehauptung.

## 10. Fachliche Prüfung der Zeitgrenze

- Implementierung: `files/mh-02-1/scripts/mh021_auswertung.py:33-39` (`rate_minute`): für `previous_closed` gilt `k = (int(time_ms) - 1) // 60000; return k * 60 - 60`. Der Kommentar/Code fordert `m + 60 < t` (L12). `evaluate_mint` verwendet `rate_minute(mode, t["time"])` für die Zeitreihe (L159) und für den ersten Buy (L181). `files/mh-02-1/scripts/lauf.py:57` ruft `A.evaluate(..., mode="previous_closed", check_time=True)` auf; damit ist die Regel im tatsächlichen Analysepfad und nicht nur in isolierten Tests aktiv.
- Unabhängige Grenzfallprüfung (Import des tatsächlichen Moduls, isoliert ausgeführt; `console/boundary-check.log`, `boundary-check.json`):
| Trade-Zeit UTC | gewählte Kerze (Ist) | erwartet | Status |
|---|---|---|---|
| 14:00:00.000 | 13:58 | 13:58 | **PASS** |
| 14:00:00.001 | 13:59 | 13:59 | **PASS** |
| 14:00:59.999 | 13:59 | 13:59 | **PASS** |
| 14:01:00.000 | 13:59 | 13:59 | **PASS** |
| 14:01:00.001 | 14:00 | 14:00 | **PASS** |
- Zusätzlich für alle 3000 Trades mit den echten Kurskerzen verglichen: gewählte Minute = größte Kerze m mit `(m+60)*1000 < t`; **0 Abweichungen**.
- Testfälle decken die Grenzen ab: `test_01` (`14:00:00.000` → 13:58; `14:00:00.001` → 13:59), `test_03` (`14:00:59.999`, `14:01:00.000` → 13:59; `14:01:00.001` → 14:00), `test_06` (Unabhängigkeit von aktueller/zukünftiger Kerze), `test_12`/`test_13` (Echtdaten). Alle 13 Tests bestanden.
- Zusätzlicher Zukunftstest auf echten Daten: alle Kerzen ab 14:00 UTC auf 999.0 geändert; Ergebnisse der neuen Fassung (Status und alle Zeilen) unverändert; alte Fassung ändert sich (Gegenprobe). Siehe `console/data-quality-check.log`.

## 11. Ergebnisqualität, Grenzen und Abweichungen

**Geprüfte Qualitätskriterien:**
- **Zukunftsdaten ausgeschlossen:** Implementierung `m+60<t`; Grenzfälle PASS; Test 06; unabhängiger Zukunftskerzen-Test PASS.
- **Fehlende Kursdaten:** 467 Trades mit `price=null`; 67 Mints mit Grund `fehlender_preis`; fehlende vorherige Kerze setzt `vorherige_kerze_fehlt` und `NOT_VERIFIED`; keine Schätzung. Im echten Datensatz 0 fehlende vorherige Kerzen.
- **Zeitstempel/Zeitzonen:** `valid_time` prüft `time` (int >= 0) und `timestamp == time // 1000`; alle 3000 Trades gültig; Ausgabezeiten in UTC (`datetime(..., timezone.utc)`); Datenzeitraum 14:00:00–14:00:17 UTC.
- **Keine stillen Datenverluste:** doppelte Zeilen werden gezählt und als `doppelte_zeile` markiert; unklare Zeitstempel, fehlende Preise, Token-Quote, fehlende Signatur/Kerze führen zu `NOT_VERIFIED`; im Sample 0 exakte Duplikate, 0 leere Signaturen. Einschränkung: `missing_rate`/`missing_time` werden intern gezählt und über Gründe sichtbar, aber nicht als separate Felder pro Mint ausgegeben; im Sample 0 Fälle.
- **Statuswerte:** `status = NOT_VERIFIED` bei Gründen, sonst `HIT` bei `multiple >= 11.0`, sonst `NO_HIT`; im Lauf 0 HIT, 7 NO_HIT, 417 NOT_VERIFIED (alt und neu gleich).
- **Grenzen des 424-Mint-Samples:** 3011 Events/3000 Trades/424 Mints, nur 18 Sekunden am 2026-12-11 14:00 UTC; 11 Kerzen; 467 fehlende Preise, 50 Token-Quote-Trades; REPORT.md weist diese Grenzen aus (Abschnitt 7) und leitet keine Aussage über den 92-Tage-Zeitraum ab; die Aussage zu 92 Tagen ist **NOT_VERIFIED** (nicht Gegenstand dieses Samples).

**Abweichungen/Fehler:**
- Keine funktionalen Fehler, keine Testfehler, keine Manifestfehler, kein Sicherheitsfund.
- Abweichung 1 (Zeitstempel): `ergebnis.json` `/erstellt_utc` 15:21:23Z → 20:37:49Z; sonst identisch.
- Abweichung 2 (Zeitstempel): `raw/lauf.txt` Zeile 2 `Zeit (UTC)` 15:21:23Z → 20:37:49Z; sonst identisch.
- Abweichung 3 (Laufzeit): frisches Testprotokoll `Ran 13 tests in 0.476s` statt geliefert `0.303s`; Inhalt/Ergebnis gleich.
- Beobachtung (kein Fehler): `lauf.py` übernimmt den Teststatus aus der mitgelieferten `tests/testergebnis.txt` (Feld `tests` in `ergebnis.json`), nicht aus dem neuen Testprotokoll; der frische Testlauf wurde separat ausgeführt und dokumentiert. `lauf.py:173` berechnet `missing_prev` ungenutzt; `edge["trades_ohne_vorherige_kerze"]` wird danach neu gesetzt (keine Auswirkung).
- `bericht.py`, `build_pdf.py`, `mh02_auswertung.py`, `mh02_sol_usd.py`, `mh02_tests.py` wurden nicht ausgeführt; dadurch wurden REPORT/PDF nicht neu erzeugt und keine neuen Daten beschafft.

## 12. Nicht durchgeführte oder nicht beweisbare Prüfungen

- Unabhängige Drittprüfung: **NOT_VERIFIED** – Freebuff ist Bereitsteller der Dateien und führte diesen Lauf selbst aus; das ist ein frischer Ausführungslauf in getrennter Umgebung, keine unabhängige Drittprüfung.
- Die Skripte `bericht.py`, `build_pdf.py`, `mh02_auswertung.py`, `mh02_sol_usd.py`, `mh02_tests.py`: nicht ausgeführt (**NOT_VERIFIED** für deren Laufzeitverhalten).
- 92-Tage-Gesamtzusammenhang/Gewinnerzahlen außerhalb des 424-Mint-Samples: **NOT_VERIFIED**; nicht Bestandteil der Daten und ausdrücklich nicht behauptet.
- Netzwerkzugriffe: nicht möglich (isolierter Netzwerk-Namespace); es wurden keine externen Daten beschafft (**NOT_APPLICABLE** für diesen Auftrag).
- Keine Aussage über Produktionssysteme oder Server; keine Serverzugriffe.

## 13. Abschließende Bewertung (strikt getrennt)

| Ebene | Status | Begründung |
|---|---|---|
| Dateiintegrität | **PASS** | 27/27 Dateien, 2 Manifeste 13/13 und 10/10, frische Hashes |
| Sicherheit/Isolation | **PASS** | statische Prüfung ohne Findings; Ausführung als `nobody` ohne Netz |
| Tests bestanden | **PASS** | 13/13 OK, Exit 0, 0 Fehler/Übersprünge |
| Analyse reproduziert | **PASS** | Exit 0; CSV byteidentisch; JSON/Protokoll nur Zeitstempel; semantisch gleich |
| Fachliche Methodik bestätigt | **PASS** | Zeitregel im Ausführungspfad; 5/5 Grenzfälle; 3000/3000 Trades; Zukunftstest |
| Unabhängige Prüfung durch Dritte | **NOT_VERIFIED** | dieser Lauf ist kein Drittnachweis |

Gesamturteil: **PASS für Dateiintegrität, Sicherheit, Testausführung, Reproduktion und fachliche Methodik im Scope des 424-Mint-Samples; NOT_VERIFIED für unabhängige Drittprüfung und für Aussagen außerhalb dieses Samples.** Die endgültige Bewertung als unabhängiger Prüfer bleibt beim Auftraggeber.

## Anhang: Beweisdateien

Alle Pfade relativ zu `files/mh-02-1-verifikation/`. Die SHA-256-Liste der Beweisdateien steht in `EVIDENCE-SHA256SUMS.txt` (ohne sich selbst).
- `execution-evidence.json` – maschinenlesbare Gesamtevidenz
- `environment.json`, `file-inventory.json`, `manifest-checks.json`, `security-review.json`
- `test-run-meta.json`, `lauf-run-meta.json`, `comparison.json`, `boundary-check.json`
- `console/test-run.log`, `console/lauf-run.log`, `console/manifest-mh02-check.log`, `console/SHA256SUMS-check.log`, `console/boundary-check.log`, `console/data-quality-check.log`, `console/diff-lauf.log`, `console/diff-testergebnis.log`, `console/isolation-check.log`
- `reproduced/ergebnis.json`, `reproduced/vergleich.csv`, `reproduced/lauf.txt`
