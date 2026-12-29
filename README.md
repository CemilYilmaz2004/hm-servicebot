# HM-Servicebot (MIA)

MIA ist der Prototyp eines Service-Chatbots für Studierende. Er beantwortet
Fragen zu Rückmeldung, Bachelorarbeit und Prüfungen aus einer Wissensbasis (RAG)
und gibt Empfehlungen anhand eines Studierendenprofils. Entstanden im Modul
Digitale Transformation an der Hochschule München.

Zweierteam (SoSe 2026, Note 1,3); die technische Umsetzung stammt vollständig von
mir.

![MIA empfiehlt passende Betreuungspersonen für das Demo-Profil](docs/screenshot.png)

> Studienprojekt, kein offizielles Angebot der Hochschule München. Profil,
> Professorinnen und Professoren sowie die FAQ sind fiktiv.

## Funktionen

- **Antworten mit Quellen:** FAQ-Fragen werden per Vektorsuche beantwortet. Ohne
  ausreichend ähnlichen Treffer antwortet MIA mit einem Hinweis statt zu raten.
- **Intent-Routing:** Regeln entscheiden, ob eine Frage an Wissensbasis, Profil,
  Studienberatung oder Professorenmatching geht. Die Route steht unter der Antwort.
- **Empfehlungen:** Module und Betreuungspersonen nach Interessen, Studienverlauf
  und freien Plätzen.
- **Anhänge:** PDF-, Text-, Markdown- und CSV-Dateien dienen als Kontext im Chat.
  Bilder werden nur gespeichert.
- **Chatverlauf:** Speichern ist optional. Gelöschte und abgelaufene Chats werden
  anonymisiert.

## Technik

| Bereich | Eingesetzt |
| --- | --- |
| Frontend | React, Vite |
| Backend | Python, FastAPI, LangChain |
| Daten | Supabase (Postgres, pgvector, Storage) |
| KI | Google Gemini (`gemini-2.5-flash`, `gemini-embedding-001`) |

## Lokal starten

Voraussetzungen: Python 3.11+, Node.js, ein Supabase-Projekt und ein
Google-API-Key.

1. `01_supabase_pgvector.sql` im Supabase SQL Editor ausführen.
2. Im Projektordner eine `.env` anlegen:

   ```env
   GOOGLE_API_KEY=...
   SUPABASE_URL=https://your-project-ref.supabase.co
   SUPABASE_SERVICE_ROLE_KEY=...
   ```

3. Backend starten:

   ```bash
   pip install -r requirements.txt
   python3 -m uvicorn backend_api:app --port 8000
   ```

4. Einmalig die FAQ indexieren:

   ```bash
   curl -X POST http://localhost:8000/api/ingest -H "Content-Type: application/json" -d '{}'
   ```

5. Frontend in einem zweiten Terminal starten und http://localhost:5173 öffnen:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

Tests (im Projektordner):

```bash
PYTHONPATH=. python3 tests/test_professor_routing.py
```

Das Deployment auf Render und Vercel beschreibt [DEPLOYMENT.md](DEPLOYMENT.md).

## Sicherheit und Grenzen

- Nur das Backend greift mit dem Service Role Key auf die Tabellen zu. Row Level
  Security ist aktiv, die Rollen `anon` und `authenticated` haben keine Rechte.
- **Die API hat keinen Login.** Wer sie erreicht, kann Profile und Chats lesen und
  ändern. Sie ist deshalb nur für lokale Demos mit fiktiven Daten gedacht.
