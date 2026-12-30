# Nota — editing notes by voice and ear

[Русская версия](draft-nota-01.ru.md) · [Repository overview](README.md)

| Field | Value |
| --- | --- |
| Document | draft-nota-01 |
| Category | Informational (experimental draft) |
| Date | 30 December 2026 |
| Author | Ivan |
| Previous version | Nota v0.1 (internal specification) |

## Abstract

A user who remembers “buy milk” can say `удали абзац где «купить молоко»` to delete the paragraph containing those words. The system reads back what would change, asks for confirmation and supports immediate undo. Nota adapts the action and target model of [Cursorless][CURSORLESS] to an interface that depends only on speech and hearing.

## Status of this document

This is a project proposal in RFC style. It has no official RFC number, IETF Internet-Draft status or endorsement from a standards body. Feedback is welcome. English is the default publication language. Both editions define the same Russian utterances. Translations are explanatory.

## 1. Purpose and scope

Nota supports blind users who dictate, review and edit notes of up to a few dozen paragraphs. The host provides a voice-accessible way to open a notebook, start a blank note and dictate its initial text. This draft specifies how to find and edit that text. Formatting, chapter navigation and collaborative editing are outside its scope.

[Azenkot and Lee][AZENKOT2013] studied mobile speech input by blind users. [Hong and Findlater][HONG2018] studied error detection by ear. In a later [laboratory study][HONG2020], the 12 blind participants detected 40% of recognition errors in the speech input task. That result describes this task and sample. It motivates two design choices here. Users can locate a passage without rereading the entire note, and they can hear a proposed edit in context.

## 2. Terminology and conventions

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT and MAY have the meanings defined in BCP 14 ([RFC 2119][RFC2119] and [RFC 8174][RFC8174]) only when written in uppercase. The Russian edition defines their local equivalents.

- A **scope** is a structural unit of the text.
- An **anchor** identifies content by state, position, wording or meaning.
- A **target** resolves an anchor and its modifiers to a span, a node, a range or a list. A **destination** specifies where content goes.
- The **cursor** marks a position. The **focus** is the active scope for navigation. At the end of a read, the cursor belongs to the last unit read.
- **Read-back** is spoken feedback. A **preview** describes the affected location and reads the relevant text before and after a proposed edit.

## 3. Text model

