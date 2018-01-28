**Intl402**

IFrame:
* Distinct errors: 3
* Total files: 5

---

```
uncaught exception: Test262Error: Expected SameValue(«true», «false») to be true
intl402/Collator/prototype/compare/compare-function-name.html
intl402/DateTimeFormat/prototype/format/format-function-name.html
intl402/NumberFormat/prototype/format/format-function-name.html
```

Comments:

Original source: _intl402/DateTimeFormat/prototype/format/format-function-name.js_

```javascript
// Copyright (C) 2016 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
esid: sec-Intl.DateTimeFormat.prototype.format
description: >
  The bound DateTimeFormat format function is an anonymous function.
info: >
  12.4.3 get Intl.DateTimeFormat.prototype.compare

  ...
  4. If the [[boundFormat]] internal slot of dtf is undefined, then
    a. Let F be a new built-in function object as defined in DateTime Format Functions (12.1.5).
    b. Let bf be BoundFunctionCreate(F, dft, « »).
    c. Perform ! DefinePropertyOrThrow(bf, "length", PropertyDescriptor {[[Value]]: 1, [[Writable]]: false, [[Enumerable]]: false, [[Configurable]]: true}).
    d. Set dtf.[[boundFormat]] to bf.
  ...
---*/

var formatFn = new Intl.DateTimeFormat().format;

assert.sameValue(Object.prototype.hasOwnProperty.call(formatFn, "name"), false);
```

The tests expects that the object `DateTimeFormat` has no property `name`, but it doesn't seem to the case.

---

```
uncaught exception: Test262Error: Formatted value for 123.44500, en-US-u-nu-arab and options {"useGrouping":false,"minimumSignificantDigits":3,"maximumSignificantDigits":5} is ١٢٣٫٤٥; expected ١٢٣٫٤٤.
intl402/NumberFormat/prototype/format/11.3.2_TRP.html
```
Comments:

The expected strings don't match. Perhaps it's an issue due to OS environment settings.

---

```
uncaught exception: Test262Error: Formatted value for 12344501000000000000000000000000000, en-US-u-nu-arab and options {"useGrouping":false,"minimumIntegerDigits":3,"minimumFractionDigits":1,"maximumFractionDigits":3} is ١٢٣٤٤٥٠١٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٫٠; expected ١٢٣٤٤٥٠١٠٠٠٠٠٠٠٠٠٤٨٧٨١٥٤٤٤٦٧٨٣١١٩٣٦٫٠.
intl402/NumberFormat/prototype/format/11.3.2_TRF.html
```

Comments:

The expected strings don't match. Perhaps it's an issue due to OS environment settings.

## Strict mode

No differences respect non-strict mode. 
