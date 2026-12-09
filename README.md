# ISLAND — 15 Minuten. Kein Auftrag.

Ein kleines Autonomie-Experiment: Ein Sprachmodell wird allein auf eine simulierte Insel gesetzt und entscheidet 15 Minuten lang selbst, womit es sich beschäftigt.

## Kostenlos und ohne API

- Die KI läuft lokal im Browser mit [WebLLM](https://github.com/mlc-ai/web-llm).
- Verwendet wird Qwen2.5-0.5B-Instruct (quantisiert).
- Kein API-Key, kein Benutzerkonto, kein Backend und keine laufenden Gebühren.
- Das Modell wird beim ersten Start einmalig aus dem öffentlichen Modell-Hosting geladen (ca. 350 MB). Danach kann der Browser es lokal zwischenspeichern.
- Die Seite muss während des Experiments geöffnet bleiben.

## Starten

1. Öffne die GitHub-Pages-Seite des Repositories oder starte lokal einen kleinen Webserver im Projektordner.
2. Verwende einen aktuellen Chrome- oder Edge-Browser auf einem Gerät mit WebGPU-Unterstützung.
3. Klicke auf **Experiment starten** und warte, bis das Modell geladen ist.
4. Lass den Tab 15 Minuten geöffnet. Die KI trifft etwa alle 18 Sekunden eine neue Entscheidung.
5. Lies anschließend das Beobachtungsprotokoll.

Für lokalen Betrieb zum Beispiel: `python3 -m http.server 8000`, danach `http://localhost:8000` öffnen.

## Was beobachtet wird

Die KI kann die Insel erkunden, Holz und Nahrung sammeln, Wasser suchen, einen Unterschlupf bauen, ruhen oder einfach beobachten und nachdenken. Es gibt keine Punkte und keinen optimalen Spielweg. Ressourcen und Energie sind nur Kontext für ihre Entscheidungen.

## Grenzen

- Das ist ein kontrolliertes Browser-Experiment, keine Behauptung über Bewusstsein oder echte Bedürfnisse.
- Die KI kann nur innerhalb der angebotenen Inselaktionen handeln.
- Das Modell wird lokal auf deinem Gerät ausgeführt. Geschwindigkeit und Speicherbedarf hängen von Gerät und Browser ab.
- Wenn WebGPU nicht verfügbar ist, startet das Experiment nicht. Es gibt absichtlich keinen kostenpflichtigen Cloud-Fallback.

## Lizenz

MIT
