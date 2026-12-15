# IT_Infrastrukturanalyse

| | |
|---|---|
| **Zweck** | IT-Infrastrukturanalyse beim Kunden vor Ort, mit KI-gestützter Auswertung |
| **Status** | Produktiv (v14) |
| **Nutzer** | Oliver – PC zum Testen/Konfigurieren, Notebook für Analysen beim Kunden |
| **Ablage** | `C:\Users\Oliver Kastler\OneDrive - Oliver Kastler\Infrastrukturanalyse` |
| **Start** | `start-tool.bat` → `npx serve .` → http://localhost:3000 (über `file://` werden API-Aufrufe blockiert) |

## Funktionen

- 15 Analyseblöcke mit KI-Analyse über die Anthropic API
- Importe: **Atera REST API**, Advanced IP Scanner / Nmap, PowerShell-Scanskript; Website-Check
- **CyberRisikoCheck** nach DIN SPEC 27076 (27 Fragen) – seit v14
- KI-generierte Angebotsskizze (DIN SPEC 27076 als Akquise- und Upsell-Hebel)
- Strategiegespräch-Modul (KI-Chat und manuelle Tabs)
- Dashboard als Startbildschirm, OneDrive-Anbindung per File System Access API

## Technik

- Lokales HTML-Tool, iterativ entwickelt (v13/v14, Mai–Juni 2026)
- Kundenanalysen als JSON im Unterordner `analysen/` (enthält Kundendaten → **nicht ins Repo**)
- Claude-Code-Starterpaket: `CLAUDE_CODE_PROMPT.md`, `config.example.json`, `.gitignore`, `start-tool.bat`, `README.md`

## Geschäftlicher Rahmen

- Wird als Digitalisierungsberatung über die **BAFA-Beratungsförderung** gefördert (über einen Fördermittelberater). Antrag immer **vor** Beginn stellen.
- In Angeboten Punkt 1 statt einer Bestandsaufnahme.
- Die Synaxon ISA-App wird nicht genutzt – dieses Tool ist das einzige Werkzeug für Infrastrukturanalysen.

## Abhängigkeiten

- Export-Quelle für das [Doku-Tool](../doku-tool/README.md)
- Soll mobil bleiben, auch als Teil des [KI-Cockpits](../ki-cockpit/README.md)
- Für Cloud-Projekte Zusammenführung mit dem [Projekt-Assistenten](../projekt-assistent/README.md) geplant

## Offene Punkte

- [ ] Eigene Landingpage zur Infrastrukturanalyse (Überlegung)
- [ ] Cloud-Scope-Variante (Ist/Soll nur für den Auftrag)

## Änderungsprotokoll

| Datum | Version | Änderung |
|---|---|---|
| 2026-05/06 | v13 | Iterative Entwicklung, 15 Analyseblöcke |
| 2026-06 | v14 | CyberRisikoCheck (DIN SPEC 27076), Strategiegespräch, Dashboard, OneDrive |
