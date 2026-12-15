# Anleitung: Docker-Testumgebung für das KI-Cockpit

Nov 23, 2026 · @Oliver Kastler

> **Ziel:** Zwei Testumgebungen für das interne KI-Cockpit einrichten – Docker Desktop auf einem Windows-PC und eine Linux-VM mit Docker Engine – und mit einem Testcontainer prüfen, dass beide gleich funktionieren.
>
> **Zeitbedarf:** ca. 2–3 Stunden.

## 0. Wichtige Regeln vorab

- **Nur Testdaten.** Keine echten Kundendaten, keine Kundenpasswörter, keine echten API-Schlüssel auf den Testsystemen.
- **Nur im Büro-LAN.** Keine Portfreigaben an der Firewall einrichten, nichts öffentlich erreichbar machen.
- **Lizenzbedingungen nicht ungefragt bestätigen.** Bei Docker Desktop erscheint beim ersten Start eine Lizenzvereinbarung – vorher kurz mit Oliver abstimmen.
- **Alles dokumentieren.** IP-Adressen, Versionen, Probleme und Lösungen notieren (siehe Abschnitt 5).
- **Bei Unklarheiten fragen**, statt etwas auszuprobieren, das sich nicht rückgängig machen lässt.

## 1. Voraussetzungen prüfen

1. **Windows-PC:** Windows 10 oder 11 (64-Bit), am besten Pro (für Hyper-V). Mindestens 16 GB RAM, wenn Docker Desktop und die Linux-VM auf demselben PC laufen sollen.
2. **Virtualisierung aktiv:** Task-Manager öffnen → Leistung → CPU → „Virtualisierung: Aktiviert“. Steht dort „Deaktiviert“, muss sie im BIOS/UEFI eingeschaltet werden – dann mit Oliver abstimmen.
3. **Adminrechte** auf dem PC.
4. **Freier Speicher:** mindestens 60 GB (Docker Desktop plus VM).

## 2. Teil A: Docker Desktop auf dem Windows-PC

1. **Download:** Docker Desktop für Windows von der offiziellen Seite docker.com herunterladen (keine anderen Download-Seiten verwenden).
2. **Installation starten:** Installer als Administrator ausführen. Bei der Abfrage die Option **„Use WSL 2 instead of Hyper-V“** aktiviert lassen.
3. **Neustart** durchführen, wenn der Installer danach fragt.
4. **Docker Desktop starten.** Beim ersten Start erscheint die Lizenzvereinbarung → vorher mit Oliver abstimmen (siehe Regeln). Ein Docker-Konto ist für den Test nicht nötig; die Anmeldung kann übersprungen werden.
5. **Funktion prüfen:** PowerShell öffnen und eingeben:

```powershell
docker --version
docker run hello-world
```

Wenn eine Begrüßungsmeldung von Docker erscheint („Hello from Docker!“), läuft Docker Desktop.

6. **Ressourcen begrenzen** (wichtig, wenn auch die VM auf diesem PC läuft): Docker Desktop → Settings → Resources. Unter WSL 2 wird der Speicher über WSL gesteuert – für den Test reichen die Standardwerte meist. Wenn der PC träge wird, Oliver Bescheid geben.

## 3. Teil B: Linux-VM mit Docker Engine

### 3.1 VM anlegen (Hyper-V)

1. **Hyper-V aktivieren** (falls noch nicht aktiv): Windows-Features → „Hyper-V“ anhaken → Neustart.
2. **Ubuntu Server herunterladen:** von ubuntu.com die aktuelle **LTS-Version** von Ubuntu Server (64-Bit) als ISO laden.
3. **Virtuellen Switch anlegen:** Hyper-V-Manager → Manager für virtuelle Switches → **Externer Switch** an die Netzwerkkarte des PCs binden, damit die VM eine IP im Büro-LAN bekommt.
4. **Neue VM erstellen** mit diesen Werten:
   - Name: `cockpit-test`
   - Generation: **2**
   - Arbeitsspeicher: **4096 MB** (dynamischen Arbeitsspeicher ausschalten)
   - Netzwerk: der externe Switch aus Schritt 3
   - Festplatte: **40 GB**
   - Installationsmedium: die Ubuntu-ISO
5. **Vor dem ersten Start:** VM-Einstellungen → Prozessor → **2** virtuelle Prozessoren. Unter Sicherheit bei „Sicherer Start“ die Vorlage **„Microsoft UEFI-Zertifizierungsstelle“** wählen (sonst startet Ubuntu nicht).

