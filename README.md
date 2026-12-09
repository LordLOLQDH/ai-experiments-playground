# ISLAND — 15 Minuten. Kein Auftrag.

Ein kleines Autonomie-Experiment: Ein Sprachmodell wird allein auf eine simulierte Insel gesetzt und entscheidet 15 Minuten lang selbst, womit es sich beschäftigt.

## Kostenlos und ohne API

- Die KI läuft lokal im Browser mit [WebLLM](https://github.com/mlc-ai/web-llm).
- Verwendet wird Qwen2.5-0.5B-Instruct (quantisiert).
- Kein API-Key, kein Benutzerkonto, kein Backend und keine laufenden Gebühren.
- Das Modell wird beim ersten Start einmalig aus dem öffentlichen Modell-Hosting geladen (ca. 300 MB; benötigt rund 945 MB GPU-Speicher). Danach kann der Browser es lokal zwischenspeichern.
- Die Seite muss während des Experiments geöffnet bleiben.

## Einmalige Veröffentlichung

1. Öffne **Settings → Pages** in diesem Repository.
2. Wähle unter **Build and deployment → Source** die Option **GitHub Actions**.
3. Der Workflow veröffentlicht die Seite bei jedem Push auf `main`.
4. Die Website ist anschließend unter https://lordlolqdh.github.io/ai-experiments-playground/ erreichbar.

## Lokal starten

Verwende einen aktuellen Chrome- oder Edge-Browser auf einem Gerät mit WebGPU-Unterstützung. Starte im Projektordner zum Beispiel `python3 -m http.server 8000`, danach `http://localhost:8000` öffnen. Klicke auf **Experiment starten** und warte, bis das Modell geladen ist. Lass den Tab 15 Minuten geöffnet. Die KI trifft etwa alle 18 Sekunden eine neue Entscheidung.

## Was beobachtet wird

Die KI kann die Insel erkunden, Holz und Nahrung sammeln, Wasser suchen, einen Unterschlupf bauen, ruhen oder einfach beobachten und nachdenken. Es gibt keine Punkte und keinen optimalen Spielweg. Ressourcen und Energie sind nur Kontext für ihre Entscheidungen.

## Grenzen

- Das ist ein kontrolliertes Browser-Experiment, keine Behauptung über Bewusstsein oder echte Bedürfnisse.
- Die KI kann nur innerhalb der angebotenen Inselaktionen handeln.
- Das Modell wird lokal auf deinem Gerät ausgeführt. Geschwindigkeit und Speicherbedarf hängen von Gerät und Browser ab.
- Wenn WebGPU nicht verfügbar ist, startet das Experiment nicht. Es gibt absichtlich keinen kostenpflichtigen Cloud-Fallback.

## Lizenz

MIT
