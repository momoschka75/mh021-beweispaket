# MH-02.1 – Beweispaket (Freebuff-Prüflauf)

Dies ist der Prüflauf von Freebuff, keine unabhängige Drittprüfung.

## Abruf

- **Vollständige Dateiliste** (23 Dateien mit Größe, SHA-256 und Abruflink):
  https://dpaste.com/HUL82UDG4.txt
  SHA-256: `e80abebf4d5ca5c4ba876af38e12dad385b69c4bebe96f2ff68d6165f2cf3a43`
- **Vollständiges ZIP** (alle 23 Dateien in Originalstruktur unter `mh-02-1-verifikation/`):
  https://paste.rs/Lh9il.zip
  56325 Bytes, SHA-256: `096287202cb9cea700bcb59739f155da2553168d406016d3212dbda6b3c692ed`
- **Prüfliste** (`sha256sum -c`, 22 Evidence-Dateien + ZIP):
  https://dpaste.com/4ZGCX8LAQ.txt
  SHA-256: `1708fe294de7f0253fe716bc25f2835c0fff1e0016fa4e9c91158bf6f6d8d96e`
- **Prüfbericht** (20.795 Bytes):
  https://dpaste.com/E2YH4BUK3.txt
  SHA-256: `66fee5b90b996b161d84787f6d92eec5ce069c325b34efd5b97665c911394635`
- **Originaldateien** (Quelle, unverändert):
  https://github.com/momoschka75/mh021-originale (Commit `466ccb48071f3ce64e4e49a33f01ba811b740169`)

## Prüfung nach dem Herunterladen

```
sha256sum mh-02-1-verifikation.zip   # 096287202cb9cea700bcb59739f155da2553168d406016d3212dbda6b3c692ed
unzip mh-02-1-verifikation.zip
cd mh-02-1-verifikation
sha256sum -c EVIDENCE-SHA256SUMS.txt  # 22x OK
```

Einzeldateien: 22 Textdateien liegen bei dpaste.com als Rohtext (`…​.txt`), `reproduced/vergleich.csv` (120437 Bytes, 425 Zeilen, CRLF) liegt im ZIP und zusätzlich als drei bytegenaue Teile bei paste.rs. Alle Links, Größen, SHA-256-Werte und der Zusammenbau stehen in der Dateiliste oben.

## Inhalt des Pakets

- `PRUEFBERICHT-MH-02.1.md` – Prüfbericht (13 Abschnitte)
- `execution-evidence.json`, `file-inventory.json`, `manifest-checks.json`, `security-review.json`, `comparison.json`, `boundary-check.json`, `environment.json`, `test-run-meta.json`, `lauf-run-meta.json`
- `console/` – 9 Konsolenprotokolle (u. a. `test-run.log`, `lauf-run.log`, `boundary-check.log`)
- `reproduced/` – frisch erzeugte Ergebnisse (`ergebnis.json`, `vergleich.csv`, `lauf.txt`)
- `EVIDENCE-SHA256SUMS.txt` – SHA-256-Manifest der 22 Evidence-Dateien
