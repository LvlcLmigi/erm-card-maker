# Erm, if you were to ask me, I’d say… card maker

A fan-made web page for writing custom cards for *Um, Actually*-style trivia correction games. Not affiliated with the game's publishers.

Live at https://erm.volbeat.vip

- Keep several decks in the browser; export and import them as `.json` files (older exports still import)
- Statement cards (highlighted hint plus a correction strip) and shiny or real-life-skills question cards
- Question games: multiple choice, matching (words or pictures), identify the picture (up to 12 pictures), text prompts (up to 12 lines, each with its own answer), put in order, spelling contest, drawing contest (example picture and scored features shown on reveal)
- **Bold**, *italic*, __underline__ and [[hint]] markup in every text field
- Present mode for projecting cards: answers hidden, animated hint, reveal button, keyboard controls (←/→, H, R, F, Esc)
- Each back is either a second question or the deck's own editable back design
- Save single front or back PNGs, or a ZIP of the whole deck: rounded and print versions of every card, mirrored double-sided print sheets, Real Life Play cards (host side with answers on the front, shuffled audience side on the back), a standalone presentation HTML file, and the deck file

It's a single static `index.html` served by GitHub Pages.
