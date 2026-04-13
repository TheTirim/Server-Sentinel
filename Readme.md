# Server Sentinel

🛡️ **Lightweight Linux Access-Security Monitor**  
für kleine und private Root-Server – mit Fokus auf nachvollziehbare Auswertung von SSH- und XRDP-bezogenen Sicherheitsereignissen.

---

## 🧠 Was ist Server Sentinel?

Server Sentinel ist ein lokales FastAPI-Projekt zur technischen Analyse sicherheitsrelevanter Zugriffsereignisse auf Linux-Systemen.

Der Fokus liegt auf:

- SSH- und XRDP-Fehlanmeldungen
- Suspicious-Detection
- Angriffswellen und Angriffsketten
- Fail2Ban-Statusauswertung
- einfacher App-interner Blockverwaltung
- lokaler Web-UI und persistenter Speicherung in SQLite

👉 Ziel: **sicherheitsrelevante Access-Ereignisse sichtbar, nachvollziehbar und lokal auswertbar machen – ohne unnötige Enterprise-Komplexität**

---

## ⚙️ Kernfunktionen

### API
- `GET /health` – einfacher Betriebszustand
- `GET /api/metrics/live` – Live-Systemmetriken via `psutil`
- `GET /api/metrics` – letzter persistierter Snapshot mit Live-Fallback
- `POST /api/metrics/snapshots` – Metrik-Snapshot speichern
- `GET /api/metrics/snapshots?limit=10` – letzte persistierte Snapshots
- `GET /api/events?limit=50` – letzte Security-Events inkl. Korrelationshinweisen und Geo-IP-Kontext
- `POST /api/events/import-ssh?max_lines=400` – SSH-Logimport aus Datei oder `journalctl`
- `POST /api/events/import-xrdp?max_lines=400` – XRDP-Logimport aus Logdateien
- `GET /api/suspicious` – Erkennung auffälliger IPs
- `GET /api/attack-waves` – Erkennung koordinierter kurzer Angriffswellen
- `GET /api/attack-timelines` – plausible Angriffsketten pro Source-IP und Dienst
- `GET /api/blocked-ips` – App-interne Blockeinträge
- `GET /api/fail2ban/status` – Live-Status von Fail2Ban
- `POST /api/blocked-ips/block` – IP blockieren/markieren
- `POST /api/blocked-ips/release` – aktive Blockierung freigeben

### Web-UI
- `/` – Dashboard
- `/events` – Security-Events
- `/attack-timelines` – Angriffsketten
- `/attack-waves` – Angriffswellen
- `/suspicious-ips` – verdächtige IPs
- `/blocked-ips` – App-Blockeinträge
- `/fail2ban` – Fail2Ban-Status

---

## 📊 Projektstatus

- Einstufung: **erweitertes MVP / kleiner produktionsnaher Prototyp**
- API, UI, Auth/Rollen, Migrationen und Scheduler sind vorhanden
- SSH-/XRDP-Import, Suspicious-Detection, Attack-Waves und Attack-Timelines sind implementiert
- Fail2Ban-Statusintegration und App-Blockverwaltung sind vorhanden
- Tests und CI-Smoke-Checks sind eingerichtet

### Aktuelle Einschränkungen
- kein Multi-Tenant-Betrieb
- Detection ist heuristisch und threshold-basiert
- Fail2Ban-Integration ist bewusst read-only
- aktive Firewall-Aktionen müssen explizit scharfgeschaltet werden

---

## 🧱 Architektur (Überblick)

- **Framework:** FastAPI
- **Datenbank:** SQLite
- **ORM:** SQLAlchemy
- **Migrationen:** Alembic
- **Metriken:** `psutil`
- **Deployment:** lokal / Linux / optional `systemd`

### Grundprinzip
- Logquelle lesen
- parser-spezifisch normalisieren
- dedupliziert in `security_events` persistieren
- Analyse-Layer für Suspicious, Timelines, Waves und Fail2Ban-Korrelation anwenden
- Ergebnisse über API und HTML-UI darstellen

### Wichtige Eigenschaften
- SSH- und XRDP-Parser bleiben getrennt, da die Logformate semantisch unterschiedlich sind
- Zeitnormalisierung ist zentral gebündelt
- Fail2Ban-Korrelation bleibt probabilistisch
- App-Blocks und Fail2Ban-Bans bleiben bewusst getrennte Domänen

---

## 📁 Projektstruktur

```text
app/
  main.py
  routers/
  services/
  models.py
  schemas.py

db_migrations/
tests/
scripts/
deploy/
