# Travertine

A YAML 1.2.2 parser and emitter for Cave. `parse` reads a whole YAML stream
(every document of it) into one arena of nodes, resolving plain scalars by
the YAML 1.2 core schema, and reports the kind, line, column and byte offset
of the first fault in libyaml's words. The nodes can be read by id, key or
dotted path, compared, converted to JSON, built and changed, and written back
as YAML that reads back equal.

**`yes`, `no`, `on`, `off`, `y` and `n` are strings.** Travertine follows
YAML 1.2, where only `true` and `false` (in any of the cases `true`, `True`,
`TRUE`) are booleans. Under YAML 1.1 (PyYAML, Go's `yaml.v2`, older Ruby)
`on: push` has the key `true` and `country: no` is false; here they are the
strings `"on"` and `"no"`. Likewise `0777` is the decimal integer 777 (octal
is `0o777`), `1_000` and `12:30` are strings, and `2024-01-01` is a string
(there is no timestamp type). The emitter quotes all of these when it writes
them, so its output means the same to a YAML 1.1 reader.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:travertine=../travertine/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`travertine::parse`). Import a
type only to write its name, such as `use travertine::Document` for a
function parameter or `use travertine::Schema` to build a variant. `match`
arms on a `Kind` or an `ErrorKind` need no import.

Travertine uses only `std`. It was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Reading a document

