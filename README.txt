EnergieManagement PWA v6

Neu:
- korrigierte Datenreihen-Bezeichnungen im Dashboard.
- Verbrauch Heizung Haus 1 monatlich; Haus 2 nur als Jahresabschätzung.
- Diagramm-Vollbild: Schließen-Button, ESC und Klick auf Hintergrund.
- Zoom 100–260 %.
- Mit Maus/Finger greifen und horizontal/vertikal verschieben; Scrollbars bleiben verfügbar.

Test: ZIP entpacken, im Ordner `python -m http.server 8080`, dann http://localhost:8080 öffnen.

V7 Korrekturen:
- Dashboard-Auswahl und Analyse verwenden dieselben aktivierten Kennzahlen.
- Umschaltung Gesamt / Haus 1 / Haus 2 wirkt nun auf Wasser und Netzstrom.
- Heizungs- und Fußbodenheizungswerte sind ausschließlich Haus 1 und verschwinden bei Haus 2.
- Bezeichnungen korrigiert: „Heizung EIN Haus 1 (h)“ und „Fußbodenheizung Haus 1 (h)“.
- KPI-Karten nennen das tatsächlich gewählte Objekt.
