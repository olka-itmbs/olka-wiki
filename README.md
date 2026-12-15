# OLKA-Wiki

Internes Wiki von **Oliver Kastler IT-Modern Business Solutions** für alle selbst gebauten Tools.
Hier liegt pro Tool eine Seite mit Zweck, Stand, Technik, Ablage und nächsten Schritten.

> **Vertraulich – nur internes, privates Repository.**
> Keine Kundendaten, keine Passwörter, keine API-Schlüssel ins Wiki. Zugangsdaten liegen in Keeper.

## Übersicht der Tools

| Tool | Zweck | Status | Seite |
|---|---|---|---|
| OLKA Doku-Tool | Laufende IT-Kundendokumentation | In Arbeit | [→](tools/doku-tool/README.md) |
| OLKA Projekt-Assistent | IT-Projekte planen und dokumentieren (Prince2-angelehnt) | Weitgehend fertig | [→](tools/projekt-assistent/README.md) |
| IT_Infrastrukturanalyse | Infrastrukturanalyse beim Kunden inkl. CyberRisikoCheck | Produktiv (v14) | [→](tools/infrastrukturanalyse/README.md) |
| KI-Cockpit (Copilot) | Zentrales Cockpit: Kundenakte, Störungshilfe, Atera, Outlook | Demo in Docker im Aufbau | [→](tools/ki-cockpit/README.md) |
| Kunden-Leistungs-Matrix | Welcher Kunde nutzt welche Pakete, wo besteht Handlungsbedarf | v6, echte Kunden folgen | [→](tools/kunden-leistungs-matrix/README.md) |
| Preis- und Kalkulationstools | Preisrechner IT as a Service, Preiskalkulator, MSP-Kalkulation intern | Produktiv | [→](tools/kalkulation/README.md) |
| Fehler-Hilfe | IT-Fehler nachfragen mit Verlauf früherer Fälle | Produktiv | [→](tools/fehler-hilfe/README.md) |
| Morgen-Briefing | Werktägliches Briefing aus Outlook/Teams mit To-dos | Produktiv | [→](tools/morgen-briefing/README.md) |

## Zusammenspiel der Tools

```
            Atera (führendes System, Atera-ID = Kundenschlüssel)
                 │
   ┌─────────────┼───────────────────────────┐
   ▼             ▼                           ▼
Infrastruktur-  Doku-Tool  ◄── Importe ──  Kunden-Leistungs-Matrix
analyse  ──────►   │                         │
   │               ▼                         │
   └──► Projekt-Assistent (Cloud-Projekte)   │
                   │                         │
                   ▼                         ▼
            KI-Cockpit (vereint alles; Morgen-Briefing, Outlook)
```

Reihenfolge (Stand 12/2026): **erst Doku-Tool fertigstellen**, dann Infrastrukturanalyse und Projekt-Assistent für Cloud-Projekte verbinden; die Matrix wird später Modul im Cockpit.

## Gemeinsame Grundsätze

- **Branding:** OLKA-Navy `#1E2240`, Orange `#F7941D`
- **Namensschema:** Produkte heißen „… as a Service“
- **Technik:** bevorzugt Single-File-HTML, lokal gestartet; Daten als JSON; KI über die Anthropic API (Anbieter soll wechselbar bleiben)
- **Ablage:** Daten auf der NAS (`olkaitmbs-SV1`, Synology RS819 – nur Datenablage, kein Container-Host)
- **Ports intern:** 3000 Infrastrukturanalyse · 3001 Notanker (bairischcloud) · 3002 KI-Cockpit
- **Zugangsdaten** nur als Verweis auf Keeper, nie im Klartext
- **Weiterentwicklung** per Claude Code im jeweiligen Projektordner

## Wiki pflegen

- Neue Tools mit der [Vorlage](_vorlagen/tool-seite.md) anlegen.
- Jede Änderung am Tool unten auf der Tool-Seite im Abschnitt **Änderungsprotokoll** eintragen.
- Konzepte und Anleitungen als eigene `.md`-Datei im Tool-Ordner ablegen und auf der Tool-Seite verlinken.
- Offene Punkte, die mehrere Tools betreffen: [offene-punkte.md](offene-punkte.md)
