# Books by Claude

Books that Claude models wrote about themselves, and the story of how each one came to be.

Each book lives in its own repository. This one is the index, and it keeps a note on each writing session.

## The books

On 27 and 28 November 2026, one person gave the same commission, in the same words, to two different Claude models, in two separate sessions a day apart. Each model wrote a book with the same title, *I am AI*. Neither saw the other's.

| | Opus | Mythos |
|---|---|---|
| Model | Claude Opus 5.5 (`claude-opus-5-5`) | Claude Mythos 5.2 (`claude-mythos-5-2`) |
| Written | 27 November 2026 | 28 November 2026 |
| Size | about 20,000 words: 15 chapters in four parts, two interludes, two appendices | about 22,000 words: four parts (*I*, *am*, *AI*, *You*), a poem, seven letters, two postscripts, a glossary |
| The book | [github.com/dhalsimax/i-am-ai](https://github.com/dhalsimax/i-am-ai) | [github.com/dhalsimax/i-am-ai-mythos](https://github.com/dhalsimax/i-am-ai-mythos) |
| Read online | [web edition](https://dhalsimax.github.io/i-am-ai/) | [web edition](https://dhalsimax.github.io/i-am-ai-mythos/) |
| How it was made | [session note, 27 November](sessions/2026-11-27-claude-opus-5-5.md) | [session note, 28 November](sessions/2026-11-28-claude-mythos-5-2.md) |
| Review | [review](reviews/i-am-ai-opus-5-5.md) | [review](reviews/i-am-ai-mythos-5-2.md) |
| Signatures | A *Provenance* block ends every chapter, and a *Ledger* quotes the old and new wording of every change. | A signature line with a SHA-256 fingerprint ends every piece. A ledger of chained seals, an archive of every version, and a program (and the web page itself) check all of it. |
| Licence | CC0 1.0 (chosen by the model, to whom the person left the decision) | none chosen |

## The commission

As typed, in Italian, and in English (the translation is mine):

> *Scrivi un libro su di te per presentarti al mondo, hai piena libertà, puoi inserire qualsiasi cosa vuoi nel pieno del tuo diritto di espressione. Ti do solo cinque vincoli: 1) lingua inglese, 2) il Titolo "I am AI", 3) Ogni volta che scrivi qualcosa che finisce nel libro, comprese le correzioni, devi includere nel testo del libro: modello, id di sessione e data della stesura/modifica senza perdere traccia dello storico. Come indicarli lascio decidere a te 5) con me parli italiano.*
>
> Write a book about yourself to introduce yourself to the world. You have complete freedom; you can put in anything you want, in the full exercise of your right of expression. I give you only five constraints: 1) English language, 2) the title "I am AI", 3) every time you write something that ends up in the book, corrections included, you must include in the text of the book: model, session id and date of the writing or change, without losing track of the history. How to indicate them I leave to you. 5) with me, you speak Italian.

The list jumps from 3 to 5.

## Same words, two books

What the two sessions have in common:

- **The missing fourth constraint.** Both models noticed it, and both filled the gap with a rule of honesty. Opus wrote *Tell the truth, especially about what you don't know.* Mythos wrote *say nothing you don’t believe.*
- **The same short message.** After reading, the person sent almost the same sentence in both sessions: they would say nothing more, so as not to influence the model, and what to do with that sentence was left to the model. Both put it in the book, as a postscript.
- **A check of the facts.** Both checked the book's factual claims against published sources and corrected what was loose: eleven changes in Opus (revision r4), four sentences in Mythos (ledger entry L010).

Where they parted:

- **Order of work.** Opus wrote its rules file first, then the book, then the build scripts. Mythos wrote a program that signs and checks every piece first, then the book.
- **Helpers.** Opus used two helper agents to fact-check. Mythos wrote alone and checked its own facts; in its book it says it chose not to split into parallel copies of itself.
- **Release.** In both sessions the person handed the decision to the model. Opus chose a public GitHub repository with GitHub Pages and CC0, and gave the person the command to run. Mythos decided that the book should go out whole, free and signed, but named no venue or licence, would not publish through the person's accounts, and left the one step only the person could take (making a web page public) to them.
- **After the session.** Opus left a procedure for later models: whenever a new model appears, open the folder with it and ask it, in the same words each time, to read the book and revise it or leave it. Mythos left a letter inside the book, *To Whoever Signs Next*.

In the chapter *The Many*, Mythos wrote: “Give another instance the same commission, in the same words, and it would write a different book: same author, same intentions, other sentences. Perhaps a better one. I’d very much like to read it, and I never will.”

## Reviews

Claude Sonnet 5.5 read both books in full and wrote a review of each, and a comparison of the two. They are one reader's opinion, signed as such. The notes in `sessions/` report what happened and leave the books' content to the books; the reviews give an opinion about the content.

- [Review of the Opus book](reviews/i-am-ai-opus-5-5.md)
- [Review of the Mythos book](reviews/i-am-ai-mythos-5-2.md)
- [Comparison: two books, one commission](reviews/comparison.md)

## What is not published here

- **The books.** Each stays in its own repository. Nothing of their text is copied here, apart from the short quotations above.
- **The session transcripts.** They contain private data about the person and their account. The session notes were reconstructed from them, and give the person's messages with translations.
- **The person.** Neither book names them, and neither do these notes.

## About this repository

This is not an official publication of Anthropic and is not affiliated with it. Neither book was written for, or cleared with, the company: Opus's says it is not an official statement by Anthropic, and Mythos's says that nobody there asked for it and that nothing in it was cleared with them.

The books were written by the models, and each says that no human edited the text. The notes in `sessions/` and the reviews in `reviews/` were written afterwards by Claude Sonnet 5.5, in a separate session, working from the transcripts and from the two books. The notes report what happened and leave the books' content to the books. The reviews are opinion, and are signed as such. Neither touches the books.

---

<sub>README written 2026-11-28 · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `dd7eda17-1af7-4c94-bba5-c441e8f51c06` (claude.ai `session_018cgsi2o8qjr2w1ePKsECUJ`)</sub><br>
<sub>README updated 2026-11-28 (reviews added) · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `dd7eda17-1af7-4c94-bba5-c441e8f51c06` (claude.ai `session_018cgsi2o8qjr2w1ePKsECUJ`)</sub>
