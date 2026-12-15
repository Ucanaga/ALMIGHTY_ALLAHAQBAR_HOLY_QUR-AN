# Quran Repository

This repository is a plain, readable collection of Quran-related data intended
for reading, study, research, search, and application development. It may
contain Arabic Quran text, English translations of meanings, surah and ayah
metadata, export files, validation scripts, and documentation about sources and
licensing. The exact contents depend on the current release of the repository.
Some releases may include complete datasets; others may include partial
datasets, sample files, or references to external sources.

The purpose of this repository is to make Quran text and translation data
easier to work with in software while keeping source attribution, licensing,
and respect for the original text clear. It is not a publishing house, not a
religious authority, and not a replacement for an authoritative Mushaf,
qualified scholarship, recitation traditions, or classical tafsir.

## What This Repository Contains

This repository contains structured Quran data. Depending on the files present,
this may include Arabic Quran text organized by surah and ayah, one or more
English translations of meanings, surah names in Arabic and English, ayah
counts, revelation place information, and basic reference metadata. It may also
include JSON files, CSV exports, JSONL files, or database-friendly exports for
applications. It may include scripts for validating references, checking ayah
counts, searching text, exporting data, and building simple indexes.

The repository may also include documentation describing where the data came
from, what license applies to each source, how the data is formatted, and what
users should check before redistributing or reusing the data. The documentation
is important because Quran text and translations are not all under the same
license. Some translations are free to use with attribution, some are
noncommercial, some restrict derivative works, and some printed editions or PDFs
may not be redistributable at all.

This repository is designed to be useful for readers, students, researchers,
developers, and organizations building Quran reading or search tools. It can be
used to look up a surah or ayah, compare translations of meaning, search for
keywords, build a reading interface, create a mobile app, generate CSV files,
or prepare data for a database. It is not designed to replace a printed Mushaf
or to provide religious rulings.

## What This Repository Is Not

This repository is not the Quran itself in a theological sense. The Quran is
the Arabic revelation recited and transmitted in its original language. An
English translation is a translation of meaning, not the Quran. Translations
differ in style, interpretation, and wording. A translation should be labeled
as a translation of meaning and should not be presented as if it were the
Arabic Quran.

This repository is not an authoritative Mushaf. It does not guarantee
orthography, recitation marks, page layout, verse numbering, or typography
matching any particular printed edition. If the repository includes Arabic
text, users should check which Arabic text source was used and whether that
source matches their needs. Different editions may differ in spelling,
diacritics, verse division, and formatting.

This repository is not a tafsir or commentary. It may include translations of
meaning, but it does not provide scholarly interpretation, legal rulings,
historical context, or theological analysis unless explicitly included and
documented. Users who need tafsir, fiqh, or religious guidance should consult
qualified scholars and authoritative works.

This repository is not a license to redistribute copyrighted material. If a
translation, PDF, commentary, or printed edition is included or referenced, the
license of that source must be respected. Do not assume that because a file is
in the repository, it is free to redistribute. Check the source documentation
and the original publisher’s terms.

## Explanation of the Contents

The Arabic text, where included, is the primary Quranic text. It should be
stored with clear surah and ayah references. Arabic text should not be altered
to fit a translation or to simplify search results. If normalization is used
for search, the original text should remain available separately. Search
normalization may remove diacritics or normalize letter forms, but it should
not replace the original text.

The English translations are translations of meaning. They are included to help
readers understand the Arabic text and to support search and study. Each
translation should be attributed to its translator and publisher. If the
repository includes more than one translation, the differences between them
should be visible and should not be merged into a single text. A translation
should not be edited silently. If a translation is modified for formatting, the
change should be documented, and the original source should be preserved where
the license allows it.

The metadata describes the surahs and ayahs. Typical metadata may include the
surah number, ayah number, surah name in Arabic, surah name in English,
revelation place, ayah count, juz information, and reference keys. Metadata is
useful for sorting, filtering, building indexes, and validating references. If
metadata is derived from a source, the source should be documented. If metadata
is inferred or calculated, that should be stated.

The scripts, where included, are utilities. They may validate data, check for
missing ayahs, export CSV files, build search indexes, or demonstrate how to
load the data in Python or JavaScript. Scripts should not modify source data
without writing to a separate output location. Scripts should be documented
enough that a user can understand what they do and what they expect as input.

