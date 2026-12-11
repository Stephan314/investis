# Investis — Persönliches Investment Dashboard

**Version 8.6** · Ein persönliches, browserbasiertes Investment-Dashboard zur Analyse und Beobachtung von Aktien, ETFs und anderen Assets. Entwickelt als wachsendes System das mit dem eigenen Wissen und den eigenen Anforderungen mitwächst.

**Live-URL:** `https://stephan314.github.io/investis/investment-dashboard.html`

**Sprache:** Oberfläche, Dokumentation und Wissensbasis sind durchgängig auf Deutsch.

### Inhalt des Repositories

| Datei | Zweck |
|---|---|
| `investment-dashboard.html` | Das gesamte Dashboard als eine einzige, selbstständige HTML-Datei |
| `README.md` | Diese Dokumentation |
| `investis_Modul2_Fundamentalkennzahlen.docx` | Wissensbasis Modul 2 — Fundamentalanalyse |
| `investis_Modul3_TechnischeIndikatoren.docx` | Wissensbasis Modul 3 — Technische Indikatoren |

> **Hinweis:** Der Cloudflare-Worker-Code (`cloudflare-worker.js`) liegt **nicht** in diesem Repository, sondern nur im Cloudflare-Account. Änderungen am Worker (z. B. neue Ticker-Zuordnungen) müssen dort direkt eingespielt werden.

---

## Features

### Watchlists
- **Hauptliste** mit 31 vordefinierten Aktien, ETFs und Rohstoff-Produkten — kuratiert nach Marktkapitalisierung >1,5 Mrd. €, ADR >5%, Volumen >5 Mio., Kurs >5 € (Ausnahme: Rohstoff-Produkte wie PDBC und Xetra-Gold als Beimischung)
- **Eigene Watchlist** — beliebige Assets hinzufügen mit Ticker, Name, Sektor, Börse, ADR%, Signal und Notiz
- **Bearbeiten** — jeder eigene Eintrag kann nachträglich editiert werden (✎-Button in der Zeile)
- Filterung nach Sektor, Sortierung nach allen Spalten
- **Export/Import** der eigenen Watchlist als JSON-Datei

### Live-Daten (`<> Live-Daten`)
- Aktualisiert Kurse, Tagesänderung, KGV, Beta und Marktkapitalisierung für alle Assets — Hauptliste **und** eigene Watchlist
- Bei Rohstoff-ETCs ohne KGV/Beta (z. B. Xetra-Gold) bleiben diese Felder leer (–)
- Datenquellen: **Financial Modeling Prep (FMP)** für US-Titel, **Yahoo Finance** als Fallback
- Europäische Titel (RHM, RWE, BESI, ASML) direkt über Yahoo mit korrekten Börsensuffixen
- Fortschrittsbalken zeigt den aktuellen Stand
- Ticker-Besonderheiten: Block Inc. handelt seit Januar 2025 unter `XYZ` (nicht mehr `SQ`), HEICO unter `HEI`

### KI-Update (`* KI-Update`)
Vier Analyse-Modi via Claude AI — öffnet ein Seitenpanel:
- **Einzelner Ticker** — Einschätzung, technische Analyse, Risiken, Handlungsempfehlung
- **Meine Watchlist** — Kurzanalyse aller selbst hinzugefügten Assets
- **Top 5 Signale** — Ranking der Kaufsignal-Titel nach Potenzial
- **Marktlage** — Makro-Überblick, Sektoren mit Rückenwind/Druck, Wochentipp

### KI alles (`* KI alles`)
- Lädt zuerst die Chartdaten aller Assets (Technik-Modul, 6 Stunden Cache) — das dauert deshalb etwas länger
- Sendet alle Assets (Hauptliste + eigene Watchlist) mit den aktuellen **Chart-Fakten** (Signal, Trend, Abstand GD50/GD200, RSI, MACD, Abstand 52W-Hoch, Chart-Score) in einem Claude-Aufruf; das alte Signal wird nicht mehr mitgegeben
- **Chart-Sperre:** Ein „Kaufen“ der KI wird auf „Beobachten“ gesetzt, wenn das Chartsignal nicht STARK oder POSITIV ist (oder keine Chartdaten vorliegen); die Notiz beginnt dann mit „Chart-Sperre (…)“. Bestehende „Halten“-Positionen bleiben, außer die KI sagt „Meiden“
- Empfohlene Reihenfolge: erst **Live-Daten**, dann **KI alles**
- Einzelanalyse im KI-Update-Panel nutzt ebenfalls die Chart-Fakten

