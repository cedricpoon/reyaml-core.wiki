# Overview
`Ryaml` is an **immutable Object** which wraps a **YAML** string as source reference. 

The main usage of `Ryaml` is to transform the underlying YAML string into `Rjson` using `.toRjson([profile = 'default'])`, while literal alteration on YAML  is also supported via `.patch(patcher => {})`.

# API

## Instantiation
### new Ryaml(raw[, config])
Each instantiation should be carried out using `new` operator.

| Parameter | Type | Description | Default Value |
| :-: | :-: | :-: | :-: |
| `raw` | `string` | YAML in Javascript string | — |
| `config` | `Object` | Environment configuration | `require('./config.js')` |

## Class Method
### Ryaml.isJunkLine({ line })
Determine whenever it is a junk line according to the following behaviours.
- Line with *only* whitespaces
- Comment
- Array separator (i.e. `---`)

| Parameter | Type | Description | Default Value |
| :-: | :-: | :-: | :-: |
| `line` | `string` | YAML line in Javascript string | — |
