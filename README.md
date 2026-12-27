# Errata to the electronic text of Brown-Driver-Briggs

Errors found in the electronic text of F. Brown, S. R. Driver, C. A. Briggs, *A Hebrew and English Lexicon of
the Old Testament*, as published by [Sefaria](https://www.sefaria.org/BDB), and misprints of the printed book
itself (Oxford, corrected impression of 1962).

We use Sefaria's text of the lexicon at [Studia Hebraica Digitalia](https://hebraica-digitalia.org), and it is a
very good one: nested senses, cognates in their own scripts, every verse a link. We are grateful to Sefaria for
making it and for giving it to everyone. While preparing it for our site we compared it with the book; this is
the list of what we found, for Sefaria and for anyone else who works with this text.

## The tables

Tab-separated text, UTF-8, no quoting; the first line names the columns.

| File | Rows | Entries | What it holds |
|---|---|---|---|
| `1_errors_of_the_electronic_text.tsv` | 1,811 | 1,173 | the typing or the link is wrong |
| `2_misprints_of_the_book.tsv` | 757 | 476 | the book itself has a wrong reference or a misprinted word |
| `3_verse_numbering.tsv` | 641 | 418 | the same verse under another number: **not errors** |
| `4_additions.tsv` | 93 | 77 | the book's own Addenda worked into the entries; entries cut off or missing, restored |

### Columns

- `entry`: Sefaria's id of the entry (`BDB02313`; `BDBA0043` in the Aramaic part). Two entries missing in the
  electronic text have ids of ours, ending in `a`.
- `page`: the page of the book. In rows not read in the scan it is an estimate and may be one off or, in a long
  entry, the page where the entry begins.
- `headword`: as in the electronic text.
- `kind`: what is wrong.
- `before`: the words just before the place, to find it by.
- `was`, `corrected`: the visible text. An empty `was` is something left out.
- `link_was`, `link_corrected`: the verse or the entry the link opens. An empty `link_corrected` means that there
  should be no link.
- `basis`: how the correction was settled.

Verse numbers in `corrected` and `link_corrected` are those of the Masoretic text as in the Biblia Hebraica
Stuttgartensia.

### Table 1

The commonest errors: a figure mistyped or lost (Pr 10:16 for Pr 10:6), a book mistyped (Ex for Ez), a letter
mistaken for one of similar shape, a link that carries on the wrong book or chapter, a number or a reference to the
Mishnah linked as a verse of the Bible, a link that opens another entry than the one meant.

### Table 2

In most of these rows the electronic text faithfully gives what the book prints. The entry's word does not stand in
the verse printed and does stand in the one we give, usually one digit away. Some rows are places where the book
leaves out the name of the book of the Bible, so that the reference seems to belong to the one named before it.

### Table 3

Editions number some verses differently: above all Exodus 20, Deuteronomy 5, Joshua 21, 1 Samuel 24, Nehemiah 7 and
1 Chronicles 12. The links may well be right for the edition they were made for; we list the places because we
changed them to our numbering. We did not check them against the text of the Bible on Sefaria. 44 rows are places
where the book gives the number of the English Bibles.

## How it was done

1. Sefaria's text was compared by a program with a second electronic text of the lexicon, Davar's, and every
   verse cited was checked against the Hebrew text: does the entry's word stand there?
2. Where the two texts disagreed, or the verse did not have the word, the place was read in a scan of the 1962
   impression. **The reading was done by an AI model (Claude, by Anthropic)**, which at the
   first reading was not told what either electronic text has.
3. The findings were sorted by rules, the doubtful ones settled one by one. The editor of Studia Hebraica Digitalia
   approved the rules and the groups of corrections, but did not look at every row.
4. Links between entries were judged one by one by comparing the entries, not in the scan.
5. Finally a random sample of 36 rows of tables 1 and 2 was looked up in the scan once more: in all 36 the
   book has what the table says.

## What was not checked

- **The book was not proofread from beginning to end.** An error that both electronic texts share, in a verse that
  does have the entry's word, was not looked for.
- Etymologies and cognates, the English wording, the bibliography.
- The vowel points: a few are corrected along with a letter, but they were not checked as such, and the points in
  `corrected` may themselves have a slip where the print is small or worn.

So these tables are surely neither complete nor free of mistakes. Corrections are welcome: please open an issue.

## Licence

The tables: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), Studia Hebraica Digitalia,
https://hebraica-digitalia.org. The text of the lexicon (1906) is in the public domain.
