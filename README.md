# Rapport – Sprachnachricht → Arbeitsbericht

> **Schaufenster-Repository.** Hier zeige ich, was das Projekt kann, wie es aufgebaut ist und wie viel
> Arbeit darin steckt. Der Quellcode liegt in einem privaten Repository.
> **Für Bewerbungen zeige ich den Code gern auf Anfrage** (z. B. als Live-Durchgang oder Lesezugriff).

**KI-Assistent fürs Handwerk.** Monteure (Sanitär, Heizung, Klima) sprechen nach dem Einsatz eine kurze
Sprachnachricht ein. Rapport macht daraus automatisch einen strukturierten Arbeitsbericht mit Kunde,
Arbeiten, Arbeitszeit und Material, ergänzt Preise aus der Preisliste und fragt beim Monteur nach,
wenn etwas fehlt. Das Büro prüft, gibt frei und erhält ein PDF und einen Rechnungsentwurf in der
Buchhaltung (Lexware Office, sevDesk oder easybill).

## 🎬 Demo-Video

<!-- VIDEO:

https://github.com/user-attachments/assets/1282d2ed-3ec9-4638-a6b9-376132fcf169

 Datei hier per Drag & Drop im GitHub-Editor einfügen -->

## Auf einen Blick

| | |
|---|---|
| **Art** | Vollständige Web-Anwendung (Backend, KI-Pipeline, Handy-App, Büro-Oberfläche, Integrationen) |
| **Umfang** | ca. 4.100 Zeilen Code (≈ 2.700 Python, 650 JavaScript, 440 CSS, 290 HTML), 64 Dateien |
| **Tests** | 48 automatisierte Tests (pytest), alle grün, CI mit GitHub Actions |
| **Testdaten** | 18 realistische Beispiel-Sprachnachrichten mit erwarteten Ergebnissen |
| **API** | 19 HTTP-Endpunkte (FastAPI), davon ein WhatsApp-Webhook mit Signaturprüfung |
| **Integrationen** | OpenAI, Lexware Office, sevDesk, easybill, WhatsApp Business Cloud API |
| **Dokumentation** | Ausführliche Anleitung für Einrichtung, Bedienung, Kosten und Datenschutz |
| **Stand** | Dezember 2026, läuft als Demo, Praxistest mit Handwerksbetrieben geplant |

## Screenshots

**Monteur-App (Handy):** Aufnahme starten, Rückfrage beantworten, Ergebnis prüfen

<p>
  <img src="screenshots/monteur-start.png" width="230" alt="Monteur-App: Start">
  <img src="screenshots/monteur-rueckfrage.png" width="230" alt="Monteur-App: Rückfrage">
  <img src="screenshots/monteur-ergebnis.png" width="230" alt="Monteur-App: Ergebnis">
</p>

**Büro (PC):** Posteingang mit Kennzahlen, Status-Ansichten und Suche

![Büro: Übersicht](screenshots/buero-uebersicht.png)

**Büro:** Rapport prüfen, bearbeiten und freigeben (Summen rechnen live mit)

![Büro: Rapport geöffnet](screenshots/buero-rapport.png)

**Dunkelmodus** folgt automatisch der Systemeinstellung

![Büro: Dunkelmodus](screenshots/buero-dunkel.png)

**Ergebnis:** der fertige Arbeitsbericht als PDF

<img src="screenshots/arbeitsbericht-pdf.png" width="520" alt="Arbeitsbericht als PDF">

## Das Problem

In kleinen Handwerksbetrieben werden Arbeitsberichte oft abends von Hand geschrieben oder gehen auf
Zetteln verloren. Material wird vergessen, Zeiten werden geschätzt, das Büro muss nachtelefonieren,
und Rechnungen gehen Tage später raus. Gleichzeitig nutzen Monteure ohnehin Sprachnachrichten.

## Die Lösung

```
Sprachnachricht (Web-App oder WhatsApp)
  → Spracherkennung (OpenAI, mit SHK-Fachbegriffen als Kontext)
  → KI liest Kunde, Arbeiten, Zeit und Material heraus (festes JSON-Schema, erfindet nichts)
  → Regelprüfung: Fehlt etwas? → automatische Rückfrage an den Monteur
  → Preise aus der Preisliste ergänzen
  → Büro prüft und gibt frei
  → Arbeitsbericht als PDF + Rechnungsentwurf in Lexware Office / sevDesk / easybill
```

Es wird nichts automatisch an Kunden verschickt: Der Mensch im Büro gibt immer frei.

## Architektur

```mermaid
flowchart LR
    M["📱 Monteur<br/>PWA oder WhatsApp"] -->|Audio| API["FastAPI<br/>Eingang + Webhook"]
    API --> P["Ablauf-Steuerung<br/>(Pipeline)"]
    P --> STT["Spracherkennung<br/>OpenAI + Fachbegriffe"]
    P --> EX["KI-Extraktion<br/>Structured Outputs"]
    P --> PR["Regelprüfung<br/>fehlt etwas?"]
    PR -->|Rückfrage| M
    P --> PL["Preisliste"]
    P --> DB[("SQLite")]
    B["🖥️ Büro<br/>Web-Oberfläche"] -->|prüfen + freigeben| API
    P --> PDF["PDF<br/>ReportLab"]
    P --> BH["Buchhaltung<br/>Lexware · sevDesk · easybill"]
```

