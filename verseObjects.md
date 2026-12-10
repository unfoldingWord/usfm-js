# Verse Objects

This document describes the common fields used by verse objects produced while parsing USFM.

## Core fields

These fields can be present on most verse objects.

| Field | Description |
|-------|-------------|
| `type` | Object type. Common values include `"text"`, `"word"`, `"milestone"`, or a paragraph/note type from `USFM_PROPERTIES`. |
| `tag` | USFM marker name, such as `"w"`, `"zaln"`, `"p"`, or `"f"`. |

## Content fields

| Field | Description |
|-------|-------------|
| `text` | Display text. Set on displayable markers   |
| `content` | Raw content. Set on markers that are not normally displayed, such as footnotes, cross-references, and milestone source content. |
| `children` | Array of child verseObjects that are contained within this object |


## Whitespace fields

| Field | Description |
|-------|-------------|
| `nextChar` | Character immediately following the marker, usually `" "` or `"\n"`. |
| `endMarkerChar` | Character captured after a milestone end marker, usually whitespace. |

## Word objects

**Word-object fields (type: `"word"`, tag: `"w"`)**

- **USFM source example:** \w और|x-occurrence="1" x-occurrences="1"\w*
  - Text of the word is between the `\w` and the `|` (`और`) in the example.
  - Attributes are fields between the `|` and the `\w*` (occurrence, occurrences) in the example.

| Field | USFM attribute(s)                    | Notes                                                             |
|-------|--------------------------------------|-------------------------------------------------------------------|
| `strong` | `strong`, `strongs`, `x-strong`      | Strongs number of original language word (e.g. "G25320")          |
| `lemma` | `x-lemma`                            | Lemma for original language word (e.g. "καί")                     |
| `morph` | `x-morph`                            | morphology for original language word (e.g. "Gr,CC,,,,,,,,")      |
| `occurrence` | `x-occurrence`                       | occurrence number for word in verse                               |
| `occurrences` | `x-occurrences`                      | total number of exact occurrences for word in verse               |
| `tw` | `x-tw`                               | tWords key - originally used to identify related translation word |
| `content-source` | `content-source`, `x-content-source` | content source attribute (e.g. `bhp`)                             |
| `x-srcloc` | `x-srcloc`                           | Source of word (e.g. `"gnt5:51.1.2.1"`)                           |
| *(any other attr)* | `<key>`                            | any other added attrib                                            |

## Alignment objects (`zaln`)

An alignment links one original-language word (Greek or Hebrew) to the target-language word or words that translate it. In USFM it is a milestone pair:

- `\zaln-s |...\*` starts the alignment. Its attributes identify the **original-language word**.
- The **target-language words** (`\w ...\w*`) aligned to it come next.
- `\zaln-e\*` ends the alignment.

### One original word, one target word

```
\zaln-s |x-content="προφήτης" x-lemma="προφήτης" x-morph="Gr,N,,,,,NMS," x-occurrence="1" x-occurrences="1" x-strong="G43960"\*\w prophets|x-occurrence="1" x-occurrences="1"\w*\zaln-e\*
```

### One original word, several target words

All the target words go between the same `\zaln-s` and `\zaln-e\*`:

```
\zaln-s |x-content="εἶπέν" x-lemma="λέγω" x-morph="Gr,V,IAA3,,S," x-occurrence="1" x-occurrences="1" x-strong="G30040"\*\w has|x-occurrence="1" x-occurrences="1"\w*
\w said|x-occurrence="1" x-occurrences="1"\w*\zaln-e\*
```

### Several original words: nested milestones

When target words translate more than one original word, the `\zaln-s` markers are nested, one per original word. The target words sit inside the innermost one, and there is one `\zaln-e\*` per `\zaln-s`. Here "their own" translates αὐτῶν ἴδιος αὐτῶν (attributes trimmed for readability):

```
\zaln-s |x-content="αὐτῶν" x-occurrence="1" x-occurrences="2"\*\zaln-s |x-content="ἴδιος" x-occurrence="1" x-occurrences="1"\*\zaln-s |x-content="αὐτῶν" x-occurrence="2" x-occurrences="2"\*\w their|x-occurrence="1" x-occurrences="1"\w*
\w own|x-occurrence="1" x-occurrences="1"\w*\zaln-e\*\zaln-e\*\zaln-e\*
```

(Full examples: `__tests__/resources/tit_1_12.alignment.usfm` and its `.json`.)

### JSON

Each `\zaln-s` becomes an object with `type: "milestone"` and `tag: "zaln"`. Its attributes become the fields in the table below, and everything between it and its `\zaln-e\*` goes in `children`. Nested alignments are therefore nested `children`, with the target words in the innermost object. The "their own" example above parses to (attributes trimmed):

```json
{
  "type": "milestone", "tag": "zaln", "content": "αὐτῶν", "occurrence": "1", "occurrences": "2",
  "endTag": "zaln-e\\*",
  "children": [
    {
      "type": "milestone", "tag": "zaln", "content": "ἴδιος", "occurrence": "1", "occurrences": "1",
      "endTag": "zaln-e\\*",
      "children": [
        {
          "type": "milestone", "tag": "zaln", "content": "αὐτῶν", "occurrence": "2", "occurrences": "2",
          "endTag": "zaln-e\\*",
          "children": [
            { "type": "word", "tag": "w", "text": "their", "occurrence": "1", "occurrences": "1" },
            { "type": "text", "text": " " },
            { "type": "word", "tag": "w", "text": "own", "occurrence": "1", "occurrences": "1" }
          ]
        }
      ]
    }
  ]
}
```

Attribute values, including `occurrence` and `occurrences`, are kept as strings.

### Alignment fields (`\zaln-s` attributes)

`x-occurrence` and `x-occurrences` on `\zaln-s` count the original-language word in the original verse. On each `\w` they count the target-language word in the translated verse.

| Field        | USFM attribute | Notes |
|--------------|----------------|-------|
| `strong`     | `strong`, `strongs`, `x-strong`      | Strongs number of original language word (e.g. "G25320")          |
| `lemma`      | `x-lemma`                            | Lemma for original language word (e.g. "καί")                     |
| `morph`      | `x-morph`                            | morphology for original language word (e.g. "Gr,CC,,,,,,,,")      |
| `occurrence` | `x-occurrence`                       | occurrence number for word in verse                               |
| `occurrences` | `x-occurrences`                      | total number of exact occurrences for word in verse               |
| `content`    | `x-content` | Original-language word as it appears in the verse (e.g. "αὐτῶν") |
| `endTag`     | *(from `\zaln-e\*`)* | The end marker, stored so it can be written back unchanged |

### Translation-word milestones (`\k-s`)

`\k-s |x-tw="..."\* ... \k-e\*` has the same milestone shape (`type: "milestone"`, `tag: "k"`, contents in `children`, `endTag: "k-e\\*"`), but it is not an alignment: it wraps original-language words and links them to a translation-words article through `x-tw`, stored as `tw`. Example: `__tests__/resources/tw_words_chunk.usfm`.

