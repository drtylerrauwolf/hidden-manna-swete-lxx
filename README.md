# Hidden Manna: Swete Septuagint word data

Word-by-word data for the Greek Old Testament (the Septuagint), as used in the Hidden Manna app at [hiddenmanna.app](https://hiddenmanna.app). Every Greek word carries its dictionary number, an English gloss, a grammar tag and, where one could be matched, the Hebrew word it translates.

This repository exists to share our corrected and extended version of an openly licensed text under the same license. The app's code, design and other data are not part of it.

## Source text

- **Greek text:** Henry Barclay Swete, *The Old Testament in Greek according to the Septuagint* (Cambridge University Press, first published 1887 to 1894), as transcribed by the [First1KGreek Project](https://opengreekandlatin.github.io/First1KGreek/), licensed CC BY-SA 4.0.
- **Starting dataset:** [QuantForgeSoftware/lxx](https://github.com/QuantForgeSoftware/lxx), CC BY-SA 4.0, which adds dictionary forms and grammar tags to the First1KGreek text.
- **Word analysis:** [Morpheus](https://github.com/perseids-tools/morpheus) (MPL-2.0), as used in the starting dataset.
- **Extended Strong's numbers** (above G5624, for Greek words Strong never listed because they do not occur in the New Testament): STEPBible.org and Tyndale House, TBESG (CC BY 4.0), [stepbible.github.io/STEPBible-Data](https://stepbible.github.io/STEPBible-Data/).
- **English verse text** in the `e` field: Berean Standard Bible, public domain.

## What we changed

- Cleaned scan errors: split words rejoined, elided forms restored, stray letters and editorial scraps removed, and about 2,200 garbled words fixed or given their dictionary word, each checked against the Hebrew of its verse.
- Added a Strong's number to every word we could identify, and re-filed words that the analyzer had tagged as a different dictionary word (for example ἔλεος "mercy" tagged as ἕλος "marsh").
- Moved verses to the English verse they translate, so each Greek verse sits beside the matching English and Hebrew (for example the Greek chapter order of Jeremiah). Where Swete numbers a verse differently, the verse carries Swete's own number in `gr`.
- Paired each Greek word with the Hebrew word it translates, using a model trained on 1,790 hand-checked pairs, with the rare words matched by hand.
- Gave verbs dictionary-style or verse-specific English glosses and repaired the grammar tags (imperatives restored, tense and voice checked against the Hebrew and the New Testament).

The matching and tagging are partly automatic and are still being checked. Corrections are welcome as issues on this repository.

## How corrections are checked

Swete's printed page is the authority. This is Swete's text, not a new edition: we restore what Swete printed where the transcription lost or garbled it, and we never choose a reading Swete did not print.

- **Nothing is filled from other editions.** Words the transcription lost stay missing rather than being supplied from Rahlfs or another text.
- **Only certain changes.** A word is respelled only when the transcribed form is not a Greek word and exactly one correction fits. A Strong's number is changed only when the form cannot come from the tagged word and the right word is certain. Where no lexicon entry exists for the right word, a wrong number is removed and the word is left untagged rather than guessed.
- **Questionable readings stay as transcribed**, even where the context suggests another word.
- **Each change is marked by how it was checked:** against the scanned page of Swete's printed edition (CCEL page images), or by at least two independent reviewers reading the Greek against the English and Hebrew. Verse moves are reviewed verse by verse and then re-checked as a whole.

## Changes

- **Dec 16 to 22, 2026:** Words filed under a simpler dictionary word given their own Strong's number, as in the New Testament: σεαυτοῦ "yourself" G4572 (153), κἀγώ "and I" G2504 (74), ἐμός "my" G1699 (72), σός "your" G4674 (54), ἐμαυτοῦ "myself" G1683 (42), σωτήριον "salvation" G4992 (21) and 5 more; the ἐμοῦ that mean "me" stay with ἐγώ (G1473). The past and future of οἶδα "to know" (ᾔδειν, εἰδήσω), 45 words, moved from G1492 to G6063, STEPBible's number for οἶδα. ἐμοῦ "me" re-tagged from the possessive S-1SGSN to the personal pronoun P-1GS (364 words). Three ἤδεισαν with a stray accent in the transcription (Deuteronomy 32:17, Job 12:24, Jeremiah 4:22) tagged as the verb, not a name. Glosses: commands read as the verb alone, with no helper "do" ("remove", not "do remove"); plain pronouns read "I" and "you", not "I myself" or "you yourself"; possessives that describe a noun read "my" and "your", not "of mine". 4,168 verses in 38 books change; only the word lists (`w`) differ: 4,999 glosses, 466 Strong's numbers, 367 grammar tags.
- **Nov 16 to 18, 2026:** 72 articles restored where the transcription had turned ὁ ("the") into ὃ or ὅ ("which"), 20 in a first pass and 52 in a second, mostly in Isaiah, plus Daniel 5:3, Jeremiah 4:18 and Micah 3:7; each was fixed only when the Hebrew noun behind it is definite and a second reviewer reading the Greek alone agreed. Λίβανος, the place Lebanon, untagged from λίβανος "frankincense" (G3030) in 62 words (Isaiah 29:17 and 61 more), since Old Testament place names carry no Strong's number. ὁδός "way" given its rough breathing in Jeremiah 4:18 and in four more words (Ezekiel 16:31, Jeremiah 32:39, Jeremiah 36:3 and 1 Kings 16:26), three of which had been tagged ὀδούς "tooth" (G3599). 1 Kings 16:26: πάσῃ and υἱοῦ respelled, and αἷς ("in which") respelled from αἶς and re-tagged from εἰς (G1519) to ὅς (G3739). 123 verses in 16 books change; only the word lists (`w`) differ.
- **Nov 11, 2026:** Job 40 to 41 renumbered to the English verses (Swete follows the Hebrew chapter break), and short verses that had been joined to a later verse put back throughout Job. Esther 10:1 to 3 given their own Greek in place of lines from Addition F. Proverbs 15:27 to 16:9, 19 and 20 realigned, and 23 Proverbs verses removed from distant verses they had been joined to. Three readings confirmed against Swete's printed page (Daniel 3:25 Ὅδε; Proverbs 24:30 ἀνὴρ ἄφρων; Proverbs 31:27 σοφοῖς, Swete's own text). Every word in the rebuilt verses checked: 104 certain spelling, tag and grammar-tag fixes, including φρενῶν (8 verses) and πενήτων (14 verses) re-filed under the right dictionary word.
- **Nov 9, 2026:** Exodus 35 to 40, 1 Kings and Jeremiah 25 to 52 put in English and Hebrew verse order, with hand fixes in Joshua, 1 Samuel, Nehemiah, Isaiah, Deuteronomy and Genesis.

## Format

One file per book in `data/`, named with three-letter codes (`Gen`, `Exo`, ... `Mal`). English chapter and verse numbering. Ecclesiastes is English only for now, because this edition's Ecclesiastes has not been tagged yet.

```
{ "1": { "1": { "e": "...", "w": [ { "h": "ἀρχῇ", "g": "beginning", "p": "N-DSF", "s": 746, "hb": 7225, "hx": [[0, 1]] }, ... ] } } }
```

Each verse:

| Field | Meaning |
|---|---|
| `e` | The English verse (Berean Standard Bible) |
| `w` | The Greek words, in order |
| `gr` | Swete's own chapter:verse, when it differs from the English |
| `nm` | Set when the Greek verse does not line up word for word with the Hebrew |

Each word:

| Field | Meaning |
|---|---|
| `h` | The Greek word as it appears in the text |
| `g` | English gloss |
| `p` | Grammar tag (Robinson-style, as in STEPBible's TAGNT); `|` separates readings the form allows |
| `s` | Strong's number (Greek), including STEPBible's extended numbers |
| `hb` | Strong's number of the Hebrew word this Greek word translates |
| `hx` | Which part of the English verse translates that Hebrew word (used to bold it) |
| `hq` | `1` when the Hebrew pairing is likely rather than confirmed |
| `hr`, `hn` | For a Hebrew word that appears more than once in the verse: which occurrence this is, of how many |
| `nm`, `alt` | Notes on names, where the Greek reads a different name from the Hebrew and English |

## License

[Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/). You may use, change and share this data, commercially or not, as long as you credit it and release your changes under the same license.

Suggested credit: *Swete Septuagint word data from the Hidden Manna project (The Fit Chemist LLC, CC BY-SA 4.0), based on the First1KGreek transcription of Swete (CC BY-SA 4.0).*

Suggested citation: H. B. Swete, *The Old Testament in Greek according to the Septuagint* (Cambridge, 1887 to 1894); digital text corrected, aligned to English and Hebrew versification and Strong's-tagged by Tyler Rauwolf, Hidden Manna (2026), https://github.com/drtylerrauwolf/hidden-manna-swete-lxx.