| Baustein | Aufgabe |
|---|---|
| **Eingang** | Nimmt Sprachnachrichten aus der Web-App und von WhatsApp an, erkennt doppelte Sendungen |
| **Spracherkennung** | Transkription mit SHK-Fachbegriffen als Kontext, damit „Schnellentlüfter“ nicht zu Unsinn wird |
| **Extraktion** | Strenges JSON-Schema: Kunde, Adresse, Leistung, Arbeiten, Zeit, Material. Erfindet nichts |
| **Prüfung** | Regeln für Pflichtfelder und ungewöhnliche Werte, erzeugt gezielte Rückfragen |
| **Rückfrage-Dialog** | Antwort des Monteurs wird mit dem bestehenden Rapport zusammengeführt |
| **Preisliste** | Ordnet Material und Arbeitszeit den Preisen des Betriebs zu |
| **Buchhaltung** | Eine gemeinsame Schnittstelle, drei Anbieter, wählbar in den Einstellungen inkl. Verbindungstest |
| **Testmodus** | Ohne API-Schlüssel läuft alles mit simulierten Diensten, ideal für Vorführungen |

## Funktionen

**Für den Monteur (Handy-App)**
- Installierbar als App (PWA), Aufnahme mit Live-Pegel, große Bedienelemente für den Einsatz vor Ort
- Kein Rapport geht verloren: Bricht die Verbindung ab, bleibt die Aufnahme im Handy gespeichert (IndexedDB) und kann erneut gesendet werden
- Rückfragen erscheinen direkt in der App, Antwort einfach per Sprachnachricht (bei WhatsApp auch per Text)

**Für das Büro**
- Aufgebaut wie ein Posteingang: *Zur Freigabe*, *Rückfrage offen*, *Fehler*, *Erledigt*, *Alle*
- Kennzahlen: wartende Rapporte, Freigaben im Monat, abgerechnete Stunden und Umsatz
- Alles editierbar, fehlende Preise und ungewöhnliche Werte werden markiert
- Originalaufnahme zum Anhören und kompletter Verlauf
- Tastaturbedienung: `/` Suche, `↑`/`↓` blättern, `Strg`+`↵` freigeben
- *Freigeben & Entwurf* erzeugt PDF und Rechnungsentwurf mit einem Klick

**Robustheit**
- Verständliche deutsche Fehlermeldungen (z. B. fehlendes OpenAI-Guthaben) und *Erneut verarbeiten*
- Abgeschaltete KI-Modelle werden automatisch durch den Nachfolger ersetzt
- WhatsApp-Webhook mit Signaturprüfung, Zugang per Code für Büro und Monteure

## Technik

| | |
|---|---|
| **Backend** | Python 3.12+, FastAPI, Pydantic, SQLite |
| **KI** | OpenAI Speech-to-Text und Extraktion mit Structured Outputs (strenges JSON-Schema) |
| **Frontend** | Progressive Web App ohne Framework (HTML, CSS, Vanilla JS), Hell-/Dunkelmodus, responsiv |
| **Integrationen** | Lexware Office, sevDesk, easybill, WhatsApp Business Cloud API |
| **PDF** | ReportLab |
| **Betrieb** | Docker Compose + Caddy (HTTPS) oder per Doppelklick unter Windows mit Cloudflare Tunnel |
| **Qualität** | 48 Tests (pytest), externe Dienste gegen simulierte APIs getestet, CI mit GitHub Actions |

## Was getestet wird

| Testbereich | Inhalt |
|---|---|
| Ablauf | Sprachnachricht → Rapport → Rückfrage → Freigabe → PDF + Rechnung, Ende zu Ende; Fehler gehen nicht verloren |
| API | Web-Ablauf, Bearbeiten im Büro, Einstellungen, doppelte Sendungen, WhatsApp-Verifizierung und -Rückfragen |
| Dienste | Lexware Office, sevDesk, easybill und OpenAI gegen simulierte Schnittstellen |
| Extraktion | Alle 18 Beispiel-Sprachnachrichten, Zahlwörter („zwei Liter“), Preise aus der Preisliste, unbekanntes Material |
| Fehlerfälle | Kein Guthaben, Rate-Limit, falscher Schlüssel, abgeschaltete Modelle → klare Meldungen und *Erneut verarbeiten* |

---

Entwickelt von [@noahkr1337](https://github.com/noahkr1337): Idee, Konzept, Produktentscheidungen und
Praxistests – **mit** Claude (Anthropic) als KI-Pair-Programmer · Dezember 2026

© 2026 noahkr1337. Alle Rechte vorbehalten. Die Bilder und Texte in diesem Repository dürfen nicht
ohne Erlaubnis weiterverwendet werden.
