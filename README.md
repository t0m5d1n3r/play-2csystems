# play.2csystems.de

Website für *Year of the GOAT* / 羊气冲天 (GitHub Pages). Duell- und Teilen-Links aus Spiel und Apps zeigen hierher.

- `/` leitet je nach Browsersprache nach `/de/`, `/en/`, `/zh/` (vereinfacht) oder `/tw/` (Langzeichen) weiter und behält `#duell-…`.
- `app.json`: Play-Store-Links (`en`, `zh`). Leer = kein App-Knopf. Nach dem Play-Start eintragen.
- Inhalte werden gebaut, nicht von Hand geändert: `python3 -I website/mksite.py <dieser Ordner>` im Projektordner `goat2027/`.
