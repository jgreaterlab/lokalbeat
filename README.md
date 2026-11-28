<div align="center">

<a href="https://lokalbeat.jgreaterlab.com/">
  <img src="https://raw.githubusercontent.com/jgreaterlab/lokalbeat/main/assets/hero-lokalbeat.png" alt="LokalBeat — Lokale Nachrichten aus deinem Ort live auf der Karte" width="100%" />
</a>

<br /><br />

<p>
  <a href="https://lokalbeat.jgreaterlab.com/"><img src="https://img.shields.io/badge/LokalBeat-Live%20Radar%20%C3%B6ffnen-10b981?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="LokalBeat Live Radar öffnen" /></a>
  <a href="https://jgreaterlab.com/firmenauftritt/"><img src="https://img.shields.io/badge/Built%20by-JGREATER-dc2626?style=for-the-badge" alt="Built by JGREATER" /></a>
  <a href="https://github.com/jgreaterlab/catchtex.app"><img src="https://img.shields.io/badge/CatchTex.app-Schwester--App-06b6d4?style=for-the-badge&logo=lightning&logoColor=white" alt="CatchTex.app Showcase" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Next.js-14-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/MapLibre_GL-5-396cb2?style=flat-square" alt="MapLibre GL 5" />
  <img src="https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/MySQL-Geo--Radar-4479a1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/basemap.at-%C3%96sterreich-0ea5e9?style=flat-square" alt="basemap.at" />
  <img src="https://img.shields.io/badge/Tex_KI-Quellen--geerdet-8e75b2?style=flat-square&logo=googlegemini&logoColor=white" alt="Tex KI" />
  <img src="https://img.shields.io/badge/PWA-Mobile--First-10b981?style=flat-square" alt="PWA" />
</p>

### Lokale Nachrichten. Live auf der Karte.