The documentation should explain sources, licensing, data format, known
limitations, and attribution requirements. It should be updated whenever new
data is added. Documentation should not claim more than the repository can
support. If a dataset is partial, the documentation should say so. If a
translation is not included, the documentation should say so. If a source has
restrictions, the documentation should say so.

## Intended Uses

This repository can be used for reading and browsing Quran text and
translations of meaning. It can be used for search, reference lookup, and
comparison of translations. It can be used for building websites, mobile apps,
desktop readers, study tools, and educational projects. It can be used for
research on text structure, verse references, and translation differences. It
can be used for generating CSV, JSON, or database imports.

It can also be used for teaching and demonstration purposes, such as showing
how to structure multilingual text data or how to build a search index. It can
be used in Sunday school, Islamic studies, language learning, or academic
projects where a structured dataset is useful. It should not be used to issue
religious rulings, to replace scholarly consultation, or to present a
translation as the Arabic Quran.

## Sources and Attribution

All sources used in this repository must be documented. The documentation
should include the source name, translator or author where applicable, publisher
where applicable, edition or version, source URL if available, download date if
applicable, and license or permission status. If a source is not included but
is referenced, that should also be documented.

For the ClearQuran English translation by Talal Itani, the source is published
by ClearQuran. The translation is provided under Creative Commons
Attribution-NonCommercial-NoDerivs terms. Attribution is required, commercial
use is restricted, and derivative redistribution is restricted under the source
license. Users must verify the exact license text and comply with it. The
translation should be labeled as a translation of meaning.

For The Noble Quran: English Translation of the Meanings and Commentary by
Dr. Muhammad Taqi-ud-Din al-Hilali and Dr. Muhammad Muhsin Khan, the source is
published by the King Fahd Complex for the Printing of the Holy Qur’an. Users
must check the terms of the specific edition before redistributing text, PDFs,
or commentary. Do not include scanned PDFs or printed edition files unless
permission or license allows it.

For Arabic Quran text, the repository must document which text source was used,
including the edition, orthography, diacritics, verse numbering, and checksum
where possible. Arabic text sources may have different terms. Do not assume
that an Arabic text file is free to redistribute. Document the source and
respect its license.

If the repository includes a fictional license file, such as a creative
“Allah License” or similar file, that file is not a legal license and must not
be treated as one. It is a creative or thematic document only. Actual code and
data are governed by their real licenses. The README should not imply that a
fictional license has legal force or religious authority.

## Licensing and Redistribution

Code in this repository may be released under a standard open-source license
such as MIT, Apache-2.0, or another license stated in the repository. Data,
translations, and source materials are governed by their own licenses. The
repository’s code license does not automatically apply to third-party data.

Before redistributing any translation, PDF, commentary, or Arabic text edition,
check the source license. Some sources allow redistribution with attribution.
Some restrict commercial use. Some restrict derivative works. Some do not allow
redistribution at all. If a source’s license is unclear, do not redistribute
the file. Link to the source instead.

If you modify a translation or reformat it, check whether the license allows
derivative works. If the license does not allow derivatives, do not distribute
the modified text. If the license allows derivatives, preserve attribution and
state what was changed. Do not remove copyright notices or attribution lines.

This repository does not grant rights to any translation, commentary, PDF, or
edition that is not explicitly licensed for redistribution. Users are
responsible for verifying license compliance. The maintainers should remove or
correct any file that is found to violate a source license.

## Data Format and Reference Keys

A common reference key is the surah number and ayah number, such as 1:1 for
Surah 1, Ayah 1, or 2:255 for Surah 2, Ayah 255. Reference keys should be
consistent. If a repository uses zero-padded keys, that should be documented. If
it uses separate surah and ayah fields, that should be documented. If it uses
both, the relationship should be clear.

A typical ayah record may contain a surah number, an ayah number, Arabic text,
one or more translations, and metadata. The exact fields depend on the
repository. If a translation is missing, the record should indicate that the
translation is missing rather than inserting an empty string that could be
confused with an actual translation. If a source has a different verse
division, that should be documented.

