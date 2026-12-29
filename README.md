# Dictionaries for Folio

Dictionaries typeset like printed books, for [Folio](https://github.com/proclus381/folio): hold a word in a book you read, and the
dictionary for its language opens beside it at that word.

- **Liddell–Scott–Jones**, *A Greek–English Lexicon* (`lsj`)
- **Every language of the English Wiktionary**, with pronunciation, grammar, senses, examples and etymologies (`w-…`, by language code);
  the languages with few words stand together in one book (`w-small`)

Folio fetches them by itself. But each volume (`1.pdf`, `2.pdf` …) is an ordinary PDF that can be read, searched and printed with any
other program. `words.bin` holds a dictionary's words and their inflected forms, packed; `index.json` lists them all.

The texts are the work of others, and free to use and pass on under the same terms: see [LICENSE.txt](LICENSE.txt).
