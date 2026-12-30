# 3DV Company · Experiences

Pages made with Pivotal. Each experience lives at `x/<name>/` and plays in the shared engine in `engine/<version>/`.

| Folder | What it is |
|---|---|
| `engine/2.0/pivotal.js` | The player. It holds no model code: it only shows the shapes packed in each experience. Never edit it; a newer Pivotal adds a new version folder beside it, so older pieces never change. |
| `x/lula-and-ethel/` | The first experience: Lula and Ethel. `geo-1.js` and `geo-2.js` are its two scenes' finished shapes. |
| `index.html` | The plain page someone sees at the top address. |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are. |

## Adding an experience

1. In Pivotal, choose **Experience…** and then **Export site folder**.
2. Unzip it. Upload the new `x/<name>/` folder here. Upload `engine/<version>/` only if this repository doesn't have that version yet.

Addresses are unlisted, not private: anyone with a link can open that page.
