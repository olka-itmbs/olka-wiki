# OLKA KI-Cockpit – Konzept

Nov 22, 2026 · @Oliver Kastler

> **Status:** Ideenphase. Es gibt einen visuellen Entwurf, gebaut ist noch nichts. Alle Namen und Daten im Entwurf sind Beispiele.
>
> **Visueller Entwurf:** [OLKA KI-Cockpit – Entwurf](https://claude.ai/artifact/9RFVL8gyA7aFuzrbJKHva5)

## 1. Ausgangslage und Ziel

Oliver Kastler IT-Modern Business Solutions arbeitet mit mehreren eigenen Tools (Projekt-Assistent, IT-Infrastrukturanalyse, Doku-Tool, Fehler-Hilfe, Morgen-Briefing) sowie mit Atera, Outlook und weiteren Werkzeugen. Jedes Tool löst ein Problem, aber die Tools wissen nichts voneinander.

**Schmerzpunkt:** Um ein Problem bei einem Kunden zu beheben, müssen oft drei, vier Tools und Dokumente geöffnet werden.

**Ziel:** Ein internes KI-Cockpit, das Prozesse vereinfacht und die Arbeit verbessert – indem es alle Informationen pro Kunde an einem Ort zusammenführt und eine KI darüberlegt, die diesen Kontext kennt.

**Entscheidung: selbst bauen.** Das Cockpit wird selbst entwickelt statt eine fertige MSP-Dokuplattform (z. B. Hudu, IT Glue) zu kaufen – nur so lassen sich die KI-Schicht und die eigenen Abläufe genau passend umsetzen. Der Betrieb (Updates, Backups, Sicherheit) liegt damit bei uns. Wichtig: klein anfangen. Das bereits begonnene Doku-Tool soll als Keimzelle der Kundenakte dienen, damit nichts doppelt gebaut wird. Einheitlicher Stack wie bei Notanker: Node.js mit Datenbank im Docker.

## 2. Grundidee: kundenzentriert statt toolzentriert

Bei einem MSP hängt fast alles am Kunden. Das Cockpit ist deshalb um die **Kundenakte** herum aufgebaut, nicht um die einzelnen Tools.

Die Kundenakte enthält auf einer Seite:

- **KI-Lagebild:** kurze Zusammenfassung, was beim Kunden gerade los ist und was ansteht
- **Umgebung:** Server, Clients, Firewall, M365, Backup, Branchensoftware
- **Leistungen und Vertrag:** gebuchte „as a Service“-Pakete, was abgedeckt ist und was extra berechnet wird
- **Ansprechpartner:** wer entscheidet, wer ist Power-User vor Ort
- **Besonderheiten:** „Achtung, bei diesem Kunden läuft X anders“
- **Historie:** frühere Störungen und ihre Lösungen
- **Projekte und Wiederkehrendes:** laufende Projekte, Fälligkeiten, KI-Vorschläge
- **Kommunikation:** Mails und Termine mit dem Kunden aus Outlook
- **Verträge & Dokumente:** Leistungsscheine, Rahmenverträge, AV-Verträge, Angebote – mit Laufzeiten und Fristen

**Zugangsdaten** bleiben bewusst draußen. Die Kundenakte verlinkt nur auf den Passwortmanager, und Passwörter gehen nie an die KI.

**Bereich „Verträge & Dokumente“:**

- **Je Dokument:** Art (Leistungsschein, Rahmenvertrag, AV-Vertrag, Angebot), Datum der Unterschrift, Laufzeit, Kündigungsfrist, Status (gültig, gekündigt, abgelaufen).
- **Ablage:** Die Datei (PDF) liegt auf der Datenablage (NAS oder Cloud-Speicher, siehe Abschnitt 9); das Cockpit speichert nur die Eckdaten und den Verweis. Verschlüsselt ablegen und in die Backups einbeziehen.
- **Erinnerungen:** „Vertrag läuft in 3 Monaten aus“ oder „Kündigungsfrist endet“ erscheinen unter „Fällig diese Woche“.
- **Verbindung zum Onboarding:** Die Schritte „Leistungsschein unterschrieben“ und „AV-Vertrag abgeschlossen“ werden abgehakt, sobald das Dokument hinterlegt ist.
- **Nicht an die KI:** Vertragsdokumente werden wie Zugangsdaten von der KI-Schicht ausgeschlossen.
- **Zugriff:** Verträge nur für berechtigte Personen sichtbar – setzt später eine Anmeldung mit Rollen voraus.
- **Aufbewahrung:** handels- und steuerrechtliche Fristen mit dem Steuerberater klären.
- **Bewusst nicht im Cockpit:** SEPA-Mandate (enthalten Kontodaten) – sie bleiben außerhalb des Cockpits.

## 3. Bereiche des Cockpits

| Bereich im Cockpit | Bisheriges Tool / Quelle | Rolle im Cockpit |
| --- | --- | --- |
| Cockpit (Startseite) | Morgen-Briefing | Tagesüberblick: Termine, offene Störungen, Fälligkeiten, Mails ohne Antwort, KI-Eingabe über alle Kunden |
| Kunden | neu | Kundenakte als gemeinsame Basis |
| Störungshilfe | Fehler-Hilfe | KI-Störungshilfe mit Gedächtnis pro Kunde; Lösung fließt in Historie und Doku |
| Prozesse | neu | Geführte Abläufe wie Onboarding, Offboarding |
| Projekte | Projekt-Assistent | Projekte hängen am Kunden; KI-Vorschläge lassen sich als Projekt anlegen |
| Infrastruktur | IT-Infrastrukturanalyse | Ergebnisse füllen den Block „Umgebung“ |
| Dokumentation | Doku-Tool | Speist die Besonderheiten; gelöste Störungen schreiben automatisch hinein |
| Wiederkehrendes | Atera / Service-Pakete | Backups, Patches, Lizenzen, Firmware |

Die KI sitzt über allem: Fragen wie „Welche Kunden laufen noch auf Server 2016?“ oder „Hatten wir das Problem schon mal?“ beantwortet sie aus allen Bereichen.

**Sonderfall Infrastrukturanalyse: bleibt mobil.** Die Infrastrukturanalyse wird beim Kunden vor Ort genutzt und bleibt deshalb ein eigenständiges Werkzeug auf Laptop oder Tablet – lauffähig ohne Internet und ohne VPN. Ihre Ergebnisse füllen anschließend den Block „Umgebung“ in der Kundenakte.

- **Übergabe ans Cockpit:** zuerst per Export/Import (z. B. JSON-Datei, im Büro hochladen); später zusätzlich direkt per VPN auf Knopfdruck. Automatischer Offline-Abgleich ist eine mögliche spätere Ausbaustufe.
- **Gemeinsames Datenformat:** Die Analyse liefert dieselben Felder, die die Kundenakte erwartet (Server, Clients, Firewall, M365, Backup usw.) – einmal festlegen, bevor das Cockpit gebaut wird.
- **KI vor Ort:** braucht Internet, z. B. über den eigenen Handy-Hotspot statt über das Kundennetz; alternativ die KI-Auswertung später im Cockpit mit dem ganzen Kundenkontext.
- **Synaxon ISA-App wird nicht genutzt.** Die eigene Infrastrukturanalyse ist das einzige Werkzeug dafür.

## 4. Anbindung Atera

**Grundsatz: Atera bleibt das Haupttool.** Das Cockpit ersetzt Atera nicht, sondern sitzt darüber und bringt den Kundenkontext dazu.

- **Tickets entstehen in Atera**, auch aus Kundenmails. Das Cockpit zeigt nur den passenden Mailverlauf daneben. So entstehen keine doppelten Tickets.
- **Störungen im Cockpit = Atera-Tickets.** Die Lösung aus der Störungshilfe wird als Kommentar und Zeiteintrag ins Ticket zurückgeschrieben, das Ticket wird dort geschlossen.
- **Gerätedaten** der Atera-Agenten (Betriebssystem, Hardware, Software, Patchstand) füllen die Umgebung in der Kundenakte automatisch.
- **Alarme** aus dem Monitoring (Festplatte voll, Backup fehlgeschlagen, Server offline) erscheinen im Cockpit beim richtigen Kunden.
- **Zeiten** aus den Tickets zeigen, was im Paket enthalten war und was extra berechnet werden kann.
- **Knopf „In Atera öffnen“** führt direkt zum Ticket oder Kunden – für alles Technische wie Fernzugriff, Skripte, Patches.
- **Kunden-Abgleich** über die Atera-Kunden-ID als Schlüssel.
- Die **eigenen KI-Funktionen von Atera** sollten geprüft werden. Der Mehrwert des Cockpits liegt im Kundenkontext über alle Tools hinweg.
- **Kunden anlegen über das Cockpit:** Die Atera-API (v3) kann Kunden und Kontakte anlegen. Neue Kunden entstehen künftig im Cockpit (Prozess Kunden-Onboarding) und werden nach Freigabe in Atera angelegt; damit ist das Cockpit führend für die Stammdaten. Bestehende Kunden werden einmalig aus Atera übernommen. Vor dem Anlegen prüft das Cockpit auf Dubletten.

Technisch: Atera-REST-API. Der API-Schlüssel hat weitreichende Rechte und liegt nur auf dem Server, nie im Browser-Code.

## 5. Arbeitsteilung: Atera, Herstellerkonsolen, Cockpit

**Grundsatz: Atera führt aus, die Herstellerkonsolen konfigurieren, das Cockpit führt zusammen.** Jede Aktion hat genau ein Zuhause – das Cockpit wird keine zweite Fernsteuerung.

| Ebene | Wo | Beispiele |
| --- | --- | --- |
| Auf Geräten ausführen | Atera | Fernzugriff, Skripte, Softwareverteilung, Patches, Geräte-Monitoring, Tickets, Zeiterfassung |
| Fachtools konfigurieren | Herstellerkonsolen | Veeam (VSPC), ESET Protect, Securepoint, Hornetsecurity, Omada |
| Zusammenführen und entscheiden | Cockpit | Kundenakte, Doku, Historie, Kommunikation, Prozesse, KI |

**Zusammenspiel:**

- **Lesen:** Das Cockpit holt Status und Warnungen aus allen Tools und zeigt sie beim richtigen Kunden. Wo ein Tool seine Meldungen schon an Atera gibt, liest das Cockpit sie aus Atera – dann gibt es nur eine Quelle.
- **Steuern:** Das Cockpit stößt Aktionen nur an; ausgeführt wird über Atera oder Microsoft 365, immer nach Freigabe.
- **Konfigurieren:** per Knopf in die jeweilige Konsole springen (wie „In Atera öffnen“).

## 6. Anbindung weiterer Tools (Klärungsschritt)

Vor dem Bauen wird pro Tool geklärt, wie es ins Cockpit kommt. Reihenfolge der Wege:

1. **Fertige Atera-Integration** – Meldungen laufen schon in Atera, das Cockpit liest dort mit.
2. **Eigene API des Tools** – direkte Anbindung an das Cockpit.
3. **Warnungen per Mail an Atera** – Notbehelf, wenn es weder Integration noch API gibt.

| Tool | Weg ins Cockpit | Stand |
| --- | --- | --- |
| ESET Protect | Ereignisse per Mail an Atera; zusätzlich gibt es eine offizielle Atera-Integration | geklärt – Integration noch ansehen |
| Hornetsecurity | keine Atera-Integration; eigene Control-Panel-API (API-Token) wahrscheinlich; geplante Berichte per Mail möglich | im Control Panel prüfen, ob es den Reiter „API Token“ gibt |
| Microsoft 365 | Microsoft Graph | geklärt |
| Veeam (VSPC) | Alarme über Atera: Die VSPC schickt Alarme per Mail an die Ticket-Adresse von Atera (alternativ überwacht der Atera-Agent das Ereignisprotokoll des Veeam-Servers) – jeder Backup-Fehler wird zum Ticket, das Cockpit liest ihn über Atera. Später optional: VSPC-REST-API nur lesend für den Backup-Status in der Kundenakte (letzter erfolgreicher Lauf, belegter Speicher), ohne zweiten Alarmweg. | geklärt – Alarm-Mails an Atera einrichten (Kunde im Betreff, nur relevante Alarme: fehlgeschlagen, Warnung, Speicher fast voll); für die spätere API eigenen Lese-Benutzer anlegen und klären, ob das VSPC-Konto API-Zugriff hat |
| Securepoint (UTM, Cloud Shield) | offen | zu klären |
| TP-Link Omada | Cloud-Based Controller. Alarme über Atera: Omada schickt Warnungen (Gerät offline, Gateway getrennt) per Mail an die Ticket-Adresse von Atera – ein Alarmweg. Status über die Omada Open API nur lesend (Client-Credentials-Modus, eigene App mit eingeschränkter Rolle): Access Points, Switches, Gateway mit Online-Status, Firmware-Stand und Anzahl verbundener Geräte im Block „Umgebung → Netzwerk“ der Kundenakte. Zuordnung: ein Omada-Standort (Site) = ein Kunde, Site-ID in der Kundenakte. | geklärt – Alarm-Mails an Atera einrichten; vor dem Bauen mit dem eigenen Cloud-Controller testen, ob die Open-API-Abfrage der Standorte funktioniert (im TP-Link-Forum werden Fehler wie -7131 „Controller ID not exist“ berichtet) |
| Synaxon EGIS | EGIS-API mit Zugangsdaten von Synaxon: Artikeldaten, Preise, Verfügbarkeit für Angebote und Projekte; bestellt wird weiter in EGIS | API-Zugang bei Synaxon anfragen |
| Synaxon Managed Backup | über den Synaxon Marketplace; öffentliche API nicht gefunden – notfalls Rechnungs- und Report-Export | bei Synaxon nach API fragen; prüfen, ob Warnungen schon in Atera ankommen |
| Synaxon Managed Endpoint Security | über den Synaxon Marketplace; API unklar | bei Synaxon nach API fragen; Abgleich mit dem ESET-Weg |
| Synaxon Security Audit | eher punktuell als laufend: Ergebnisbericht in die Kundenakte übernehmen, offene Maßnahmen als Projektvorschläge | Export-Format der Berichte prüfen |
| Keeper (nur intern) | Keeper Secrets Manager als Tresor für die API-Schlüssel des Cockpits (Atera, KI, Hornetsecurity, EGIS …), per JavaScript-SDK beim Start geholt; in der Kundenakte nur ein Link in den Keeper-Ordner des Kunden – keine Kundenpasswörter im Cockpit, nie an die KI | prüfen, ob der Secrets Manager im Keeper-Tarif enthalten ist oder zugebucht werden muss |

**Hinweise ESET per Mail:** Kunde muss aus der Mail erkennbar sein (Gruppen- oder Kundenname im Betreff), nur relevante Ereignisse senden (Bedrohung gefunden, Schutz deaktiviert, Erkennungsmodule veraltet), einheitliches Betreff-Schema z. B. „ESET | Kunde | Ereignis“.

**Hornetsecurity im Cockpit:** weniger ein Alarm-Tool, eher für Fragen wie „Ist Mail X angekommen, warum wurde sie gefiltert?“. Über die API könnte die Störungshilfe direkt im Mail-Tracking nachsehen.

**Synaxon:** Der Synaxon Marketplace verfolgt für die Synaxon-Produkte eine ähnliche Idee (Produkte, Kennzahlen und Rechnungen pro Kunde an einem Ort). Er deckt aber nur Synaxon ab – für das Cockpit ist er eine Quelle, keine Konkurrenz. Ziel: Pro Kunde lesen, welche Synaxon-Produkte gebucht sind, mit Status und Kosten – dann ist „Leistungen & Vertrag“ in der Kundenakte automatisch aktuell. Fragen an den Synaxon-Services-Support: (1) Gibt es eine API für Marketplace bzw. Managed-Services-Produkte mit Produkten, Status und Rechnungsdaten pro Kunde? (2) Welche Zugangsdaten braucht man für die EGIS-API?

## 7. Anbindung Outlook / Microsoft 365

- **Mails automatisch dem Kunden zuordnen** über die Absenderdomain. In der Kundenakte erscheint der Block „Kommunikation“.
- **Mails ohne Antwort** pro Kunde auf der Startseite, mit KI-Einschätzung (Störung, Anfrage, Onboarding …).
- **Antworten entwerfen:** Die KI legt Antworten nur als **Entwurf** in Outlook ab. Gesendet wird erst nach Freigabe – nie automatisch.
- **Kalender:** Termine mit dem Kunden erscheinen in der Kundenakte, Termine lassen sich aus Projekten anlegen.
- **Teams** kann später über denselben Weg dazukommen.

Technisch: Microsoft Graph über eine App-Registrierung in Entra ID mit Rechten für Mail und Kalender – dieselbe Basis wie beim Morgen-Briefing. Start mit Lesen und Zuordnen, Schreiben nur als Entwurf.

## 8. Prozesse

Prozesse machen aus dem Cockpit mehr als eine Übersicht: Es hilft, die Arbeit zu erledigen.

**Beispiel Onboarding eines neuen Mitarbeiters beim Kunden:**

1. **Auslöser:** Die KI erkennt eine Mail wie „Neue Kollegin ab 1.12.“ und schlägt vor, den Prozess zu starten (alternativ manuell aus der Kundenakte).
2. **Eckdaten:** Name, Startdatum, Rolle, Gerät, „Rechte wie …“ – von der KI vorausgefüllt, bestätigt.
3. **Checkliste aus Vorlage:** Grundvorlage (M365-Konto, Lizenz, Gruppen, Postfach, Gerät, MFA, Passwortübergabe) plus kundenspezifische Schritte aus der Kundenakte (z. B. ERP-Zugang, Praxissoftware).
4. **Fälligkeiten und Zuständigkeit:** rückwärts vom Startdatum gerechnet; einzelne Schritte kann der Praktikant übernehmen.
5. **Abschluss:** Doku wird automatisch ergänzt, Kurzinfo an den Kunden als Entwurf, Aufwand im Atera-Ticket.

**Automatisierung in drei Stufen:**

- **Stufe 1 – geführte Checkliste:** abhaken, nichts wird vergessen.
- **Stufe 2 – halbautomatisch:** Das Cockpit bereitet Schritte vor (M365-Benutzer über Graph, Atera-Skript für die Geräteeinrichtung); ausgeführt wird erst nach Freigabe.
- **Stufe 3 – weitgehend automatisch:** erst, wenn die Abläufe sitzen.

**Weitere Prozessvorlagen:** Offboarding (sicherheitlich besonders wichtig), Gerätetausch, Lizenzänderung, Kunden-Onboarding, Monatsbericht pro Kunde.

**Beispiel Kunden-Onboarding mit Anlage in Atera:**

1. Neuer Kunde wird im Cockpit angelegt: Name, Adresse, Ansprechpartner, gebuchte Pakete.
2. Das Cockpit prüft, ob es den Kunden in Atera schon gibt, und zeigt, was dort angelegt wird (Kunde und Kontakte). Ausgeführt wird erst nach Freigabe.
3. Atera gibt die Kunden-ID zurück; das Cockpit speichert sie in der Kundenakte – die Zuordnung beider Systeme ist von Anfang an sauber.
4. Die Checkliste führt weiter: Atera-Agent ausrollen, Infrastrukturanalyse durchführen, Keeper-Ordner anlegen usw.

Kontakte immer mit E-Mail-Adresse anlegen, sonst können sie in Atera keine Tickets per Mail erstellen. Später ausbaubar nach demselben Muster, z. B. Firma in der VSPC anlegen oder Keeper-Ordner vorbereiten – jeweils mit Freigabe.

Die Vorlagen werden zentral gepflegt – das standardisiert die Abläufe und hilft bei Praktikanten und weiteren Mitarbeitern.

## 9. Technik und Betrieb

**Warum ein Backend nötig ist:** Ein reiner HTML-Entwurf kann auf OneDrive oder dem NAS liegen. Das echte Cockpit braucht einen Server-Teil, weil

- API-Schlüssel (Atera, KI) nicht im Browser liegen dürfen,
- Microsoft 365 eine Anmeldung über OAuth verlangt,
- die gemeinsame Datenbasis (Kundenakten, Historie, Prozessvorlagen) eine Datenbank braucht.

**Hosting auf der Synology statt OneDrive:**

- **Container Manager (Docker):** Backend z. B. mit Node.js und SQLite oder PostgreSQL – derselbe Stack wie bei Notanker.
- **Reverse Proxy** in DSM vor dem Cockpit.
- **Hyper Backup** für die Datenbank, möglichst mit Ziel außerhalb des NAS.
- **Voraussetzung:** Das NAS-Modell muss den Container Manager unterstützen (meist Plus-Modelle mit x86-Prozessor). Prüfen über Systemsteuerung → Info-Center oder im Paket-Zentrum nach „Container Manager“ suchen.
- **Verfügbarkeit:** Fällt das NAS aus, ist das Cockpit weg – Atera und Outlook laufen aber weiter.

**Ergebnis NAS-Check (26.11.2026): Die vorhandene Synology RS819 ist als Cockpit-Plattform ungeeignet.** Sie hat eine ARM-CPU (Realtek RTD1296), für die Synology den Container Manager offiziell nicht anbietet – es gäbe nur einen inoffiziellen Installationsweg per Skript, der für ein Firmen-Tool mit Kundendaten nicht in Frage kommt. Außerdem hat sie nur 2 GB RAM. **Die RS819 bleibt Backup-Ziel** für die Datenbank des Cockpits.

**Plattform wird nach der Demo festgelegt.** Optionen:

1. Linux-VM (Ubuntu Server + Docker) auf einem vorhandenen Hyper-V-Host – günstigster Weg, wenn Ressourcen frei sind (2 Kerne, 4 GB RAM, 40 GB).
2. Kleiner x86-Mini-PC (z. B. 16 GB RAM, SSD) mit Ubuntu Server und Docker, nur für das Cockpit.
3. Neues Synology Plus-Modell mit x86-CPU – nur sinnvoll, wenn die RS819 ohnehin ersetzt werden soll.

Am Konzept ändert sich dadurch nichts: Der Container läuft auf jedem Linux-Host mit Docker gleich; Zugriff nur im LAN, später per VPN über die Securepoint.

**Festlegung für den Betrieb: Aufteilung der Daten**

- **Cockpit-Host (z. B. Mini-PC):** Cockpit und Datenbank laufen lokal auf der SSD. Keine Live-Datenbank auf einer Netzwerkfreigabe – Dateisperren über SMB/NFS sind unzuverlässig, es wäre langsamer, und ein NAS-Ausfall würde das Cockpit mit stilllegen.
- **NAS (RS819) als Backup-Ziel:** automatische, nächtliche Sicherung der Datenbank auf eine NAS-Freigabe, mehrere Versionen (z. B. 30 Tage); Snapshots auf dem NAS als zusätzlicher Schutz.
- **NAS als Datenablage für Dateien:** sobald das Cockpit Dateien verwaltet (PDFs, Exporte der Infrastrukturanalyse, Berichte des Security Audits, Screenshots), liegen sie auf einer NAS-Freigabe; die Datenbank speichert nur den Verweis. Ist das NAS kurz nicht erreichbar, läuft das Cockpit weiter, nur die Dateien sind in dem Moment nicht abrufbar.
- **Außer Haus:** Die RS819 sichert zusätzlich auf den S3-Speicher – damit ist die 3-2-1-Regel erfüllt.
- **Wiederherstellungstest:** Das Backup einmal auf einer Testmaschine zurückspielen und prüfen, ob das Cockpit damit startet.

**Alternative: Cloud-Speicher statt NAS**

Die Datenbank läuft auch dann lokal auf dem Cockpit-Host – nur Backup und Datenablage wandern in die Cloud.

- **Backup in S3-kompatiblen Speicher** (z. B. der bereits genutzte bluechip S3): automatisch außer Haus, mit Versionierung und möglichst Objektsperre (Object Lock) gegen Ransomware. Vor dem Hochladen verschlüsseln (z. B. mit restic oder rclone), Schlüssel in Keeper. Die Datenbank ist klein, Sicherung und Wiederherstellung gehen auch über eine normale Leitung schnell.
- **Datenablage für Dateien im bairischcloud Cloudstorage (Nextcloud)**, sobald dieser steht – eigenes Produkt selbst nutzen, Praxistest und Argument gegenüber Kunden. Bis dahin lokale Ablage mit Backup.
- **Zu bedenken:** Bei Internetausfall im Büro sind die Dateien nicht abrufbar (das Cockpit läuft weiter); größere Dateien laden etwas langsamer als im LAN; Anbieter müssen Firmensitz und Datenhaltung in DE/EU haben, mit AV-Vertrag.
- **Lokale Zweitkopie behalten**, wenn das NAS ganz abgelöst wird, z. B. eine USB-Platte am Cockpit-Host – damit ist auch bei Internetausfall eine Wiederherstellung möglich.

**Zugriff von unterwegs: VPN über die Securepoint-Firewall**

- Das VPN endet auf der Firewall, nicht auf dem NAS. Das NAS bekommt keine Portfreigabe ins Internet.
- Optionen auf der UTM: **WireGuard** (erste Wahl), SSL-VPN (OpenVPN) oder IPsec.
- Firewall-Regel: Das VPN-Netz darf nur auf das NAS und dort nur auf den Port des Cockpits (HTTPS 443).
- Eigene VPN-Zugänge pro Person (z. B. für den Praktikanten).
- Interner DNS-Name, z. B. cockpit.olka.local.
- **Zertifikat:** Ohne öffentliche Erreichbarkeit Let's Encrypt per DNS-Challenge (z. B. mit Hetzner-DNS) oder ein internes Zertifikat von UTM bzw. Synology.
- Verbindungen zu Microsoft 365 und Atera laufen nur nach außen; nach innen muss nichts geöffnet werden.

## 10. Datenschutz und Sicherheit

- Kundendaten liegen auf dem eigenen NAS, nicht in einer fremden Cloud. Nur was gerade an die KI geht, verlässt das Haus.
- **AV-Vertrag** mit dem KI-Anbieter, da Kundenmails und Kundendaten personenbezogene Daten enthalten.
- Die KI sieht nur, was für die aktuelle Aufgabe nötig ist – nicht das ganze Postfach.
- Keine Zugangsdaten im Cockpit und nie an die KI; nur Verweis auf den Passwortmanager.
- API-Schlüssel nur auf dem Server, sicher verwahrt.
- Senden, Skripte und Änderungen in Microsoft 365 nur nach Freigabe.
- Hinweis „KI-generierte Antworten können Fehler enthalten“ in der Oberfläche.

## 11. KI-Auswahl

**Grundsatz: modellunabhängig bauen.** Das Cockpit spricht die KI über eine OpenAI-kompatible Schnittstelle an. So bleibt der Anbieter austauschbar, ohne neu zu bauen.

**Kandidaten:**

- **Langdock (Berlin):** eine API für viele Modelle (u. a. Mistral, Claude, GPT), EU-Hosting, AVV nach deutschem Recht, ISO 27001 / SOC 2; ca. 10 % Aufschlag auf die Providerpreise. Wird ohnehin als Partner geprüft. Einschränkung: läuft teils auf US-Hyperscalern in der EU; neue Modelle kommen mit einigen Wochen Verzögerung.
- **DeutschlandGPT (Germering):** regionaler Anbieter, mehrere Modelle mit API, teils auf deutscher Infrastruktur (Telekom Cloud). Synergie mit dem bairischcloud-Portal. Zu prüfen: welche Modelle tatsächlich per API verfügbar sind, Kostentransparenz (Tokenverbrauch), Erreichbarkeit – nach dem Erstgespräch kam bisher keine Rückmeldung.
- **Mistral direkt (Paris):** EU-Unternehmen, Datenverarbeitung standardmäßig in der EU – passt am besten zum Souveränitätskriterium.
- **IONOS AI Model Hub (Karlsruhe):** Open-Source-Modelle aus deutschen Rechenzentren, OpenAI-kompatibel; Qualität bei kniffliger Fehleranalyse selbst testen.
- **US-Anbieter (Claude, GPT über EU-Regionen):** stark bei Analyse, aber US-Firmensitz – beim Souveränitätskriterium der schwächste Punkt.

**Idee für den Einsatz:** ein Standardmodell (z. B. Mistral) für den Alltag mit Kundendaten (Mails einordnen, Lagebild, Zusammenfassungen); ein stärkeres Modell gezielt bei kniffligen Störungen, personenbezogene Daten vorher möglichst entfernen.

**Nächster Schritt:** DeutschlandGPT und Langdock nebeneinander testen – mit denselben anonymisierten Fällen aus der Historie. Kriterien: Qualität bei typischen Störungen, per API verfügbare Modelle, Kostentransparenz, Reaktionszeit und Support. Bei DeutschlandGPT dazu konkret einen API-Testzugang anfragen.

## 12. Vorgehen in Stufen

1. **Demo lokal auf dem Windows-PC** mit Docker Desktop (WSL2). Docker-Test mit nginx auf Port 3002 erfolgreich (26.11.2026). Inhalt der Demo: Kundenakte und Störungshilfe mit erfundenen Beispielkunden, KI zunächst mit **vorgefertigten Antworten**, Port 3002. Umsetzung nach der Bauvorgabe mit Claude Code.
2. **Echte KI-Anbindung in der Demo:** Vergleichstest DeutschlandGPT / Langdock, nur mit Demodaten.
3. **Plattform festlegen und Demo umziehen:** RS819 ist ungeeignet (siehe Abschnitt 9). Optionen: Linux-VM auf Hyper-V-Host, Mini-PC oder neues Synology Plus-Modell. Dieselbe Compose-Datei wird mitgenommen; weiterhin nur im Büro-LAN, internes Zertifikat. Backup der Datenbank auf die RS819.
4. **VPN-Zugriff von außen** über die Securepoint (WireGuard) ergänzen – am Cockpit selbst ändert sich nichts.
5. **Tool-Anbindungen klären** (Abschnitt 6), parallel zu den Schritten 1–4 möglich.
6. **Kundenakte als echte Datenbasis** aufbauen – mit dem Doku-Tool als Keimzelle.
7. **Fehler-Hilfe als Störungshilfe** produktiv einbinden.
8. **Atera anbinden** (Tickets, Gerätedaten, Alarme).
9. **Outlook anbinden** (Lesen und Zuordnen, dann Entwürfe).
10. **Prozesse** als geführte Checklisten starten, später halbautomatisch.
11. **Projekt-Assistent anbinden; Infrastrukturanalyse** per Export/Import an die Kundenakte koppeln (bleibt mobil).

Optional als Übung für den Praktikanten: Linux-VM mit Docker nach der Anleitung aufsetzen – sie kann später auch Option 1 der Plattform werden.

**Spätere Ausbaustufe: CRM light** – erst, wenn Kundenakte, Störungshilfe, Atera und Outlook stehen; nicht Teil der Demo. Die Kundenakte deckt einen Großteil eines CRM bereits ab, ergänzt würden nur:

- **Interessenten:** Kundenakte mit Status „Interessent“ (z. B. aus BNI-Empfehlungen, LinkedIn, Webseiten-Anfragen).
- **Verkaufschancen:** einfache Liste bzw. Spalten-Ansicht (Erstkontakt → Termin → Angebot → gewonnen/verloren) mit Betrag und erwartetem Abschluss.
- **Notizen und Wiedervorlagen:** Gesprächsnotizen und „nachfassen am …“ – Wiedervorlagen erscheinen im Morgen-Briefing.
- **Herkunft des Kontakts:** BNI, Empfehlung, Webseite usw. – zeigt, welcher Kanal wirklich etwas bringt.
- **Übergang zum Kunden:** Wird ein Interessent Kunde, startet mit einem Klick das Kunden-Onboarding inklusive Atera-Anlage, ohne Daten neu zu erfassen.

**Bewusst nicht im Cockpit:** Newsletter und Marketing-Automatisierung, Rechnungsstellung und Buchhaltung, aufwendige Umsatzprognosen, Kampagnen-Verwaltung – dafür gibt es spezialisierte Werkzeuge.

## 13. Offene Punkte

- Plattform fürs Cockpit festlegen (Linux-VM auf Hyper-V-Host, Mini-PC oder neues Synology Plus-Modell) – die RS819 ist ungeeignet und bleibt Backup-Ziel.
- Hornetsecurity: im Control Panel prüfen, ob es den Reiter „API Token“ gibt.
- ESET: offizielle Atera-Integration ansehen.
- Veeam, Securepoint und Omada: Weg ins Cockpit klären.
- DeutschlandGPT: nachhaken und API-Testzugang anfragen.
- Vergleichstest DeutschlandGPT / Langdock; danach KI-Anbieter festlegen und AV-Vertrag abschließen.
- Atera-KI-Funktionen prüfen und Abgrenzung zum Cockpit festlegen.
- Mail-zu-Ticket-Weg in Atera festlegen.
- Zertifikatsweg (DNS-Challenge oder intern) festlegen.
- Erste Prozessvorlagen definieren (Onboarding, Offboarding).
- Entscheiden, wie das Doku-Tool in die Kundenakte übergeht.
- Synaxon: API für Marketplace / Managed Services (Backup, Endpoint Security, Security Audit) und Zugang zur EGIS-API anfragen.
- Datenformat für die Übergabe Infrastrukturanalyse → Kundenakte festlegen.
- Keeper: prüfen, ob der Secrets Manager im Tarif enthalten ist.
