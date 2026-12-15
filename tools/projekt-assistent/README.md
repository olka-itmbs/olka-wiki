# OLKA Projekt-Assistent

| | |
|---|---|
| **Zweck** | Unterstützung von IT-Projekten über Konzept, Projektplan und Dokumentation |
| **Status** | Weitgehend fertig (12/2026) |
| **Nutzer** | Oliver, im Büro am PC |
| **Ablage** | Projektordner auf Netzlaufwerk/OneDrive (File System Access API) |
| **Start** | Lokales Single-File-HTML |

## Funktionen

- Fünf Projektvorlagen: **M365-Migration, Backup, Netzwerk/Firewall, ESET Endpoint, generisch**
- Projektplan angelehnt an **Prince2**, mit **Gantt-Ansicht**
- Export als Word/PDF mit OLKA-Branding
- KI-Unterstützung über die Anthropic API

## Technik

- Single-File-HTML
- Modell: `claude-sonnet-4-6`
- `config.json` für API-Schlüssel und Einstellungen (nicht ins Repo!)
- File System Access API für Projektordner

## Abhängigkeiten

- Für Cloud-Projekte soll der Assistent mit der [Infrastrukturanalyse](../infrastrukturanalyse/README.md) zusammenwachsen: Ist/Soll nur für den Auftragsscope (z. B. größere Kunden mit eigener IT, die nur die Cloud beauftragen). Auf bestehenden Tools aufbauen statt neu bauen.
- Erst nach Fertigstellung des [Doku-Tools](../doku-tool/README.md).

## Offene Punkte

- [ ] Tablet-Tauglichkeit: iOS Safari unterstützt die File System Access API nicht
- [ ] Git for Windows als Voraussetzung für die Claude-Code-Integration
- [ ] Zusammenführung mit Infrastrukturanalyse für Cloud-Projekte

## Weiterführende Dokumente

- Briefing-Dokument für Claude Code – bitte als `briefing.md` hier ergänzen

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-07 | – | Anforderungen und Design |
| 2026-12 | – | Tool weitgehend fertig |
