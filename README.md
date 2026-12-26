# MH-02.1 – Beweispaket (Freebuff-Prüflauf)

Dies ist der Prüflauf von Freebuff, keine unabhängige Drittprüfung.

## Abruf (gültig ab 2026-12-26)

- **Vollständiges ZIP** (23 Dateien in Originalstruktur unter `mh-02-1-verifikation/`):
  https://raw.githubusercontent.com/momoschka75/mh021-beweispaket/main/mh-02-1-verifikation.zip
  56325 Bytes, SHA-256: `096287202cb9cea700bcb59739f155da2553168d406016d3212dbda6b3c692ed`
  (Spiegel: https://paste.rs/Lh9il.zip)
- **Alle 23 Einzeldateien** (Rohtext, bytegleich):
  https://github.com/momoschka75/mh021-beweispaket/tree/main/mh-02-1-verifikation
  bzw. einzeln: `https://raw.githubusercontent.com/momoschka75/mh021-beweispaket/main/mh-02-1-verifikation/<Pfad>`
- **Dateiliste** (23 Dateien mit Größe, SHA-256 und Abruflink): `DATEILISTE.md` in diesem Repo
- **Prüfbericht** (20795 Bytes): https://raw.githubusercontent.com/momoschka75/mh021-beweispaket/main/mh-02-1-verifikation/PRUEFBERICHT-MH-02.1.md
- **Originaldateien** (Quelle, unverändert): https://github.com/momoschka75/mh021-originale (Commit `466ccb48071f3ce64e4e49a33f01ba811b740169`)

## Prüfung nach dem Herunterladen

```
sha256sum mh-02-1-verifikation.zip   # 096287202cb9cea700bcb59739f155da2553168d406016d3212dbda6b3c692ed
unzip mh-02-1-verifikation.zip
cd mh-02-1-verifikation
sha256sum -c EVIDENCE-SHA256SUMS.txt  # 22x OK
```

## Hinweis

Die dpaste.com-Links der früheren Fassung funktionieren nicht mehr (Sperre für das Freebuff-Netz, HTTP 400). GitHub ist jetzt der Hauptweg; paste.rs bleibt als Spiegel für das ZIP und drei Teile von `reproduced/vergleich.csv` erreichbar.

Zählweise: 22 Evidence-Dateien + Manifest `EVIDENCE-SHA256SUMS.txt` = 23 Dateien; im ZIP zusätzlich 3 Ordner-Einträge.

## Inhalt des Pakets

- `PRUEFBERICHT-MH-02.1.md` – Prüfbericht (13 Abschnitte)
- `execution-evidence.json`, `file-inventory.json`, `manifest-checks.json`, `security-review.json`, `comparison.json`, `boundary-check.json`, `environment.json`, `test-run-meta.json`, `lauf-run-meta.json`
- `console/` – 9 Konsolenprotokolle
- `reproduced/` – `ergebnis.json`, `vergleich.csv`, `lauf.txt`
- `EVIDENCE-SHA256SUMS.txt` – SHA-256-Manifest der 22 Evidence-Dateien
