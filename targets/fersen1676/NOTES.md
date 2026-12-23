# Fabian von Fersen to Karl XI from Malmö, 8-19 July 1676: six letters in the key of fersen1677

Status: in progress. Read in part so far: 1,572 of 1,728 cipher words (91.0%), 85.3% to 96.8% by letter. The letter of 8 July is read; the other five are read in part. Open before a write-up: two editions that we could not open (`## Search in print`).

Stockholm, Riksarkivet, SE/RA/1134/12/1/7, image series R0003389 (the volume of catalogue 5786 and 5787). Transcriptions,
readings and translations by Gustav Fagerlind with Claude (AI), December 2026, issue #3202. The key is Viktor Kvant's
(issue #1566, `targets/fersen1677/`). Contributed under CC BY 4.0.

`115R` means the right-hand page of image R0003389_00115, `L01` the first line under the salutation.

| letter | images | groups | cipher words | deciphered at the time | read with the key only | holes | read share |
|---|---|---|---|---|---|---|---|
| 8 July 1676 | 113R, 114L, 114R, 115L | 1,620 | 345 | 345 | 0 | 11 | 0.968 |
| 10 July 1676 | 115R | 1,221 | 241 | 0 | 241 | 25 | 0.896 |
| 11 July 1676 | 116R | 637 | 143 | 0 | 143 | 21 | 0.853 |
| 11 July 1676, duplicate | 117R | 602 | 143 | 0 | 143 | 13 | 0.909 |
| 13 July 1676 | 118R, 119L | 1,652 | 348 | 338 | 4 (+ 6 lost) | 31 | 0.911 |
| 17 July 1676 | 120L (upside down), 119R | 1,873 | 378 | 11 | 367 | 36 | 0.905 |
| 19 July 1676 | 120R, 121L | 651 | 130 | 0 | 130 | 19 | 0.854 |

Words are the words of the reading written in cipher; clear text is not counted. Every probable code, unread code and
supplied letter is a hole. By that rule the letter of 8 July is over 95% ("read") and the other six texts are under 95% ("read in part"). Most holes are
single letters that the writer left out or miswrote (*bring[e]n*, *umbg[e]b[e]n*).

## What is deciphered at the time

- **8 July:** all cipher passages, between the lines. `contemporary_decipherment_0708.txt` gives it line by line. It
  corrects the writer's slips and modernises (*mühe* for `62 26 74 59`, m-u-d-h-e), and twice has a different word: *weil*
  for `127` da (114L L06), *ihm* for *ihnen* (115L L13).
- **13 July:** all cipher passages, between the lines. `contemporary_decipherment_0713.txt` gives it line by line. The
  leaf is damaged at the foot of 118R and the head of 119L. No legible decipherment remains for four words,
  *so* (118R L18), *der* (118R L20), *sie* (118R L31) and *seyn* (119L L04); at least six words are lost in both cipher and
  decipherment (an estimate).
- **17 July:** only the first eleven cipher words, 120L L02-L04: "Landskrona wurd gestern von einem großen Prahm und
  Schiffe starck beschoßen".
- **10, 11 and 19 July:** nothing.

## Codes corrected in the fersen1677 key

**What the letter of 8 July settles.** 33 different three-digit codes occur in it, and the decipherment of the time agrees with
the value of each (127 da apart, see above). Seven are new in `key.tsv`: 131 Ammunition, 245 Krieg, 267 Monat, 303 Proviant,
310 quitt-, 340 Soldat, 370 Wacht. **None of the codes that rest on context occurs in it**, so it does not prove Obrist (277),
Compagnie (151), Tromp (357) or any of the others; they stay [?word].

- **105 = den / denn** (was dann). Where *dann* cannot stand: 119L L17 `54 84 24 105 42 88 25 27 68 93 26 73`, deciphered
  "bey den trouppen"; 119L L24 `121 105 54 55 85 15 73 59 48`, deciphered "in den brunnen". Also 8 July, 114R L27
  `131 105 116`, deciphered "ammunition den ich".
- **118 = uns** (was so). From the two copies of 11 July, 116R and 117R:
  - 117R L17 `59 82 115 112 118 10`, "bey undt auch uns"; 116R L17 spells it out: `24 365 19 85 97 23 85 48 32`, "bey undt a-u-c-h u-n-s".
  - 117R L19 `118 18 22 19 59 36`, "uns kraef-"; 116R L22 (the addition marked + at the foot) spells it out: `52 15 98 76 88 19 59 36`, "u-n-s kraef-".
- **112 = auch** (was uns): the same pair, 117R L17 against 116R L17; 13 July, 118R L24 `112 104`, deciphered "auch die".
- **123 = durch** and **193 = Flotte**: decipherment of 8 July; 193 also 13 July, 118R L23.
- **128 = wird** (new): 116R L12 `38 128` against 117R L12 `38 95 66 22 16`, w-i-r-d.
- **367 = Volck**: 116R L08 against 117R L08, where *uolcker* is spelled out.

`key.tsv` has the source of each code. Codes from 392 up fit no word and are entered as nulls, probable.

- **323 = Resolution** is now sure: the decipherment of 13 July has "resolution" there (118R L10-L11).

## Remaining gaps

- 8 July: 11 holes, all letters that the writer left out, miswrote or added.
- Unread codes: 107, 114, 117 (twice), 159, 161, 226 (both copies of 11 July), 300 - blocker: open-codes. In 13 July,
  119L L04, `117 74` stands under a faint "wirdt", so 117 may be *wir*; that does not fit 10 July, 115R L30.
- 16 code values are from context and alphabetical order only and are marked [?word]; none occurs in the letter of 8 July - blocker: open-codes.
- The damaged edge of the letter of 13 July - blocker: illegible.
- No second independent transcription.
- Print: two editions not opened, see `## Search in print`.

## Checks

`python docs/_replay.py fersen1676`: 7,475 letters and words of the key output, 99.3% as written, 54 marked, one unmarked
(a doubled s in *daß [s]sie*, 121L L07). `python docs/_check_profile.py fersen1676`: valid.
`python docs/_check_reading.py fersen1676`: reading_0708 readable, 41 of 49 sentences.

## Escalation

- [x] known-keys: the key of fersen1677 fits; six codes were corrected or added from it.
- [x] clear-pages: the decipherments of 13 and 17 July were used.
- [x] siblings: the letter of 8 July 1676 (113R-115L) is transcribed with its decipherment. It settles none of the codes that rest on context.
- [ ] print: searched online, nothing found; Weibull 1873 and Johnsson 1910 still have to be opened.
- [x] key-rebuild and retry: seven codes added from 8 July; the other texts do not change, because these codes do not occur in them.

## Search in print

23 December 2026, online only. No printed text of these letters found; that is not proof that there is none.

- Not opened, and the first places to look: Martin Weibull, *Skånska samlingar* II:1, "Skånska kriget och snapphanefejden
  1676-79" (Lund 1873), and Pehr Johnsson, *Snapphanefejden. Bref och anteckningar* (Örebro 1910). Both print papers from the
  war. We know them from the footnotes of a study on academia.edu (52567272) and found no text online that we could open.
- Loenbom, *Handlingar til Konung Carl XI:tes historia* (1763-1774): the start of the archive.org text of one volume
  (`handlingartilko00loengoog`, poor OCR). It has the battle of Lund; no letter from Malmö of July 1676. The other parts were not read.
- Alf Åberg (ed.), *Rutger von Aschebergs journal och korrespondens* (Historiska handlingar 34:1, 1951): contents and the first
  part. Letters from Ascheberg to the king, none from Fersen seen.
- Knud Fabricius, *Skaanes overgang fra Danmark til Sverige* III (1952): the first part of the file. It uses letters to Fersen
  of 1 and 4 July 1676 and says that he sent a matter on to Karl XI; no printed text of his own letters seen, and the notes
  were not legible to us.
- Steen Jacobsen, *Den Nordiske Krigs Krønike* (Danish translation 2021), and *Kampen om Skåne* (1983): first part only, nothing.
- Web searches in Swedish and German for Fersen, Malmö, 1676, *Schnaphanen*, Landskrona and Karl XI: nothing.

## Transcription doubts

- ?44 (115L L16) - read: 44 (a), only the 4 is whole at the torn edge; checked: image, decipherment ("engagirt")
- 12 (114L L19) - read: 12 (q), as written; checked: image, decipherment ("überhandt"); the sense wants r, a hole
- 16 (114L L22) - read: 16 (d), as written; checked: image, decode; the sense wants a (*maiestet*), a hole
- 76 (114R L12) - read: 76 (k), as written; checked: image, decipherment ("haben"); the sense wants n, a hole
- 87 (113R L22, 114R L15) - read: 87 (b), as written; checked: image, decipherment; a letter too many in both places
- 58 (118R L04) - read: 58 (o), as written; checked: image, decode; the sense wants l (*menschlich*), a hole
- 103 (118R L20) - read: 103 (der), smudged; checked: image, decode; perhaps cancelled, the clear text goes on with "Derselbe"
- ?15, ?46, ?86, ?172 (118R L08, L30, L31, 119L L02) - read: as shown, figure partly lost; checked: image, decode, decipherment
- 323 (118R L10) - read: 323 (Resolution), blurred; checked: image, decipherment ("resolution")
- 119 (118R L13) - read: 119; checked: image; the word above looks like "mein", entered as probable
- end of the leaf 119R, L10-L24 - read: as written; checked: image; about a dozen words lack an e

## Sources

- Riksarkivet R0003389, images 00113-00121: https://sok.riksarkivet.se/bildvisning/R0003389_00115 and following.
- `targets/fersen1677/`, issue #1566; issue #3202.
