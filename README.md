# Gu’edena

*A board game of Sumerian kings, boundary stones and the* Royal Game of Ur*.*
A final project for NES 217: From Ur to Catan, by Edward Myers & Gwendolyn Lawrence.

Gu’edena is a Catan-like strategy game for 1–4 players set in Early Dynastic Sumer (about 2500–2400 BCE). Four rulers, Enmetena of Lagash, Il of Umma, Puabi of Ur and Lugal-kinesh-dudu of Uruk, march two armies across a board of octagons and squares, set boundary stones on the land, learn arts in the outer cities, swear brotherhood pacts or break them, and race to become *lugal*. Its pieces, knucklebone battles and storm come from the *Royal Game of Ur* and its Babylonian rule tablet.

Hover over, focus or tap anything on the board to see what it does. The How to Play page carries short history notes cited to the course readings, and the References page lists the readings.

## Play it

Once this repository is published with GitHub Pages, the game is at `https://<your-username>.github.io/<repository-name>/`. You can also download the repository and open `index.html` in a browser.

- **Play vs bots:** you against 1–3 computer kings (Easy, Normal, Hard).
- **Pass and play:** 2–4 people sharing one screen, with bots in empty seats.
- **Play online:** works only when the game is opened as a Claude artifact, which provides the shared database the online lobby uses. On GitHub Pages the rest of the game works normally.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The whole game, its rules and references in one file (fonts included). |
| `tex/` | Hand-drawn textures and icons by Gwendolyn Lawrence. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |
| `LICENSE` | MIT License for the game code and text. |
| `FONTS-LICENSE.md` | Licences for the embedded typefaces. |

## Rules in brief

Roll two dice; tiles with that number pay the king whose boundary stone is on them. Each army marches once a turn; ending on a tile collects its goods and sets your stone. A 7 brings the Storm, which blocks a tile and drives other armies home. Battles: each side throws a knucklebone plus bonuses. Learn Movement, Weapons and Statecraft in the outer cities, build temples at home, trade with the bank (2:1 at Dilmun) or with other kings, and swear brotherhood pacts. Glory comes from art levels, temples, battles won (up to 3), the Widest Fields (most stones, at least 5: 2), holding the Gu’edena (2), a sworn brotherhood (1 while it lasts) and being wronged by an oathbreaker (1, kept). First to the glory goal (10 by default) on their own turn wins.

## Licence

© 2026 Edward Myers & Gwendolyn Lawrence. The game code and text are released under the MIT License (see `LICENSE`). The embedded fonts keep their own SIL Open Font License (see `FONTS-LICENSE.md`), and the short quotations from course readings remain the property of their authors and publishers.
