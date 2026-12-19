# rattle-hyphenation

`rattle-hyphenation` is a word hyphenation library for [Rattle](https://github.com/anthropics/rattle). It finds possible breaks in a word and picks one that fits the space left on a line.

The library ships with [seven dictionaries for six languages](#working-with-multiple-languages), including separate US and British English patterns. Its API draws on [Pyphen](https://doc.courtbouillon.org/pyphen/stable/api_reference.html). Hyphenation works offline without Python.

> [!NOTE]
> **Experimental.** The library has not yet been compiled or tested with Rattle. The examples below show expected results.

## Quick start

Save this example as `src/main.rt` in a [Rattle project that depends on `rattle-hyphenation`](#add-rattle-hyphenation-to-a-rattle-project). The examples use [Rattle's Rust dialect](https://github.com/anthropics/rattle/blob/main/rattle/tests/dialect/README.md).

```rust
#![dialect(Rust)]

use hyphen::Hyphenator;

fn main() {
    let en = Hyphenator::new("en-US").unwrap();
    assert_eq!(en.positions("Hyphenation"), vec![2usize, 6]);
    assert_eq!(en.inserted("Hyphenation"), "Hy-phen-ation");

    // Seven characters fit on the line, including the hyphen.
    let (head, tail) = en.wrap("Hyphenation", 7).unwrap();
    println!("{head}\n{tail}");
}
```

Expected output

```text
Hyphen-
ation
```

Each call to `Hyphenator::new(tag)` parses the selected dictionary into a prefix tree. Reuse the same instance across words. For multilingual text, a `Catalog` caches dictionaries as you need them.

## Add rattle-hyphenation to a Rattle project

Start with a working Rattle and Bazel setup. Place a checkout of this repository in `vendor/rattle-hyphenation` under your project's root. Keep the existing Rattle configuration and add the following to your root `MODULE.bazel`.

```starlark
bazel_dep(name = "rattle-hyphenation")
local_path_override(
    module_name = "rattle-hyphenation",
    path = "vendor/rattle-hyphenation",
)
```

Add `@rattle-hyphenation//:hyphen` to the dependencies of your `rattle_binary` or `rattle_library` target. A minimal `BUILD.bazel` for the quick start looks like this.

```starlark
load("@rattle//bazel:rules.bzl", "rattle_binary")

rattle_binary(
    name = "app",
    deps = [
        "@rattle//library/std",
        "@rattle-hyphenation//:hyphen",
    ],
)
```

Run `bazel run //:app` from your project's root. To work on the library itself, see [Build and test](#build-and-test).

## Word API

| Method | Result |
| --- | --- |
| `h.positions(word)` | A `Vec<usize>` of break positions in ascending order. Position 3 means the break follows the third character. |
| `h.inserted(word)` | A string with a hyphen at each break. |
| `h.inserted_with(word, marker)` | Uses your marker, such as `"\u{ad}"` for a soft hyphen. |
| `h.iterate(word)` | An iterator of `(String, String)` pairs, from the rightmost break to the leftmost, without an added marker. |
| `h.wrap(word, width)` | The first split in that order whose first part fits with a trailing hyphen, or `None` if no split fits. |
| `h.wrap_with(word, width, marker)` | Counts the full marker toward the width and appends it to the first part. |
| `h.with_minima(left, right)` | Consumes the hyphenator and returns it with new minimum lengths on either side of a break. Both default to 2. |

Positions, widths and minimum lengths count Unicode scalar values. A combining mark counts separately. For proportional fonts, use `iterate` and measure each candidate with your text renderer. The library matches words in lowercase, preserves the original case and skips Unicode normalization.

## Working with multiple languages

`hyphen::LANGUAGES` lists the bundled dictionaries. Each file is embedded at build time. A `Catalog` parses a dictionary on first use and shares it across tags that resolve to the same entry.

| Language | Example tag | Dictionary | Example result |
| --- | --- | --- | --- |
| English (US) | `en`, `en-US` | [`en_US`](src/dictionaries/hyph_en_US.dic) | com-put-er |
| English (UK) | `en-GB` | [`en_GB`](src/dictionaries/hyph_en_GB.dic) | com-puter |
| French | `fr` | [`fr_FR`](src/dictionaries/hyph_fr_FR.dic) | bi-blio-thèque |
| German | `de` | [`de_DE`](src/dictionaries/hyph_de_DE.dic) | Wör-ter-buch |
| Italian | `it` | [`it_IT`](src/dictionaries/hyph_it_IT.dic) | pro-gram-ma-zio-ne |
| Russian | `ru` | [`ru_RU`](src/dictionaries/hyph_ru_RU.dic) | биб-лио-те-ка |
| Spanish | `es` | [`es_ES`](src/dictionaries/hyph_es_ES.dic) | pro-gra-ma-ción |

```rust
#![dialect(Rust)]

use hyphen::{Catalog, Hyphenator};

fn main() {
    let mut catalog = Catalog::new();
    assert_eq!(catalog.get("en").unwrap().inserted("computer"), "com-put-er");
    assert_eq!(catalog.get("en-GB").unwrap().inserted("computer"), "com-puter");

    // A one-word Dutch dictionary for this catalog only.
    let nl = Hyphenator::from_dic("UTF-8\n.let1ter1gre1pen.").unwrap();
    catalog.register("nl", nl).unwrap();
    let dutch = catalog.get("nl-NL").unwrap();
    assert_eq!(dutch.inserted("lettergrepen"), "let-ter-gre-pen");
}
```

Lookup ignores case and treats `-` and `_` alike. It tries the full tag first, then drops one component at a time from the right. For example, `en-GB-variant` resolves to `en_GB`, while `en-CA` falls back to `en` and selects `en_US`.

- `hyphen::language_fallback(tag)` returns the canonical bundled code or `None`.
- `catalog.register(tag, h)` adds or replaces a dictionary in that catalog. At each lookup step, a registration takes precedence over a bundled match. Register a full tag for a regional override or a short code for a language default.
- `catalog.get(tag)` takes `&mut self` and returns a borrowed `&Hyphenator` on success. Finish using that reference before looking up another language in the same catalog.

## Custom dictionaries

Use `Hyphenator::from_file(path)` to read a UTF-8 `.dic` file or `Hyphenator::from_dic(text)` to parse a string. You can use the result directly or register it in a catalog.

Start the file with `UTF-8`, then write one lowercase pattern per line. This one-word dictionary marks all three breaks in `let-ter-gre-pen`.

```text
UTF-8
.let1ter1gre1pen.
```

Dots anchor a pattern to word boundaries. When several patterns match, the highest digit at each position wins. Odd values allow a break and even values block it.

- Blank lines and lines starting with `%` or `#` are ignored. The parser accepts `^^hh` hexadecimal escapes.
- [Hunspell spelling changes](https://github.com/hunspell/hyphen/blob/master/README.nonstandard) can replace letters at a break. For example, `.as1sz/sz=sz,2,3` replaces three letters starting at the second letter, turning `asszony` into `asz-szony`. The short form `f1f/ff=f` replaces the entire match, excluding boundary dots.
- A replacement span must contain exactly one odd-weight position, counting both edges. Other breaks outside the span stay unchanged. For overlapping replacements, `inserted` keeps the leftmost one.
- Dictionary minimum-length directives are ignored. Set limits with `with_minima`. Word edges are always excluded, even when both minima are zero.
- Only UTF-8 dictionaries with a single pattern level are supported. The parser rejects `NEXTLEVEL`.

All three `Hyphenator` constructors return `Result<Hyphenator, Error>`. The [error variants](src/lib.rt) are `UnknownLanguage`, `Io`, `UnsupportedEncoding`, `EmptyDictionary` and `InvalidPattern(line)`. Line numbers start at 1 and include the encoding header.

## Build and test

The reference toolchain is [Rattle at 3237c14](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle) with [Bazel 9.3.1](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/.bazelversion) on x86-64 Linux with AVX2. Follow the [upstream setup guide](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md#getting-started) to prepare Rattle first.

Place the prepared `anthropics/rattle` checkout at `source/` so that `source/rattle/MODULE.bazel` exists. If you keep it elsewhere, adjust the paths in [MODULE.bazel](MODULE.bazel) and [.bazelrc](.bazelrc). From the repository root, run these commands.

```sh
bazel build //:hyphen
bazel test //:hyphen_test
bazel run //examples:demo
```

The [tests](src/tests.rt) cover locale fallback, cache overrides, Unicode positions, pattern priority and spelling changes. The [demo](examples/src/main.rt) should print the following output.

```text
биб-лио-те-ка
библио-
тека
Hyphen | ation
Hy | phenation
```

## License and dictionary sources

The library's source code is licensed under the [MIT License](LICENSE). The third-party dictionaries retain their own notices and terms.

- The US English and Russian dictionaries come unchanged from LibreOffice. See the [English source](https://github.com/LibreOffice/dictionaries/blob/master/en/hyph_en_US.dic) and [notice](src/dictionaries/README_hyph_en_US.txt), and the [Russian source](https://github.com/LibreOffice/dictionaries/blob/master/ru_RU/hyph_ru_RU.dic) and [notice](src/dictionaries/README_ru_RU.txt).
- British English, French, German, Italian and Spanish patterns come from [tex-hyphen at 5684c0f](https://github.com/hyphenation/tex-hyphen/tree/5684c0f51c0b81133db2efbe60a408b4155a3ff5/hyph-utf8/tex/generic/hyph-utf8/patterns/tex). Each dictionary header includes the upstream file link, copyright and MIT or MIT/X11 terms. The conversion writes one pattern per line and encodes the eight British English exceptions as whole-word patterns with weights 8 and 9.
