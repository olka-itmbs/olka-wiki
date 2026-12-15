# KI-Cockpit (Copilot)

| | |
|---|---|
| **Zweck** | Ein Cockpit statt drei, vier Tools pro Kundenproblem: Kundenakte, Störungshilfe, Atera, Outlook |
| **Status** | Demo lokal in Docker im Aufbau (vorgefertigte KI-Antworten) |
| **Nutzer** | Admin, Techniker/Mitarbeiter, Praktikant (nur lesend) |
| **Ablage** | Demo: `C:\copilot-demo` (Bauvorgabe `BAUVORGABE.md`) |
| **Start** | `docker compose up -d --build` → http://localhost:3002 |

## Grundentscheidungen

- Selbst bauen statt kaufen
- **Atera bleibt Haupttool**; Cockpit bindet Atera-Tickets und Outlook an
- KI zunächst Claude, Anbieter soll später wechselbar bleiben
- Kundenakte enthält auch Verträge/Dokumente – **SEPA-Mandate bewusst nicht**
- Morgen-Briefing wird integriert; CRM light ist spätere Ausbaustufe
- Berechtigungskonzept: Beträge/Umsätze nur für Admin

## Plattform

- Synology RS819 (ARM, 2 GB RAM) ist als Cockpit-Plattform **ungeeignet** – bleibt Datenablage und Backup-Ziel
- Live-Datenbank lokal auf dem Cockpit-Host (z. B. Mini-PC oder VM)
- Plattform wird nach erfolgreicher Demo festgelegt

## Vorgehen

1. Demo lokal mit vorgefertigten Antworten (Docker-Test erfolgreich)
2. Echte KI-Anbindung
3. Plattform festlegen und umziehen
4. VPN (Securepoint)
5. Tool-Anbindungen klären (parallel): ESET-Ereignisse per Mail an Atera, Veeam-Alarme als Atera-Tickets, VSPC-API ggf. nur lesend
6. Ausbau mit echten Daten

## Demo – Abnahmekriterien

- `docker compose up -d --build` startet ohne Fehler, Startseite unter `http://localhost:3002`
- Drei Beispielkunden mit vollständiger Kundenakte
- Neue Störung aufnehmen → Störungshilfe zeigt ähnliche Fälle und Mock-Antworten
- „In Historie übernehmen“ schließt die Störung, Lösung erscheint in der Historie
- Daten bleiben nach `docker compose down` erhalten
- Funktioniert offline

## Weiterführende Dokumente

- [Konzept](konzept.md) (Export aus dem Claude-Doc, Stand 12/2026)
- [Anleitung Docker-Testumgebung](docker-testumgebung.md) (für den Praktikanten)
- Entwurf (Design): https://claude.ai/artifact/9RFVL8gyA7aFuzrbJKHva5
- Konzept (Live-Dokument): https://claude.ai/artifact/1DZhvqHfnaCnbaSgidvwrQ

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-11 | – | Ideenphase, visueller Entwurf, Konzept |
| 2026-11-23 | – | Anleitung Docker-Testumgebung |
| 2026-11-26 | – | NAS-Check: RS819 ungeeignet |
| 2026-12 | – | Bauvorgabe für Claude Code, Demo-Ordner `C:\copilot-demo` |
