# Gorilla LAB · Reel per Instagram

Reel di [@gorillalabroma](https://www.instagram.com/gorillalabroma/), gestiti con lo stesso flusso di wired.velvet:
gli MP4 in `reels/` stanno su GitHub e Buffer li prende dall'indirizzo raw
(`https://raw.githubusercontent.com/drew1981/gorilla-lab-reels/main/reels/<file>`).

- Formato: 1080×1920, 14 s, H.264, esploso animato nello stile del sito.
- `calendario.json`: data, ora (Europe/Rome), file, didascalia e hashtag di ogni Reel. `scheduled` passa a `true`
  quando il post è in coda su Buffer.
- Ogni didascalia contiene 🦍 (alla fine della prima riga).
- Regole: niente foto del laboratorio, niente strumenti musicali (quelli sono di wired.velvet), massimo 5 hashtag.
- Nulla si programma senza l'ok di Andrea.

Nota sul calendario: il Reel GPS è stato anticipato a mercoledì 9 dicembre alle 18:30, su richiesta di Andrea
(il file mantiene il nome con la data 17). Mercoledì 16 esce il Reel di Natale «Ultimo giorno».