A `Document` holds every node in an arena and names them by `i32` ids. The
root of the first document is id 0. Functions that look something up return
-1 when it is not there, and every reader accepts -1 (`kind` says `Missing`),
so lookups chain without checks. The `*_or` readers take a dotted path and a
default, like Slate's and Jasper's.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("name: CI\non:\n  push:\n    branches: [main]\njobs:\n  test:\n    runs-on: ubuntu-latest\n    timeout-minutes: 30\n    steps:\n      - uses: actions/checkout@v4\n      - run: make test\n")
    match travertine::parse(&text) {
        Ok(doc) => {
            // Dotted paths from the root, with a default for anything missing.
            print(travertine::i64_or(&doc, 0, "jobs.test.timeout-minutes", 60))   // 30
            print(travertine::bool_or(&doc, 0, "jobs.test.continue-on-error", false)) // false

            var runner: bytes = seq_new()
            let found = travertine::string_or(&doc, 0, "jobs.test.runs-on", "?", &mut runner)
            print(&runner)                                                      // ubuntu-latest

            // A number in a path indexes a sequence.
            var step: bytes = seq_new()
            let ok = travertine::string_copy(&doc, travertine::get_path(&doc, "jobs.test.steps.1.run"), &mut step)
            print(&step)                                                        // make test

            // `on` is a string key in YAML 1.2, not the boolean true.
            print(travertine::get(&doc, 0, "on") >= 0)                          // true

            // Or step by step: ids, kinds and typed reads.
            let steps = travertine::get_path(&doc, "jobs.test.steps")
            match travertine::kind(&doc, steps) {
                Array => { print(travertine::array_len(&doc, steps)) }          // 2
                _ => { print("not a sequence") }
            }
            print(travertine::get(&doc, 0, "missing"))                          // -1
            return 0
        }
        Err(e) => {
            var msg: bytes = seq_new()
            travertine::append_error(&mut msg, e)
            print(&msg)
            return 1
        }
    }
}
```

`get` matches a key by its text, whatever its style or type: `get(doc, m,
"1")` finds `1: x` as well as `"1": x`, and `get(doc, m, "")` finds an empty
or `null` key. For a collection key (`? [a, b]`) use `find_key` with a node
to compare against, or walk the pairs with `map_key_at` and `map_value_at`.
A path segment that is a number indexes a sequence; a path cannot name a key
that contains `.` (use `get`).

### Multi-document streams

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("kind: Namespace\nmetadata: {name: shop}\n---\nkind: Deployment\nmetadata:\n  name: cart\nspec:\n  replicas: 3\n...\n")
    match travertine::parse(&text) {
        Ok(doc) => {
            for i in 0..travertine::document_count(&doc) {
                let root = travertine::document_root(&doc, i)
                var line: bytes = seq_new()
                let k = travertine::string_copy(&doc, travertine::get(&doc, root, "kind"), &mut line)
                std::append_str(&mut line, " ")
                let n = travertine::string_copy(&doc, travertine::get_path_from(&doc, root, "metadata.name"), &mut line)
                std::append_str(&mut line, " replicas=")
                std::append_i64_decimal(&mut line, travertine::i64_or(&doc, root, "spec.replicas", 1))
                print(&line)            // Namespace shop replicas=1, then Deployment cart replicas=3
            }
            // Every document as JSON.
            var json: bytes = seq_new()
            match travertine::to_json(&doc, travertine::document_root(&doc, 1), &mut json) {
                Ok(x) => { print(&json) }   // {"kind":"Deployment","metadata":{"name":"cart"},"spec":{"replicas":3}}
                Err(e) => { return 1 }
            }
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

An empty stream has no documents (`document_count` is 0, and
`document_root(doc, 0)` is -1). `--- ` with nothing after it is a document
whose root is null.

### Anchors, aliases and merge keys

An alias is not a copy: it is the id of the anchored node. A document is a
directed acyclic graph, so `&a [*b, *b, ...]` nested ten deep (a "billion
laughs") costs a few hundred bytes, not gigabytes. The walks that expand
aliases (`to_json`, `to_json_pretty`, `equal`, `expanded_size`) stop with
`BudgetExceeded` after `walk_budget()` node visits; `expanded_size` with a
smaller budget is a cheap check before converting an untrusted document. An
alias to a node that contains it (`&a [*a]`) is the error `RecursiveAlias`,
so no walk can loop.

Merge keys (`<<: *base`, or `<<: [*a, *b]`) are not part of YAML 1.2. They
are off by default, leaving `<<` an ordinary string key; turn them on with
`merge_keys`:

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("base: &base {retries: 3, timeout: 10}\nfast:\n  <<: *base\n  timeout: 1\nsame: *base\n")
    match travertine::parse(&text) {
        Ok(doc) => {
            // An alias is the anchored node itself: the same id.
            print(travertine::get(&doc, 0, "same") == travertine::get(&doc, 0, "base"))   // true
            // Merge keys are off by default: `<<` is an ordinary key.
            print(travertine::map_len(&doc, travertine::get(&doc, 0, "fast")))           // 2
        }
        Err(e) => { return 1 }
    }
    var o = travertine::parse_options()
    o.merge_keys = true
    match travertine::parse_with(&text, &o) {
        Ok(doc) => {
            print(travertine::i64_or(&doc, 0, "fast.retries", 0))    // 3
            print(travertine::i64_or(&doc, 0, "fast.timeout", 0))    // 1: explicit keys win
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

With merge keys on, a mapping's own keys win over merged ones, earlier
merged mappings win over later ones, and the merged pairs come after the
mapping's own pairs. A `<<` whose value is not a mapping or a sequence of
mappings is the error `InvalidMerge`.

### Errors

`parse` returns the first fault as a `ParseError`: its `kind`, its 1-based
`line` and `column` (counted in bytes) and its 0-based byte `offset`.
`append_error` writes the message libyaml would give, with the context it
was found in:

```cave
fn report(text: &str) {
    let b = std::bytes_from_str(text)
    match travertine::parse(&b) {
        Ok(doc) => { print("ok") }
        Err(e) => {
            match e.kind {
                DuplicateKey => { print("a key is repeated") }
                ExpectedFlowSequenceEnd => { print("a flow sequence is not closed") }
                _ => { print(&travertine::error_kind_name(e.kind)) }
            }
            var msg: bytes = seq_new()
            std::append_str(&mut msg, "  ")
            std::append_i64_decimal(&mut msg, e.line as i64)
            std::append_str(&mut msg, ":")
            std::append_i64_decimal(&mut msg, e.column as i64)
            std::append_str(&mut msg, " (byte ")
            std::append_i64_decimal(&mut msg, e.offset as i64)
            std::append_str(&mut msg, ") ")
            travertine::append_error(&mut msg, e)
            print(&msg)
        }
    }
}

fn main() -> i32 {
    report("server:\n  host: example.com\n  host: example.org\n")
    report("ports: [80, 443\n")
    report("server:\n  host: example.com\n  ports: [80, 443\n  tls: true\n")
    report("a: b\n\tc: d\n")
    return 0
}
```

prints

```
a key is repeated
  3:3 (byte 30) line 3, column 3: found duplicate key (while composing a mapping at line 2, column 3)
a flow sequence is not closed
  2:1 (byte 16) line 2, column 1: did not find expected ',' or ']' (while parsing a flow sequence at line 1, column 8)
InvalidIndentation
  4:3 (byte 48) line 4, column 3: found a line inside a flow collection that is not indented enough (is a closing bracket missing?) (while parsing a flow sequence at line 3, column 10)
TabIndentation
  2:1 (byte 5) line 2, column 1: found a tab character that violates indentation (while scanning a plain scalar at line 1, column 4)
