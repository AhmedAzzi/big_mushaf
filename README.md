# big_mushaf

A collection of Quran Mushaf page images and SQLite databases for four riwayat
(readings), plus a large companion database with tafsir, word-level analysis,
tajweed, i'rab, and recitation timing data.

## Repository layout

```
big_mushaf/
├── hafs/
│   ├── hf_quran.db          # Hafs database (~23 MB)
│   └── pages/1.jpg … 604.jpg
├── azraq/
│   ├── az_quran.db          # Azraq database (~21 MB)
│   └── pages/1.jpg … 604.jpg
├── asbahani/
│   ├── as_quran.db          # Asbahani database (~21 MB)
│   └── pages/1.jpg … 604.jpg
├── qaloun/
│   ├── ql_quran.db          # Qaloun database (~20 MB)
│   └── pages/1.jpg … 604.jpg
├── surah_database_app.db    # Companion database (~248 MB, Git LFS)
├── .vscode/settings.json
├── .gitattributes
└── .gitignore
```

Each variant folder contains 604 Mushaf page images (`pages/1.jpg` to `604.jpg`)
and a SQLite database with the text, glyph boxes, page metadata, and ayah
timings for that riwayah.

All `*.db` files are tracked with **Git LFS** (see `.gitattributes`).
Install Git LFS before cloning, otherwise the databases will be plain pointer
files:

```bash
git lfs install
git clone https://github.com/AhmedAzzi/big_mushaf.git
```

## Variant databases

The four per-riwayah databases share the same core schema:

| Table | Rows | Description |
| --- | ---: | --- |
| `quran` | 6236 | Ayah text with tafsir Moyassar, i'rab, juz, page, and asbab al-nuzul |
| `arabic_text` | 6214 | Per-ayah Arabic text (`sura`, `ayah`, `text`; variants add `page_number`, `arabic_text`) |
| `page` | 662 | Page content and search indexes |
| `glyphs` | ~13.7k | Per-word glyph boxes (`min_x`, `max_x`, `min_y`, `max_y`, page, line, position) |
| `quran_pages` | 604 | Mapping of each Mushaf page to its first and last surah/ayah |
| `quran_index` | 114 | Surah list with ayah count and revelation type |
| `quran_ajzaa` | 30 | Juz boundaries (surah, ayah) |
| `quran_arba3` / `quran_athman` | 240 / 480 | Hizb / thumn (quarter) boundaries with text and page ranges |
| `times` | 6218–6236 | Per-ayah recitation durations (in ms) for one or more reciters |
| `android_metadata` | 1 | Locale marker |

### Per-variant details

| Folder | Reading | Database | Duration reciters (`times` table) |
| --- | --- | --- | --- |
| `hafs` | Hafs 'an 'Asim | `hf_quran.db` | 45 reciters (Abdul Basit, Alafasy, Hudhaify, Husary, Minshawy, Sudais, Shuraym, …) |
| `azraq` | Warsh (Azraq) | `az_quran.db` | 13 reciters (Yacine, Al Hosary Warsh, Abdul Basit Warsh, Ibrahim Dosary, …) |
| `asbahani` | Warsh (Asbahani) | `as_quran.db` | 1 reciter (Tawfik Khouzaii) |
| `qaloun` | Qaloun 'an Nafi' | `ql_quran.db` | 3 reciters (Ahmad Khedr, Hudhaifi Qaloun, Hosary Qaloun) |

`hafs/hf_quran.db` also has its own `quran_arba3` table; the other three use
`quran_athman` instead.

## Companion database: `surah_database_app.db`

A ~248 MB SQLite database with 40 tables covering the Quran text, word-level
linguistics, tafsir, and page layout. Highlights:

| Area | Tables |
| --- | --- |
| Quran text & pages | `SurahMatrix`, `PageMatrix`, `pageLineInfo`, `page_header_matrix`, `pageSizes`, `linePaddingLR`, `linePaddingTB`, `QuranNajm`, `quran_text_with_tajweed`, `quran_word_summary` |
| Word-level data | `QuranWordInfo` (83,895 rows: harakat, imlaee, normalized text, root, translations), `WordCoordinateS2` (83,897 word boxes), `quran_word_summary` (77,436 rows), `QuranicVerbs` (2,006 rows) |
| Morphology & grammar | `word_content_irab`, `word_content_sarf`, `word_content_rasm`, `word_content_meaning`, `word_content_locations`, `ayah_content_irab` |
| Tafsir | `QuranTafseer` (Mukhtasar), `tafsir_baghawy`, `tafsir_katheer`, `tafsir_moyassar`, `tafsir_saadi`, `tafsir_tabary` (6,236 rows each) |
| Ayah metadata | `ayah_summary`, `ayah_content_nozool`, `ayah_content_tajweed`, `sajdah_info`, `surah_content`, `surah_stats`, `quranpointers` |
| Qira'at | `qeraat_info` (77,432 rows), `quran_mutashabihat` |
| Recitation & audio | `ReciterInfo` (14 reciters), `ayah_timing_info` (181,755 rows) |
| Misc | `mokhtasar_fawaed` (2,212 rows), `Tag`, `Settings` |

Example query:

```sql
SELECT surahNo, ayahNo, wordWithHaraqah, Root, TranslationEn
FROM QuranWordInfo
WHERE surahNo = 1 AND ayahNo = 1;
```

## Usage

Any SQLite client works, for example:

```python
import sqlite3

con = sqlite3.connect("hafs/hf_quran.db")
for sura, aya, text in con.execute("SELECT sura, aya, aya FROM quran LIMIT 5"):
    print(sura, aya, text)
```

Page images can be opened directly, e.g. `hafs/pages/1.jpg` is page 1 of the
Hafs Mushaf.

## Notes

- Database files are stored in Git LFS; the repository's GitHub LFS quota
  applies to clones.
- The page images and the texts/tafsir in the databases come from third-party
  Mushaf and Quran data sources. No license file is included in this
  repository; verify the original sources' terms before redistribution or
  commercial use.
