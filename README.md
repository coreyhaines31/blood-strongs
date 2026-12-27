# blood-strongs

Blood library that looks up public-domain Strong's Hebrew and Greek dictionary entries by Strong's number.

Give it a Strong's number such as `H430`, `h0430`, `G26` or `g0026` and it returns the entry from
James Strong's 1890 dictionaries: the lemma (Greek only, see [Limits](#limits-of-v1)), the
transliteration, the pronunciation, and Strong's derivation, definition and King James
renderings. It also finds entries whose transliteration or Greek lemma starts with a prefix.

It works with Strong's numbers and dictionary entries only. It does not fetch, store, search or
display Bible verse text, and it makes no network calls.

It is written in [Blood](https://github.com/anomalyco/blood), Anomaly's systems language.
**Blood is pre-alpha**: the language and standard library change between releases, and this
library is tested only with the toolchain version it pins.

## Build

You need the Blood toolchain **0.0.24** (pinned in `package.blood`) and Clang 16 or later.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood check
blood test
blood build -o bin/strongs
sh tools/smoke.sh bin/strongs
```

`blood` switches to the pinned version on its own. To try another installed toolchain, set
`BLOOD_TOOLCHAIN`, which overrides the pin: `BLOOD_TOOLCHAIN=0.0.25 blood test`. Blood is
pre-alpha, so other versions may not compile this code.

## Command line

```console
$ bin/strongs H430
H430  'elohiym
  pronunciation: el-o-heem'
  derivation:    plural of 433;
  definition:    gods in the ordinary sense; but specifically used (in the plural thus, especially with the article) of the supreme God; occasionally applied by way of deference to magistrates; and sometimes as a superlative
  KJV usage:     angels, X exceeding, God (gods)(-dess, -ly), X (very) great, judges, X mighty.
  see also:      H433

$ bin/strongs G26 --json
{"query":"G26","found":true,"number":"G26","padded":"G0026","language":"greek","lemma":"ἀγάπη","transliteration":"agápē","pronunciation":"ag-ah'-pay","variants":null,"derivation":"from G25;","definition":"love, i.e. affection or benevolence; specially (plural) a love-feast","usage":"(feast of) charity(-ably), dear, love.","refs":["G25"]}

$ bin/strongs 430 --hebrew      # a bare number needs --hebrew or --greek
$ bin/strongs H1 G3056 --json   # several numbers: one JSON object per line
$ bin/strongs search agape      # prefix search on transliteration or Greek lemma
G26	ἀγάπη agápē	love, i.e. affection or benevolence; specially (plural) a love-feast
G27	ἀγαπητός agapētós	beloved
```

Numbers are case-insensitive and may have leading zeros. Run `strongs --help` for every option.

| Exit status | Meaning |
|---|---|
| 0 | every number was found (or the search found something) |
| 1 | a number is past the end of the dictionary or one Strong left unused, or the search found nothing |
| 2 | bad usage or an invalid number such as `X1`, `H0` or a bare `430` |
| 3 | the data files could not be read |

With `--json`, numbers that were not found print an object with `"found":false`, an `error` of
`not_found`, `unused` or `invalid_number`, and a `message`. Empty text fields are `null`.

### Where the data comes from

The binary does not embed the dictionary. It reads `hebrew.tsv` and `greek.tsv` from, in order:
the directory given with `--data DIR`, the directory in `$STRONGS_DATA`, or `./data`. Running it
from the repository root therefore just works; elsewhere, pass `--data` or set `STRONGS_DATA`.

## Library

The package is named `strongs`. Add it from Git and grant it the capabilities its CLI entry
needs (Blood checks every program in a package, and the CLI lives beside the library):

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "strongs", source: .Git { url: "https://github.com/coreyhaines31/blood-strongs", rev: "<commit sha>" }, caps: [.Env, .Fs, .Stdio] }
    ]
}
```

Then run `blood pkg lock`. Because the package pins its toolchain in `package.blood`, it can't be a
member of your workspace; use it as a Git dependency.

```blood
namespace app

pub fn main() -> u8 needs { std.sys.Fs, std.sys.Stdio } {
    let d = try { strongs.Dictionary.load("path/to/blood-strongs/data")? } catch {
        _ => return 3,
    }
    let id = strongs.Id.parse("g0026") catch {
        strongs.InvalidNumber { .. } => return 2,
    }
    match d.lookup(id) {
        .Found(e) => std.sys.Stdio.eprintln("${e.id.to_str()} ${e.lemma} ${e.transliteration}: ${e.definition}")
        .Unused(_) | .Missing(_) => return 1
    }
    for e in d.search("logos", .Some(strongs.Language.Greek), 5) {
        std.sys.Stdio.eprintln(e.id.padded())
    }
    0
}
```

The main pieces:

- `strongs.Id.parse(text)` and `Id.parse_with(text, .Some(Language.Hebrew))` normalize a number,
  or fail with `InvalidNumber { input, problem }`. `id.to_str()` gives `H430`, `id.padded()` gives
  `H0430`.
- `strongs.Dictionary.load(dir)` reads the TSV files; `Dictionary.parse(hebrew_tsv, greek_tsv)`
  builds one from text you already hold, with no file access.
- `d.lookup(id)` returns `.Found(Entry)`, `.Unused(id)` (G2717 and G3203 to G3302) or
  `.Missing(id)`. `d.lookup_str(text, language)` parses and looks up in one call.
- `d.search(prefix, language, limit)` returns entries whose transliteration or Greek lemma starts
  with `prefix`, ignoring case, transliteration accents, and the `'` and `` ` `` marks for aleph
  and ayin.
- `Entry` has `id`, `lemma`, `transliteration`, `pronunciation`, `variants`, `derivation`,
  `definition`, `usage` (the King James renderings after Strong's ":--") and `refs`.

## Limits of v1

- **No Hebrew script.** The public-domain Hebrew source has transliterations only, in the
  e-text's ASCII scheme (`'elohiym`), so Hebrew entries have an empty `lemma`.
- **Strong's text only.** No Thayer, Brown-Driver-Briggs, Abbott-Smith or later expansions, and
  no word counts or verse lists.
- **Field splits follow the sources.** For Hebrew, the derivation is the text up to Strong's first
  semicolon. A few Greek entries keep their whole text in `derivation` because the source marks
  them up that way.
- **Search is prefix-only.** Greek lemmas match exactly apart from case, so `αγαπ` without accents
  does not find `ἀγάπη`; search the transliteration (`agap`) instead. There is no full-text
  search of definitions.
- **The data is read from disk.** Blood 0.0.24 has no way to embed files in a binary.

## Data source and license

The code is MIT licensed (see [LICENSE](LICENSE)). The data in [`data/`](data) is not: it is
Strong's public-domain text, and [`data/DATA-LICENSE.md`](data/DATA-LICENSE.md) records exactly
where it came from, how each license statement was verified, and what the conversion changed.

- Hebrew: the CrossWire SWORD module
  [StrongsHebrew](https://www.crosswire.org/ftpmirror/pub/sword/packages/rawzip/StrongsHebrew.zip)
  1.2, marked `DistributionLicense=Public Domain` ("Strong's Exhaustive Concordance by James
  Strong ... 1890 ... Public Domain -- Copy Freely").
- Greek: [`strongsgreek.xml`](https://github.com/morphgnt/strongs-dictionary-xml) 1.9 by Ulrik
  Sandborg-Petersen, released under the Creative Commons CC0 waiver; its prologue says "Public
  Domain -- Copy Freely".

`tools/convert.py` regenerates the TSV files from those downloads.

## Related

[Scholion Bible](https://scholionbible.com) is a free study Bible.

## Other Blood church libraries

- [blood-versification](https://github.com/coreyhaines31/blood-versification): a versification mapper that converts Bible references between numbering systems
- [blood-cross-references](https://github.com/coreyhaines31/blood-cross-references): looks up public-domain Treasury of Scripture Knowledge cross references for a verse
- [blood-lectionary](https://github.com/coreyhaines31/blood-lectionary): returns the appointed readings for a date from the 1871 revision of the 1662 Book of Common Prayer Table of Lessons, as references
- [blood-liturgical-calendar](https://github.com/coreyhaines31/blood-liturgical-calendar): computes Western church-year dates and seasons for a given year
