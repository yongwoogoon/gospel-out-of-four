# The Gospel out of Four

**A Harmony of Matthew, Mark, Luke, and John**

*넷이 전한 복음서: 사복음서 조화본*

Matthew, Mark, Luke, and John in one continuous account, in Korean and English. The two editions share the same order and verse numbers, and so does a plain-language version of the Korean text.

[한국어](README.md)

## Contents

| File | Description |
|---|---|
| [`text/ko.md`](text/ko.md) | Korean edition in traditional church vocabulary: preface, guide to the edition, text, and notes |
| [`text/ko-easy.md`](text/ko-easy.md) | Korean edition in plainer words, for young readers and new believers |
| [`text/en.md`](text/en.md) | English edition, arranged in the same way |
| [`data/ko.json`](data/ko.json), [`data/ko-easy.json`](data/ko-easy.json), [`data/en.json`](data/en.json) | Data for apps |
| [`data/ko.marked.md`](data/ko.marked.md), [`data/ko-easy.marked.md`](data/ko-easy.marked.md) | Korean manuscripts with markers for selectable terms |
| [`data/terms.json`](data/terms.json) | List of selectable terms |
| [`data/references.json`](data/references.json) | Index from the chapters and verses of the four Gospels to the verses of this book |
| [`data/README.md`](data/README.md) | Data format (in Korean) |

The work has a prologue and twelve parts, with 181 sections and 3,071 verses. `5.12.4` means part 5, section 12, verse 4.

The preface, [The Editor to the Reader](text/en.md#the-editor-to-the-reader), explains why the book was made and how the text was prepared.

## The Text

- The **English edition** is composed from the King James Version (KJV), corrected to the Greek text, and revised into modern English.
- The **Korean edition** is translated from the Greek.
- The **Greek text** followed in both is SBLGNT. Words found only in the KJV are kept in the text and marked.
- **References** at the end of each verse name the passages from which it is made.
- **Differences among the Gospels** are not altered to agree; they are given in notes. The order of events and the joining of parallel accounts are editorial.
- An artificial intelligence tool (Claude) assisted in the translation and editing.

## Marks

| Mark | Meaning |
|---|---|
| `~~Text~~` | Words found in the KJV but not in SBLGNT. **They are not deleted; they stand as part of the text.** Every verse with such words carries a note. |
| `==Text==` | A passage absent from the earliest surviving manuscripts, but which the church has traditionally received |
| `[Text]` | Words supplied to join the accounts |

On GitHub, `~~ ~~` appears as strikethrough and `== ==` appears as plain symbols.

## License

© 2026 Jerome Lee

Available under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).

- You may copy and distribute the work for noncommercial purposes with attribution.
- You may not distribute altered versions of the text. Choosing among the selectable Korean terms, and showing or hiding the marks, notes, and parenthetical names, are permitted.
- **Commercial use requires separate permission from the copyright holder.**

For permission: Jerome Lee, <idealismoo@gmail.com>

See [LICENSE.md](LICENSE.md) for details and the form of attribution.

## Corrections

Please report errors in the text, references, or notes through Issues, giving the verse number (for example, `5.12.4`). Maintained by [@yongwoogoon](https://github.com/yongwoogoon) on GitHub.
