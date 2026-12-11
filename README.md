bplist-creator
==============

[![CI](https://github.com/joeferner/node-bplist-creator/actions/workflows/ci.yml/badge.svg)](https://github.com/joeferner/node-bplist-creator/actions/workflows/ci.yml)

Binary Mac OS X Plist (property list) creator.

## Installation

```bash
$ npm install bplist-creator
```

## Quick Examples

This package ships both ES module and CommonJS builds, so either import style works.

```javascript
// ESM
import bplist from 'bplist-creator';

const buffer = bplist({
  key1: [1, 2, 3]
});
```

```javascript
// CommonJS
const bplist = require('bplist-creator');

const buffer = bplist({
  key1: [1, 2, 3]
});
```

## null and undefined

Binary plists have no null type. Object keys whose value is `null` or
`undefined` are left out of the output, as `JSON.stringify` does. A `null` or
`undefined` array item or top-level value throws a `TypeError`.

## Map and Set

A `Map` is written as a dictionary and a `Set` as an array. Map keys must be
strings; any other key throws a `TypeError`. Entries whose value is `null` or
`undefined` are left out, as they are for objects. The parser reads them back
as a plain object and an array.

## Real/Double/Float handling

Javascript don't have different types for `1` and `1.0`. This package
will automatically store numbers as the appropriate type, but can't
detect floats that is also integers.

If you need to force a value to be written with the `real` type pass
an instance of `Real`.

```javascript
// ESM: import bplist, { Real } from 'bplist-creator';
// CommonJS: Real is also available as bplist.Real
const buffer = bplist({
  backgroundRed: new Real(1),
  backgroundGreen: new Real(0),
  backgroundBlue: new Real(0)
});
```

Whole numbers outside the safe integer range (beyond `Number.MAX_SAFE_INTEGER`,
such as `1e20`) are written as `real`, since a JavaScript number can't hold them
exactly. Pass a `BigInt` to write a large value as an `integer`.

In `xml` the corresponding tags is `<integer>` and `<real>`.

## Requirements

Node.js 22.12 or newer.

## License

(The MIT License)

Copyright (c) 2012 Near Infinity Corporation

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