**LokalBeat** ist ein **Mobile-First Regional-Radar für Österreich**, das Meldungen, Gemeindetermine, Debatten und regionale Medien rund um deinen Ort live auf einer Karte sichtbar macht — **jede Meldung mit direkter Originalquelle**.<br />
Direkt im Browser unter **[lokalbeat.jgreaterlab.com](https://lokalbeat.jgreaterlab.com/)** kostenlos und ohne Login nutzbar.

</div>

---

> Alle Screenshots auf dieser Seite stammen direkt aus der öffentlich zugänglichen **[Live-App auf lokalbeat.jgreaterlab.com](https://lokalbeat.jgreaterlab.com/)** ohne Anmeldung.

---

## Was an LokalBeat für Entwickler spannend & neu ist

Lokale Informationen in Österreich sind extrem fragmentiert: Gemeinde-Websites, gem2go-Kalender, RSS-Feeds, YouTube-Kanäle, öffentliche Seiten und lokale Hinweise leben in dutzenden Silos. **LokalBeat** führt diese Signale zu einem schnellen, kartenbasierten Live-Radar zusammen — auf einem schlanken Single-VPS-Stack:

### 1. Live Spatial Radar Map (`MapLibre GL 5` + `basemap.at` Österreich)
Statt einer statischen Listen-App bildet eine interaktive **MapLibre-GL-5-Radarkarte** über offizielle österreichische **`basemap.at`**-Kacheln den Einstiegspunkt:
- **Animierter Radar-Sweep** mit dynamisch wählbarem Umkreis (`2 km`, `5 km`, `15 km`, `30 km`)
- **Live-Ortswetter** pro Gemeinde, **Cluster-Badges** & **Aktivitäts-Hitze** im Radius
- **Instant Dark Glass & Light Mode** mit synchronisierbarem Hintergrundbild

### 2. Österreich-spezifische Multi-Quellen-Ingest-Pipeline (`FastAPI` + Python-Sammler)
Im Hintergrund arbeiten autonome Sammler-Prozesse mit Lock, Heartbeat und Live-Statusanzeige direkt im UI (`4 Sammler`):
- **Gemeindeportale & `gem2go`** (`.gv.at` Veranstaltungskalender, Amtstafeln & Gemeinde-News)
- **RSS/Atom-Feeds (`feedparser`)**, **YouTube** & öffentliche regionale Quellen
- **Ortsteil- & Gemeinde-Auflösung** inkl. Geocoding (`Nominatim`), Deduplizierung, Quellen-Zähler und **strikt verpflichtendem Link zur Originalquelle**

### 3. Quellen-geerdeter KI-Assistent („Tex“) mit strikter Quellen-Isolation
**Tex** beantwortet Fragen zum lokalen Geschehen im gewählten Umkreis — aber nach einem klaren, prüfbaren Architekturprinzip:
- **Strikte Quellen-Erdung:** Tex darf ausschließlich aus Meldungen antworten, die aktuell live sind und die der Leser selbst öffnen kann.
- **Respektiert Nutzer-Filter:** Quellen, die ein Nutzer ausgeblendet hat (`user_hidden_sources`), werden vor dem KI-Aufruf hart herausgefiltert und tauchen garantiert nicht im Kontext auf.
- **Direkte Story-Referenzen:** Jede Aussage lässt sich unmittelbar auf die zugrunde liegende Meldung zurückführen, begleitet von präzisem Gemini-Token-Accounting.

### 4. Geo-Radius, Warnmeldungen & individuelle Quellenkontrolle
- **Räumliche Abfragen direkt in MySQL**: Gemeinden im Umkreis, Region-Framing, Nähe-Sortierung und Gelesen-Sync über Geräte hinweg.
- **Regionale Warnmeldungen & Wetter-Kontext** direkt im Radar integriert.
- **Volle Kontrolle beim Leser**: Einzelne Quellen lassen sich jederzeit ein- oder ausblenden; neue lokale Quellen können direkt vorgeschlagen werden.

### 5. Nahtlose Ökosystem-Brücke zu [CatchTex.app](https://github.com/jgreaterlab/catchtex.app)
**LokalBeat** und **[CatchTex.app](https://catchtex.app)** teilen sich ein leichtgewichtiges Ökosystem:
- **SSO-Handoff**: Wer in CatchTex.app angemeldet ist, wechselt nahtlos ohne zweiten Login.
- **Shared Style & Wallpaper Sync**: Gewähltes Design und eigenes Hintergrundbild synchronisieren sich über beide Apps.
- **1-Klick-Speichern**: Jede Meldung aus dem Radar-Feed landet per Klick auf das Blitz-Symbol direkt als fertige Karte im eigenen **CatchTex.app**-Vault.

### 6. Community-Meldungen, Präsentationsmodus & Mobile-First PWA
- **Community-Beiträge**: Leser können lokale Hinweise inkl. Foto und Karten-Pin melden, Meldungen upvoten und kommentieren.
- **Präsentationsmodus**: Spezielle Vollbild-Ansicht des Radar-Feeds (z. B. für Infobildschirme in Vereinen, Gemeinden oder Betrieben).
- **Kein App-Store nötig**: Direkt als Web-App (PWA) auf Smartphone und Desktop installierbar.

---

## Live-Einblicke (aus der öffentlichen App ohne Login)

### Live-Radarkarte, Ortswetter & Instant Light Mode

<div align="center">
  <a href="https://lokalbeat.jgreaterlab.com/">
    <img src="https://raw.githubusercontent.com/jgreaterlab/lokalbeat/main/assets/showcase-radar-light.png" alt="LokalBeat Live-Radarkarte im Light Mode, 2 km Sweep und 15 km Dark Glass" width="100%" />
  </a>
</div>

<br />

### Mobile-First PWA, Originalquellen & 1-Klick nach CatchTex.app

<div align="center">
  <a href="https://lokalbeat.jgreaterlab.com/">
    <img src="https://raw.githubusercontent.com/jgreaterlab/lokalbeat/main/assets/showcase-mobile-community.png" alt="LokalBeat auf Desktop und Smartphone mit Feed, Karte und CatchTex.app-Save" width="100%" />
  </a>
</div>

<br />

### System-Architektur für Entwickler

<div align="center">
  <img src="https://raw.githubusercontent.com/jgreaterlab/lokalbeat/main/assets/showcase-architecture.png" alt="LokalBeat System-Architektur — Autonome Sammler, MapLibre Geo-Engine, Tex KI und CatchTex.app Bridge" width="100%" />
</div>

---

## Tech-Stack & Betriebsmodell

| Schicht | Technologie | Warum wir es so gebaut haben |
| :--- | :--- | :--- |
| **Frontend & Karte** | Next.js 14, React 18, TypeScript, Tailwind CSS, Framer Motion, **MapLibre GL 5** (`basemap.at`) | Flüssige 60-fps-Radarkarte mit offiziellen Österreich-Karten ohne teure Mapbox-Abhängigkeit |
| **Backend & Sammler** | **Python 3 / FastAPI**, `httpx`, `feedparser`, `BeautifulSoup`, Worker-Jobs mit Heartbeat | Schneller, wartbarer Ingest für heterogene Gemeinde- und Medienquellen |
| **Datenhaltung** | **MySQL** (`pymysql`) mit Geo-Radius-, Quellen- & Gelesen-Sync | Bewährte relationale Basis mit niedrigen Betriebskosten auf einem einzelnen VPS |
| **KI & Kontext** | **Google Gemini** (`google-genai`), quellen-geerdeter Tex-Chat + Token-Accounting | Schnelle Kurz-Zusammenfassungen & lokale Antworten ohne Halluzinationen außerhalb der Quellen |
| **Ökosystem** | SSO-Handoff, Shared Style Sync & 1-Klick-Save zu **[CatchTex.app](https://catchtex.app)** | Entdecken in LokalBeat → dauerhaft merken & weiterverarbeiten in CatchTex.app |

---

## In 30 Sekunden selbst ausprobieren

1. **[lokalbeat.jgreaterlab.com](https://lokalbeat.jgreaterlab.com/)** im Browser öffnen — **kostenlos & ohne Registrierung**.
2. Deinen Ort wählen (z. B. **Scheibbs**, **Ybbs**, **Melk**, **Pöchlarn** oder jede andere österreichische Gemeinde) und den Radius zwischen **2 km und 30 km** verstellen.
3. Zwischen **Dunkel & Hell** wechseln, Meldungen direkt bei der **Originalquelle** öffnen oder per Blitz-Icon direkt in **[CatchTex.app](https://catchtex.app)** merken.

> **Hinweis zum Repository:** Dies ist das offizielle Produkt- & Architektur-Showcase von **LokalBeat**. Der produktive Quellcode wird privat von **JGREATER** gepflegt. Feedback, Quellen-Vorschläge und Ideen sind jederzeit willkommen!

---

## Entwickelt von JGREATER

<div align="center">

<a href="https://jgreaterlab.com/firmenauftritt/">
  <img src="https://raw.githubusercontent.com/jgreaterlab/jgreaterlab/main/assets/company-banner-jgreater.png?v=2" alt="JGREATER — Hilfe zur Selbsthilfe mit den aktuellen Coding-Tools" width="100%" />
</a>

<br /><br />

**Du möchtest mit modernen KI-Coding-Tools eigene Lösungen bauen — für dich privat oder für dein kleines Unternehmen (KMU)? Hilfe zur Selbsthilfe mit gratis Erstgespräch.**

<p>
  <a href="https://jgreaterlab.com/firmenauftritt/"><img src="https://img.shields.io/badge/JGREATER%20besuchen-jgreaterlab.com-dc2626?style=for-the-badge" alt="JGREATER besuchen" /></a>
  <a href="https://jgreaterlab.com/firmenauftritt/#kontakt"><img src="https://img.shields.io/badge/Gratis%20Erstgespr%C3%A4ch-anfragen-06b6d4?style=for-the-badge" alt="Gratis Erstgespräch anfragen" /></a>
</p>

<sub>© JGREATER · Ing. Johann Größbacher · 3270 Scheibbs, Österreich · <a href="https://lokalbeat.jgreaterlab.com/">lokalbeat.jgreaterlab.com</a> · <a href="https://catchtex.app">catchtex.app</a></sub>

</div>