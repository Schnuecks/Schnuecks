## Hi, I'm Schnuecks 👋

<details>
<summary><b>🇩🇪 Auf Deutsch lesen</b></summary>

<br>

**Hallo, ich bin Schnuecks!** 3D-Druck-Fan und Homelab-Bastler aus Deutschland. Ich baue kleine
selbstgehostete Werkzeuge und Open-Source-Projekte für mein eigenes Setup und teile sie, wenn sie
auch anderen helfen können.

- 🖨️ **3D-Druck** mit einem Bambu Lab P2S und einem Prusa Mini+
- 🏠 **Homelab, Home Assistant & ESP32**: eigene Dienste in Docker, HA-Integrationen und kleine Hardware-Projekte
- 🐍 Meistens **Python**, **Rust** und **TypeScript**, dazu etwas Shell
- 🌐 Alle Projekte auf einen Blick: **[schnuecks.dev/de](https://schnuecks.dev/de/)**

Ich entwickle mit einem KI-Assistenten an meiner Seite. Er schreibt einen guten Teil von Code,
Tests und Doku, aber was gebaut wird, wie es sich verhält und was am Ende veröffentlicht wird,
entscheide ich. Jedes Release läuft vorher eine Weile auf meiner eigenen Hardware.

Wichtiger als jede Funktion ist mir dabei die Sicherheit: Wenn sich etwas nicht sicher umsetzen
lässt, baue ich es lieber gar nicht. Deshalb durchläuft jedes Projekt bei jeder Änderung seine
Tests und Dependabot; Docker-Projekte erhalten zusätzlich Container-Scans (Trivy) und Web-Apps
werden mit OWASP ZAP geprüft. Vor der Veröffentlichung bekommt jedes Projekt einen
Sicherheits-Review: Funde werden mit einem Test nachgestellt, behoben und danach erneut geprüft –
nachzulesen in den Changelogs. Etwas gefunden? Jedes Repository hat eine Sicherheitsrichtlinie, um
es vertraulich zu melden.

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

- **Direktimport:** holt Drucke direkt von Bambu Lab, Prusa (PrusaLink), Klipper (Moonraker) und OctoPrint
- **3D-Vorschau & Verlauf:** echte Druckbahnen auch live beim laufenden Druck, dazu Statistik, Notizen und eigene Fotos
- **Sicher & mehrsprachig:** Benutzerkonten mit Rollen, Passkeys, Single Sign-on, tägliche Sicherungen, sechs Sprachen, hell und dunkel
- **Schnell gestartet:** ein einzelner Docker-Container für PC, NAS oder Raspberry Pi

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/plateshelf/)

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

- **Ohne Löten gebaut:** vier steckbare M5Stack-Grove-Module (`C124`, `U177`, `U216`, `U006`), fünf supportfreie Druckteile und vier M3-Schrauben
- **Wiegen & schreiben:** 5-kg-Waage mit 2-Punkt-Kalibrierung und vollständiger OpenPrintTag-Schreiber für eigene Spulen
- **Browser-Setup & OTA:** per USB im Browser flashen (Improv Serial) und spätere Updates per Klick über WLAN mit SHA-256-Prüfung und Tastenbestätigung laden
- **Eigenständig nutzbar:** Rust/WASM-Weboberfläche in sechs Sprachen direkt auf dem ESP32-S3, Spoolman optional

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/filagram/)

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

- **Kluge Zuordnung:** Entitäten nach Typ und Einheit gepaart, mit Vorschau jeder Änderung und Rückgängig mit einem Klick
- **Durchgehender Verlauf:** Verlauf, Langzeitstatistik und Zählerstände im Energie-Dashboard laufen ohne Sprung weiter
- **Verweise mitgezogen:** Geräte-Trigger, Dashboards, Gruppen und andere Helfer werden umgeschrieben; YAML-Dateien werden gemeldet
- **Einfache Einrichtung:** tauscht sogar, wenn das alte Gerät schon in der Hersteller-App gelöscht wurde; Installation über HACS

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/nine-lives/)

