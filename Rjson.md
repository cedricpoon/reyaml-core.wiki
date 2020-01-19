# Overview
`Rjson` is an **immutable class** which wraps a **JSON Object** as source reference. 

The main usage of `Rjson` is to transform the underlying JSON Object into D3 Hierarchy Object using `.toD3()`, while features including children Object marking, traversing, modification and truncation are also available.

# API
## Instantiation
### `new Rjson(raw[, config])`
Each instantiation should be carried out using `new` operator.

| Parameter | Type | Description | Default Value | Required |
| :-: | :-: | - | :-: | :-: |
| `raw` | `Object` | JSON Object | — | Yes |
| `config` | `Object` | Immutable Environment configuration | `require('./config.js')` | No |

## Object Attribute
### `.raw`
Underlying **mutable** JSON Object (i.e. Update object hierarchy in `.raw` *will* alter `Rjson`).

| Accessibility | |
| :-: | :-: |
| Getter | Yes |
| Setter | No |

### `.keyCount`
Number of keys in raw object.

| Accessibility | |
| :-: | :-: |
| Getter | Yes |
| Setter | No |

## Object Method
### `.clone()`
Clone underlying JSON Object via stringify-parsing (i.e. `JSON.parse(string)`).

| Return | Type | Description |
| :-: | :-: | - |
| * | `Rjson` | Immutable `Rjson` |

***

### `.insert({ key, insertee })`
Insert "insertee" inside every "key" in object hierarchy.

| Parameter | Type | Description | Default Value | Required |
| :-: | :-: | - | :-: | :-: |
| `key` | `string` | Key of keypair in JSON object | — | Yes
| `insertee` | `Rjson` | Immutable Rjson to be inserted | — | Yes

| Return | Type | Description |
| :-: | :-: | - |
| * | `Rjson` | Immutable `Rjson` |

#### Example
```js
const { Rjson } = require('reyaml-core');

console.log(
    new Rjson([
        { b: { a: 'a' } }, 
        { b: { d: 'd' } }
    ])
    .insert({ 
        key: 'b', 
        insertee: new Rjson({ c: 'c' }) 
    }).raw);

// [ { b: { a: 'a', c: 'c' } }, { b: { d: 'd', c: 'c' } } ]
```

***

### `.markLine({ lineNo })`

> This method uses the following variables from **config** -> `marker`, `markerMap.highlight`.

Transform raw object on active YAML line to target marked form.

| Parameter | Type | Description | Default Value | Required |
| :-: | :-: | - | :-: | :-:
| `lineNo` | `number` | Active YAML line number for indicating which object in raw object hierarchy to be transformed | — | Yes

| Return | Type | Description |
| :-: | :-: | - |
| * | `Rjson` | Immutable `Rjson` |

#### Example
```js
const { Rjson } = require('reyaml-core');

console.log(
    new Rjson({ a: { b: 'b' } })
    .markLine({ lineNo: 0 })
    .raw);

// { a: { '*': 'highlight', '**': { b: 'b' } } }
```

***

### `.truncate({ lineNo[, level][, siblingSize] })`

> This method uses the following variables from **config** -> `marker`, `markerMap.truncatedUp`, `markerMap.truncatedDown`, `markerMap.truncatedLeft`, `markerMap.truncatedRight`, `symbol.sectionLeft`, `symbol.sectionRight`.

Truncate raw object hierarchy pivoted to object with `lineNo`, vertically by `level`, horizontally by `siblingSize`.

| Parameter | Type | Description | Default Value | Required |
| :-: | :-: | - | :-: | :-: |
| `lineNo` | `number` | Pivot to lineNo for trimming | — | Yes |
| `level` | `number` | Retain N level upwards N level downwards | — | No |
| `siblingSize` | `number` | Retain N left siblings N right siblings | — | No |

| Return | Type | Description |
| :-: | :-: | - |
| * | `Rjson` | Immutable `Rjson` |

#### Example on `level`
```js
const { Rjson } = require('reyaml-core');

console.log(
    new Rjson({ a: { b: { c: { d: { e: 'e' } } } } })
    .truncate({ lineNo: 2, level: 1 })
    .raw);

// { b: { c: { d: { '*': 'truncatedDown' } } } }
```

#### Example on `siblingSize`
```js
const { Rjson } = require('reyaml-core');

console.log(
    new Rjson([ 0, 1, 2, 3, 4 ])
    .truncate({ lineNo: 5, siblingSize: 1 })
    .raw);

// [ { '*': 'truncatedLeft' }, 1, 2, 3, { '*': 'truncatedRight' } ]
```

***

### `.traverse(traverser => traverser)`
Traverse underlying JSON Object. Please view [Traverse API](./Traverse) for usage on `traverser`.

| Parameter | Type | Description | Default Value | Required
| :-: | :-: | - | :-: | :-:
| `traverser` | `Traverse` | Traverse using `traverse()` with clone of raw object. `traverser` should return itself at the end of lambda function | — | Yes

| Return | Type | Description |
| :-: | :-: | - |
| * | `Rjson` | Immutable `Rjson` |

#### `traverser.then(callback)`

This method acts like `.then()` in `Promise.js`, which will conduct actual traversal constructed by `traverser.toXXX()`, while running `callback` after reaching targeted destination(s). `callback` is structured with the following parameters as `(sourceObj, name, self) => { ... }`.

| Parameter | Type | Description |
| :-: | :-: | - |
| `sourceObj` | `Object` | Parent object of destinating object |
| `name` | `string` | Key of destinating object in `sourceObj` |
| `self` | `Traverse` | Self reference of `traverser` (i.e. equivalent to `this` inside `traverser`) |


#### Example
```js
const { Rjson } = require('reyaml-core');
const rj = new Rjson({ foo: bar });

rj.traverse(t => t
    .toDeepestTerminal(t.to.MIDDLE)
    .then((sourceObj, name, self) => { /* ... */ })
);
// or
rj.traverse(t => { return t
    .toDeepestTerminal(t.to.MIDDLE)
    .then((sourceObj, name, self) => { /* ... */ }));
});
```

***

(meow)