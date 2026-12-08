# Links to PUCK and *Let Us Make Us a Name*

The author wants the three novels linked into clusters of meaning: places
where the same thing (a play, a myth, a line, a song) turns up in more than
one book. Hamlet is the prototype: it is the spine of this novel and turns up
in PUCK and in Model Wars too.

## How a link is written

- A bare link on the allusive phrase itself, no commentary, as PUCK and
  Model Wars already do.
- Reference style, so prose lines stay short: `[phrase][key]` in the text and
  `[key]: url` at the end of the chapter file. Keys start `puck-` or `mw-`.
- A chapter title may carry a link; `bin/site` strips link markup when it
  makes the contents page and the page title.
- Targets:
  - PUCK: `https://gcallah.github.io/PUCK/pages/<fragment>.html`, or
    `gloss-<slug>.html`, or `hub-<name>.html`.
  - Model Wars: the public site only,
    `https://gcallah.github.io/ModelWarsPublic/chapters/<NN-slug>.html#<id>`.
    Use a document heading's id, never a `#historian-N` id (they shift).
    Percent-encode accented ids.
- Check every target exists before committing (clone ModelWarsPublic, grep
  for `id="..."`; PUCK pages are in `~/Writing/PUCK/docs/pages/`).
- Model Wars has a sealed contest. Before linking into Model Wars, ask the
  author whether the link could act as a clue; keep such links rare.
  Don't edit the PUCK or Model Wars repos from a hambone session without
  checking for work in progress there first.

## Clusters and their links (2026-12-08)

| Cluster | hambone phrase | Target |
|---|---|---|
| Hamlet: the play to catch a conscience | ch3 "a little test" | MW 15, SUTRADHAR's play |
| | ch3 "new song wrote especially for this occasion" | PUCK ch04-s5-p021-021, "the dumb show" |
| Hamlet: Polonius | ch2 "a man gotta be brief." | MW 1, "brevity is the soul of wit" |
| Hamlet: hoist with his own petard | ch4 "on a trip to visit Winthrop" | PUCK gloss "unbudging pet guards" |
| Hamlet: the dead father | ch5 "I need you to see something, my son." | MW 6, the graveyard scene |
| Brother kills brother | ch2 "Cain and Abel" | PUCK ch08-s1-p001-002, "cainines… annubations" |
| | ch3 "Cain so jealous of his closest kin" | MW 16, "Are we our brother's keeper?" |
| | ch5 "The more my brother looks like me" | PUCK in-s1-p002-002, Duke Esiro (Osiris) |
| Puck, the ass, the dream | ch5 "feels like an ass" | MW 9, "what fools these mortals be" |
| | ch5 "get the puck out of here" | PUCK pr-s1-p001-004, "Puck you all!" |
| Alice | ch5 "A white rabbit" | MW 13, a girl down a rabbit hole |
| | ch5 "leaving only his smile behind" | PUCK ch04-s2-p030-044, "mad as a hatter" |
| Doctored drugs, drugged dreams | ch1 "tainted coke" | MW 5, ZIMA "brings dreams of snow" |
| | ch1 "He poisoned his drugs." | PUCK ch08-s2-p013-015, heroin spiked with Copenhagen II |
| | ch5 "vivid and strange" | PUCK ch05-s3-p015-015, Copenhagen II dreams |
| Songs as chapter titles | ch2 title | MW 13, "Fireworks, Calliopes and Clowns" |
| | ch3 title | MW 7's playlist, "I Heard It Through the Grapevine" |
| | ch4 title | MW 7, "What's Going On" |
| | ch4 "Bob Marley" | MW 7's playlist, "Pimper's Paradise" |
| | ch5 "Jerry festival" | PUCK ep-s2-p030-034, "Stella Blue" |
| Joyce's "The Dead" | ch5 "snow-laden fir trees" | PUCK ch04-s3-p000-001, the snowfall |
| Shakespeare in the margins | ch5 "lack of mercy ain't strained" | MW 7, "The quality of mercy is not strained" |
| | ch5 "A spot of blood" | MW 16, "What's done is done" |
| | ch5 "This cell is *very* dark." | MW 11, "If music be the food of love" |
| | ch5 "Professor Calliban" | MW 11, "the isle is full of noises" |
| The books themselves | ch4 *PUCK* on Hiram's coffee table | PUCK's home page |

PUCK gathers the Hamlet cluster in a hub, Elsinore (`hubs/elsinore.md` in the
PUCK repo, `pages/hub-elsinore.html` on its site).

## Not linked, on purpose

- The look-alike drunk and Hiram's hidden plotting: too close to Model Wars'
  sealed material.
- The American South, the FBI, gospel, philosopher names: no real match in
  the other two books.