### Handlungs-Matrix
- Alle Assets als Karten mit farbcodierten Signalen: Kaufen / Beobachten / Halten / Meiden
- Assets ohne ADR-Angabe zeigen „–“ statt eines Wertes
- Filterbar nach Signal-Typ
- Eigene Assets mit ★ markiert

### Chart
- Eingebettete TradingView-Charts per Klick aus Watchlist oder Sidebar
- Vorgeladene Indikatoren: Moving Average (9), RSI (14), MACD
- Sidebar mit Kennzahlen und Handlungs-Matrix pro Asset: Signal, Chart-Signal, Score x/8 und Balken für Trend, Momentum, Timing, Bewertung (echte Chartwerte, nicht mehr aus ADR/KGV/Beta abgeleitet)

### Wissensbasis
- Nachschlagewerk im Dashboard zu KGV, KBV, EV/EBITDA, FCF Yield, ADR, ATR, Beta, RSI, MACD, Chart-Grundlagen, Strategien, Risikomanagement
- Ausführliche Module als Word-Dokumente im Repository: Modul 2 (Fundamentalkennzahlen) und Modul 3 (Technische Indikatoren)

### Strategie
- Trading-Strategie-Framework mit fünf Pfeilern: Setup & Kontext, Fundamentaldaten, Technische Analyse, Risikomanagement, Execution & Review
- Handlungsmatrix, Pre-Trade-Checkliste und Exit-Regeln
- Checkliste und eigene Strategienotizen werden im Browser gespeichert (localStorage)

### Portfolio-Tracker
- Positionen mit Stückzahl, Einstiegspreis und Währung (USD, EUR, CAD, GBP)
- Gesamtwert, investierter Betrag, Gewinn/Verlust, Live-Tagesänderung und Allokation
- Kurse über „Kurse aktualisieren“; Daten liegen im Browser (localStorage)

### Preisalarm
- Alarme „steigt über“ / „fällt unter“ pro Ticker, serverseitig im Cloudflare KV (`investis-alerts`) gespeichert
- Prüfung per Cron alle 15 Minuten, Benachrichtigung per E-Mail über Resend
- Alarme sind unabhängig vom Browser und funktionieren auch bei geschlossenem Dashboard

### Technik
- Technische Analyse aus reinen Kursdaten (Modul `InvestisTechnik` im HTML): GD20/GD50/GD200, EMA200, RSI(14), MACD(12,26,9), ATR(14)
- Unterstützungs- und Widerstandszonen aus Swing-Punkten, Trend und Chartsignal (STARK / POSITIV / WATCH / AVOID / NEUTRAL)
- Order-Plan mit drei Tranchen (30/30/40 %) und Stop-Loss nach den investis-Regeln
- Zeitraum 1, 2 oder 5 Jahre; GD200 braucht mindestens 200 Handelstage
- **Score (v8.6):** Chart 0–6 (Trend 3: über GD200, GD50 über GD200 und GD200 steigend, über GD50; Momentum 2: RSI 45–70, MACD über Signal und Null; Timing 1: Chance/Risiko ≥ 2:1) plus Bewertung 0–2 (profitabel, KGV ≤ 40). Bei ETF, Rohstoffen und Krypto entfällt die Bewertung (max. 6). Schwellen im Anteil der Maximalpunkte: ≥ 75 % STARK, ≥ 55 % POSITIV, ≥ 35 % WATCH, darunter AVOID — alle Werte stehen in `CONFIG`
- **Chart-Sperre:** Ist das Chartsignal nicht STARK/POSITIV, ist das Gesamtsignal höchstens WATCH, egal wie gut die Fundamentaldaten sind
- Ab zwei offenen Risiken gilt WATCH, kein Neueinstieg (Gate, zählt nicht als Scorepunkt)
- „Alle Ticker scannen“ zeigt Chart-Signal, Score, Gesamtsignal, Abstand zu GD50/GD200 und nächste Zonen für alle Assets, sortiert nach Score; in der Matrix-Karte steht „T: Signal · Score“
- Alle Ergebnisse sind Vorschläge nach Regelwerk, keine Anlageberatung