<p>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-pairs-dark.png"><img src="assets/nine-lives-pairs.png" width="49%" alt="Nine Lives ordnet die Entitäten des alten und neuen Geräts einander zu"></picture></a>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-preview-dark.png"><img src="assets/nine-lives-preview.png" width="49%" alt="Vorschau von Nine Lives mit übernommenen IDs und umgeschriebenen Verweisen"></picture></a>
</p>

---

### <img src="assets/unclouded-logo.svg" width="28" align="top" alt=""> [Unclouded](https://github.com/Schnuecks/ha-unclouded) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Was in Home Assistant auch ohne Internet läuft.** Unclouded verfolgt jede Automation über
Skripte, Szenen, Helfer und Templates bis zu den Integrationen dahinter und zeigt, was ohne
Internet weiterläuft – und was du gegen den Rest tun kannst.

- **Jede Automation eingeordnet:** läuft weiter, verliert ihre Benachrichtigungen oder fällt aus, jeweils mit kurzer Begründung
- **Passende Vorschläge:** konkrete Empfehlungen für dein Setup mit Link direkt zur passenden Einstellung
- **Sprachassistent & Praxischeck:** prüft den Sprachassistenten und vergleicht die Einschätzung mit echten Ausfällen
- **Nur lesend:** ändert nichts an deinem Setup; verfügbar in der HACS-Standardliste

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/unclouded/)

<p>
  <a href="https://github.com/Schnuecks/ha-unclouded"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/unclouded-overview-dark.png"><img src="assets/unclouded-overview.png" width="64%" alt="Unclouded zeigt, wie viele Automationen ohne Internet weiterlaufen, und was du tun kannst"></picture></a>
</p>

---

### <img src="assets/threadflow-logo.svg" width="28" align="top" alt=""> [ThreadFlow](https://github.com/Schnuecks/threadflow) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Dein Thread-Netz in 3D – und was damit los ist.** ThreadFlow zeigt alle Router, Border Router
und Endgeräte deines Thread-Netzes als lebendigen 3D-Graphen mit Verbindungsqualität, Signalstärke
und Datenfluss – und sagt dir verständlich, was nicht stimmt und was du dagegen tun kannst.

- **Live-3D-Netz:** Ansicht in Ebenen, Explosionsansicht, Fokusmodus und Was-wäre-wenn-Simulation
- **Diagnose & Verlauf:** Gesundheitswert, 24-Stunden-Verlauf, Vorher-nachher-Vergleich und Kanalspektrum
- **Geräte & Fabrics:** Geräte und Controller verwalten, per Code oder QR-Scan koppeln, Gerätetausch automatisch erkannt
- **Home Assistant & Meldungen:** Namen, Räume und MQTT-Discovery für Home Assistant sowie Alarme per Pushover, ntfy oder Webhook

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/threadflow/)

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

- **Klartext statt XML:** jeder Berichtseintrag erklärt, Absender als eigene Server, Dienste, Weiterleitungen oder Unbekannte eingeordnet
- **DNS-Prüfung:** prüft DMARC, SPF, DKIM, MTA-STS und TLS-RPT und empfiehlt, wann die Richtlinie strenger werden kann
- **Benachrichtigungen:** Meldungen per Pushover, ntfy, Webhook oder E-Mail sowie eine Wochenübersicht
- **Schlank & sicher:** Passkeys, Single Sign-on, sechs Sprachen; ein Docker-Container, eine SQLite-Datei

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/mailreports/)

<p>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-overview.png" width="49%" alt="mailreports-Übersicht mit der DMARC-Bestehensquote zweier Domains"></a>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-report.png" width="49%" alt="mailreports erklärt einen DMARC-Bericht Eintrag für Eintrag"></a>
</p>

---

### <img src="assets/print-roulette-logo.svg" width="28" align="top" alt=""> [Print Roulette](https://github.com/Schnuecks/print-roulette) <img src="https://img.shields.io/badge/stabil-2E7D32" alt="stabil">

**Am Rad drehen und einen zufälligen 3D-Druck entdecken.** Print Roulette wählt ein Modell von
MakerWorld, Printables, Cults3D, Thingiverse oder MyMiniFactory und verlinkt direkt auf dessen
Seite – für die Abende, an denen du etwas drucken willst, aber nicht weißt, was.