### 3.2 Ubuntu Server installieren

1. VM starten und die Installation durchlaufen. Sprache und Tastatur: Deutsch.
2. Netzwerk: DHCP ist für den Test in Ordnung. **Die angezeigte IP-Adresse notieren.**
3. Benutzer anlegen: Name z. B. `olka`, sicheres Passwort → **in Keeper ablegen**, nicht auf Zettel.
4. **„Install OpenSSH server“ anhaken**, damit man sich später per SSH verbinden kann.
5. Keine zusätzlichen „Featured Server Snaps“ auswählen (vor allem nicht „docker“ – Docker wird im nächsten Schritt sauber installiert).
6. Nach der Installation neu starten und anmelden.
7. System aktualisieren:

```bash
sudo apt update && sudo apt upgrade -y
```

### 3.3 Docker Engine installieren

Für eine Test-VM ist das offizielle Installationsskript von Docker der schnellste Weg:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Danach den eigenen Benutzer zur Docker-Gruppe hinzufügen, damit nicht jeder Befehl `sudo` braucht:

```bash
sudo usermod -aG docker $USER
```

Abmelden und neu anmelden (oder `newgrp docker`), dann prüfen:

```bash
docker --version
docker compose version
docker run hello-world
```

Erscheint „Hello from Docker!“, läuft Docker auf der VM.

### 3.4 Prüfpunkt sichern

Im Hyper-V-Manager einen **Prüfpunkt (Checkpoint)** der VM erstellen, Name z. B. `Docker installiert`. Damit kann man jederzeit auf diesen sauberen Stand zurück.

## 4. Teil C: Gemeinsamer Test mit Docker Compose

Der gleiche Testcontainer soll auf **beiden** Systemen laufen. Damit prüfen wir, dass später dieselbe Compose-Datei auf PC, VM und NAS funktioniert.

1. **Ordner anlegen:**
   - Windows: `C:\cockpit-test`
   - Linux-VM: `mkdir ~/cockpit-test && cd ~/cockpit-test`
2. **Datei `docker-compose.yml`** in diesem Ordner anlegen (Windows: mit einem Texteditor, Linux: `nano docker-compose.yml`) mit genau diesem Inhalt:

```yaml
services:
  testweb:
    image: nginx:alpine
    container_name: cockpit-testweb
    ports:
      - "3002:80"
    restart: unless-stopped
```

3. **Container starten** (im Ordner ausführen):

```bash
docker compose up -d
```

4. **Im Browser prüfen:**
   - Windows-PC: `http://localhost:3002`
   - Linux-VM: von einem Büro-PC aus `http://<IP-der-VM>:3002`

   Erscheint „Welcome to nginx!“, funktioniert alles.
5. **Status und Logs ansehen:**

```bash
docker compose ps
docker compose logs
```

6. **Container wieder stoppen:**

```bash
docker compose down
```

Port 3002 ist bewusst gewählt: 3000 und 3001 sind für andere interne Tools reserviert.

## 5. Dokumentation und Rückmeldung

Nach Abschluss bitte kurz festhalten und an Oliver geben:

- **Windows-PC:** Rechnername, Windows-Version, RAM, Docker-Desktop-Version
- **Linux-VM:** Ubuntu-Version, IP-Adresse, Docker-Version, Docker-Compose-Version, Name des Prüfpunkts
- **Test:** Hat die nginx-Testseite auf beiden Systemen funktioniert?
- **Probleme:** Was hat nicht geklappt, und wie wurde es gelöst?
- **Zeitaufwand** insgesamt

## 6. Checkliste

- [ ] Voraussetzungen geprüft (Virtualisierung, RAM, Speicher)
- [ ] Docker Desktop installiert, `hello-world` erfolgreich
- [ ] Hyper-V-VM `cockpit-test` angelegt (2 Kerne, 4 GB RAM, 40 GB)
- [ ] Ubuntu Server LTS installiert, IP notiert, Passwort in Keeper
- [ ] Docker Engine installiert, `hello-world` erfolgreich
- [ ] Prüfpunkt „Docker installiert“ erstellt
- [ ] Compose-Test auf dem Windows-PC erfolgreich
- [ ] Compose-Test auf der Linux-VM erfolgreich (Aufruf von einem anderen Büro-PC)
- [ ] Dokumentation an Oliver übergeben