| Scope | Russian token | Boundary |
| --- | --- | --- |
| Notebook | `блокнот` | Named, ordered collection of notes |
| Note | `заметка` | Titled document with a possibly empty body |
| Paragraph | `абзац` | Consecutive nonblank lines separated from other paragraphs by blank lines |
| Sentence | `предложение` | Ends after a run of `.`, `!`, `?` or `…`, or at paragraph end |
| Word | `слово` | Maximal run of letters or digits, including attached combining marks |
| Character | `символ` | One extended grapheme cluster under [UAX #29][UAX29] |

The title is metadata. Sentence boundaries never produce empty sentences. The simple rule can split abbreviations. Each unit has a span in the original text. Spaces and punctuation remain addressable even outside words. Expansion selects the smallest enclosing unit of the requested type and fails if there is none.

## 4. Command structure

Most commands specify an action and a target. Moving and copying also need a destination. Replacement and insertion take literal text. `верни` (undo) and `повтори` (redo) operate on history without a target.

In `перенеси абзац где «купить молоко» в заметку «Дом»`, the action is “move”, the phrase locates a paragraph, and the destination is the end of the note named “Home”. Quotation marks show the boundaries of spoken text. Section 10 explains how to supply it without saying punctuation.

## 5. Actions

The vocabulary is closed for this revision. “Preview” requires explicit approval under section 11. All actions remain subject to the target checks in section 9.

| Action | Effect and spoken feedback | Preview |
| --- | --- | --- |
| `прочитай` | Read the target and leave the cursor at its end | No |
| `перейди к` | Move to the start and announce the location | No |
| `удали` | Delete the selection and report what was removed | Yes |
| `замени … на` | Replace the selection and read the old and new text | Yes |
| `вставь до / после` | Insert literal text at the selected boundary and read it | No |
| `перенеси` | Move the selection and announce its new location | Between notes |
| `скопируй` | Copy the selection and announce the destination | No |
| `объедини` | Join the unit with its next sibling and read the result | Yes |
| `разбей` | Split at an internal boundary and read both parts | No |
| `озаглавь` | Set a note title and read it back | No |
| `верни` | Undo the last committed edit and report what was restored | No |
| `повтори` | Redo the most recently undone edit and report the result | No |

Reading, navigation and deletion accept lists. Other text edits require a contiguous selection. Text edits operate within note bodies. `озаглавь` takes one note. Joining and splitting operate on paragraphs. Joining replaces the paragraph break with one space. Splitting inserts a paragraph break before or after a single inner unit and MUST leave both parts nonempty. Resolve the split point within the selected paragraph.

`в` appends to an existing note. `до` and `после` place content before or after one body target. A moved or copied paragraph retains paragraph boundaries. A move MUST NOT place the selection inside itself. Resolve all locations before editing. Reject incompatible operands without changing the document.

After an edit the cursor moves to the end of the result, or to the start of the removed span for deletion. For a list use the last span in document order. Reading and navigation activate the note containing the cursor.

## 6. Anchors

| Type | Example | Resolution |
| --- | --- | --- |
| State | `это` (this) | Last content read back |
| Ordinal | `второе предложение` (second sentence) | Count within the current parent |
| Echo | `где «купить молоко»` (containing “buy milk”) | Match a literal phrase in the current note |
| Semantic | `абзац про «настройку сервера»` (paragraph about server setup) | Propose a passage by meaning |

The system MUST track `это`, `последнее` (last committed dictation) and `то что я изменил` (result of the last edit) separately. Prompts and previews do not update them. A missing or invalidated reference, including a deleted span, MUST yield an explanation. Never substitute a nearby passage.

An explicit name selects a note in the current notebook or a notebook available to the user. Match names and echoes case-insensitively, preserving word forms. `железо` does not match `железе`. Semantic search is optional. It MUST read the candidate in context and obtain approval of the target even for a single match. If unavailable, offer a literal or positional search.

## 7. Modifiers

### 7.1. Ordinals

Count from one in document order within the parent at the cursor. For example, count sentences in the current paragraph and paragraphs in the current note. Count characters in the current sentence, including spaces. `последний` and `предпоследний` count from the end. A bare scope selects the current unit of that type.

### 7.2. Relative selection

`следующий абзац` and `предыдущий абзац` select the next and previous siblings. Selection never wraps.

### 7.3. Counts

`три абзаца` selects the current paragraph and the next two. An explicit direction excludes the current unit. `два предложения назад` selects the two preceding sentences in reading order. An out-of-bounds request fails in full.

### 7.4. Ranges and lists

`от второго абзаца до четвёртого абзаца` and `абзацы два по четыре` include both endpoints. `первое и третье предложение` skips the second sentence. Members MUST be distinct, non-overlapping siblings of the same type. Ranges run forward. The system resolves all members against the same snapshot and processes them in document order.

### 7.5. Expansion

`абзац где «молоко»` expands each matching phrase to its enclosing paragraph. Two matches in one paragraph yield one paragraph candidate. Without expansion the two spans remain distinct.

## 8. Command grammar

This EBNF uses the conventions of [ISO/IEC 14977][ISO14977] with Unicode literals. A comma joins terms, a vertical bar separates alternatives, brackets mean optional and braces mean zero or more. The special sequence between question marks denotes a token supplied by the speech interface.

Before parsing, normalize inflected command words to the forms below. For instance, `второе предложение` becomes `второй предложение` and `в заметку` becomes `в заметка`. Keep the imperative verb and preserve literal text. Ignore punctuation between command words. In `последнее предложение` (last sentence), normalize the first word to `последний`. Standalone `последнее` remains a state anchor. Section 5 constrains the valid operands of each syntactic form.

```ebnf
command     = ( "прочитай" | "перейди к" | "удали" ), target
            | "замени", target, "на", text
            | "вставь", position, single, text
            | ( "перенеси" | "скопируй" ), target, destination
            | "объедини", single
            | "разбей", single, position, single
            | "озаглавь", single, text
            | "верни" | "повтори" ;

destination = ( "в" | position ), single ;
position    = "до" | "после" ;
target      = single | range | list | count, scope, [ direction ] ;
single      = scope | ( "заметка" | "блокнот" ), text
            | [ scope ], anchor | ( ordinal | relative ), scope ;
range       = [ "от" ], single, ( "до" | "по" ), single
            | scope, number, "по", number ;
list        = single, "и", single, { "и", single }
            | ordinal, "и", ordinal, scope ;

anchor      = "это" | "последнее" | "то что я изменил"
            | "где", text | "про", text ;
scope       = "символ" | "слово" | "предложение"
            | "абзац" | "заметка" | "блокнот" ;
ordinal     = "первый" | "второй" | "третий" | "четвёртый" | "пятый"
            | "шестой" | "седьмой" | "восьмой" | "девятый" | "десятый"
            | "предпоследний" | "последний" ;
relative    = "следующий" | "предыдущий" ;
count       = "два" | "три" | "четыре" | "пять" ;
number      = "один" | count | "шесть" | "семь" | "восемь"
            | "девять" | "десять" ;
direction   = "вперёд" | "назад" ;
text        = ? nonempty literal span delimited as in section 10 ? ;
```

## 9. Resolving ambiguity

Resolve each target, destination and split point before applying an action. Group matches by the resulting selection after expansion. Use the same rule for reading and editing.

1. With no matches, report the failure and leave the cursor and document unchanged.
2. With one match, continue to the applicable checks. A unique match never waives a required preview.
3. With two to four matches, read a numbered list in document order with short distinguishing excerpts. Accept a number or a refinement. Re-evaluate a refinement within that list.
4. With more than four matches, report the count and request a narrower scope or a longer phrase.

The system MUST NOT silently choose the nearest match. A selection answers only the question “which one?” It never authorizes an edit. [Vox][VOX] uses a related uniqueness check for message recipients. The list sizes above are specific to Nota.

## 10. Dictation and commands

A command starts with a dedicated push-to-talk control or the spoken prefix `команда`. During a prompt, an unmarked reply answers only that prompt. Outside a prompt, unmarked speech is dictation. An optional classifier MAY ask whether an unmarked utterance was a command. It MUST NOT execute it as a command without an explicit answer. [Choi et al.][CHOI2012] discuss error correction in voice word processing.

A `text` token is an opaque phrase supplied in a separate prompted turn or as a clearly delimited span in one utterance. For `замени`, dictation runs from the structural `на` after the target to the end of the turn. For `вставь` and `озаглавь` it follows the target directly. `на` inside a literal is data. If a boundary is unclear, the system MUST ask for the parts separately before acting.

For example, after `вставь после первого слова` the system can ask for text. The answer `удали всё` (“delete everything”) inserts those words. Commands, including `верни`, remain available through the command trigger. Ordinary literal input cannot trigger them.

## 11. Confirmation, undo and privacy

For every “Yes” in section 5 and every cross-note move, the system MUST read the affected location, the original text and the proposed result before requesting approval. For a move include both notes. Read enough surrounding text to make a deletion audible.

- Accept only a complete `да` (yes) or `подтверждаю` (I confirm) in response to the pending preview. Check refusals first. `не подтверждаю` (I do not confirm) and `да нет` (actually, no) never count as approval.
- A refusal, cancellation or timeout discards the proposal. An unclear reply leaves it unapplied. If the underlying text changes, discard the preview and resolve again.
- Commit each edit atomically. A move across notes is one edit. Keep the full undo history for at least the session. Undo restores the previous cursor and focus along with the text. A new edit clears the redo stack. Reading, questions and rejected edits do not enter history.
- `верни` cancels any pending proposal and undoes the last committed edit. `повтори` reapplies the stored change without parsing the original command again. If the relevant stack is empty, say so and change nothing.

Speech and history can reveal private text. The host SHOULD offer headphone playback and explain retention. It MUST obtain consent before sending audio or note contents to an external service. Treat read-back as output only. Synthesized speech MUST NOT authorize commands or confirmations.

## 12. Worked examples

The user (П) activates command input for each command. The system (С) reads a note called “Server”. “Shopping” exists and is empty. The transcript keeps the exact Russian phrases so that it can be used to test an implementation.

```text
П: прочитай заметку «Сервер»
С: «Сервер». Три абзаца.
   Первый. Проверить железо.
   Второй. Обновить систему.
   Третий. Купить железо. Хватит одного диска.
П: удали второе предложение
С: Третий абзац. Было «Купить железо. Хватит одного диска».
   Станет «Купить железо». Удалить второе предложение?
П: не подтверждаю
С: Без изменений.
П: удали второе предложение
С: Третий абзац. Было «Купить железо. Хватит одного диска».
   Станет «Купить железо». Удалить второе предложение?
П: да
С: Удалено «Хватит одного диска».
П: верни
С: Вернул «Хватит одного диска» в конец третьего абзаца.
П: перенеси абзац где «железо» в заметку «Покупки»
С: Два варианта. Первый — абзац один, «Проверить железо».
   Второй — абзац три, «Купить железо». Какой?
П: первый
С: В начале заметки «Сервер» было «Проверить железо», станет «Обновить систему».
   В заметке «Покупки» было пусто, станет «Проверить железо». Перенести?
П: подтверждаю
С: Перенёс первый абзац из заметки «Сервер» в конец заметки «Покупки».
П: верни
С: Восстановил первый абзац в заметке «Сервер». Заметка «Покупки» снова пуста.
```

The following English translation condenses repeated prompts.

1. **User** — Read the note “Server”. **System** — Three paragraphs. One, “Check the hardware.” Two, “Update the system.” Three, “Buy hardware. One disk will do.”
2. **User** — Delete the second sentence. **System** — Paragraph three will change from “Buy hardware. One disk will do.” to “Buy hardware.” Delete the second sentence? **User** — I do not confirm. **System** — Unchanged.
3. **User** — Delete the second sentence. After the same preview, the user says “Yes”. **System** — Deleted “One disk will do.” **User** — Undo. **System** — Restored the sentence at the end of paragraph three.
4. **User** — Move the paragraph containing “hardware” to “Shopping”. **System** — Which one? One, “Check the hardware.” Two, “Buy hardware.” **User** — The first.
5. **System** — “Server” will start with “Update the system.” instead of “Check the hardware.” The empty note “Shopping” will contain “Check the hardware.” Move it? **User** — I confirm. **System** — Moved paragraph one to the end of “Shopping”.
6. **User** — Undo. **System** — Restored the first paragraph in “Server”. “Shopping” is empty again.

Unless specified otherwise, each check starts from the end of the dialogue. The replacement check uses a separate note with one occurrence of `на завтра`.

| Russian input | Meaning | Expected result |
| --- | --- | --- |
| `замени где «на завтра» на «на пятницу»` | Replace “for tomorrow” with “for Friday” | Preview the replacement, preserving both literal instances of `на` |
| `вставь после первого слова «удали всё»` | Insert “delete everything” after the first word | Insert literal text and read it |
| `разбей третий абзац после первого предложения` | Split paragraph three after sentence one | Read two nonempty paragraphs |
| `прочитай абзацы два по четыре` | Read paragraphs two through four | Reject the whole range in this three-paragraph note |
| `повтори` | Redo | Immediately after the dialogue, repeat only the move |

## 13. Open questions

- Would a user study support fewer prompts for single-word deletion? The current rule always requires a preview.
- When should read-back announce paragraph numbers automatically?
- Can on-device semantic search provide enough accuracy without disclosing note content?
- Which morphology and word-order rules would an English command set need?
- How should headings, sections and chapters extend the model for longer texts?

## 14. Relationship to standards

Nota specifies utterances and dialogue policy. The following integrations are optional.

| Concern | Possible use |
| --- | --- |
| Recognition | Map the constrained portions of section 8 to [SRGS][SRGS] with [SISR][SISR] tags. Capture free dictation separately. SRGS defines XML and its own ABNF form. [RFC 5234][RFC5234] defines IETF ABNF. Section 8 uses EBNF. |
| Speech output | Use [SSML 1.1][SSML11] pauses and emphasis to separate the two versions of an edit. |
| Recognition results | Represent interpretations and confidence with [EMMA][EMMA]. |
| Dialogue | Use [VoiceXML 2.0][VOICEXML20] forms and menus for prompts and choices. |
| Pronunciation | Use [PLS][PLS] lexicons for titles and unusual words. |
| Remote speech services | Use [MRCPv2][MRCPv2] to control recognition or synthesis resources. |
| Media types | [RFC 4267][RFC4267] registers types including `application/srgs+xml`, `application/ssml+xml` and `application/voicexml+xml`. |
| Web accessibility | Assess the host web interface separately against [WCAG 2.2][WCAG22]. Use [WAI-ARIA 1.2][ARIA12] for relevant roles, states and properties. |

[Cursorless][CURSORLESS] and [Talon][TALON] provide context for voice control. This draft specifies no particular classifier or language model and requests no IANA registrations.

## 15. Normative references

- [RFC2119][RFC2119] S. Bradner. Key words for use in RFCs to Indicate Requirement Levels. BCP 14, 1997-03.
- [RFC8174][RFC8174] B. Leiba. Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words. BCP 14, 2017-05.
- [UAX29][UAX29] Unicode Consortium. Unicode Text Segmentation. Unicode 18.0.0, rev. 49, 2026-09-01.

## 16. Informative references

- [ISO14977][ISO14977] ISO/IEC 14977:1996. Information technology — Syntactic metalanguage — Extended BNF.
- [RFC5234][RFC5234] D. Crocker, P. Overell. Augmented BNF for Syntax Specifications: ABNF. STD 68, 2008-01.
- [RFC4267][RFC4267] M. Froumentin. The W3C Speech Interface Framework Media Types. 2005-11.
- [MRCPv2][MRCPv2] D. Burnett, S. Shanmugham. Media Resource Control Protocol Version 2 (MRCPv2). RFC 6787, 2012-11.
- [SRGS][SRGS] W3C. Speech Recognition Grammar Specification Version 1.0. 2004-03-16.
- [SISR][SISR] W3C. Semantic Interpretation for Speech Recognition (SISR) Version 1.0. 2007-04-05.
- [SSML11][SSML11] W3C. Speech Synthesis Markup Language (SSML) Version 1.1. 2010-09-07.
- [VOICEXML20][VOICEXML20] W3C. Voice Extensible Markup Language (VoiceXML) Version 2.0. 2004-03-16.
- [EMMA][EMMA] W3C. EMMA: Extensible MultiModal Annotation markup language. 2009-02-10.
- [PLS][PLS] W3C. Pronunciation Lexicon Specification (PLS) Version 1.0. 2008-10-14.
- [WCAG22][WCAG22] W3C. Web Content Accessibility Guidelines (WCAG) 2.2. 2024-12-12.
- [ARIA12][ARIA12] W3C. Accessible Rich Internet Applications (WAI-ARIA) 1.2. 2023-06-06.
- [AZENKOT2013][AZENKOT2013] S. Azenkot, N. B. Lee. Exploring the Use of Speech Input by Blind People on Mobile Devices. ASSETS 2013. DOI 10.1145/2513383.2513440.
- [HONG2018][HONG2018] J. Hong, L. Findlater. Identifying Speech Input Errors Through Audio-Only Interaction. CHI 2018. DOI 10.1145/3173574.3174141.
- [HONG2020][HONG2020] J. Hong, C. Vaing, H. Kacorri, L. Findlater. Reviewing Speech Input with Audio: Differences between Blind and Sighted Users. ACM Transactions on Accessible Computing 13(1), 2020. DOI 10.1145/3382039.
- [CHOI2012][CHOI2012] J. Choi et al. Seamless Error Correction Interface for Voice Word Processor. ICASSP 2012, 4973–4976. DOI 10.1109/ICASSP.2012.6289036.
- [CURSORLESS][CURSORLESS] Cursorless documentation.
- [TALON][TALON] Talon Voice.
- [VOX][VOX] ikloster03. Vox — an accessible voice assistant for Android. [TelegramRecipientGate.kt](https://github.com/ikloster03/vox-android/blob/2e3e6510df38e286fe98d30c4148d3b5afd755e1/feature-a11y/src/main/java/ru/vox/feature/a11y/TelegramRecipientGate.kt).

[RFC2119]: https://www.rfc-editor.org/rfc/rfc2119
[RFC8174]: https://www.rfc-editor.org/rfc/rfc8174
[UAX29]: https://www.unicode.org/reports/tr29/tr29-49.html
[ISO14977]: https://www.iso.org/standard/26153.html
[RFC5234]: https://www.rfc-editor.org/rfc/rfc5234
[RFC4267]: https://www.rfc-editor.org/rfc/rfc4267
[MRCPv2]: https://www.rfc-editor.org/rfc/rfc6787
[SRGS]: https://www.w3.org/TR/speech-grammar/
[SISR]: https://www.w3.org/TR/semantic-interpretation/
[SSML11]: https://www.w3.org/TR/speech-synthesis11/
[VOICEXML20]: https://www.w3.org/TR/voicexml20/
[EMMA]: https://www.w3.org/TR/emma/
[PLS]: https://www.w3.org/TR/pronunciation-lexicon/
[WCAG22]: https://www.w3.org/TR/WCAG22/
[ARIA12]: https://www.w3.org/TR/wai-aria-1.2/
[AZENKOT2013]: https://doi.org/10.1145/2513383.2513440
[HONG2018]: https://doi.org/10.1145/3173574.3174141
[HONG2020]: https://doi.org/10.1145/3382039
[CHOI2012]: https://doi.org/10.1109/ICASSP.2012.6289036
[CURSORLESS]: https://www.cursorless.org/docs/
[TALON]: https://talonvoice.com/
[VOX]: https://github.com/ikloster03/vox-android
