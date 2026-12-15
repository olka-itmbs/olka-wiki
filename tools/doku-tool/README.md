# OLKA Doku-Tool

| | |
|---|---|
| **Zweck** | Laufende IT-Dokumentation pro Kunde (keine Projektarbeit) |
| **Status** | In Arbeit – Kopfdatensatz fertig, „Unsere Leistungen“ als Nächstes |
| **Nutzer** | zunächst Oliver; später Kollegen und Praktikanten |
| **Ablage** | künftig zentral auf der NAS (Zugriff nur im Büro-LAN), keine Freigabe über OneDrive |
| **Start** | Single-File-HTML, Weiterentwicklung per Claude Code |

## Zweck und Umfang

Eigenständiges Tool mit eigenem Tech-Stack, getrennt vom [Projekt-Assistenten](../projekt-assistent/README.md).
Ziel ist eine laufend gepflegte Kundendoku, die möglichst automatisch aus Atera befüllt wird.

## Funktionen (geplant und umgesetzt)

- **Kopfdatensatz** (Kundenstammdaten inkl. Ansprechpartner) – zentral gepflegt, von allen Dokutypen referenziert ✅
- **Unsere Leistungen** – eigene Services pro Kunde, ausdrücklich **ohne Preise** (nächster Schritt)
- **Systemobjekt mit Abhängigkeiten**
- **Systemübersicht** als erste Ansicht
- **Netzwerkdoku**
- **Zugangsdaten/Systeme-Übersicht** – nur Verweise auf Keeper, kein Klartext
- Später: **Verfahrensdoku** (GoBD, DSGVO, ORP.4)

Inhalte entstehen auf drei Wegen: Freitext-zu-Doku, KI-Interview-Modus, Import-Analyse.

## Technik

- Datei pro Kunde im Kundenordner + zentrales Metadaten-Register (JSON auf Netzlaufwerk), kein eigener Server
- Importquellen: **Atera (API, Hauptquelle)**, Exporte der [Infrastrukturanalyse](../infrastrukturanalyse/README.md), Bilder/Scans (Bildanalyse)
- Ausgabe: Arbeitsansicht im Tool + Export als Word/PDF mit OLKA-Branding
- Register-Erinnerungen: technische Prüfung alle 6 Monate, Jahresgespräch alle 12 Monate

## Abhängigkeiten

- Wird zuerst fertiggestellt, bevor Infrastrukturanalyse und Projekt-Assistent für Cloud-Projekte verbunden werden.
- Später Datenquelle für das [KI-Cockpit](../ki-cockpit/README.md).

## Offene Punkte / Nächste Schritte

- [ ] Abschnitt „Unsere Leistungen“ (ohne Preise)
- [ ] Systemobjekt mit Abhängigkeiten
- [ ] Systemübersicht
- [ ] Netzwerkdoku
- [ ] Atera-Import automatisieren
- [ ] Danach: Umstellung auf Mehrbenutzerbetrieb (Daten auf NAS, nur Büro-LAN)

## Weiterführende Dokumente

- Konzeptdokument (Word) – bitte als `konzept.md` hier ergänzen

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-12 | – | Konzept abgeschlossen, Grundgerüst (Single-File-HTML) gebaut, Kopfdatensatz fertig |
| 2026-12-13 | – | Entscheidung: „Unsere Leistungen“ vor Systemobjekt umsetzen |
