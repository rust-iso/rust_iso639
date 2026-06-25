# rust_iso/iso639

A rust crate providing ISO 639-1, ISO 639-2 and ISO 639-3 support.

## What is ISO 639

[ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) is a standardized nomenclature used to classify languages. Each language is assigned a two-letter (639-1) and three-letter (639-2 and 639-3) lowercase abbreviation, amended in later versions of the nomenclature.

This table lists all of:

[ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1): two-letter codes, one per language for [ISO 639 macrolanguage](https://en.wikipedia.org/wiki/ISO_639_macrolanguage)
And some of:

[ISO 639-2/T](https://en.wikipedia.org/wiki/ISO_639-2): three-letter codes, for the same languages as 639-1

[ISO 639-2/B](https://en.wikipedia.org/wiki/ISO_639-2): three-letter codes, mostly the same as 639-2/T, but with some codes derived from English names rather than native names of languages (in the following table, these differing codes are highlighted in boldface)

[ISO 639-3](https://en.wikipedia.org/wiki/ISO_639-3): three-letter codes, the same as 639-2/T for languages, but with distinct codes for each variety of an ISO 639 macrolanguage

> _-- [Wikipedia](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)_

## Installing

```sh
[dependencies]
rust_iso639 = "0.1.0"
```

### Optional features

- `serde` — derive-free `Serialize`/`Deserialize` for `LanguageCode`. A value
  serializes to its canonical code string (preferring 639-3, then 639-2/T,
  639-2/B, 639-1) and deserializes case-insensitively via the `from_code_*`
  lookups. Enable with `cargo add rust_iso639 -F serde`.

### WebAssembly

By default the crate exposes a plain Rust struct (with public fields) even on
`wasm32`, so it can be used as a normal dependency in WebAssembly projects. To
build the JavaScript/npm bindings (`#[wasm_bindgen]` getters), run:

```sh
scripts/build-wasm.sh   # sets RUSTFLAGS="--cfg direct_wasm" and runs wasm-pack
```

## License

rust-iso/rust_iso639 is licensed under the Apache-2.0 license.

## Using

See [using](https://crates.io/crates/rust_iso639) section of the documentation.

Quick guide:

```rust
let lang = rust_iso639::from_code_1("zh");
let lang = rust_iso639::from_code_2t("zho");
let lang = rust_iso639::from_code_2b("chi");
let lang = rust_iso639::from_code_3("zho");

println!("{:?}", rust_iso639::ALL);
println!("{:?}", rust_iso639::ALL_1);
println!("{:?}", rust_iso639::ALL_2T);
println!("{:?}", rust_iso639::ALL_2B);
println!("{:?}", rust_iso639::ALL_3);

println!("{:?}", rust_iso639::ALL_MAP);
println!("{:?}", rust_iso639::ALL_1_MAP);
println!("{:?}", rust_iso639::ALL_2T_MAP);
println!("{:?}", rust_iso639::ALL_2B_MAP);
println!("{:?}", rust_iso639::ALL_3_MAP);

```

Data sample:

```rust
pub struct LanguageCode {
    ///ISO Language Name
    pub name: &'static str,
    ///639-1
    pub code: &'static str,
    ///639-2/T
    pub code_2t: &'static str,
    ///639-2/B
    pub code_2b: &'static str,
    //639-3 Macrolanguage
    pub code_3: &'static str,

    pub individual_languages: &'static [IndividualLanguages],
}

#[derive(Debug, Copy, Clone)]
pub struct IndividualLanguages {
    ///Name
    pub name: &'static str,
    ///Code
    pub code: &'static str,
}
```

## Source(s)

- https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
- https://en.wikipedia.org/wiki/ISO_639_macrolanguage
- https://www.rfc-editor.org/rfc/bcp/bcp47.txt
- http://www.iana.org/assignments/language-subtag-registry/language-subtag-registry
- https://www.alchemysoftware.com/livedocs/ezscript/Topics/Catalyst/Language.htm
- https://www.zhihu.com/question/21980689
- https://en.wikipedia.org/wiki/Language_code
- https://iso639-3.sil.org/code_tables/download_tables
