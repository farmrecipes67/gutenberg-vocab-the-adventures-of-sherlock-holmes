<!--
<meta property="og:title" content="gutenberg-vocab-the-adventures-of-sherlock-holmes" />
<meta property="og:description" content="Vocabulary frequency data extracted from Project Gutenberg's 'The Adventures of Sherlock Holmes' (Gutenberg ID: 1661). Contains 8,174 unique words with frequency counts and capitalization variants." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://github.com/your-username/gutenberg-vocab-the-adventures-of-sherlock-holmes" />
<meta property="og:image" content="https://raw.githubusercontent.com/your-username/gutenberg-vocab-the-adventures-of-sherlock-holmes/main/preview.png" />
<meta property="og:site_name" content="gutenberg-vocab-the-adventures-of-sherlock-holmes" />
-->

# gutenberg-vocab-the-adventures-of-sherlock-holmes

[![Unique words](https://img.shields.io/badge/unique_words-8174-brightgreen)](./vocabulary.js)
[![Gutenberg ID](https://img.shields.io/badge/Gutenberg%20ID-1661-blue)](https://www.gutenberg.org/ebooks/1661)
[![License](https://img.shields.io/badge/license-Public%20Domain-lightgrey)](https://www.gutenberg.org/policy/license.html)
[![Top word](https://img.shields.io/badge/top_word-the-orange)](#top-words)

Vocabulary frequency data extracted from Project Gutenberg's "The Adventures of Sherlock Holmes" by Arthur Conan Doyle (Gutenberg ID: 1661). The dataset is provided as a JavaScript array in `vocabulary.js`, sorted by frequency (descending).

This repository is intended for linguistics exploration, corpus analysis, teaching, or any project that benefits from word-frequency information for this public-domain text.

---

## Contents

- vocabulary.js — JavaScript array containing 8,174 unique words with frequency counts and capitalization variants.
- README.md — this file.

Repository size: lightweight (data-only). See `vocabulary.js` for the full dataset.

---

## Data summary

- Total unique words: 8,174
- Top 5 words:
  1. the — 5,822
  2. and — 3,085
  3. to — 2,826
  4. of — 2,781
  5. in — 1,826

The array in `vocabulary.js` is sorted by frequency in descending order (most frequent words first).

---

## Data structure

Each entry in the `vocabulary` array is an object with the following fields:

- word (string): the lowercase form used as the canonical token.
- frequency (number): how many times the token appears in the text.
- variants (array of strings): capitalization variants observed in the text (if any), e.g. `"The"`, `"THE"`.

Example entries (excerpt):

```js
// vocabulary.js (excerpt)
[
  { word: "the", frequency: 5822, variants: ["The"] },
  { word: "and", frequency: 3085, variants: ["And"] },
  { word: "to", frequency: 2826, variants: ["To"] },
  { word: "of", frequency: 2781, variants: ["Of"] },
  { word: "in", frequency: 1826, variants: ["In"] },
  // ... total 8,174 entries
]
```

Notes:
- Words are normalized to a canonical lowercase form in `word`.
- `variants` lists capitalization forms found exactly in the text (not lemmatized forms).
- Sorting: highest `frequency` first.

---

## Usage examples

Node (CommonJS)
```js
// load the data (if you clone this repo)
const vocabulary = require('./vocabulary.js');

// get top 10 words
const top10 = vocabulary.slice(0, 10);
console.log(top10);

// lookup frequency for a specific word
function freq(word) {
  const entry = vocabulary.find(e => e.word === word.toLowerCase());
  return entry ? entry.frequency : 0;
}
console.log(freq('Holmes')); // prints count for "holmes"
```

ES Module / Browser
```html
<!-- include vocabulary.js as a module or bundle it -->
<script type="module">
  import vocabulary from './vocabulary.js';

  // find words that appear exactly once (hapax legomena)
  const hapaxes = vocabulary.filter(e => e.frequency === 1);
  console.log(`Hapaxes: ${hapaxes.length}`);

  // show capitalization variants for "Sherlock"
  const entry = vocabulary.find(e => e.word === 'sherlock');
  console.log(entry); // { word: "sherlock", frequency: N, variants: ["Sherlock"] }
</script>
```

Common queries
- Top N most frequent words: `vocabulary.slice(0, N)`
- Frequency lookup: `vocabulary.find(e => e.word === 'token')`
- Words with multiple capitalization variants: `vocabulary.filter(e => e.variants && e.variants.length > 1)`
- Generate a normalized frequency map: `Object.fromEntries(vocabulary.map(e => [e.word, e.frequency]))`

---

## Attribution

Text source: "The Adventures of Sherlock Holmes" by Arthur Conan Doyle — Project Gutenberg (Gutenberg ID: 1661). This source text is in the public domain in many jurisdictions (see Project Gutenberg license and policies for details): https://www.gutenberg.org/ebooks/1661

This repository contains derived data (word frequencies) generated from that text.

If you use these data in a publication or project, you may cite:
- Arthur Conan Doyle. The Adventures of Sherlock Holmes. Project Gutenberg (ID: 1661).

---

## License

The original text is provided by Project Gutenberg. The frequency dataset in this repository is derived from that public-domain text.

If you want to explicitly license the extracted data, apply a permissive/public-domain dedication (for example, CC0) in the repository. Currently the repository includes a "Public Domain" badge to reflect the public-domain origin of the source material; verify applicable local laws and Project Gutenberg terms before reuse.

---

## Contributing

Contributions are welcome (fixes, tooling for re-extraction, alternate normalizations, etc.). Please open an issue or a pull request. If you re-extract or extend the dataset, include your extraction script and a short description of tokenization/normalization choices.

---

## Contact

For questions, issues, or suggestions, please open an issue in this repository or contact the maintainer via GitHub.

Thank you for exploring the language of Sherlock Holmes.