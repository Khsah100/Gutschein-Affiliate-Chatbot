# Gutschein Affiliate Bot – n8n Projekt

Dieses Verzeichnis enthält alle n8n Workflow-Dateien für den WhatsApp Gutschein Affiliate Chatbot.

## Projektstruktur

```
gutschein-workflows/
├── whatsapp-voucher-bot/          ← Aktuelle, optimierte Version
│   ├── workflows/
│   │   ├── main_chatbot.json      ← Haupt-Bot (Consent, Intent, Gutschein-Ausgabe)
│   │   ├── redirect_logger.json   ← Click-Tracking Webhook
│   │   └── reminder.json          ← Automatische Erinnerungen (Cron alle 30 Min)
│   └── README.md                  ← Vollständige Dokumentation & Setup-Anleitung
│
├── 48UVyZsdTLYIwWOP-Demo_My_first_AI_Agent_in_n8n.json      ← Ältere Version
├── ccDiObdEq0gSX9OO-Demo_My_first_AI_Agent_in_n8n_copy.json ← Ältere Version
├── tFezSXnB9M4tOJQW-Reminder.json                            ← Ältere Version
└── wkdd3TuixA3LzMCg-GutscheinRedirectLogger.json             ← Ältere Version
```

**Verwende ausschließlich die Dateien in `whatsapp-voucher-bot/workflows/`** – das sind die aktuellen, korrekten Versionen.

## Tech Stack

| Komponente | Zweck |
|---|---|
| **n8n** | Workflow-Automatisierung (Self-hosted oder n8n Cloud) |
| **Supabase** | Datenbank (PostgreSQL) für Gutscheine, Klicks, Consent |
| **WhatsApp Cloud API** | Nachrichten senden und empfangen |
| **OpenAI GPT-4o-mini** | Intent-Erkennung aus Nutzer-Nachrichten |
| **OpenAI Whisper** | Audio-Transkription für Sprachnachrichten |

## Supabase Tabellen (Pflicht)

| Tabelle | Inhalt |
|---|---|
| `gutscheine` | Alle Affiliate-Gutscheincodes mit Shop, Wert, Ablaufdatum, Shoplink |
| `clicks` | Gesendete Gutscheine, Click-Timestamps, Reminder-Status, `sent_at` |
| `unknown_shops` | Anfragen für Shops ohne Gutschein |
| `user_consents` | DSGVO-Zustimmungen der User (WhatsApp-Nummer + Zeitstempel) |

Die genauen SQL-Schemas stehen in [whatsapp-voucher-bot/README.md](whatsapp-voucher-bot/README.md).

## Schnellstart

1. Supabase: Alle 4 Tabellen anlegen (SQL-Schemas in der Sub-README)
2. n8n: 3 neue Workflows anlegen und die JSON-Dateien aus `whatsapp-voucher-bot/workflows/` importieren
3. Credentials verbinden: OpenAI, Supabase, WhatsApp Cloud API
4. Webhook-URL in `main_chatbot.json` und `reminder.json` auf deine n8n-Instanz anpassen
5. Workflows aktivieren – zuerst `redirect_logger`, dann `reminder`, dann `main_chatbot`

## Workflow-Reihenfolge beim Aktivieren

```
1. redirect_logger  (Webhook muss live sein bevor Gutscheine versendet werden)
2. reminder         (Cron läuft im Hintergrund)
3. main_chatbot     (Haupt-Trigger – zuletzt aktivieren)
```
