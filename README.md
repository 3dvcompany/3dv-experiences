# 3DV Company · Experiences

Pages made with Pivotal. Each experience lives at `x/<name>/` and plays in the shared engine in `engine/<version>/`.

| Folder | What it is |
|---|---|
| `engine/2.0/pivotal.js` | The player. It holds no model code: it only shows the shapes packed in each experience. Never edit it; a newer Pivotal adds a new version folder beside it, so older pieces never change. |
| `engine/2.0/piano/` | The recorded piano notes the music is played from: Salamander Grand Piano by Alexander Holm, CC BY 3.0. Named by MIDI note and loudness layer. |
| `x/ethel/` | Ethel, the experience behind the 3dvcompany.com hero. `geo-1.js` is its finished shape. |
| `index.html` | The plain page someone sees at the top address. |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are. |

## Adding an experience

1. In Pivotal, choose **Experience…** and then **Export site folder**.
2. Unzip it. Upload the new `x/<name>/` folder here. Upload `engine/<version>/` only if this repository doesn't have that version yet.

Addresses are unlisted, not private: anyone with a link can open that page.

## Music

Every experience has a **Listen** button. The player reads the model's own line and plays it by one fixed rule, the same for every model (`MUS_RULE` in the engine): height sets the note, distance from the center sets the loudness, bends set how many notes, and the side it is on sets the chord.

In `index.html`, a model can carry `"music": {"inst": "piano", "oct": 0}` to choose an instrument and an octave, or `"music": false` for no button. Leaving it out means piano. A new instrument is a folder of notes beside `piano/` and one line in `MUS_INST`.