---

## Infrastruktur-Übersicht

```
Browser (GitHub Pages)
    │
    ├── TradingView Widget API  →  Charts (kostenlos, direkt)
    │
    └── Cloudflare Worker  →  Proxy für externe APIs
            │
            ├── Anthropic Claude API  →  KI-Analysen
            ├── Financial Modeling Prep (FMP)  →  US-Kursdaten
            ├── Yahoo Finance  →  Europäische Titel + Fallback + Kursverläufe (Technik)
            └── Cloudflare KV + Cron + Resend  →  Preisalarme per E-Mail
```

**Worker-Aktionen** (Header `X-Action`): `fmp-quote`, `history`, `alerts-list`, `alerts-add`, `alerts-toggle`, `alerts-remove`. KI-Aufrufe laufen ohne `X-Action` direkt als Claude-Request.


---

## Setup — Ersteinrichtung

### 1. GitHub Pages
1. Repository erstellen (Public)
2. `investment-dashboard.html` und `README.md` hochladen
3. Settings → Pages → Branch: main → Save
4. Nach 1–2 Minuten erreichbar unter `https://BENUTZERNAME.github.io/REPOSITORY/investment-dashboard.html`

### 2. Cloudflare Worker (API-Proxy)
Der Worker ist notwendig weil Browser direkte API-Aufrufe aus Sicherheitsgründen blockieren (CORS).

