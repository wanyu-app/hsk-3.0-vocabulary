# HSK 3.0 Vocabulary List (GF 0025-2021) — pinyin, English and Spanish

The HSK 3.0 standard (GF 0025-2021) has **11,092 words** across levels 1–6 and the advanced band 7–9; this dataset lists all of them as **11,329 entries**, one per pronunciation, each with tone-marked pinyin, its HSK 3.0 level, its HSK 2.0 level where the word already existed, and a short meaning in English and in Spanish.

It is the word list behind [Wanyu · 万语](https://wanyu.app), a free iPhone app for studying Chinese vocabulary with spaced repetition and audio on every word ([App Store](https://apps.apple.com/app/id6790624016?pt=129164361&ct=github&mt=8)). The CSV and JSON files here are free to use under CC BY-SA 4.0.

Maintained by Brais, the creator of Wanyu.

## How many words does each HSK 3.0 level have?

| HSK 3.0 level | Words in the official list | Entries in this dataset | Extra readings | With an HSK 2.0 level |
|---|---:|---:|---:|---:|
| 1 | 500 | 516 | 7 | 299 |
| 2 | 772 | 795 | 38 | 443 |
| 3 | 973 | 986 | 25 | 654 |
| 4 | 1,000 | 1,020 | 32 | 638 |
| 5 | 1,071 | 1,099 | 34 | 649 |
| 6 | 1,140 | 1,175 | 44 | 341 |
| 7–9 | 5,636 | 5,738 | 112 | 1,589 |
| **Total** | **11,092** | **11,329** | **292** | **4,613** |

Levels 7, 8 and 9 are a single band in the standard: they are studied together and tested in one exam, so the list does not split them.

**4,493 of the 5,000 HSK 2.0 words are still in HSK 3.0** (counted as distinct words with an HSK 2.0 level in this dataset). The other 59 % of the entries are new to HSK 3.0.

## Which standard is this? (Not the November 2025 exam syllabus)

This is the 2021 national standard, *国际中文教育中文水平等级标准* (GF 0025-2021), published by the Ministry of Education of China. It is the list most people mean by "HSK 3.0".

The exam syllabus that Chinese Testing International published in November 2025 is a **different list**. In levels 1–6, only 1,486 of its 5,400 words sit at the same level as in the 2021 standard (our count, November 2026), and a few words appear in only one of the two. This dataset follows the 2021 standard and does not try to match the exam syllabus.

## Why are there more entries than words?

Because a word with two pronunciations gets two entries. The official list gives one entry per word and only splits a few readings (还 hái / huán); here every reading has its own pinyin and meaning, so 得 is three entries: dé, de and děi. The numbers:

- The official list has **11,092** entries. **79** of them repeat a word already listed at a lower level (the same word with a further use, such as 等 at level 1 and again at level 2); here that word appears once, at the lower level. That leaves 11,013 distinct entries.
- **24** more entries come from official entries that give two forms, such as 爸爸 | 爸 or the pattern 有（一）些 (here 有些 and 有一些). Together: **11,037** entries whose word and reading are in the official list (`official_reading = true`).
- **292** entries are not in the official list (`official_reading = false`) and their level is our own assignment: 291 are further readings of listed characters and words that the list does not give separately, and one is a common expression the list leaves out (你好).
- 11,037 + 292 = **11,329** entries.

## Files and columns

`data/hsk30-all.csv` and `data/hsk30-all.json` hold the whole list; `data/hsk30-1.csv` … `data/hsk30-7-9.csv` (and their `.json`) hold one level each. CSV files are UTF-8 with a header row. Entries are ordered by level and, within each level, roughly by how common the word is.

| Column | Example | Meaning |
|---|---|---|
| `hanzi` | 已经 | The word in simplified characters |
| `pinyin` | yǐ jīng | Pinyin with tone marks, syllables separated by spaces |
| `hsk30_level` | 2 | HSK 3.0 level: `1`–`6` or `7-9` |
| `hsk20_level` | 2 | HSK 2.0 level (1–6), empty if the word was not in HSK 2.0 |
| `official_reading` | true | Whether this word *with this reading* is in the official 2021 list |
| `meaning_en` | already | Short meaning in English |
| `meaning_es` | ya | Short meaning in Spanish |

Only simplified characters. No example sentences, audio or grammar: those live in the app.

## How was it made?

The word list, levels and pinyin start from the open dataset [complete-hsk-vocabulary](https://github.com/drkameleon/complete-hsk-vocabulary), checked against a transcription of the official list ([ivankra/hsk30](https://github.com/ivankra/hsk30)). Every pronunciation became its own entry. The English meanings start from [CC-CEDICT](https://cc-cedict.org/wiki/) and were shortened to fit a flashcard; the Spanish meanings were written from them. Both were reviewed.

This release was exported from the word list of the Wanyu version on the App Store (`release-1.4.2`, 71b0f0f6).

## Limitations

- Meanings are short glosses for study, not full dictionary definitions; a word with many uses shows the main ones.
- For entries with `official_reading = false`, the level is our assignment, not an official one.
- The HSK 2.0 level comes from the HSK 2.0 list by word, not by reading.

In 2 words the pinyin here differs from the reading the official list gives:

- 出血: official *chūxiě*, here *chū xuè*
- 献血: official *xiànxiě*, here *xiàn xuè*

## Found a mistake?

Open an issue in this repository with the word, the column and what you think is right. Fixes go into the app and into the next release of this dataset.

## License and attribution

This dataset is licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (see `LICENSE`), because its meanings build on CC-CEDICT, which uses the same license. You can use it for any purpose, including commercial, if you credit it and share what you build from the data under the same license. Suggested credit:

> HSK 3.0 Vocabulary List by Brais, Wanyu (https://wanyu.app), CC BY-SA 4.0. Meanings based on CC-CEDICT.

Sources and the notices of the MIT-licensed projects it builds on are in `NOTICE`.
