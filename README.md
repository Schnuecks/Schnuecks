## Hi, I'm Schnuecks 👋

<details>
<summary><b>🇩🇪 Auf Deutsch lesen</b></summary>

<br>

**Hallo, ich bin Schnuecks!** 3D-Druck-Fan und Homelab-Bastler aus Deutschland. Ich baue kleine selbstgehostete Werkzeuge
für mein eigenes Setup und teile sie, wenn sie auch anderen helfen können.

- 🖨️ **3D-Druck** mit einem Bambu Lab P2S und einem Prusa Mini+
- 🏠 **Homelab & Self-Hosting**: eigene Dienste zuhause, in Docker
- 🐍 Meistens **Python** und **Rust**, dazu etwas Shell
- 🌐 Alle Projekte auf einen Blick: **[schnuecks.dev/de](https://schnuecks.dev/de/)**

Ich entwickle mit einem KI-Assistenten an meiner Seite. Er schreibt einen guten Teil von Code,
Tests und Doku, aber was gebaut wird, wie es sich verhält und was am Ende veröffentlicht wird,
entscheide ich. Jedes Release läuft vorher eine Weile auf meiner eigenen Hardware.

Wichtiger als jede Funktion ist mir dabei die Sicherheit: Wenn sich etwas nicht sicher umsetzen
lässt, baue ich es lieber gar nicht. Deshalb durchläuft jedes Projekt bei jeder Änderung
seine Tests, einen Container-Scan (Trivy) und Dependabot; die Web-Apps werden zusätzlich mit
OWASP ZAP gescannt. Vor der Veröffentlichung bekommt jedes Projekt einen Sicherheits-Review:
Funde werden mit einem Test nachgestellt, behoben und danach erneut geprüft – nachzulesen in den
Changelogs. Etwas gefunden? Jedes Repository hat eine Sicherheitsrichtlinie, um es vertraulich
zu melden.

Wenn dir meine Projekte helfen, kannst du mir gern auf Ko-fi einen Kaffee ausgeben ☕

<p>
  <a href="https://ko-fi.com/schnuecks"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Unterstütze mich auf Ko-fi"></a>
</p>

---

### <img src="assets/plateshelf-logo.svg" width="28" align="top" alt=""> [PlateShelf](https://github.com/Schnuecks/plateshelf) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Ein selbstgehostetes Archiv für deine 3D-Drucke.** PlateShelf liest geslicte Dateien aus
Bambu Studio, OrcaSlicer, PrusaSlicer, Cura und anderen und zeigt sie so übersichtlich wie dein
Slicer: Platten mit Vorschau, Druckzeit, Filament, Kosten und eine 3D-Vorschau der echten
Druckbahnen.

- Direktimport von **Bambu-Lab-**, **Prusa-** (PrusaLink), **Klipper-** (Moonraker) und **OctoPrint-**Druckern
- **Druckverlauf** mit Statistik, Notizen je Druck und eigenen Fotos vom fertigen Druck
- Benutzerkonten mit Rollen, Passkeys, Single Sign-on, tägliche Sicherungen, sechs Sprachen, helles und dunkles Design
- Läuft als ein einziger Docker-Container auf PC, NAS oder Raspberry Pi

<p>
  <a href="https://github.com/Schnuecks/plateshelf"><img src="assets/plateshelf-overview.png" width="49%" alt="PlateShelf-Übersicht aller Projekte"></a>
  <a href="https://github.com/Schnuecks/plateshelf"><img src="assets/plateshelf-preview.png" width="49%" alt="PlateShelf mit der 3D-Vorschau der Druckbahnen"></a>
</p>

---

### <img src="assets/filagram-logo.svg" width="28" align="top" alt=""> [Filagram](https://github.com/Schnuecks/filagram) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Eine NFC-Spulenstation für OpenPrintTag – mit Waage, ohne Löten.** Spule auflegen: Filagram
liest den OpenPrintTag (NFC-V), wiegt das verbleibende Filament und schreibt den aktuellen Bestand
direkt auf den Tag zurück. Die Daten bleiben auf der Spule selbst; Spoolman lässt sich optional
anbinden.

- **Vier steckbare M5Stack-Grove-Module** (`C124`, `U177`, `U216`, `U006`), fünf supportfreie Druckteile, vier M3-Schrauben, kein Löten
- **5-kg-Waage mit 2-Punkt-Kalibrierung** und vollständiger OpenPrintTag-Schreiber für eigene Spulen
- **Browser-Flash per USB** (Improv Serial) und 1-Klick-WLAN-OTA-Updates mit SHA-256-Prüfung und Bestätigung per Taste
- **Rust/WASM-Weboberfläche** in sechs Sprachen, läuft komplett ohne eigenen Server. Mehr auf [schnuecks.dev](https://schnuecks.dev/de/filagram/)

<p>
  <a href="https://github.com/Schnuecks/filagram"><img src="assets/filagram-banner.png" width="49%" alt="Filagram zeigt 612 g verbleibendes PLA-Filament auf einer Spule mit OpenPrintTag"></a>
  <a href="https://github.com/Schnuecks/filagram"><img src="assets/filagram-station.png" width="49%" alt="Zusammengebaute Filagram-Station mit Wiegeplatte, Zentrierkegel und Konsole"></a>
</p>

---

### <img src="assets/nine-lives-logo.svg" width="28" align="top" alt=""> [Nine Lives](https://github.com/Schnuecks/ha-nine-lives) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Einem Gerät in Home Assistant ein neues Leben geben.** Nine Lives ersetzt ein Gerät, ohne etwas
kaputtzumachen: Das neue Gerät übernimmt Entity-IDs, Einstellungen und Verlauf des alten, und
Automationen, Dashboards und das Energie-Dashboard laufen einfach weiter – zum Beispiel beim
Umzug von Sensoren von Zigbee auf Thread/Matter.

- **Entitäten nach Typ und Einheit gepaart**, mit Vorschau jeder Änderung und Rückgängig mit einem Klick
- **Verlauf und Langzeitstatistik** laufen weiter, Zählerstände ohne Sprung im Energie-Dashboard
- **Verweise mitgezogen**: Geräte-Trigger, Dashboards, Gruppen und andere Helfer; YAML-Dateien werden nur gemeldet
- Tauscht sogar, wenn das alte Gerät schon in der App des Herstellers gelöscht wurde; Installation über HACS

<p>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-pairs-dark.png"><img src="assets/nine-lives-pairs.png" width="49%" alt="Nine Lives ordnet die Entitäten des alten und neuen Geräts einander zu"></picture></a>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-preview-dark.png"><img src="assets/nine-lives-preview.png" width="49%" alt="Vorschau von Nine Lives mit übernommenen IDs und umgeschriebenen Verweisen"></picture></a>
</p>

---

### <img src="assets/unclouded-logo.svg" width="28" align="top" alt=""> [Unclouded](https://github.com/Schnuecks/ha-unclouded) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Was in Home Assistant auch ohne Internet läuft.** Unclouded verfolgt jede Automation über
Skripte, Szenen, Helfer und Templates bis zu den Integrationen dahinter und zeigt, was ohne
Internet weiterläuft – und was du gegen den Rest tun kannst.

- **Jede Automation eingeordnet**: läuft weiter, verliert ihre Benachrichtigungen oder fällt aus, jeweils mit kurzer Begründung
- **Vorschläge, die zu deinem Setup passen**, mit Link direkt zur passenden Einstellung
- Prüft den **Sprachassistenten** und vergleicht die Einschätzung mit **echten Ausfällen**
- Liest nur und ändert nichts; in der HACS-Standardliste. Mehr auf [schnuecks.dev](https://schnuecks.dev/de/unclouded/)

<p>
  <a href="https://github.com/Schnuecks/ha-unclouded"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/unclouded-overview-dark.png"><img src="assets/unclouded-overview.png" width="64%" alt="Unclouded zeigt, wie viele Automationen ohne Internet weiterlaufen, und was du tun kannst"></picture></a>
</p>

---

### <img src="assets/threadflow-logo.svg" width="28" align="top" alt=""> [ThreadFlow](https://github.com/Schnuecks/threadflow) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Dein Thread-Netz in 3D – und was damit los ist.** ThreadFlow zeigt alle Router, Border Router
und Endgeräte deines Thread-Netzes als lebendigen 3D-Graphen mit Verbindungsqualität, Signalstärke
und Datenfluss – und sagt dir verständlich, was nicht stimmt und was du dagegen tun kannst.

- **Live-3D-Netz** in Ebenen, Explosionsansicht, Fokusmodus und Was-wäre-wenn-Simulation
- **Diagnose mit Gesundheitswert**, 24-Stunden-Verlauf, Vorher-nachher-Vergleich und Kanalspektrum
- **Geräte und Controller (Fabrics) verwalten**, neue Geräte per Code oder QR-Scan koppeln, Gerätetausch automatisch erkannt
- **Home Assistant** (Namen, Räume, MQTT-Discovery) und Benachrichtigungen per Pushover, ntfy oder Webhook. Mehr auf [schnuecks.dev](https://schnuecks.dev/de/threadflow/)

<p>
  <a href="https://github.com/Schnuecks/threadflow"><img src="assets/threadflow-mesh.png" width="49%" alt="ThreadFlow zeigt ein Thread-Netz in 3D"></a>
  <a href="https://github.com/Schnuecks/threadflow"><img src="assets/threadflow-diagnosis.png" width="49%" alt="ThreadFlow-Diagnose mit Gesundheitswert und Befunden"></a>
</p>

---

### <img src="assets/mailreports-logo.svg" width="28" align="top" alt=""> [mailreports](https://github.com/Schnuecks/mailreports) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**DMARC- und TLS-Berichte im Klartext.** mailreports holt die täglichen DMARC- und
SMTP-TLS-Berichte deiner Domains aus einem Postfach und erklärt sie: wer in deinem Namen
E-Mails versendet hat, ob sie echt waren und wie die empfangenden Server damit verfahren sind –
statt XML und Fehlercodes.

- **Jeder Berichtseintrag erklärt**, Absender eingeordnet als eigene Server, beauftragte Dienste, Weiterleitungen oder Unbekannte, mit Reverse-DNS und Netz
- **DNS-Prüfung** für DMARC, SPF, DKIM, MTA-STS und TLS-RPT und eine Empfehlung, wann die Richtlinie strenger werden kann
- **Benachrichtigungen** per Pushover, ntfy, Webhook oder E-Mail, dazu eine Wochenübersicht
- Passkeys, Single Sign-on, sechs Sprachen; ein Container, eine SQLite-Datei. Mehr auf [schnuecks.dev](https://schnuecks.dev/de/mailreports/)

<p>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-overview.png" width="49%" alt="mailreports-Übersicht mit der DMARC-Bestehensquote zweier Domains"></a>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-report.png" width="49%" alt="mailreports erklärt einen DMARC-Bericht Eintrag für Eintrag"></a>
</p>

---

### <img src="assets/print-roulette-logo.svg" width="28" align="top" alt=""> [Print Roulette](https://github.com/Schnuecks/print-roulette) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Am Rad drehen und einen zufälligen 3D-Druck entdecken.** Print Roulette wählt ein Modell von
MakerWorld, Printables, Cults3D, Thingiverse oder MyMiniFactory und verlinkt direkt auf dessen
Seite – für die Abende, an denen du etwas drucken willst, aber nicht weißt, was.

- **Glücksrad** in den Farben der Plattformen: für eine zufällige Plattform drehen oder direkt auf einer würfeln
- **Spezialfelder:** Jackpot, Joker, Niete und druckbare Modelle der NASA, abschaltbar
- **Vorschaubild, Titel und Ersteller**, Filter für kostenlose Modelle und gegen NSFW-Inhalte
- **Keine Datenbank, keine Anmeldung, kein Tracking**, sechs Sprachen, helles und dunkles Design
- Ein kleiner Container ohne Abhängigkeiten außer der Python-Standardbibliothek

<p>
  <a href="https://github.com/Schnuecks/print-roulette"><img src="assets/print-roulette-desktop.png" width="64%" alt="Print Roulette mit Glücksrad, Ergebnis und Verlauf"></a>
</p>

<details>
<summary>Handy-Ansicht anzeigen</summary>
<p>
  <a href="https://github.com/Schnuecks/print-roulette"><img src="assets/print-roulette-mobile.png" width="31%" alt="Print Roulette auf dem Handy im hellen Design"></a>
</p>
</details>

---

### <img src="assets/traefik-pihole-sync-logo.svg" width="28" align="top" alt=""> [traefik-pihole-sync](https://github.com/Schnuecks/traefik-pihole-sync) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Traefik-Hostnamen als lokale DNS-Einträge in Pi-hole v6.** Starte einen Container mit einer
`Host()`-Regel, und eine Minute später löst sein Name im ganzen Netz auf; entfernst du ihn,
verschwindet auch der Eintrag.

- **A-, AAAA- oder CNAME-Einträge**, für einen oder mehrere Pi-holes gleichzeitig
- **Sicher gebaut:** löscht nur Einträge, die es selbst angelegt hat, verzögertes Löschen, Probelauf-Modus
- Domainfilter, ruhige Logs und ein kleiner Container ohne Root-Rechte für amd64 und arm64

---

</details>

3D printing enthusiast and homelab tinkerer from Germany. I build small self-hosted tools
for my own setup and share them when they might be useful to others too.

- 🖨️ **3D printing** on a Bambu Lab P2S and a Prusa Mini+
- 🏠 **Homelab & self-hosting**: my own services at home, running in Docker
- 🐍 Mostly **Python** and **Rust**, with a bit of Shell
- 🌐 All my projects at a glance: **[schnuecks.dev](https://schnuecks.dev)**

I build my projects with an AI assistant by my side. It writes a good share of the code, tests
and docs, but what gets built, how it behaves and what finally gets released is my decision.
Every release runs on my own hardware for a while first.

Security matters more to me than any feature: if something can't be done securely, I'd rather
not build it at all. That's why every project runs its test suite, a container
scan (Trivy) and Dependabot on each change; the web apps are also scanned with OWASP ZAP.
Before going public, each project gets a security review: findings are reproduced with a test,
fixed, and the fix is checked again – you can follow it in the changelogs. Found something?
Every repository has a security policy for reporting it privately.

If my projects are useful to you, you can buy me a coffee ☕ on Ko-fi

<p>
  <a href="https://ko-fi.com/schnuecks"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
</p>

---

### <img src="assets/plateshelf-logo.svg" width="28" align="top" alt=""> [PlateShelf](https://github.com/Schnuecks/plateshelf) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**A self-hosted archive for your 3D prints.** PlateShelf reads sliced files from Bambu Studio,
OrcaSlicer, PrusaSlicer, Cura and others and shows them as clearly as your slicer does:
plates with previews, print time, filament, costs and a 3D preview of the actual toolpaths.

- Direct import from **Bambu Lab**, **Prusa** (PrusaLink), **Klipper** (Moonraker) and **OctoPrint** printers
- **Print history** with statistics, notes per print and your own photos of the result
- User accounts with roles, passkeys, single sign-on, daily backups, six languages, light and dark theme
- Runs as a single Docker container on a PC, NAS or Raspberry Pi

<p>
  <a href="https://github.com/Schnuecks/plateshelf"><img src="assets/plateshelf-overview.png" width="49%" alt="PlateShelf overview of all projects"></a>
  <a href="https://github.com/Schnuecks/plateshelf"><img src="assets/plateshelf-preview.png" width="49%" alt="PlateShelf 3D preview of the toolpaths"></a>
</p>

---

### <img src="assets/filagram-logo.svg" width="28" align="top" alt=""> [Filagram](https://github.com/Schnuecks/filagram) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**An NFC spool station for OpenPrintTag – with scale, no soldering.** Put a filament spool on the
station: Filagram reads its OpenPrintTag (NFC-V) tag, weighs how much filament is left and writes
the updated amount straight back to the tag. Everything lives on the spool itself; Spoolman can be
connected optionally.

- **Four plug-in M5Stack Grove modules** (`C124`, `U177`, `U216`, `U006`), five support-free printed parts, four M3 screws, no soldering
- **5 kg scale with 2-point calibration** and full OpenPrintTag writer for your own spools
- **Browser flashing via USB** (Improv Serial) and one-click Wi-Fi OTA updates with SHA-256 verification and physical button confirmation
- **Rust/WASM web UI** in six languages, works completely standalone without a server. More at [schnuecks.dev](https://schnuecks.dev/filagram/)

<p>
  <a href="https://github.com/Schnuecks/filagram"><img src="assets/filagram-banner.png" width="49%" alt="Filagram showing 612 g of remaining PLA filament on an OpenPrintTag spool"></a>
  <a href="https://github.com/Schnuecks/filagram"><img src="assets/filagram-station.png" width="49%" alt="Assembled Filagram station with weighing plate, centring cone and rear console"></a>
</p>

---

### <img src="assets/nine-lives-logo.svg" width="28" align="top" alt=""> [Nine Lives](https://github.com/Schnuecks/ha-nine-lives) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Give a device a new life in Home Assistant.** Nine Lives replaces a device without breaking
anything: the new device takes over the entity IDs, settings and history of the old one, so
automations, dashboards and the energy dashboard simply keep working – for example when moving
sensors from Zigbee to Thread/Matter.

- **Entities paired by type and unit**, with a preview of every change and one-click undo
- **History and long-term statistics** continue, meter sums without a jump in the energy dashboard
- **References taken along**: device triggers, dashboards, groups and other helpers; YAML files are only reported
- Swaps even when the old device was already deleted in the manufacturer's app; installed via HACS

<p>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-pairs-dark.png"><img src="assets/nine-lives-pairs.png" width="49%" alt="Nine Lives pairing the entities of the old and the new device"></picture></a>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-preview-dark.png"><img src="assets/nine-lives-preview.png" width="49%" alt="Nine Lives preview with the entity IDs taken over and the rewritten references"></picture></a>
</p>

---

### <img src="assets/unclouded-logo.svg" width="28" align="top" alt=""> [Unclouded](https://github.com/Schnuecks/ha-unclouded) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**What in Home Assistant still works without the internet.** Unclouded follows every
automation through scripts, scenes, helpers and templates down to the integrations behind it,
and shows what keeps running when the internet is gone – and what you can do about the rest.

- **Every automation sorted**: keeps working, loses its notifications, or stops, each with a short reason
- **Suggestions that fit your setup**, with a link straight to the right setting
- Checks the **voice assistant** and compares the estimate with **real outages**
- Only reads, never changes anything; in the HACS default list. More at [schnuecks.dev](https://schnuecks.dev/unclouded/)

<p>
  <a href="https://github.com/Schnuecks/ha-unclouded"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/unclouded-overview-dark.png"><img src="assets/unclouded-overview.png" width="64%" alt="Unclouded showing how many automations keep working without the internet, and what you can do"></picture></a>
</p>

---

### <img src="assets/threadflow-logo.svg" width="28" align="top" alt=""> [ThreadFlow](https://github.com/Schnuecks/threadflow) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Your Thread network in 3D – and what is wrong with it.** ThreadFlow shows every router, border
router and end device of your Thread mesh as a live 3D graph with link quality, signal strength
and data flow – and tells you in plain language what is wrong and what to do about it.

- **Live 3D mesh** in layers, explode view, focus mode and what-if failure simulation
- **Diagnosis with health score**, 24-hour history, before/after comparisons and channel spectrum
- **Manage devices and controllers (fabrics)**, pair via setup code or QR scan, automatic device swap recognition
- **Home Assistant** (names, rooms, MQTT discovery) and notifications via Pushover, ntfy or webhook. More at [schnuecks.dev](https://schnuecks.dev/threadflow/)

<p>
  <a href="https://github.com/Schnuecks/threadflow"><img src="assets/threadflow-mesh.png" width="49%" alt="ThreadFlow showing a Thread mesh in 3D"></a>
  <a href="https://github.com/Schnuecks/threadflow"><img src="assets/threadflow-diagnosis.png" width="49%" alt="ThreadFlow diagnosis panel with health score and findings"></a>
</p>

---

### <img src="assets/mailreports-logo.svg" width="28" align="top" alt=""> [mailreports](https://github.com/Schnuecks/mailreports) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**DMARC and TLS reports in plain words.** mailreports fetches the daily DMARC and SMTP TLS
reports for your domains from a mailbox and explains them: who sent email in your name,
whether it was genuine and what the receiving servers did with it – instead of XML and
result codes.

- **Every report record explained**, senders classified as your own servers, services, forwarders or unknown, with reverse DNS and network
- **DNS check** for DMARC, SPF, DKIM, MTA-STS and TLS-RPT, and a recommendation when the policy can be tightened
- **Notifications** via Pushover, ntfy, webhook or email, plus a weekly summary
- Passkeys, single sign-on, six languages; one container, one SQLite file. More at [schnuecks.dev](https://schnuecks.dev/mailreports/)

<p>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-overview.png" width="49%" alt="mailreports overview with the DMARC pass rate of two domains"></a>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-report.png" width="49%" alt="mailreports explaining a DMARC report record by record"></a>
</p>

---

### <img src="assets/print-roulette-logo.svg" width="28" align="top" alt=""> [Print Roulette](https://github.com/Schnuecks/print-roulette) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Spin the wheel and discover a random 3D print.** Print Roulette picks a model from
MakerWorld, Printables, Cults3D, Thingiverse or MyMiniFactory and links straight to its page, for the
evenings when you want to print something but don't know what.

- **Prize wheel** in the platform colours: spin for a random platform or roll on one directly
- **Special fields:** jackpot, joker, blank and printable models from NASA, can be switched off
- **Preview image, title and creator**, filters for free models and for hiding NSFW content
- **No database, no login, no tracking**, six languages, light and dark mode
- A small container with no dependencies beyond the Python standard library

<p>
  <a href="https://github.com/Schnuecks/print-roulette"><img src="assets/print-roulette-desktop.png" width="64%" alt="Print Roulette with the prize wheel, a result and the history"></a>
</p>

<details>
<summary>Show phone view</summary>
<p>
  <a href="https://github.com/Schnuecks/print-roulette"><img src="assets/print-roulette-mobile.png" width="31%" alt="Print Roulette on a phone in light mode"></a>
</p>
</details>

---

### <img src="assets/traefik-pihole-sync-logo.svg" width="28" align="top" alt=""> [traefik-pihole-sync](https://github.com/Schnuecks/traefik-pihole-sync) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Traefik hostnames as local DNS records in Pi-hole v6.** Start a container with a `Host()`
rule and its name resolves on your network a minute later; remove it and the record goes
away again.

- **A, AAAA or CNAME records**, for one or several Pi-holes at once
- **Safe by design:** only deletes records it created itself, delayed deletion, dry-run mode
- Domain filter, quiet logs and a small non-root container for amd64 and arm64