1. Account erstellen auf [cloudflare.com](https://cloudflare.com)
2. Workers & Pages → Create application → Start with Hello World
3. Name vergeben (z.B. `investis-proxy`), Deploy klicken
4. Edit code → gesamten Code ersetzen mit Inhalt aus `cloudflare-worker.js` → Deploy
5. Settings → Variables and Secrets → zwei Secrets anlegen:
   - `ANTHROPIC_API_KEY` → API-Key von [console.anthropic.com](https://console.anthropic.com)
   - `FMP_API_KEY` → API-Key von [financialmodelingprep.com](https://financialmodelingprep.com)
   - `RESEND_API_KEY` und `ALERT_EMAIL_TO` → für E-Mail-Preisalarme
6. Für Preisalarme: KV-Namespace `investis-alerts` unter Storage & Databases anlegen und im Worker unter Bindings eintragen; Cron-Trigger auf alle 15 Minuten setzen

### 3. Worker-URL ins Dashboard eintragen
In `investment-dashboard.html` die Konstante `WORKER` anpassen:
```javascript
const WORKER = 'https://DEIN-WORKER.DEIN-ACCOUNT.workers.dev';
```

### 4. Anthropic API — Guthaben
Die Claude API ist kostenpflichtig. Mindestguthaben: **5 $** auf [console.anthropic.com](https://console.anthropic.com) → Billing. Für den persönlichen Gebrauch reicht das sehr lange.

---

## Updates einspielen

1. Neue `investment-dashboard.html` auf GitHub hochladen (alte Datei überschreiben)
2. Im Browser: **Strg+Shift+R** (Hard Refresh) um Cache zu leeren
3. Versionsnummer oben links prüfen

**Wichtig vor jedem Update:** Eigene Watchlist exportieren (`↓ Export`) — auf GitHub Pages bleibt der localStorage zwar erhalten, aber zur Sicherheit immer vorher sichern.

---

## Eigene Watchlist — Geräteübergreifend

Die Watchlist ist im Browser-localStorage gespeichert und gerätegebunden. Für mehrere Geräte:

1. Auf Gerät A: Meine Watchlist → `↓ Export` → JSON-Datei in Google Drive / iCloud ablegen
2. Auf Gerät B: Datei aus Drive laden → `↑ Import` im Dashboard

Das Export-Format ist ein einfaches JSON-Array und kann auch manuell bearbeitet werden.

---

## Datenquellen & Ticker-Besonderheiten

| Ticker | Besonderheit | Lösung |
|--------|-------------|--------|
| `SQ` | Block Inc. wechselte Ticker zu `XYZ` (Jan. 2025) | Worker und TV-Symbol auf `XYZ` gesetzt |
| `HEICO` | Handelt an NYSE unter `HEI` | Yahoo-Map auf `HEI` gesetzt |
| `RHM` | Xetra, kein FMP-Zugang im Free Plan | Yahoo Finance: `RHM.DE` |
| `RWE` | Xetra, kein FMP-Zugang im Free Plan | Yahoo Finance: `RWE.DE` |
| `BESI` | Amsterdam, kein FMP-Zugang im Free Plan | Yahoo Finance: `BESI.AS` |
| `ASML` | Amsterdam, kein FMP-Zugang im Free Plan | Yahoo Finance: `ASML.AS` |
| `4GLD` | Xetra-Gold (Gold-ETC, WKN A0S9GB), Xetra-Kürzel | Yahoo-Symbol im Worker (`YAHOO_MAP`) ergänzen und prüfen, vermutlich `4GLD.DE`; TradingView: `XETRA:4GLD` |

**FMP Free Plan:** Unterstützt nur US-Titel über die neue `/stable/` API.
**FMP Legacy API (`/api/v3/`):** Abgeschaltet — nur noch für Accounts vor August 2025.

---

## Diagnose & Fehlerbehebung

### Allgemeine Prüfung
Buttons funktionieren nicht oder Daten werden nicht geladen → JavaScript-Fehler.
- **F12** → Console → Fehlermeldungen lesen
- Häufigste Ursache: falsche Worker-URL oder nicht deployeter Worker-Code

### Chrome DevTools — Cache leeren
- **Schnell:** Strg+Shift+R
- **Gründlich:** F12 → Rechtsklick auf Reload-Button → "Cache leeren und hart neu laden"
- **Komplett:** Strg+Shift+Entf → "Bilder und Dateien im Cache" → "Daten löschen"

### Console-Tests für die Datenanbindung

In Chrome: **F12 → Console → `allow pasting` eingeben → Enter → Test-Code einfügen**.

**Test 1 — Claude API / Worker erreichbar?**
```javascript
fetch('https://DEIN-WORKER.workers.dev', {
  method:'POST',
  headers:{'Content-Type':'application/json'},
  body:JSON.stringify({model:'claude-sonnet-4-6',max_tokens:10,messages:[{role:'user',content:'Hi'}]})
}).then(r=>r.json()).then(d=>console.log(JSON.stringify(d))).catch(e=>console.error(e))
```
✅ Erwartet: JSON mit `content`-Array und `text:"Hallo..."` oder ähnlich  
❌ `Failed to fetch` → Worker-URL falsch oder Worker nicht deployed  
❌ `not_found_error` → Modellname veraltet, aktuell: `claude-sonnet-4-6`  
❌ `Host not in allowlist` → Cloudflare-Sicherheitsregel aktiv, Worker-Code prüfen

**Test 2 — FMP-Daten für US-Ticker?**
```javascript
fetch('https://DEIN-WORKER.workers.dev', {
  method:'POST',
  headers:{'Content-Type':'application/json','X-Action':'fmp-quote'},
  body:JSON.stringify({ticker:'NVDA'})
}).then(r=>r.json()).then(d=>console.log(JSON.stringify(d))).catch(e=>console.error(e))
```
✅ Erwartet: `{"ticker":"NVDA","price":225.32,"beta":2.24,...}`  
❌ Alle Felder `null` → FMP API-Key nicht gesetzt oder falscher Endpoint  
❌ `"Legacy Endpoint"` Fehler → FMP Free Plan, `/api/v3/` abgeschaltet → `/stable/` verwenden  
❌ `"Premium Qu..."` in Fehlermeldung → Europäischer Ticker auf FMP Free Plan → auf Yahoo umleiten

**Test 3 — Yahoo Finance für europäische Ticker?**
```javascript
fetch('https://DEIN-WORKER.workers.dev', {
  method:'POST',
  headers:{'Content-Type':'application/json','X-Action':'fmp-quote'},
  body:JSON.stringify({ticker:'RHM'})
}).then(r=>r.json()).then(d=>console.log(JSON.stringify(d))).catch(e=>console.error(e))
```
✅ Erwartet: `{"ticker":"RHM","price":1120,"source":"Yahoo",...}`  
❌ `Internal Server Error` → Worker-Code veraltet (Legacy FMP-Endpoints)  
❌ `price:null` → Yahoo-Symbol falsch, YAHOO_MAP im Worker prüfen

**Test 4 — Mehrere Ticker gleichzeitig testen**
```javascript
['IONQ','HIMS','SANA','HEICO','SQ'].forEach(tk =>
  fetch('https://DEIN-WORKER.workers.dev', {
    method:'POST',
    headers:{'Content-Type':'application/json','X-Action':'fmp-quote'},
    body:JSON.stringify({ticker:tk})
  }).then(r=>r.json()).then(d=>console.log(tk, d.price, d.source, d.unavailable||'OK'))
)
```
✅ Erwartet: Jeder Ticker mit Preis und Quelle (FMP oder Yahoo)  
❌ `unavailable: true` → Ticker bei weder FMP noch Yahoo gefunden  
→ Mögliche Ursachen: Ticker umbenannt (wie SQ→XYZ), falsches Symbol, Premium erforderlich

**Test 5 — FMP direkt testen (ohne Worker)**
```javascript
fetch('https://financialmodelingprep.com/stable/quote?symbol=NVDA&apikey=DEIN_FMP_KEY')
.then(r=>r.json()).then(d=>console.log(JSON.stringify(d))).catch(e=>console.error(e))
```
✅ Erwartet: Array mit Kurs-Daten  
❌ `403 Forbidden` mit Legacy-Meldung → `/api/v3/` verwenden war alt, jetzt `/stable/`  
❌ Leeres Array → Ticker nicht im Free Plan enthalten

### Häufige Fehlerbilder und Lösungen

| Fehlerbild | Ursache | Lösung |
|---|---|---|
| Buttons zeigen Unicode-Text (`\u21BB`) | Python hat Escapes nicht aufgelöst | HTML-Entities oder direkte Zeichen verwenden |
| `0 Titel aktualisiert` | Falscher FMP-Endpoint oder Key | `/stable/` API verwenden, Key prüfen |
| Nur 10-14 Titel aktualisiert | Europäische Titel fehlen, FMP Free Plan | Yahoo Finance für EU-Titel in YAHOO_MAP |
| Chart zeigt "Symbol gibt es nicht" | Falsche Börse im TV-Symbol (z.B. NYSE:TSLA) | TV_SYM-Map im Dashboard korrigieren |
| KI-Update: `Failed to fetch` | Lokale Datei, kein GitHub Pages | Dashboard über GitHub Pages URL aufrufen |
| Watchlist leer nach Update | localStorage an alte URL gebunden | Vor Updates exportieren, danach importieren |
| Neuer Ticker zeigt keine Live-Daten oder Technik | Ticker fehlt in der Worker-Zuordnung (`YAHOO_MAP`) | Worker in Cloudflare ergänzen, siehe Tabelle oben |

---

## Kennzahlen

| Kennzahl | Beschreibung |
|---|---|
| ADR% | Average Daily Range — durchschnittliche Tagesbewegung |
| KGV | Kurs-Gewinn-Verhältnis |
| KBV | Kurs-Buchwert-Verhältnis |
| Beta | Marktkorrelation und Volatilitätsmaß |
| Signal | KI-Handlungsempfehlung: Kaufen / Beobachten / Halten / Meiden |
| Live-Kurs | Aktueller Kurs via FMP oder Yahoo (nach Live-Update) |
| Änd% | Tagesveränderung in % (nach Live-Update) |

---

## Kosten-Übersicht

| Komponente | Anbieter | Kosten |
|---|---|---|
| Hosting | GitHub Pages | kostenlos |
| API-Proxy | Cloudflare Workers | kostenlos (100k Req/Tag) |
| KI-Analysen | Anthropic Claude API | ~5 $ = sehr lange |
| US-Kursdaten | Financial Modeling Prep | kostenlos (250 Req/Tag) |
| EU-Kursdaten | Yahoo Finance (inoffiziell) | kostenlos |
| Charts | TradingView Widget | kostenlos |

---

## Roadmap

- [x] Live-Kurse via FMP + Yahoo Finance
- [x] Kennzahlen-Aktualisierung (KGV, Beta, Marktkapitalisierung)
- [x] KI-Analyse für alle Assets auf einmal
- [x] Eigene Watchlist bearbeiten
- [x] Live-Daten und KI für eigene Watchlist
- [x] Portfolio-Tracker mit Einstiegspreisen und P&L
- [x] Preisalarme per E-Mail (Cloudflare KV, Cron, Resend)
- [x] Technik-Baustein (GD50/GD200, Zonen, Chartsignal, Order-Plan)
- [x] Strategie-Framework mit Checkliste
- [ ] Google Drive Integration für geräteübergreifende Watchlist
- [ ] News-Feed pro Ticker
- [ ] Ereignisbasierte E-Mail-Benachrichtigungen (über reine Preisalarme hinaus)
- [ ] Dynamisches Währungslabel im Alarm-Formular
- [ ] Wissensbasis Modul 4: Chart-Strukturen (Support/Widerstand, Chartmuster, Fibonacci)
- [ ] Automatisches tägliches Update via Cloudflare Cron
- [ ] Mobile-optimierte Ansicht

---

## Versionsverlauf

| Version | Änderungen |
|---|---|
| v8.6 | Chart-first-Bewertung: Score (Chart 0–6 + Bewertung 0–2) mit Chart-Sperre und Zwei-Risiken-Gate; „KI alles“ und Einzelanalyse erhalten Chart-Fakten statt des alten Signals und setzen Kaufsignale ohne intakten Chart auf Beobachten; Sidebar-Balken im Chart-Tab zeigen echte Chartwerte; Technik-Scan mit Score-Spalten; KI-Antwortlimit für „KI alles“ auf 4000 Tokens; Datum der Marktlage-Analyse dynamisch |
| v8.5 | Xetra-Gold (`4GLD`) als Beobachtungs-Eintrag in der Hauptliste; ADR-Anzeige zeigt „–“ bei fehlendem Wert; README auf aktuellen Stand gebracht |
| v8.4 | Neuer Tab „Technik“ (GD50/GD200, RSI, MACD, ATR, Zonen, Order-Plan, Scan über alle Ticker) |
| v8.3 | Preisalarm-Tab (Cloudflare KV, 15-Minuten-Cron, E-Mail über Resend) |
| v6.5 | Live-Daten und KI alles auf eigene Watchlist erweitert; Asset-Bearbeitung |
| v6.4 | Block Inc. Ticker SQ → XYZ; HEICO → HEI korrigiert |
| v6.3 | Button-Encoding-Fix; Retry-Logik für Yahoo Finance |
| v6.2 | Yahoo Finance als Fallback für alle Ticker; Encoding-Fixes |
| v6.1 | Cloudflare Worker mit Yahoo Finance für europäische Titel |
| v6.0 | FMP Live-Daten; KI alles Button; Live-Kurs und Änd%-Spalten |
| v5.1 | Export/Import für eigene Watchlist |
| v5.0 | KI-Update Panel via Cloudflare Worker |
| v4.0 | Eigene Watchlist mit lokalem Speicher |
| v3.0 | TradingView Charts; Handlungs-Matrix; Wissensbasis |

---

*Entwickelt mit Claude (Anthropic) · Persönliches Projekt · Kein kommerzieller Einsatz*
