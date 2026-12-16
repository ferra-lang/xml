# Ferra XML

A small XML writer and reader for [Ferra](https://github.com/ferra-lang/ferra).

Ferra XML handles a well-formed subset: elements, attributes, text, and the predefined entities. It reads values straight from a document string, without building a tree.

## Features

- Text escaping, and unescaping of `&amp;`, `&lt;`, `&gt;`, `&quot;`, and `&apos;`.
- Element writing with escaped text.
- Root element name lookup, skipping a leading `<?xml ...?>` declaration.
- Text and attribute lookup by name.
- No external dependencies.

## Install

```sh
ferra add xml
```

Packages are published through the [Ferra registry](https://github.com/ferra-lang/registry).

## Quick start

```ferra
fn main() {
    println!("{}", xml::element("p", "hello & bye"));
    // <p>hello &amp; bye</p>
}
```

Reading values:

```ferra
let doc = "<root><name>ferra</name></root>";
let root = xml::root_name(doc);       // "root"
let name = xml::text_of(doc, "name"); // "ferra"
let href = xml::attr_of("<a href=\"x&amp;y\">t</a>", "href"); // "x&y"
```

## API overview

| Function | Description |
| --- | --- |
| `element(name, text) -> String` | `<name>text</name>` with escaped text |
| `escape(s) -> String` | Escape `&`, `<`, `>`, `"` |
| `unescape(s) -> String` | Decode predefined entities |
| `root_name(doc) -> String` | Name of the root element |
| `text_of(doc, name) -> String` | Unescaped direct text of the first matching element, or `""` |
| `attr_of(doc, name) -> String` | Unescaped value of the first `name="..."` in the document, or `""` |

## Build and test

```sh
ferra build
ferra test
```

Run the example:

```sh
cd examples/demo
ferra run
```

## Current scope

- No namespaces, DTD, CDATA, comment processing, or tree DOM.
- `text_of` returns the direct text of the first matching element only, and matches on a name prefix.
- `attr_of` searches the whole document rather than a specific element, and reads only double-quoted values.
- `escape` does not escape `'`.
- No validation: malformed input is not reported as an error.
- `element` writes text-only elements without attributes.

## License

See [LICENSE](LICENSE).
