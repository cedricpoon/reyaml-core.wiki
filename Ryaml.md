# Overview
Recalling from [README](https://github.com/cedricpoon/reyaml-core/blob/master/README.md), `Ryaml` is an **immutable Object** which wraps a **YAML** string as source reference. The main usage of `Ryaml` is to transform the underlying YAML string into `Rjson` using `.toRjson([profile = 'default'])`, while literal alteration on YAML  is also supported via `.patch(patcher => {})`.

# API
## Instantiation
Every new instantiation should be carried out using `new` operator
```js
const { Ryaml } = require('reyaml-core');
const yaml = "foo: bar";

const ryaml = new Ryaml(yaml);
```