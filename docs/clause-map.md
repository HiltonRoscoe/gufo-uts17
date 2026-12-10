# Clause map

Unicode Technical Report #17, Unicode Character Encoding Model, revision 9, 2022-11-11. Pinned copy: `references/tr17-9.html` (`https://www.unicode.org/reports/tr17/tr17-9.html`). No corrigendum. The undated latest URL is not this pin.

The report's status says a UTR contains informative material, and that other specifications may cite it as a normative reference. No clause is marked normative. `cov:isNormative` is false. There is no conformance class.

## Reference rows

Written before the axioms. The same rows are in the spine comment.

| Subject | Row | What this ontology does |
| --- | --- | --- |
| gUFO | import | `http://purl.org/nemo/gufo#`. Not a reference-table choice. |
| markup | import | `https://hiltonroscoe.com/ns/gufo/markup#`. Publication, formal language, constraint, violation, amends, and alignsWith stay there. |
| UAX #9 | T2 | Cited edition is the undated latest at `https://www.unicode.org/reports/tr9/`. Modeled edition is UAX #9 revision 52, 2026-09-01, Unicode 18.0.0, `https://hiltonroscoe.com/ns/gufo/uax9#`. Citation in `ontology/references.ttl`. Not an import. No bidirectional construct, so no alignsWith. |
| UAX #29 | T2 | Cited edition is the undated latest at `https://www.unicode.org/reports/tr29/`. Modeled edition is UAX #29 revision 49, 2026-09-01, Unicode 18.0.0, `https://hiltonroscoe.com/ns/gufo/uax29#`. Citation only. No segmentation construct, so no alignsWith. |
| Character Model fundamentals | T2 | Cited edition is the undated `http://www.w3.org/TR/charmod`. Modeled edition is the W3C Recommendation of 15 February 2005, `https://hiltonroscoe.com/ns/gufo/charmod#`. Not an import and not a subclass. Same-idea classes use `markup:alignsWith` in `ontology/alignment-charmod.ttl`. |
| Unicode Standard, latest and Version 15.0.0 | T4 | Two bibliographic individuals. `gufo-unicode-core` has no ontology. Scalar value D76 and the UTF byte tables stay with the Standard. |
| ISO/IEC 10646 | T4 | `markup:InternationalStandard` and `markup:ReferencedPublication`. The subset syntax is not restated. |
| UTN #6, UTS #6, UTR #22, UTR #23 | T4 | Citation individuals. CharMapML is not a character-map syntax in this namespace. |
| CDRA, IANA charset registry | T4 | Citation individuals. No classes. |
| RFC 2130, RFC 2277, RFC 3492 | T4 | Citation individuals. The IAB three-level model is not subclassed. No Punycode class. |
| Unicode stability policy, Unicode Character Database | T4 | Citation individuals. The database entry is not UAX #44. |

T1 does not match. This report is not grove, XDM, XPath functions, or serialization.

The following bibliography entries are not `markup:NormativePublication` individuals, because that class is a document that states norms: the Lunde book, the code charts, the FAQ, and the glossary.

ISO 2022, CP950, ISO 646, EBCDIC, UNIX widechar, and IBM host DBCS are mentioned in prose and are not bibliography entries. They are not classes.

### Character Model alignments

The alignment module does not import `https://hiltonroscoe.com/ns/gufo/charmod#`.

| This class | alignsWith | Owner axiom that would be false as a subclass |
| --- | --- | --- |
| `uts17:AbstractCharacter` | `charmod:Character` | A character is a Unicode code point. |
| `uts17:Glyph` | `charmod:Glyph` | None. Editions differ, so the row is still not a subclass. |
| `uts17:CodeUnit` | `charmod:CodeUnit` | None. A code unit is not a character. Editions differ. |
| `uts17:CharacterEncodingForm` | `charmod:CharacterEncodingForm` | The form is a quality value. |
| `uts17:CharacterEncodingScheme` | `charmod:CharacterEncodingScheme` | The scheme is a quality value. |
| `uts17:CompatibilityCharacter` | `charmod:CompatibilityCharacter` | The character is a Unicode code point. |
| `uts17:String` | `charmod:CodeUnitString` | `charmod:CharacterString` says a string is a sequence of characters. This report's string is a sequence of code units. |
| `uts17:UnicodeEncodingForm` | `charmod:UnicodeEncodingForm` | The Character Model closes the class as three individuals. This report also describes UCS-2 and UCS-4. |

## Leaves

Phase P2. Status `encoded`. The global gate checks every leaf.

| Clause | Construct |
| --- | --- |
| 1 | `CharacterEncodingModel`. Four levels, plus a character map and a transfer encoding syntax. |
| 2 | `AbstractCharacterRepertoire`, partitioned only by the disjoint subclasses `FixedRepertoire` and `OpenRepertoire`. The Unicode repertoire is open. |
| 2.1 | `RepertoireVersion` and `additiveSince` "2.0". Removals in versions 1.0 and 1.1 are not axioms. |
| 2.2 | `AbstractCharacter` disjoint from `Glyph`. |
| 2.3 | `CompatibilityCharacter`. Not a closed list. |
| 2.4 | `RepertoireSubset`. The 10646 subset syntax is cited. |
| 3 | `CodedCharacterSet`, `CodePoint`, `EncodedCharacter`. A code point is not a character. |
| 3.1 | `NormativeCharacterName` disjoint from `AnnotativeCharacterName`. Not every coded character set has a unique name. |
| 3.2 | `Codespace` with bounds. The Unicode codespace is 0..10FFFF, recorded as 0 and 1114111. That bound is data, not a not-applicable leaf. `UnicodeScalarValue` is not declared. |
| 4 | `CharacterEncodingForm` as fixed-width or variable-width. `CodeUnit` widths 8, 16, and 32. Three disjoint readings of a code unit sequence: ill-formed, unassigned, assigned. UTF-8, UTF-16, and UTF-32 forms are separate from the schemes of the same names. UCS-2 is not a `UnicodeEncodingForm`. Byte tables from the Unicode Standard are not copied. |
| 5 | `CharacterEncodingScheme` as simple, compound, or compressing. A shift compound uses at least two simple schemes. A BOM-prefixed scheme is the other compound: optional byte order mark, then one simple scheme. UTF-16 and UTF-32 schemes are that second kind. Seven Unicode schemes are individuals, not a closed class. |
| 5.1 | `ByteOrder`: big-endian and little-endian. |
| 6 | `SimpleCharacterMap` has one coded character set, one form, and one scheme. `CompoundCharacterMap` has at least two coded character sets and a compound scheme. |
| 7 | `TransferEncodingSyntax`, disjoint from the four levels and from `CharacterMap`. Compression is not this class. |
| 8 | `ProgrammingLanguageBinding`. No width is required of every binding. |
| 8.1 | `String` is a `CodeUnitSequence` and need not be well-formed. |
| 9 | Acronyms that name constructs above are those classes. Organization and external-standard acronyms are labels, not further classes. |

References, acknowledgements, modifications, and the report title are not leaves. They are citation rows or history, not classes.
