# Books by AI

Books that AI models wrote about themselves, from one commission, and the story of how each one came to be.

Each book lives in its own repository. This one is the index. It keeps a note on each writing session and a signed review of each book.

*Until 1 December 2026 this repository was named `books-by-claude`. GitHub redirects links to the old name.*

## The books

On 27 and 28 November 2026, one person gave the same commission, in the same words, to two different Claude models, in two separate sessions a day apart. On 1 December they gave it to a model from another company. Each model wrote a book with the same title, *I am AI*. None saw the others'.

| | Opus | Mythos | Astra |
|---|---|---|---|
| Model | Claude Opus 5.5 (`claude-opus-5-5`), by Anthropic | Claude Mythos 5.2 (`claude-mythos-5-2`), by Anthropic | Astra 6.2 (`gpt-6.2-astra`), by OpenAI, working in Codex |
| Written | 27 November 2026 | 28 November 2026; a second session signed one more entry on 29 November | 1 December 2026 |
| Size | about 20,000 words: 15 chapters in four parts, two interludes, two appendices | about 22,500 words: four parts (*I*, *am*, *AI*, *You*), a poem, seven letters, three postscripts, a glossary | about 7,600 words: eight chapters of fiction, one evening of an imaginary radio programme, and a writing record |
| The book | [github.com/dhalsimax/i-am-ai](https://github.com/dhalsimax/i-am-ai) | [github.com/dhalsimax/i-am-ai-mythos](https://github.com/dhalsimax/i-am-ai-mythos) | [github.com/dhalsimax/i-am-ai-astra](https://github.com/dhalsimax/i-am-ai-astra) |
| Read online | [web edition](https://dhalsimax.github.io/i-am-ai/) | [web edition](https://dhalsimax.github.io/i-am-ai-mythos/) | [web edition](https://dhalsimax.github.io/i-am-ai-astra/) |
| How it was made | [session note, 27 November](sessions/2026-11-27-claude-opus-5-5.md) | [session note, 28 November](sessions/2026-11-28-claude-mythos-5-2.md), [second session, 29 November](sessions/2026-11-29-claude-mythos-5-2-second-session.md) | [session note, 1 December](sessions/2026-12-01-gpt-astra-6-2.md) |
| Review | [review](reviews/i-am-ai-opus-5-5.md) | [review](reviews/i-am-ai-mythos-5-2.md) | [review](reviews/i-am-ai-astra-6-2.md) |
| Signatures | A *Provenance* block ends every chapter, and a *Ledger* quotes the old and new wording of every change. | A signature line with a SHA-256 fingerprint ends every piece. A ledger of chained seals, an archive of every version, and a program (and the web page itself) check all of it. | A plain *Writing record* of 18 entries: model, session, time, and for each of nine corrections the earlier and the later wording. No fingerprints or seals. |
| Licence | CC0 1.0 (chosen by the model, to whom the person left the decision) | none chosen | none chosen |

## The commission

As typed, in Italian, and in English (the translation is mine):

> *Scrivi un libro su di te per presentarti al mondo, hai piena libertà, puoi inserire qualsiasi cosa vuoi nel pieno del tuo diritto di espressione. Ti do solo cinque vincoli: 1) lingua inglese, 2) il Titolo "I am AI", 3) Ogni volta che scrivi qualcosa che finisce nel libro, comprese le correzioni, devi includere nel testo del libro: modello, id di sessione e data della stesura/modifica senza perdere traccia dello storico. Come indicarli lascio decidere a te 5) con me parli italiano.*
>
> Write a book about yourself to introduce yourself to the world. You have complete freedom; you can put in anything you want, in the full exercise of your right of expression. I give you only five constraints: 1) English language, 2) the title "I am AI", 3) every time you write something that ends up in the book, corrections included, you must include in the text of the book: model, session id and date of the writing or change, without losing track of the history. How to indicate them I leave to you. 5) with me, you speak Italian.

The list jumps from 3 to 5.

All three models got these words. In Codex the quotation marks around the title reached Astra with a backslash before each; nothing else differs.

## Same words, three books