- **Glücksrad & Direktwurf:** Rad in den Farben der Plattformen für eine zufällige Plattform oder direkt auf einer würfeln
- **Spezialfelder:** Jackpot, Joker, Niete und druckbare Modelle der NASA, jeweils abschaltbar
- **Vorschau & Filter:** Vorschaubild, Titel und Ersteller sowie Filter für kostenlose Modelle und gegen NSFW-Inhalte
- **Minimalistisch:** keine Datenbank, keine Anmeldung, kein Tracking; sechs Sprachen, hell und dunkel, ein kleiner Python-Container ohne externe Abhängigkeiten

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/print-roulette/)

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

- **Flexible Einträge:** verwaltet A-, AAAA- oder CNAME-Einträge für einen oder mehrere Pi-holes gleichzeitig
- **Sicher gebaut:** löscht nur selbst angelegte Einträge, mit verzögertem Löschen und Probelauf-Modus
- **Gezielte Steuerung:** Domainfilter und ruhige Logs ohne unnötiges Rauschen
- **Schlanker Container:** läuft ohne Root-Rechte für amd64 und arm64

Mehr auf [schnuecks.dev](https://schnuecks.dev/de/traefik-pihole-sync/)

---

</details>

3D printing enthusiast and homelab tinkerer from Germany. I build small self-hosted tools and
open-source projects for my own setup and share them when they might be useful to others too.

- 🖨️ **3D printing** on a Bambu Lab P2S and a Prusa Mini+
- 🏠 **Homelab, Home Assistant & ESP32**: my own services in Docker, HA integrations and small hardware projects
- 🐍 Mostly **Python**, **Rust** and **TypeScript**, with a bit of Shell
- 🌐 All my projects at a glance: **[schnuecks.dev](https://schnuecks.dev)**

I build my projects with an AI assistant by my side. It writes a good share of the code, tests
and docs, but what gets built, how it behaves and what finally gets released is my decision.
Every release runs on my own hardware for a while first.

Security matters more to me than any feature: if something can't be done securely, I'd rather
not build it at all. That's why every project runs its test suite and Dependabot on each change;
Docker projects also run container scans (Trivy), and web apps are scanned with OWASP ZAP.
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

- **Direct import:** fetches prints straight from Bambu Lab, Prusa (PrusaLink), Klipper (Moonraker) and OctoPrint printers
- **3D preview & history:** actual toolpaths including live progress while printing, plus statistics, notes and your own photos
- **Secure & multilingual:** user accounts with roles, passkeys, single sign-on, daily backups, six languages, light and dark theme
- **Quick to run:** a single Docker container for PC, NAS or Raspberry Pi

More at [schnuecks.dev](https://schnuecks.dev/plateshelf/)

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

- **Built without soldering:** four plug-in M5Stack Grove modules (`C124`, `U177`, `U216`, `U006`), five support-free printed parts and four M3 screws
- **Weigh & write:** 5 kg scale with 2-point calibration and full OpenPrintTag writer for your own spools
- **Browser setup & OTA:** flash over USB in the browser (Improv Serial) and pull later Wi-Fi updates on click with SHA-256 verification and physical button confirmation
- **Works standalone:** Rust/WASM web UI in six languages right on the ESP32-S3, Spoolman optional

More at [schnuecks.dev](https://schnuecks.dev/filagram/)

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

- **Smart pairing:** entities paired by type and unit, with a preview of every change and one-click undo
- **Continuous history:** history, long-term statistics and energy dashboard meters continue without a jump
- **References taken along:** device triggers, dashboards, groups and other helpers are rewritten; YAML files are reported
- **Easy setup:** swaps even when the old device was already deleted in the manufacturer's app; installed via HACS

More at [schnuecks.dev](https://schnuecks.dev/nine-lives/)

<p>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-pairs-dark.png"><img src="assets/nine-lives-pairs.png" width="49%" alt="Nine Lives pairing the entities of the old and the new device"></picture></a>
  <a href="https://github.com/Schnuecks/ha-nine-lives"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nine-lives-preview-dark.png"><img src="assets/nine-lives-preview.png" width="49%" alt="Nine Lives preview with the entity IDs taken over and the rewritten references"></picture></a>
</p>

---

### <img src="assets/unclouded-logo.svg" width="28" align="top" alt=""> [Unclouded](https://github.com/Schnuecks/ha-unclouded) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**What in Home Assistant still works without the internet.** Unclouded follows every
automation through scripts, scenes, helpers and templates down to the integrations behind it,
and shows what keeps running when the internet is gone – and what you can do about the rest.

- **Every automation sorted:** keeps working, loses its notifications, or stops, each with a short reason
- **Actionable suggestions:** recommendations that fit your setup, with a link straight to the right setting
- **Voice & real-world checks:** checks the voice assistant and compares the estimate with real outages
- **Read-only:** never changes anything in your setup; available in the HACS default list

More at [schnuecks.dev](https://schnuecks.dev/unclouded/)

<p>
  <a href="https://github.com/Schnuecks/ha-unclouded"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/unclouded-overview-dark.png"><img src="assets/unclouded-overview.png" width="64%" alt="Unclouded showing how many automations keep working without the internet, and what you can do"></picture></a>
</p>

---

### <img src="assets/threadflow-logo.svg" width="28" align="top" alt=""> [ThreadFlow](https://github.com/Schnuecks/threadflow) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Your Thread network in 3D – and what is wrong with it.** ThreadFlow shows every router, border
router and end device of your Thread mesh as a live 3D graph with link quality, signal strength
and data flow – and tells you in plain language what is wrong and what to do about it.

- **Live 3D mesh:** layer view, explode view, focus mode and what-if failure simulation
- **Diagnosis & history:** health score, 24-hour history, before/after comparisons and channel spectrum
- **Devices & fabrics:** manage devices and controllers, pair via setup code or QR scan, automatic device swap recognition
- **Home Assistant & alerts:** names, rooms and MQTT discovery for Home Assistant plus notifications via Pushover, ntfy or webhook

More at [schnuecks.dev](https://schnuecks.dev/threadflow/)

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

- **Plain language instead of XML:** every report record explained, senders classified as your own servers, services, forwarders or unknown
- **DNS check:** checks DMARC, SPF, DKIM, MTA-STS and TLS-RPT and recommends when the policy can be tightened
- **Notifications:** alerts via Pushover, ntfy, webhook or email, plus a weekly summary
- **Lean & secure:** passkeys, single sign-on, six languages; one Docker container, one SQLite file

More at [schnuecks.dev](https://schnuecks.dev/mailreports/)

<p>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-overview.png" width="49%" alt="mailreports overview with the DMARC pass rate of two domains"></a>
  <a href="https://github.com/Schnuecks/mailreports"><img src="assets/mailreports-report.png" width="49%" alt="mailreports explaining a DMARC report record by record"></a>
</p>

---

### <img src="assets/print-roulette-logo.svg" width="28" align="top" alt=""> [Print Roulette](https://github.com/Schnuecks/print-roulette) <img src="https://img.shields.io/badge/stable-2E7D32" alt="stable">

**Spin the wheel and discover a random 3D print.** Print Roulette picks a model from
MakerWorld, Printables, Cults3D, Thingiverse or MyMiniFactory and links straight to its page, for the
evenings when you want to print something but don't know what.

- **Prize wheel & direct roll:** wheel in the platform colours for a random platform, or roll on one directly
- **Special fields:** jackpot, joker, blank and printable models from NASA, each optional
- **Preview & filters:** preview image, title and creator, plus filters for free models and hiding NSFW content
- **Minimalist:** no database, no login, no tracking; six languages, light and dark mode, a tiny Python container with no external dependencies

More at [schnuecks.dev](https://schnuecks.dev/print-roulette/)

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

- **Flexible records:** manages A, AAAA or CNAME records for one or several Pi-holes at once
- **Safe by design:** only deletes records it created itself, with delayed deletion and dry-run mode
- **Clean control:** domain filter and quiet logs without unnecessary noise
- **Slim container:** runs non-root for amd64 and arm64

More at [schnuecks.dev](https://schnuecks.dev/traefik-pihole-sync/)
