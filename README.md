[English](README.md) · [Deutsch](README.de.md)

# NVIDIA Riva Translate on a research website

How well did NVIDIA `riva-translate-4b-instruct-v2` translate [research.amanidunia.berlin](https://research.amanidunia.berlin)? Two automatic checks by other models, run from 12 to 20 November 2026. Licensed under CC BY 4.0 (see [LICENSE](LICENSE)).

**What is not here:** the translations themselves. They came from the free trial endpoint on build.nvidia.com, and the NVIDIA API Trial Terms of Service (§4.2) do not allow passing Generated Content on to others. This repository holds counts, check scores, our own source texts and the checkers' verdicts. The examples below give the meaning of Riva's version in our own words, not Riva's text.

**Status:** no human has reviewed the translations. The checks were done by other models, not by people.

## What was translated

| Run | Source | Target languages | Calls | Result |
|---|---|---|---|---|
| Questions | 311 research questions, English | 17: ar es fr hi id it ja ko nl pl pt ru th tr uk vi zh | 5,287 | all HTTP 200 |
| Website | the whole site, 2,625 passages, English | 15 the site did not have yet: bg cs da el et fi hr hu lt lv no ro sk sl sv | 39,375 | all HTTP 200 |
| Summaries | 50 report summaries in four lengths, German | English, three ways (see check 2) | | |

For the website, Riva received text only: pages were split at block tags, and tags, placeholders and names were protected before sending. Riva does not support Hebrew or Malay. Counts per language: [riva/aufrufe.json](riva/aufrufe.json).

## Check 1: clef:27b reads every website passage (9 languages)

For each passage, clef:27b answered three yes/no questions: does the translation carry the full meaning of the source (*sinn*), is it in the target language (*sprache*), are tags, placeholders, numbers and names unchanged (*form*). It read 10 passages per call; the values are the probability of "yes". Batching pulls values towards the middle, so the thresholds are low: below 0.2 the passage is flagged (*hakt*), 0.2 to 0.35 needs a look (*pruefen*), above that nothing was found (*ok*).

To test the checker, 4 deliberately wrong pairs were mixed into each language (2 swapped translations, 2 untranslated passages). In the final data all 36 fall below the threshold. In a first Latvian attempt clef caught only 2 of 4; that run stopped and was restarted.

| Language | Meaning: nothing found | needs a look | flagged |
|---|---|---|---|
| Danish | 92.2 % | 154 | 52 |
| Norwegian | 90.4 % | 187 | 64 |
| Romanian | 90.4 % | 210 | 41 |
| Czech | 87.2 % | 243 | 92 |
| Lithuanian | 85.5 % | 290 | 91 |
| Hungarian | 85.3 % | 258 | 128 |
| Latvian | 84.4 % | 291 | 118 |
| Finnish | 77.6 % | 378 | 211 |
| Greek | 73.1 % | 474 | 231 |
| **All 23,625 passages** | **85.1 %** | 2,485 | 1,028 |

Flagged examples, with the meaning of Riva's version in our words:

| Language | Source | What Riva's version says |
|---|---|---|
| no | What kind of entity is a model, … | What kind of entity is a human example, … |
| cs | The life of a model | The life of a (fashion) model |
| cs | … dated, newest first. | … sorted by date, oldest first |
| da | a model which only performs concern | a model that only exerts influence |
| ro | tamper-evident benchmarks | evidently visible benchmarks |

"Model" (as in AI model) is the most frequent trap: Riva receives each passage on its own, without the page around it.

## Check 2: GPT-6 Luna compares Apple and Riva (German → English)

50 report summaries in four lengths (tldr, short, medium, long) were translated into English by Apple Translation and by Riva in three ways: the whole text in one call, sentence by sentence, and in groups of sentences. GPT-6 Luna (reasoning high) judged each version against the German original: faithful, complete, facts right, language quality 0 to 3, and every concrete error.

| | Faithful | Complete | Facts right | Language (0–3) | Errors | of which omitted | Length of long version (median, EN/DE) |
|---|---|---|---|---|---|---|---|
| Apple | 39.5 % | 79.5 % | 62.5 % | 2.15 | 361 | 8 | 94 % |
| Riva, whole text | 37.9 % | 61.0 % | 77.4 % | 2.54 | 284 | 117 | **27 %** |
| Riva, sentence by sentence | 29.6 % | 58.2 % | 56.1 % | 2.20 | 431 | 21 | 93 % |
| Riva, groups of sentences | 43.5 % | 68.0 % | 65.0 % | 2.38 | 348 | 22 | 91 % |

Given a long text in one call, Riva wrote the most natural English, but quietly dropped most of it: the long versions came out at a median of 27 % of the German length. Sentence by sentence, nothing goes missing, but context does, and meaning errors go up. Groups of sentences were the best compromise in this sample. Luna is strict: Apple, too, is rated fully faithful in only 39.5 % of versions.

## Limits

- A machine checks a machine. "Nothing found" means the checker found nothing, not that the translation is right.
- Part of the errors follow from our setup: Riva received isolated passages without the page around them.
- The site's 13 earlier languages (Apple Translation and GLM) were checked separately by Claude Haiku 5.5 (reasoning high, batch), which led to 781 accepted corrections. That run is not part of this repository.
- The imprint and privacy pages are left out, because they contain personal contact data.

## Files and formats

Field names are German: *sinn* meaning, *sprache* language, *form* form, *quelle* source, *treu* faithful, *vollstaendig* complete, *fakten* facts, *weggelassen* omitted, *begriff* term, *verschiebung* shifted negation or attribution, *hinzugefuegt* added, *deutsch* German passage, *besser* Luna's suggested translation.

| Path | Content |
|---|---|
| `riva/aufrufe.json` | HTTP status counts per run and language |
| `pruefung/clef/bericht.json` | counts per language, and every passage with a value below 0.35: id, English source, three values |
| `pruefung/clef/<lang>.json` | the three values per passage, including the controls (`kontrolle-…`) |
| `pruefung/luna/<variant>/<Q>.json` | Luna's verdict per report and length; each error with the German passage and Luna's suggestion |
| `pruefung/luna/vergleich.json` | totals per variant |
