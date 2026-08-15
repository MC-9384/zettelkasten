# Zettelkasten

PWA zum schnellen Erfassen von Notizen unterwegs — kategorisieren, sammeln und wöchentlich als Markdown-Bericht ins Second Brain exportieren.

## Funktionen

- **Erfassen:** Notiz tippen, Kategorie antippen, speichern — minimale Reibung. Die zuletzt genutzte Kategorie bleibt vorausgewählt.
- **Notizen:** Liste aller Notizen, gruppiert nach Tag, filterbar nach Kategorie. Antippen zum Bearbeiten oder Löschen.
- **Export:** Wochenbericht (Mo–So, per ‹ › navigierbar) als MD-Datei — auf dem Handy per Teilen-Dialog, sonst als Download. Notizen werden als exportiert markiert. Die Datei kommt in `00 - Inbox` des Second Brain; die Inbox-Verarbeitung verteilt die Inhalte in die Bereiche.
- **Mehr:** Kategorien frei konfigurierbar (Start-Set = die sechs Second-Brain-Bereiche + Sonstiges), JSON-Backup (Export/Import), alles lokal im Browser (localStorage, Key `zettelkasten-v1`).

## Berichtsformat

```markdown
# Zettelkasten – Wochenbericht KW 33/2026

_10.08.2026–16.08.2026 · 2 Notizen · exportiert am 15.08.2026_

## 🤾 Handball

### Sa, 15.08.2026, 21:10 Uhr
Trainingsidee: 1-gegen-1 mit Auftaktbewegung öfter einbauen
```

## Technik

Eine `index.html` mit allem inline, `manifest.json`, `sw.js` (Network-first mit Offline-Cache), `icon.svg`. Keine Abhängigkeiten, kein Build. Lokal starten:

```bash
python -m http.server 8648 --directory Projects/zettelkasten
```
