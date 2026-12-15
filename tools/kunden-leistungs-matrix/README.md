# Kunden-Leistungs-Matrix

| | |
|---|---|
| **Zweck** | Reine Übersicht: welcher Kunde nutzt welche Pakete, wo besteht Handlungsbedarf |
| **Status** | v6 fertig – als Nächstes echte Kunden eintragen |
| **Nutzer** | Oliver; später Rollen im Cockpit |
| **Ablage** | `Kunden_Leistungs_Matrix_v6.html`, Daten als JSON (z. B. auf der NAS) |
| **Start** | Lokales Single-File-HTML im OLKA-Look |

## Inhalt

- **Geschäftskunden:** IT as a Service Grundpaket, Managed Security, Server-Paket, Backup as a Service, M365 as a Service, NAS-Management; geplant Awareness, Arbeitsplatz as a Service
- **Privatkunden:** Ein für alles Paket (jährlich oder monatlich), NAS, Security, Backup – Geschäftspakete nicht wählbar
- **bairischcloud** (nur Geschäftskunden) in eigenem Tab; „Managed Private Cloud“ mit Status „☁️ bairischcloud“ listet den Kunden automatisch dort
- **Firewall** als Auswahlfeld (inkl. wer sie betreut – Partner CuT-Sivers)

## Ampel

- 🔴 Firewall fehlt/unbetreut, Backup fehlt, Arbeitsplätze ohne Paket
- 🟡 offene Angebote oder Interesse
- 🟢 sonst

## Grundsätze

- **Atera-ID** ist der führende Kundenschlüssel
- Keine Doku – Freitext kurz halten
- Anzahl Arbeitsplätze/Server und Beträge vorerst nicht; Beträge später nur für Admin im Cockpit

## Offene Punkte

- [ ] Echte Kunden eintragen (Schritt 6)
- [ ] Klären: Dürfen Praktikanten Privatkunden sehen?
- [ ] Später als Modul ins [KI-Cockpit](../ki-cockpit/README.md)

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-12 | v2 | „Eigene Leistungen“ → „Gebuchte Leistungen“ direkt nach Kundenspalte |
| 2026-12 | v3 | Gruppen Partner und Handlungsbedarf getauscht |
| 2026-12 | v4 | Firewall als Auswahlfeld, Backup-Block entfernt |
| 2026-12 | v5 | bairischcloud in eigenem Tab |
| 2026-12 | v6 | Leistung „Managed Private Cloud“ |
