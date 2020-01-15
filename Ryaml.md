# Overview
## Instantiation
Every new instantiation should be carried out using `new` operator
```js
const { Ryaml } = require('reyaml-core');
const yaml = "foo: bar";

const ryaml = new Ryaml(yaml);
```