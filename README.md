# #1529 reader sheets: Team 2's cleaner rules for U+200B and U+202F (Data B)

Thank you for reading. Take the sheet for your language, fill in `label` (and `note` if needed), and attach it on
[issue #1](https://github.com/keshavamurali/era-v5-lab/issues/1). It
takes about a minute a row. On a sheet's page, the "Download raw file" button saves it; the download links below do the
same.

| Language | Sheet | Direct download | Rows | sha256 (as sent) |
|---|---|---|---:|---|
| Hindi | [`db_cards_v1_4_hindi.csv`](db_cards_v1_4_hindi.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_hindi.csv) | 22 | `a4bff1c8ab54…` |
| Nepali | [`db_cards_v1_4_nepali.csv`](db_cards_v1_4_nepali.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_nepali.csv) | 30 | `bed79e2dcfa6…` |
| Dogri | [`db_cards_v1_4_dogri.csv`](db_cards_v1_4_dogri.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_dogri.csv) | 21 | `113e2d1c5966…` |
| Punjabi | [`db_cards_v1_4_punjabi.csv`](db_cards_v1_4_punjabi.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_punjabi.csv) | 20 | `ab22cb506fa8…` |
| Bodo | [`db_cards_v1_4_bodo.csv`](db_cards_v1_4_bodo.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_bodo.csv) | 20 | `9b840bbed7c0…` |
| Konkani | [`db_cards_v1_4_konkani.csv`](db_cards_v1_4_konkani.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_konkani.csv) | 5 | `e95eb2aed8fe…` |
| Maithili | [`db_cards_v1_4_maithili.csv`](db_cards_v1_4_maithili.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_maithili.csv) | 3 | `e2eaa6d94648…` |
| Assamese | [`db_cards_v1_4_assamese.csv`](db_cards_v1_4_assamese.csv) | [download](https://raw.githubusercontent.com/keshavamurali/era-v5-lab/readers-1529/db_cards_v1_4_assamese.csv) | 1 | `6407ea92209c…` |

The one document from the Bengali pack is Hindi and is read on Shankar's sheet (branch `readers-1529` of
`shankarpandala/era-v5-lab`), so it is not here.

**Note:** the text is from public datasets (IndicCorpV2, FineWeb-2, Sangraha), the samples behind the counts on #1529. This
branch is for the readers only and is not part of the lab repo.

## What the rules do

The cleaner removes some invisible characters before the text is used for training. Two new rules do this:

- **DB-A1-003** removes the **zero-width space** (U+200B, shown as `<200B>`) when it sits in a run of two or more, at the
  start or end of a document, or next to a space. It keeps one that comes right after a virama (halant), and a single one
  between two letters.
- **DB-A1-004** (Nepali only) removes the **narrow no-break space** (U+202F, shown as `<202F>`) just before a danda (।),
  so the danda follows the word directly.

Your task: for each row, check that removing the character did **not damage the text**.

## What a row shows

| Column | What it is |
|---|---|
| `row` | the row's id, for example R049; the numbers are not continuous on your sheet |
| `rule` | which rule made the change (DB-A1-003 or DB-A1-004) |
| `pack`, `doc_id` | where the document comes from |
| `change` | what was removed, and how many characters |
| `before` | the text around the change, before the rule |
| `after` | the same text after the rule |
| `v13_action`, `rule_then_v13_action` | the cleaner's keep/drop decision; you can ignore these |
| `label` | **you fill this in** |
| `note` | **you may fill this in** |

In `before` and `after`:

- `⟦ ⟧` marks the place of the change. In `before` it holds the removed characters; in `after` it is empty, because they
  are gone. Only this marked place is what you judge.
- `<200B>`, `<202F>` and other `<XXXX>` codes are invisible characters, written out so you can see them.
- `⏎` is a line break. `…` means the document goes on beyond what is shown. `␣` is a space at the very edge of the cell.
- Other `<200B>` or `<202F>` in the `after` column may also be gone: the rule removes every one that matches, but each
  row asks about the marked one only.

## How to label

Write exactly one of these words in `label` (lower case):

- **right**: the `after` text reads as the writer meant. The words on both sides of the marked place are as they should
  be (separate where they should be separate, joined where they should be joined), no letter or sign is lost, and the
  meaning is the same.
- **harm**: removing the character damaged the text. For example, two words that should be separate now run together,
  a letter or conjunct now looks or reads differently, or the meaning changed. Please add a short note saying what is
  wrong.
- **unsure**: you cannot tell. Please add a short note saying why.

What to look at:

- **DB-A1-003 rows:** look at the words just before and just after the marked place in `after`. Should they be one word or
  two? If they should be two words and there is no space between them in `after`, that is harm.
- **DB-A1-004 rows (Nepali):** the danda now follows the word directly. Is that correct Nepali writing at this place?

Ignore problems elsewhere in the text, like spelling, broken sentences, or mixed languages. They were there before the
rule and are not what this test checks. Please read on your own and don't discuss the labels with other readers. A row
you were unsure about may go to another reader, who won't see your label.

## How to fill in and return the sheet

1. Fill in only the `label` and `note` columns. Do not change, sort, add or delete anything else. Even a small change in
   another cell makes the sheet fail the import check.
2. In Google Sheets: open the file, fill in the two columns, then **File → Download → Comma-separated values (.csv)**. In
   a text editor or another spreadsheet program: save as CSV, UTF-8.
3. Name the file with your GitHub handle, for example `db_cards_v1_4_hindi_<your-github-handle>.csv`, and attach it in a
   comment on [issue #1 of this fork](https://github.com/keshavamurali/era-v5-lab/issues/1) (drag the file into the comment
   box), with the **date you read it**. GitHub records your handle with the comment: TSAI's harm test records the reader,
   the date and the sheet's sha256 for each rule.

## How the result is used

TSAI's pass rule (#1463): a rule passes only if no row is labelled harm. Each unsure row goes to a second reader, who reads
it without seeing the first label; if it is unsure again, it counts as harm. A harm row sends the rule back to be changed,
and its rows are read again.