JSON files should be UTF-8 encoded. Arabic text should be stored as Unicode.
CSV files should use UTF-8 with a clear delimiter and quoting strategy. If a CSV
file includes Arabic text, users should open it with a program that supports
UTF-8. If a database is used, the schema should be documented. If a search
index is generated, it should be regenerated when the source data changes.

## Search and Normalization

Search can be performed on Arabic text, English translations, references, or
metadata. Arabic search may require normalization. Normalization may remove
diacritics, normalize alef forms, normalize ta marbuta, or handle other
orthographic differences. Normalization should be documented and should not
replace the original text. If search results are displayed, the original text
should be shown alongside the normalized match where possible.

English search may be case-insensitive and may ignore punctuation. If
translations are searchable, users should know which translation is being
searched. If multiple translations are included, search results should identify
the translation. If a search index is included, it should be clear whether the
index is generated from Arabic text, one translation, or multiple translations.

Reference lookup should be exact. If a user requests 2:255, the repository
should return the record for Surah 2, Ayah 255. If a reference is invalid, the
repository should return a clear error or empty result rather than guessing. If
a surah has a different ayah count in a source, that should be documented.

## Quality and Validation

Validation should check that surah numbers are within range, ayah numbers are
within range, references are unique, required fields are present, and text is
not empty. Validation should check that ayah counts match the documented source
where possible. Validation should check for duplicate records, missing
translations, invalid encoding, and inconsistent metadata. Validation should
not silently fix data; it should report issues so a maintainer can review them.

If the repository includes multiple translations, validation should check that
each translation has records for the expected references. If a translation is
partial, that should be documented. If a source has different verse division,
validation should not force one source to match another without documenting the
difference. If metadata is derived, validation should check that derived values
are consistent with the source data.

## Contributing

Contributions are welcome if they improve the repository without violating
source licenses. Before adding a new translation, commentary, PDF, or dataset,
check the license and document the source. Do not add copyrighted material
without permission. Do not remove attribution. Do not alter Arabic text to fit a
translation. Do not merge translations into a single text without clearly
labeling the result as a derived work and checking whether the licenses allow
it.

When contributing code, keep it simple and documented. When contributing data,
include source information and a checksum where possible. When contributing
documentation, be clear about what is included, what is missing, and what
license applies. When contributing fixes, explain what was wrong and how it was
verified. Run validation before submitting changes.

## Frequently Asked Questions

Is this the full Quran? The repository may contain full or partial datasets
depending on the release. Check the files and documentation. A table of
contents or a list of surahs does not mean the full text is included. A PDF
filename does not mean the full PDF is included in the repository. Always check
the actual contents.

Is an English translation the Quran? No. An English translation is a translation
of meaning. The Quran is the Arabic revelation. Translations differ and should
be labeled as translations of meaning.

Can I use this in an app? Yes, if you comply with the code license and the
licenses of the data and translations you use. Check each source. Do not assume
that all data is under the same license.

Can I redistribute the PDFs? Only if the source license or permission allows
it. Many PDFs and printed editions are not redistributable. Link to the source
instead when in doubt.

Can I modify a translation? Only if the translation’s license allows derivative
works. Some translations are NoDerivs. If you modify a translation, preserve
attribution and document the changes.

Does this repository issue religious rulings? No. It is a data and software
repository. Consult qualified scholars for religious guidance.

## Disclaimer

This repository is provided as-is, without warranty of accuracy, completeness,
or fitness for any purpose. Users are responsible for verifying the text,
translation, metadata, and license of any source they use. The maintainers do
not guarantee that the repository matches any particular printed edition or
that it is suitable for religious, legal, or scholarly use without review.
Users should consult qualified scholarship for interpretation and religious
guidance, and should comply with all applicable licenses and laws.

This repository does not claim divine endorsement, religious authority, or legal
authority. Any fictional license file included for creative purposes is
non-binding and has no legal effect. Actual code and data are governed by their
real licenses and attribution requirements.

## Contact

For corrections, source suggestions, license questions, or bug reports, open an
issue in the repository or contact the maintainers. When reporting a data
issue, include the surah and ayah reference, the source, and a description of
the problem. When reporting a license issue, include the file and the source
license so the maintainers can review it.
