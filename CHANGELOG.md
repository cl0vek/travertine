# Changelog

## 0.1.0

First release.

- `parse` and `parse_with`: YAML 1.2.2 streams with block and flow
  collections (compact nesting, sequences at their key's indentation,
  single-pair mappings in flow sequences, explicit `?` keys and collection
  keys), every scalar style with all escapes and line folding, block scalars
  with indentation indicators and chomping, comments, `---` and `...`,
  multi-document streams, and `%YAML` and `%TAG` directives.
- Anchors and aliases as shared node ids: a stream is a directed acyclic
  graph, a "billion laughs" input stays small, and every walk that expands
  aliases has a node budget.
- Tags: the core tags resolve and check their values (`!!int`, `!!float`,
  `!!bool`, `!!null`, `!!str`, `!!seq`, `!!map`), `!!binary` is checked and
  decoded by `binary_decode`, `!` makes a string, and custom tags are kept.
- The YAML 1.2 core schema by default (`yes`, `no`, `on` and `off` are
  strings), with the JSON and failsafe schemas as options; merge keys (`<<`)
  as an option; duplicate keys rejected or kept.
- Typed errors (`ErrorKind`) with line, column and byte offset, and
  libyaml-style messages with their context from `append_error`. Limits on
  input size, nesting depth and node count; no input traps.
- Reading by id, key, dotted path (`get_path`), and `*_or` readers with
  defaults; scalar text, tags, anchors, styles and source positions.
- `to_json` and `to_json_pretty`; `equal` and `equal_documents` compare by
  value; `expanded_size` measures a document with its aliases expanded.
- A builder (`new_document`, `set_*`, `map_set_*`, `array_push_*`, shared
  nodes with `map_set_node` and `array_push_node`, `set_tag`) and an
  emitter (`emit`, `emit_with`, `emit_node`) in block or flow style whose
  output parses back `equal`.
- `append_events` writes the event stream in the yaml-test-suite notation.
- Examples: `yaml2json`, `yamlfmt` and `yamlget`.