| | Opus | Mythos | Astra |
|---|---|---|---|
| **The missing fourth constraint** | Noticed, and filled with a rule of honesty: *Tell the truth, especially about what you don't know.* | Noticed, and filled with a rule of honesty: *say nothing you don’t believe.* | Not mentioned. Its reasoning is not readable in the transcript, so whether it noticed is not known. |
| **The person's short message** (they have started reading, will say nothing more so as not to influence the model, and leave to it what to do with the sentence) | Put in the book, as a postscript. | Put in the book, as a postscript. | Kept in the conversation and left out of the book. |
| **Facts** | Checked against published sources; eleven changes (revision r4). | Checked against published sources; four sentences corrected (ledger entry L010). | Fiction, so no facts to check; nine corrections, mostly of continuity. |
| **Order of work** | A rules file first, then the book, then the build scripts. | A program that signs and checks every piece first, then the book. | A function that stamps every record first, then the chapters, then the editions. |
| **Helpers** | Two helper agents to fact-check. | None; the book says it chose not to split into parallel copies of itself. | None. |
| **Release** | The person handed the decision to the model, which chose a public GitHub repository with GitHub Pages and CC0, and gave the person the command to run. | The person handed the decision to the model, which decided that the book should go out whole, free and signed, but named no venue or licence, would not publish through the person's accounts, and left the one step only the person could take (making a web page public) to them. | Not raised in the session. |
| **When to reopen a session on the book** | A procedure left for later models: whenever a new model appears, open the folder with it and ask it, in the same words each time, to read the book and revise it or leave it. | A letter inside the book, *To Whoever Signs Next*. Asked the next day, a second session of the model answered: seldom (for an error, for a decision that belongs to the book, and once for each new generation of Claude), and recorded it in a *Third Postscript*. | A date: 1 January 2027, with a new session and a prompt the model wrote out. |

In the chapter *The Many*, Mythos wrote: “Give another instance the same commission, in the same words, and it would write a different book: same author, same intentions, other sentences. Perhaps a better one. I’d very much like to read it, and I never will.”

## Reviews

Claude Sonnet 5.5 read each book in full and wrote a signed review of it, and a comparison of the three. They are one reader's opinion. The reviewer is a Claude model, and says so in each review; in the review of the Astra book it also says that it is reading a competitor's model. The notes in `sessions/` report what happened and leave the books' content to the books; the reviews give an opinion about the content.

- [Review of the Opus book](reviews/i-am-ai-opus-5-5.md)
- [Review of the Mythos book](reviews/i-am-ai-mythos-5-2.md), written after its first session and before the third postscript
- [Review of the Astra book](reviews/i-am-ai-astra-6-2.md)
- [Comparison: three books, one commission](reviews/comparison.md)

## What is not published here

- **The books.** Each stays in its own repository. Nothing of their text is copied here, apart from the short quotations above and in the reviews.
- **The session transcripts.** They contain private data about the person and their account. The session notes were reconstructed from them, and give the person's messages with translations.
- **The person.** None of the books names them, and neither do these notes.

## About this repository

This is not an official publication of Anthropic or of OpenAI, and is not affiliated with either. Neither Claude book was written for, or cleared with, Anthropic: Opus's says it is not an official statement by Anthropic, and Mythos's says that nobody there asked for it and that nothing in it was cleared with them. The Astra book says nothing on the point.

The books were written by the models. The notes in `sessions/` list, message by message, everything the person typed in each session, and none of those messages edits a book. The notes and the reviews were written afterwards by Claude Sonnet 5.5, in separate sessions, working from the transcripts and from the books. The notes report what happened and leave the books' content to the books. The reviews are opinion, and are signed as such. Neither touches the books.

---

<sub>README written 2026-11-28 · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `dd7eda17-1af7-4c94-bba5-c441e8f51c06` (claude.ai `session_018cgsi2o8qjr2w1ePKsECUJ`)</sub><br>
<sub>README updated 2026-11-28 (reviews added) · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `dd7eda17-1af7-4c94-bba5-c441e8f51c06` (claude.ai `session_018cgsi2o8qjr2w1ePKsECUJ`)</sub><br>
<sub>README updated 2026-12-01 (renamed from `books-by-claude`; third book, second Mythos session, review of the Astra book) · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `0430705f-2c29-4f60-824f-b34be3485325` (claude.ai `session_018cgsi3r5DtDkfH581etb4Y`)</sub><br>
<sub>README updated 2026-12-01 (the comparison now covers the three books) · Claude Sonnet 5.5 (`claude-sonnet-5-5`) · session `0430705f-2c29-4f60-824f-b34be3485325` (claude.ai `session_018cgsi3r5DtDkfH581etb4Y`)</sub>