```

Duplicate keys are an error by default (YAML requires keys to be unique;
two keys are the same when they are equal values, so `0x10` and `16`
collide, as do `a` and `"a"`). Set `duplicate_keys` to `Duplicates::KeepAll`
to keep every pair; `get` then finds the first. Only scalar keys are checked.

The other options are limits: `max_input_len` (default 64 MiB, `TooLarge`),
`max_depth` (default 128 nested collections, at most `hard_max_depth()`,
1000; `TooDeep`) and `max_nodes` (default 16777216; `TooManyNodes`). No
input makes `parse` trap or recurse without bound; see the Tests section.

### Schemas and tags

```cave
use travertine::Schema

fn show(text: &str, o: &travertine::ParseOptions) {
    let b = std::bytes_from_str(text)
    match travertine::parse_with(&b, o) {
        Ok(doc) => {
            var out: bytes = seq_new()
            match travertine::to_json(&doc, 0, &mut out) {
                Ok(x) => { print(&out) }
                Err(e) => { }
            }
        }
        Err(e) => { print("error") }
    }
}

fn main() -> i32 {
    let t = "[yes, on, ~, 0o17, 0x1F, 1_000, .inf, 1e3, !!str 12, ! 12]"
    var o = travertine::parse_options()
    show(&t, &o)        // ["yes","on",null,15,31,"1_000",".inf",1e3,"12","12"]
    o.schema = Schema::Json
    show(&t, &o)        // ["yes","on","~","0o17","0x1F","1_000",".inf",1e3,"12","12"]
    o.schema = Schema::Failsafe
    show(&t, &o)        // ["yes","on","~","0o17","0x1F","1_000",".inf","1e3","12","12"]

    // Tags: core tags check their values, custom tags are kept.
    let doc_text = std::bytes_from_str("logo: !!binary aGVsbG8=\npoint: !xy {x: 1, y: 2}\n")
    match travertine::parse(&doc_text) {
        Ok(doc) => {
            var raw: bytes = seq_new()
            let ok = travertine::binary_decode(&doc, travertine::get(&doc, 0, "logo"), &mut raw)
            print(&raw)                                                      // hello
            var tag: bytes = seq_new()
            let t2 = travertine::tag_copy(&doc, travertine::get(&doc, 0, "point"), &mut tag)
            print(&tag)                                                      // !xy
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

The core schema resolves `null`, `Null`, `NULL`, `~` and empty values to
null; `true`/`false` (three cases) to booleans; decimal, `0o` octal and `0x`
hex integers; and decimal floats with `.inf`, `-.inf` and `.nan` in three
cases. An integer outside the `i64` range is still an `Integer` (`as_i64`
gives `None`; `scalar_text` and `to_json` keep its digits). The JSON schema
accepts only JSON's spellings, and the failsafe schema makes every scalar a
string. Quoted and block scalars are always strings.

Explicit tags: `!!str`, `!!int`, `!!float`, `!!bool`, `!!null`, `!!seq` and
`!!map` convert or check the value (`!!int 1.5` is `TagMismatch`; `!!float
1` is the float 1.0; `!!str 12` is a string). `!!binary` must hold base64;
the node stays a string and `binary_decode` gives the bytes. `!` makes a
plain scalar a string. Any other tag (`!point`, `!!set`, `!!timestamp`,
`tag:example.com,2024:x`) is kept, readable with `tag_copy` and `has_tag`,
written back by the emitter, and does not change the value: a scalar with a
custom tag is a string, and a collection stays a collection. `%TAG`
directives are expanded, so `tag_copy` always gives the full tag.

### Building and emitting

```cave
fn main() -> i32 {
    var doc = travertine::new_document()
    let ok = travertine::set_map(&mut doc, 0)
    let name = travertine::map_set_str(&mut doc, 0, "name", "demo")
    let version = travertine::map_set_str(&mut doc, 0, "version", "1.10")
    let defaults = travertine::map_set_map(&mut doc, 0, "defaults")
    let r = travertine::map_set_i64(&mut doc, defaults, "retries", 3)
    let debug = travertine::map_set_str(&mut doc, defaults, "debug", "off")
    let hosts = travertine::map_set_array(&mut doc, 0, "hosts")
    for i in 0..2 {
        let h = travertine::array_push_map(&mut doc, hosts)
        var addr: bytes = seq_new()
        std::append_str(&mut addr, "10.0.0.")
        std::append_i64_decimal(&mut addr, (i + 1) as i64)
        let a = travertine::map_set_null(&mut doc, h, "addr")
        let s = travertine::set_string(&mut doc, a, &addr)
        let d = travertine::map_set_node(&mut doc, h, "settings", defaults)    // shared, not copied
    }
    let motd = travertine::map_set_str(&mut doc, 0, "motd", "Welcome!\nBe nice.\n")

    var out: bytes = seq_new()
    match travertine::emit(&doc, &mut out) {
        Ok(x) => { }
        Err(e) => { return 1 }
    }
    let w = fs::write_all(1, &out)

    // What was written reads back as an equal document.
    match travertine::parse(&out) {
        Ok(again) => { print(travertine::equal_documents(&doc, &again)) }     // true
        Err(e) => { return 1 }
    }
    return 0
}
```

prints

```yaml
name: demo
version: '1.10'
defaults: &id001
  retries: 3
  debug: 'off'
hosts:
  - addr: '10.0.0.1'
    settings: *id001
  - addr: '10.0.0.2'
    settings: *id001
motd: |
  Welcome!
  Be nice.
true
```

`new_document` makes a stream with one null root (id 0); the `set_*`
functions change a node in place, `map_set_*` set a key (replacing an
existing value) and `array_push_*` append, each returning the new node's id.
`map_set_node` and `array_push_node` add an existing node a second time
instead of copying it, refusing a cycle; the emitter then writes it once
with an anchor and refers to it with aliases. Parsed documents can be
changed the same way.

`emit` writes block style with two-space indentation, `---` between
documents, and these rules for scalars:

- A string is written plain only when it reads back as the same string
  under the core and JSON schemas and under YAML 1.1. Otherwise it is
  single-quoted, or double-quoted with escapes when it holds control
  characters, a line break with `literal_strings` off, or other characters
  YAML cannot write literally.
- A multi-line string is a literal block (`|`, with `-` or `+` chomping and
  an indentation indicator when it starts with a space).
- Integers, floats, booleans and null are written in a canonical form:
  `16` for `0x10`, `true` for `True`, `null` for `~` or an empty value,
  `.inf` and `.nan`. A parsed float keeps its spelling when it is already
  canonical (`1e3`), and big integers keep their digits.
- A collection reached more than once gets an anchor (its source name when
  it had one and no other node uses it, otherwise `id001`, `id002`, ...).
  An anchored scalar is written with its anchor; other repeated scalars are
  written again. Custom tags are written back (`!point`, `!!set`, or
  `!<...>` verbatim).
- Comments, source styles, key order quirks such as flow style for small
  collections, and `%` directives are not reproduced.

`emit_with` takes an `EmitOptions`; `emit_node` writes one node as a
document of its own:

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("a: [1, 2]\nb: {c: \"x y\"}\n")
    match travertine::parse(&text) {
        Ok(doc) => {
            var o = travertine::emit_options()
            o.flow = true
            var out: bytes = seq_new()
            match travertine::emit_with(&doc, &o, &mut out) {
                Ok(x) => { let w = fs::write_all(1, &out) }      // {a: [1, 2], b: {c: x y}}
                Err(e) => { return 1 }
            }
            o.flow = false
            o.indent = 4
            o.indent_sequences = false
            o.explicit_start = true
            var out2: bytes = seq_new()
            match travertine::emit_with(&doc, &o, &mut out2) {
                Ok(x) => { let w = fs::write_all(1, &out2) }
                Err(e) => { return 1 }
            }
            return 0
        }
        Err(e) => { return 1 }
    }
}
```

prints

```yaml
{a: [1, 2], b: {c: x y}}
---
a:
- 1
- 2
b:
    c: x y
```

## API

Types: `Document`, `Node` (internal), `Kind` (`Missing`, `Null`, `Bool`,
`Integer`, `Float`, `String`, `Array`, `Map`), `Style` (`Any`, `Plain`,
`SingleQuoted`, `DoubleQuoted`, `Literal`, `Folded`, `Block`, `Flow`),
`Schema` (`Core`, `Json`, `Failsafe`), `Duplicates` (`Reject`, `KeepAll`),
`ParseOptions` (`schema`, `merge_keys`, `duplicate_keys`, `max_depth`,
`max_nodes`, `max_input_len`), `ParseError` (`kind`, `line`, `column`,
`offset`, and `problem`, `context`, `context_line`, `context_column` for
`append_error`), `ErrorKind`, `EmitOptions` (`indent`, `flow`,
`indent_sequences`, `explicit_start`, `literal_strings`) and `WalkError`
(`MissingNode`, `TooDeep`, `BudgetExceeded`).

### Parsing

| Function | What it does |
|---|---|
| `parse(input: &[u8]) -> Result<Document, ParseError>` | Parses a stream with the default options |
| `parse_with(input: &[u8], options: &ParseOptions) -> Result<Document, ParseError>` | Parses with a schema, merge keys, duplicate keys and limits |
| `parse_options() -> ParseOptions` | The defaults: core schema, no merge keys, duplicates rejected |
| `append_error(out: &mut bytes, e: ParseError)` | Appends `line L, column C: problem (context at line L, column C)` |
| `error_kind_name(kind: ErrorKind) -> str` | The variant's name, such as `"MissingColon"` |
| `append_events(input: &[u8], out: &mut bytes) -> Result<bool, ParseError>` | Writes the event stream in yaml-test-suite notation |
| `max_depth() -> i32`, `hard_max_depth() -> i32`, `max_input_len() -> i32`, `max_nodes() -> i32`, `walk_budget() -> i64` | The default limits: 128, 1000, 64 MiB, 16777216, 10000000 |

### Reading

| Function | What it does |
|---|---|
| `document_count(doc: &Document) -> i32` | The number of documents |
| `document_root(doc: &Document, i: i32) -> i32` | The root of document `i`, or -1 |
| `node_count(doc: &Document) -> i32` | Nodes in the arena (shared nodes count once) |
| `kind(doc: &Document, id: i32) -> Kind` | The node's type; `Missing` for no node |
| `style(doc: &Document, id: i32) -> Style` | How the node was written |
| `node_line(doc: &Document, id: i32) -> i32`, `node_column(...)` | Where the node starts (1-based; 0 for built nodes) |
| `is_null(doc: &Document, id: i32) -> bool` | Whether the node is null |
| `as_bool(doc: &Document, id: i32) -> Option<bool>` | A `Bool`'s value |
| `as_i64(doc: &Document, id: i32) -> Option<i64>` | An `Integer`'s value if it fits |
| `as_f64(doc: &Document, id: i32) -> Option<f64>` | A `Float`'s or `Integer`'s value |
| `string_len(doc: &Document, id: i32) -> i32` | A `String`'s length in bytes, or -1 |
| `string_copy(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends a `String`'s value |
| `string_eq(doc: &Document, id: i32, text: &str) -> bool` | Whether the node is that string |
| `scalar_text(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends any scalar's text as written (`0x1F`, `~`) |
| `binary_decode(doc: &Document, id: i32, out: &mut bytes) -> bool` | Decodes a base64 (`!!binary`) string |
| `tag_copy(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends the explicit tag in full form |
| `has_tag(doc: &Document, id: i32, tag: &str) -> bool` | Whether the node has that tag (`!!binary` shorthand allowed) |
| `anchor_copy(doc: &Document, id: i32, out: &mut bytes) -> bool` | Appends the node's anchor name |
| `array_len(doc: &Document, id: i32) -> i32` | Items of an `Array`, or -1 |
| `array_at(doc: &Document, id: i32, i: i32) -> i32` | Item `i`, or -1 |
| `map_len(doc: &Document, id: i32) -> i32` | Pairs of a `Map`, or -1 |
| `map_key_at(doc: &Document, id: i32, i: i32) -> i32` | The key of pair `i`, or -1 |
| `map_value_at(doc: &Document, id: i32, i: i32) -> i32` | The value of pair `i`, or -1 |
| `get(doc: &Document, map: i32, key: &str) -> i32` | The value of the first scalar key written `key` |
| `get_bytes(doc: &Document, map: i32, key: &[u8]) -> i32` | `get` with a byte key |
| `find_key(doc: &Document, map: i32, key_doc: &Document, key: i32) -> i32` | The value whose key `equal`s a node (collection keys) |
| `get_path(doc: &Document, path: &str) -> i32` | Follows `a.b.0.c` from the first root |
| `get_path_from(doc: &Document, from: i32, path: &str) -> i32` | Follows a path from any node |
| `i64_or`, `f64_or`, `bool_or` `(doc: &Document, from: i32, path: &str, default) -> T` | The typed value at a path, or `default` |
| `string_or(doc: &Document, from: i32, path: &str, default: &str, out: &mut bytes) -> bool` | Appends the string at a path, or `default` |
| `equal(a: &Document, ida: i32, b: &Document, idb: i32) -> bool` | Value equality (numbers by value, mappings in any order) |
| `equal_documents(a: &Document, b: &Document) -> bool` | Every document `equal` |
| `expanded_size(doc: &Document, id: i32, budget: i64) -> Result<i64, WalkError>` | The node count with aliases expanded, within a budget |

### Building and changing

| Function | What it does |
|---|---|
| `new_document() -> Document` | One document with a null root, id 0 |
| `add_document(doc: &mut Document) -> i32` | Appends a document with a null root; returns the root |
| `set_null`, `set_array`, `set_map` `(doc: &mut Document, id: i32) -> bool` | Changes a node in place |
| `set_bool`, `set_i64`, `set_f64`, `set_str` `(doc: &mut Document, id: i32, value) -> bool` | Changes a node to a scalar in place |
| `set_string(doc: &mut Document, id: i32, value: &[u8]) -> bool` | Sets a string from bytes (must be UTF-8) |
| `map_set_null`, `map_set_array`, `map_set_map` `(doc: &mut Document, map: i32, key: &str) -> i32` | Sets a key to a new node; returns its id |
| `map_set_bool`, `map_set_i64`, `map_set_f64`, `map_set_str` `(doc: &mut Document, map: i32, key: &str, value) -> i32` | Sets a key to a scalar |
| `map_set_node(doc: &mut Document, map: i32, key: &str, node: i32) -> i32` | Sets a key to an existing node, shared |
| `map_remove(doc: &mut Document, map: i32, key: &str) -> bool` | Removes the first pair with that key |
| `array_push_null`, `array_push_array`, `array_push_map` `(doc: &mut Document, array: i32) -> i32` | Appends a new node; returns its id |
| `array_push_bool`, `array_push_i64`, `array_push_f64`, `array_push_str` `(doc: &mut Document, array: i32, value) -> i32` | Appends a scalar |
| `array_push_node(doc: &mut Document, array: i32, node: i32) -> i32` | Appends an existing node, shared |
| `array_remove(doc: &mut Document, array: i32, i: i32) -> bool` | Removes item `i` |
| `set_tag(doc: &mut Document, id: i32, tag: &str) -> bool` | Sets or (with `""`) removes a node's explicit tag |

### Writing

| Function | What it does |
|---|---|
| `emit(doc: &Document, out: &mut bytes) -> Result<bool, WalkError>` | The whole stream as block YAML |
| `emit_with(doc: &Document, options: &EmitOptions, out: &mut bytes) -> Result<bool, WalkError>` | The stream with options |
| `emit_node(doc: &Document, id: i32, options: &EmitOptions, out: &mut bytes) -> Result<bool, WalkError>` | One node as a document |
| `emit_options() -> EmitOptions` | Block style, indent 2, indented sequences, literal blocks |
| `to_json(doc: &Document, id: i32, out: &mut bytes) -> Result<bool, WalkError>` | Compact JSON, aliases expanded |
| `to_json_pretty(doc: &Document, id: i32, indent: i32, out: &mut bytes) -> Result<bool, WalkError>` | Indented JSON |

`to_json` writes `.inf`, `-.inf` and `.nan` as the strings `".inf"`,
`"-.inf"` and `".nan"`, a non-string key as the text of its JSON (`1: a`
gives `{"1":"a"}`, `[a, b]: c` gives `{"[\"a\",\"b\"]":"c"}`), and an
integer beyond `i64` with its digits.

### Error kinds

| Kind | Raised for |
|---|---|
| `TooLarge` | Input longer than `max_input_len` |
| `InvalidUtf8` | Bytes that are not UTF-8 (a UTF-16 or UTF-32 stream included) |
| `InvalidCharacter` | A control character YAML does not allow written as itself |
| `UnexpectedCharacter` | A character that cannot start a token (`` ` ``, `@`, `-` or `?` before a flow indicator), or content after `...` on its line |
| `TabIndentation` | A tab where indentation is required |
| `InvalidIndentation` | A line indented less than its context requires, in a block or a flow collection |
| `MappingValueNotAllowed` | A `:` where a value cannot start (`a: b: c`) |
| `BlockEntryNotAllowed` | A `- ` where a sequence entry cannot start |
| `MappingKeyNotAllowed` | A `? ` where a key cannot start |
| `MissingColon` | A scalar where only a key can be, with no `:` after it on its line |
| `UnterminatedString` | The stream ending inside a quoted scalar |
| `InvalidEscape` | An unknown escape or a bad `\x`, `\u`, `\U` value |
| `InvalidBlockScalar` | A bad block scalar header or under-indented leading lines |
| `InvalidComment` | A `#` not preceded by white space |
| `InvalidDirective` | A malformed `%YAML` or `%TAG`, or a directive after a document not closed by `...` |
| `DuplicateDirective` | Two `%YAML`, or two `%TAG` for one handle, in a document |
| `UnsupportedVersion` | `%YAML 2.0` and later (1.x is accepted and read as 1.2) |
| `InvalidAnchor` | An empty or malformed anchor or alias name, or one not followed by space |
| `InvalidTag` | A malformed tag |
| `UndefinedTagHandle` | A `!x!` handle without a `%TAG` |
| `UnexpectedDocumentMarker` | `---` or `...` at the start of a line inside a quoted scalar |
| `ExpectedDocumentStart` | Directives not followed by `---` |
| `ExpectedNodeContent` | A node missing where one is required (`[a, , b]`) |
| `ExpectedBlockEntry` | Content in a block sequence that is not an entry |
| `ExpectedKey` | Content in a block mapping that is not a key |
| `ExpectedFlowSequenceEnd` | A flow sequence missing a `,` or `]` |
| `ExpectedFlowMappingEnd` | A flow mapping missing a `,` or `}` |
| `UndefinedAlias` | `*a` before or without `&a` in the same document |
| `RecursiveAlias` | An alias inside the node it names |
| `DuplicateKey` | Two equal scalar keys in a mapping (unless `KeepAll`) |
| `TagMismatch` | A core tag on a value it cannot hold (`!!int x`, `!!map []`, bad `!!binary`) |
| `InvalidMerge` | A `<<` value that is not a mapping or list of mappings (with `merge_keys`) |
| `TooDeep` | Nesting beyond `max_depth` |
| `TooManyNodes` | More nodes than `max_nodes` |

## What is accepted

Everything in YAML 1.2.2: block mappings and sequences (sequences at their
key's indentation, compact nesting such as `- - a` and `- a: b`), flow
collections (nesting, trailing commas, multi-line, single-pair mappings in
flow sequences such as `[a: 1]`, explicit `?` keys), all scalar styles with
line folding, every escape (`\x`, `\u`, `\U`, `\N`, `\_`, `\L`, `\P`, `\e`,
...), block scalars with indentation indicators and keep/strip/clip
chomping, explicit keys and collection keys, comments everywhere they are
allowed, `---` and `...`, bare documents, `%YAML` and `%TAG`, anchors on any
node, aliases as keys, and a UTF-8 byte order mark at the start of a
stream.

Where the spec and common parsers differ, Travertine follows the spec:

- A tab may separate tokens and may precede a top-level flow node, but not
  indent a block node.
- `-`, `?` and `:` start a plain scalar only when followed by a non-space
  character (in flow, one that is not a flow indicator), so `[-]` and `{?}`
  are errors.
- An anchor or tag must be followed by white space (or `,`, `]`, `}` in
  flow); an anchor name may contain any character but white space and flow
  indicators (`&a:b` is the name `a:b`).
- Continuation lines of a multi-line quoted or plain scalar, and the lines
  of a flow collection, must be indented more than the enclosing block.
- A `%TAG` applies to its own document only.
- `%YAML 1.1` is accepted, but the document is still read with YAML 1.2
  rules and the core schema.
- Only UTF-8 input is accepted. A byte order mark is recognized at the
  start of the stream only.

## Performance and memory

Measured on one x86-64 machine with a `--release` build:

| Input | Nodes | `parse` | `parse` + `to_json` + `emit` | Peak process memory |
|---|---|---|---|---|
| 51 MB, 300000 records (block mappings, flow lists, literal blocks) | 6.3 million | 4.4 s | 7.1 s | 690 MB |
| 59 MB, one mapping of 3.4 million `key: int` pairs | 6.8 million | 4.4 s | 5.4 s | 1050 MB |
| 0.7 MB, 20000 small documents | 200000 | 0.14 s | 0.16 s | |

A node costs about 100 bytes plus its text: roughly ten to fifteen times
the size of ordinary YAML. Use `max_input_len` and `max_nodes` to bound it.
Duplicate-key detection is linear for mappings of up to 16 pairs and hashed
above that.

## Limits

- The whole input must be in memory; there is no streaming or event API
  beyond `append_events`, which writes text.
- Comments, blank lines, key order quirks and scalar styles are not kept
  through `emit`: the output is a normal form, not an edit of the input.
- No YAML 1.1 schema: a `%YAML 1.1` document is read as 1.2 (see the top
  of this file). `!!timestamp`, `!!set`, `!!omap` and `!!pairs` are kept as
  tags without being constructed.
- A custom tag on a scalar leaves it a string: `!celsius 21` reads back as
  the string `"21"` with the tag `!celsius`.
- Duplicate keys are detected among scalar keys only; two equal collection
  keys are not reported.
- `get` and `map_set_*` are linear in the size of the mapping (there is no
  index after parsing); `find_key` and `equal` on large mappings are
  quadratic.
- Changed and removed nodes, and replaced strings, are not reclaimed:
  their space stays in the arena.
- `get_path` cannot name keys that contain `.`; use `get` step by step.
- A plain scalar is not written longer than one line: the emitter does not
  fold long strings.
- Inputs are limited to what an `i32` can index, and by default to 64 MiB.

## Examples

- `examples/yaml2json`: `yaml2json [-pretty] [-merge] [FILE]` writes each
  document as one line of JSON (or indented).
- `examples/yamlfmt`: `yamlfmt [-flow] [-indent N] [-flat] [-merge]
  [-check] FILE` rewrites a file in the normal form above, or checks that it
  is in it.
- `examples/yamlget`: `yamlget [-merge] FILE PATH` prints the value at a
  dotted path from every document of a stream.

Each has sample files (a GitHub Actions workflow, a Docker Compose file with
anchors and merge keys, a three-document Kubernetes manifest) in its
`samples` folder.

```sh
quarry build --compiler /path/to/cave --manifest examples/yamlget/quarry.manifest
examples/yamlget/quarry-out examples/yamlget/samples/k8s.yaml spec.template.spec.containers.0.image
```

## Tests

```sh
cave test tests/travertine_test.cave --dep travertine=src --timeout 300
```

597 tests cover every public function and every error kind. They
include 318 cases of the yaml-test-suite (250 valid, among them the
specification's examples, and 68 invalid), as embedded in the tree-sitter
YAML grammar's test corpus, with reference event streams and JSON values
computed by the npm `yaml` package: the event streams are compared exactly,
and every valid case is also round-tripped through `emit` in block and flow
style. There are also property tests that build random documents,
emit them and parse them back equal; truncation, byte deletion and byte
substitution of documents using every construct; and the billion-laughs,
deep-nesting and size limits.

Beyond the unit tests, Travertine was cross-checked against independent
implementations; the scripts are kept outside the package.

- The 318 cases: all 68 invalid ones are rejected and 248 valid ones give
  the reference event stream exactly. The other two are inputs that the
  corpus marks valid but YAML 1.2.2 makes errors (a
  second `%YAML` directive, and a `%TAG` handle used in a later document),
  which Travertine rejects. Of the 247 cases with reference JSON, 238 match;
  the 9 others are a duplicate key (accepted with `KeepAll`), the rejected
  duplicate directive, `!!binary`, `!!set` and `!!omap` that the reference
  constructs, and documents that the reference's own event stream does not
  have.
- 30000 generated documents (every scalar style, flow and block nesting,
  anchors, tags, multi-document streams, YAML 1.1 lookalikes), compared as
  canonical JSON: the npm `yaml` package (2.9.0, core schema) agrees on all
  30000, and PyYAML (with YAML 1.2 resolvers) on all of them but 1251 where
  PyYAML reads `?` in a flow scalar as an indicator, as YAML 1.1 does. Every
  one also parses back equal from `emit` in block and in flow style, and
  that output, in both styles, agrees with `yaml` and with PyYAML on all
  30000: the emitter avoids what YAML 1.1 readers take differently.
- 20000 mutations of those documents (bytes deleted, inserted and swapped)
  and 20000 truncations: nothing trapped or hung. `yaml` agrees on 19784 of
  the mutations. Of the 216 others, 137 are accept/reject differences. In
  113 of them Travertine rejects and PyYAML agrees (mostly a directive
  without `---`, a mapping value at the wrong indentation under an explicit
  key, and an empty directive name). In 18 Travertine accepts a tab before
  a top-level flow collection, which the spec allows (yaml-test-suite Q5MG)
  and both references reject. The 6 others are `{?}`, `[?]` and an
  under-indented flow line, which the spec forbids and both references
  accept. The remaining 79 parse to different values. In 53 a block scalar
  ends the input without a line break: `yaml` adds one, while Travertine
  follows the spec's grammar (the scalar's last line break is a line break
  or the end of the input), as libyaml and PyYAML do. In the other 26 `yaml`
  reads a stray `...` as an extra document or writes a float key
  differently; the event streams are the same.
- PyYAML disagrees on 842 mutations beyond the `?` difference. Sorted by
  its error message, they come from YAML 1.1 rules (tabs as separators,
  anchor names limited to letters and digits, no bare document after
  `...`) and PyYAML's leniency (under-indented continuation lines, `#`
  without a space before it, duplicate keys).
