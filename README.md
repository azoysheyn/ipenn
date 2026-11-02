# iPenn

A constructed language grown from its ancestor by regular sound change, written in its own
syllabary. The name is a phrase of the language: *nassa i penn*, "our speech" — *penn*,
"words", from ancient *qejumən*.

Этот репозиторий одновременно является волтом Obsidian: открой его корень как волт.
Рабочее имя языка — *seasian* («something seasian» в гуглотаблице).

![iPenn](images/cover.png)

## Structure

| Folder | What's inside |
| --- | --- |
| `Language/Lexicon/` | One note per word, named after its modern form. Each keeps the whole derivation: ancient form → stress shift → vowel loss → consonant shift → modern, plus pronunciation and plural |
| `Language/Affixes/` | *ək-*, *n-*, *-la*, *-ta* |
| `Language/Grammar/` | Word order (OSV), irregular plurals, pronouns, word formation |
| `Language/Phonology/` | Ancient and modern sounds, the sound laws in order |
| `Script/` | The syllabary |
| `Corpus/` | Example sentences with glosses |
| `Meta/` | Note templates and Obsidian Bases tables |
| `images/` | Frames from Figma |
| `tools/` | Checks and build |
| `build/` | Written by the build script, not stored in git |

Start with [Sound changes](Language/Phonology/Sound%20changes.md) and [Examples](Corpus/Examples.md).

## Language

- **Historical phonology.** Every word is traced from the ancient form through stress shift,
  vowel loss and consonant shift — about 20 sound laws (*q → kʷ → p*, *kj → c → θ*, *f → h*).
- **Grammar.** OSV word order; plurals by doubling a consonant (*naru → narru*) or by an old
  suffix (*nutu* "house" → *nusanin* "houses"); predicate marker *ək-*; direction *n-*.
- **Lexicon.** 43 words, about half with a meaning so far.

![Syllabary](images/syllabary.png)

## Working in the vault

- **Add a word**: a note in `Language/Lexicon/` named after the modern form, then
  *Insert template* (Cmd+P) → `Lexeme`.
- **See the whole lexicon**: `Meta/Bases/Lexicon.base` — the derivation of every word
  side by side, words with no meaning, words to check.
- **Before committing**:

  ```bash
  python3 tools/check.py && python3 tools/build.py
  ```

## Sources

Collected on 2 November 2026 from the Google Sheet *something seasian* (sheet *Лист1*) and
the Figma frames already in `images/`.

---

Made by [Azoy Sheyn](https://youtube.com/@azoysheyn).
