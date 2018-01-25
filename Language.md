**Language**

IFrame:

* Distinct errors: 28
* Total files: 552

```
ReferenceError: assignment to undeclared variable x
language/expressions/assignment/S11.13.1_A5_T5.html
language/expressions/compound-assignment/S11.13.2_A5.10_T5.html
language/expressions/compound-assignment/S11.13.2_A5.11_T5.html
language/expressions/compound-assignment/S11.13.2_A5.1_T5.html
language/expressions/compound-assignment/S11.13.2_A5.2_T5.html
language/expressions/compound-assignment/S11.13.2_A5.3_T5.html
language/expressions/compound-assignment/S11.13.2_A5.4_T5.html
language/expressions/compound-assignment/S11.13.2_A5.5_T5.html
language/expressions/compound-assignment/S11.13.2_A5.6_T5.html
language/expressions/compound-assignment/S11.13.2_A5.7_T5.html
language/expressions/compound-assignment/S11.13.2_A5.8_T5.html
language/expressions/compound-assignment/S11.13.2_A5.9_T5.html
language/expressions/postfix-decrement/S11.3.2_A5_T5.html
language/expressions/postfix-increment/S11.3.1_A5_T5.html
language/expressions/prefix-decrement/S11.4.5_A5_T5.html
language/expressions/prefix-increment/S11.4.4_A5_T5.html
```

Comments:

Original test: _language/expressions/assignment/S11.13.1_A5_T5.js_.

```javascript
/*---
info: Assignment Operator calls PutValue(lref, rval)
es5id: S11.13.1_A5_T5
description: >
    Evaluating LeftHandSideExpression lref returns Reference type; Reference
    base value is an environment record and environment record kind is
    object environment record. PutValue(lref, rval) uses the initially
    created Reference even if the environment binding is no longer present.
    No ReferenceError is thrown when assignment is in strict-mode code and the
    original binding is no longer present.
---*/

var global = this;
Object.defineProperty(this, "x", {
  configurable: true,
  value: 1
});

(function() {
  "use strict";
  x = (delete global.x, 2);
})();

if (this.x !== 2) {
  $ERROR('#1: this.x === 2. Actual: ' + (this.x));
}
```

The original test claims that _"No ReferenceError is thrown when assignment is in strict-mode code and the original binding is no longer present."_, but that doesn't seem to be true when running the test in a browser. If 'x' is declared at the beginning of the test, the test runs OK.

---
```
SyntaxError: bad method definition
language/expressions/class/fields-asi-1.html
language/expressions/class/fields-asi-2.html
language/expressions/class/fields-asi-5.html
language/expressions/class/fields-derived-cls-direct-eval-err-contains-supercall-1.html
language/expressions/class/fields-derived-cls-direct-eval-err-contains-supercall-2.html
language/expressions/class/fields-derived-cls-direct-eval-err-contains-supercall.html
language/expressions/class/fields-derived-cls-direct-eval-err-contains-superproperty-1.html
language/expressions/class/fields-derived-cls-direct-eval-err-contains-superproperty-2.html
language/expressions/class/fields-derived-cls-indirect-eval-err-contains-supercall-1.html
language/expressions/class/fields-derived-cls-indirect-eval-err-contains-supercall-2.html
language/expressions/class/fields-derived-cls-indirect-eval-err-contains-supercall.html
language/expressions/class/fields-derived-cls-indirect-eval-err-contains-superproperty-1.html
language/expressions/class/fields-derived-cls-indirect-eval-err-contains-superproperty-2.html
language/expressions/class/fields-direct-eval-err-contains-arguments.html
language/expressions/class/fields-direct-eval-err-contains-newtarget.html
language/expressions/class/fields-indirect-eval-err-contains-arguments.html
language/expressions/class/fields-indirect-eval-err-contains-newtarget.html
language/expressions/class/fields-multiple-definitions-computed-names.html
language/expressions/class/fields-multiple-definitions-computed-symbol-names.html
language/expressions/class/fields-multiple-definitions-literal-names.html
language/expressions/class/fields-multiple-definitions-private-names.html
language/expressions/class/fields-multiple-definitions-static-computed-names.html
language/expressions/class/fields-multiple-definitions-static-computed-symbol-names.html
language/expressions/class/fields-multiple-definitions-static-literal-names.html
language/expressions/class/fields-multiple-definitions-static-private-names.html
language/expressions/class/fields-multiple-definitions-string-literal-names.html
language/statements/class/fielddefinition-initializer-abrupt-completion.html
language/statements/class/fields-asi-1.html
language/statements/class/fields-asi-2.html
language/statements/class/fields-asi-5.html
language/statements/class/fields-derived-cls-direct-eval-err-contains-supercall-1.html
language/statements/class/fields-derived-cls-direct-eval-err-contains-supercall-2.html
language/statements/class/fields-derived-cls-direct-eval-err-contains-supercall.html
language/statements/class/fields-derived-cls-direct-eval-err-contains-superproperty-1.html
language/statements/class/fields-derived-cls-direct-eval-err-contains-superproperty-2.html
language/statements/class/fields-derived-cls-indirect-eval-err-contains-supercall-1.html
language/statements/class/fields-derived-cls-indirect-eval-err-contains-supercall-2.html
language/statements/class/fields-derived-cls-indirect-eval-err-contains-supercall.html
language/statements/class/fields-derived-cls-indirect-eval-err-contains-superproperty-1.html
language/statements/class/fields-derived-cls-indirect-eval-err-contains-superproperty-2.html
language/statements/class/fields-direct-eval-err-contains-arguments.html
language/statements/class/fields-direct-eval-err-contains-newtarget.html
language/statements/class/fields-indirect-eval-err-contains-arguments.html
language/statements/class/fields-indirect-eval-err-contains-newtarget.html
language/statements/class/fields-multiple-definitions-computed-names.html
language/statements/class/fields-multiple-definitions-computed-symbol-names.html
language/statements/class/fields-multiple-definitions-literal-names.html
language/statements/class/fields-multiple-definitions-private-names.html
language/statements/class/fields-multiple-definitions-static-computed-names.html
language/statements/class/fields-multiple-definitions-static-computed-symbol-names.html
language/statements/class/fields-multiple-definitions-static-literal-names.html
language/statements/class/fields-multiple-definitions-static-private-names.html
language/statements/class/fields-multiple-definitions-string-literal-names.html
language/statements/class/privatefieldget-typeerror-1.html
language/statements/class/privatefieldset-typeerror-1.html
language/statements/class/privatename-not-valid-eval-earlyerr-3.html
language/statements/class/static-fielddefinition-initializer-abrupt-completion.html
language/statements/class/super-fielddefinition-initializer-abrupt-completion.html
```

Comments:

Original test: language/expressions/class/fields-asi-1.js

```javascript
// Copyright (C) 2017 Valerie Young. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
description: ASI test in field declarations -- computed name interpreted as property
esid: sec-automatic-semicolon-insertion
features: [class-fields]
---*/

var obj = {}
var C = class {
  x = obj
  ['lol'] = 42
}

var c = new C();

assert.sameValue(c.x, 42)
assert.sameValue(obj['lol'], 42);
});
```

When running this test inside a browser, either Firefox and Chrome, a SyntaxError is thrown at line:

```javascript
x = obj
```

The issue is that this block of tests, test class-fields (https://github.com/tc39/proposal-class-fields) which is a feature not yet supported in browsers.

---
```
SyntaxError: identifier starts immediately after numeric literal
language/expressions/addition/bigint-arithmetic.html
language/expressions/addition/coerce-bigint-to-string.html
language/expressions/bitwise-and/bigint-non-primitive.html
language/expressions/bitwise-and/bigint.html
language/expressions/bitwise-not/bigint-non-primitive.html
language/expressions/bitwise-not/bigint.html
language/expressions/bitwise-or/bigint-non-primitive.html
language/expressions/bitwise-or/bigint.html
language/expressions/bitwise-xor/bigint-non-primitive.html
language/expressions/bitwise-xor/bigint.html
language/expressions/division/bigint-arithmetic.html
language/expressions/division/bigint-complex-infinity.html
language/expressions/does-not-equals/bigint-and-bigint.html
language/expressions/does-not-equals/bigint-and-boolean.html
language/expressions/does-not-equals/bigint-and-incomparable-primitive.html
language/expressions/does-not-equals/bigint-and-non-finite.html
language/expressions/does-not-equals/bigint-and-number-extremes.html
language/expressions/does-not-equals/bigint-and-number.html
language/expressions/does-not-equals/bigint-and-object.html
language/expressions/does-not-equals/bigint-and-string.html
language/expressions/equals/bigint-and-bigint.html
language/expressions/equals/bigint-and-boolean.html
language/expressions/equals/bigint-and-incomparable-primitive.html
language/expressions/equals/bigint-and-non-finite.html
language/expressions/equals/bigint-and-number-extremes.html
language/expressions/equals/bigint-and-number.html
language/expressions/equals/bigint-and-object.html
language/expressions/equals/bigint-and-string.html
language/expressions/exponentiation/bigint-arithmetic.html
language/expressions/exponentiation/bigint-exp-operator-negative-throws.html
language/expressions/exponentiation/bigint-zero-base-zero-exponent.html
language/expressions/greater-than-or-equal/bigint-and-bigint.html
language/expressions/greater-than-or-equal/bigint-and-non-finite.html
language/expressions/greater-than-or-equal/bigint-and-number-extremes.html
language/expressions/greater-than-or-equal/bigint-and-number.html
language/expressions/greater-than/bigint-and-bigint.html
language/expressions/greater-than/bigint-and-non-finite.html
language/expressions/greater-than/bigint-and-number-extremes.html
language/expressions/greater-than/bigint-and-number.html
language/expressions/left-shift/bigint-non-primitive.html
language/expressions/left-shift/bigint.html
language/expressions/less-than-or-equal/bigint-and-bigint.html
language/expressions/less-than-or-equal/bigint-and-non-finite.html
language/expressions/less-than-or-equal/bigint-and-number-extremes.html
language/expressions/less-than-or-equal/bigint-and-number.html
language/expressions/less-than/bigint-and-bigint.html
language/expressions/less-than/bigint-and-non-finite.html
language/expressions/less-than/bigint-and-number-extremes.html
language/expressions/less-than/bigint-and-number.html
language/expressions/logical-not/bigint.html
language/expressions/modulus/bigint-arithmetic.html
language/expressions/modulus/bigint-modulo-zero.html
language/expressions/multiplication/bigint-arithmetic.html
language/expressions/postfix-decrement/bigint.html
language/expressions/postfix-increment/bigint.html
language/expressions/prefix-decrement/bigint.html
language/expressions/prefix-increment/bigint.html
language/expressions/right-shift/bigint-non-primitive.html
language/expressions/right-shift/bigint.html
language/expressions/strict-does-not-equals/bigint-and-bigint.html
language/expressions/strict-does-not-equals/bigint-and-boolean.html
language/expressions/strict-does-not-equals/bigint-and-incomparable-primitive.html
language/expressions/strict-does-not-equals/bigint-and-non-finite.html
language/expressions/strict-does-not-equals/bigint-and-number-extremes.html
language/expressions/strict-does-not-equals/bigint-and-number.html
language/expressions/strict-does-not-equals/bigint-and-object.html
language/expressions/strict-does-not-equals/bigint-and-string.html
language/expressions/strict-equals/bigint-and-bigint.html
language/expressions/strict-equals/bigint-and-boolean.html
language/expressions/strict-equals/bigint-and-incomparable-primitive.html
language/expressions/strict-equals/bigint-and-non-finite.html
language/expressions/strict-equals/bigint-and-number-extremes.html
language/expressions/strict-equals/bigint-and-number.html
language/expressions/strict-equals/bigint-and-object.html
language/expressions/strict-equals/bigint-and-string.html
language/expressions/subtraction/bigint-arithmetic.html
language/expressions/typeof/bigint.html
language/expressions/unary-minus/bigint-non-primitive.html
language/expressions/unary-minus/bigint.html
language/expressions/unary-plus/bigint-throws.html
language/expressions/unsigned-right-shift/bigint-non-primitive.html
language/expressions/unsigned-right-shift/bigint.html
```

Comments:

These tests depend on the feature "BigInt", which is not supported yet in Firefox.

---
```
SyntaxError: illegal character
language/expressions/class/fields-after-same-line-gen-private-names.html
language/expressions/class/fields-after-same-line-gen-static-private-names.html
language/expressions/class/fields-after-same-line-method-private-names.html
language/expressions/class/fields-after-same-line-method-static-private-names.html
language/expressions/class/fields-after-same-line-static-async-gen-private-names.html
language/expressions/class/fields-after-same-line-static-async-gen-static-private-names.html
language/expressions/class/fields-after-same-line-static-async-method-private-names.html
language/expressions/class/fields-after-same-line-static-async-method-static-private-names.html
language/expressions/class/fields-after-same-line-static-gen-private-names.html
language/expressions/class/fields-after-same-line-static-gen-static-private-names.html
language/expressions/class/fields-after-same-line-static-method-private-names.html
language/expressions/class/fields-after-same-line-static-method-static-private-names.html
language/expressions/class/fields-multiple-stacked-definitions-private-names.html
language/expressions/class/fields-multiple-stacked-definitions-static-private-names.html
language/expressions/class/fields-new-no-sc-line-method-private-names.html
language/expressions/class/fields-new-no-sc-line-method-static-private-names.html
language/expressions/class/fields-new-sc-line-gen-private-names.html
language/expressions/class/fields-new-sc-line-gen-static-private-names.html
language/expressions/class/fields-new-sc-line-method-private-names.html
language/expressions/class/fields-new-sc-line-method-static-private-names.html
language/expressions/class/fields-regular-definitions-private-names.html
language/expressions/class/fields-regular-definitions-static-private-names.html
language/expressions/class/fields-same-line-async-gen-private-names.html
language/expressions/class/fields-same-line-async-gen-static-private-names.html
language/expressions/class/fields-same-line-async-method-private-names.html
language/expressions/class/fields-same-line-async-method-static-private-names.html
language/expressions/class/fields-same-line-gen-private-names.html
language/expressions/class/fields-same-line-gen-static-private-names.html
language/expressions/class/fields-same-line-method-private-names.html
language/expressions/class/fields-same-line-method-static-private-names.html
language/expressions/class/fields-wrapped-in-sc-private-names.html
language/expressions/class/fields-wrapped-in-sc-static-private-names.html
language/module-code/privatename-valid-no-earlyerr.html
language/statements/class/fields-after-same-line-gen-private-names.html
language/statements/class/fields-after-same-line-gen-static-private-names.html
language/statements/class/fields-after-same-line-method-private-names.html
language/statements/class/fields-after-same-line-method-static-private-names.html
language/statements/class/fields-after-same-line-static-async-gen-private-names.html
language/statements/class/fields-after-same-line-static-async-gen-static-private-names.html
language/statements/class/fields-after-same-line-static-async-method-private-names.html
language/statements/class/fields-after-same-line-static-async-method-static-private-names.html
language/statements/class/fields-after-same-line-static-gen-private-names.html
language/statements/class/fields-after-same-line-static-gen-static-private-names.html
language/statements/class/fields-after-same-line-static-method-private-names.html
language/statements/class/fields-after-same-line-static-method-static-private-names.html
language/statements/class/fields-multiple-stacked-definitions-private-names.html
language/statements/class/fields-multiple-stacked-definitions-static-private-names.html
language/statements/class/fields-new-no-sc-line-method-private-names.html
language/statements/class/fields-new-no-sc-line-method-static-private-names.html
language/statements/class/fields-new-sc-line-gen-private-names.html
language/statements/class/fields-new-sc-line-gen-static-private-names.html
language/statements/class/fields-new-sc-line-method-private-names.html
language/statements/class/fields-new-sc-line-method-static-private-names.html
language/statements/class/fields-regular-definitions-private-names.html
language/statements/class/fields-regular-definitions-static-private-names.html
language/statements/class/fields-same-line-async-gen-private-names.html
language/statements/class/fields-same-line-async-gen-static-private-names.html
language/statements/class/fields-same-line-async-method-private-names.html
language/statements/class/fields-same-line-async-method-static-private-names.html
language/statements/class/fields-same-line-gen-private-names.html
language/statements/class/fields-same-line-gen-static-private-names.html
language/statements/class/fields-same-line-method-private-names.html
language/statements/class/fields-same-line-method-static-private-names.html
language/statements/class/fields-wrapped-in-sc-private-names.html
language/statements/class/fields-wrapped-in-sc-static-private-names.html
language/statements/class/privatefieldadd-typeerror.html
language/statements/class/privatefieldget-success-1.html
language/statements/class/privatefieldget-success-2.html
language/statements/class/privatefieldget-success-3.html
language/statements/class/privatefieldget-success-4.html
language/statements/class/privatefieldget-success-5.html
language/statements/class/privatefieldget-typeerror-2.html
language/statements/class/privatefieldget-typeerror-3.html
language/statements/class/privatefieldget-typeerror-4.html
language/statements/class/privatefieldget-typeerror-5.html
language/statements/class/privatefieldset-typeerror-2.html
language/statements/class/privatefieldset-typeerror-3.html
language/statements/class/privatefieldset-typeerror-4.html
language/statements/class/privatefieldset-typeerror-5.html
language/statements/class/privatename-not-valid-eval-earlyerr-4.html
language/statements/class/privatename-not-valid-eval-earlyerr-5.html
language/statements/class/privatename-valid-no-earlyerr.html
```

Comments:

These tests depend on the feature "class-fields", which is not supported yet in Firefox.

---
```
SyntaxError: missing : after property id
language/expressions/class/fields-after-same-line-gen-computed-names.html
language/expressions/class/fields-after-same-line-gen-computed-symbol-names.html
language/expressions/class/fields-after-same-line-gen-literal-names.html
language/expressions/class/fields-after-same-line-gen-static-computed-names.html
language/expressions/class/fields-after-same-line-gen-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-gen-static-literal-names.html
language/expressions/class/fields-after-same-line-gen-string-literal-names.html
language/expressions/class/fields-after-same-line-method-computed-names.html
language/expressions/class/fields-after-same-line-method-computed-symbol-names.html
language/expressions/class/fields-after-same-line-method-literal-names.html
language/expressions/class/fields-after-same-line-method-static-computed-names.html
language/expressions/class/fields-after-same-line-method-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-method-static-literal-names.html
language/expressions/class/fields-after-same-line-method-string-literal-names.html
language/expressions/class/fields-after-same-line-static-async-gen-computed-names.html
language/expressions/class/fields-after-same-line-static-async-gen-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-async-gen-literal-names.html
language/expressions/class/fields-after-same-line-static-async-gen-static-computed-names.html
language/expressions/class/fields-after-same-line-static-async-gen-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-async-gen-static-literal-names.html
language/expressions/class/fields-after-same-line-static-async-gen-string-literal-names.html
language/expressions/class/fields-after-same-line-static-async-method-computed-names.html
language/expressions/class/fields-after-same-line-static-async-method-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-async-method-literal-names.html
language/expressions/class/fields-after-same-line-static-async-method-static-computed-names.html
language/expressions/class/fields-after-same-line-static-async-method-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-async-method-static-literal-names.html
language/expressions/class/fields-after-same-line-static-async-method-string-literal-names.html
language/expressions/class/fields-after-same-line-static-gen-computed-names.html
language/expressions/class/fields-after-same-line-static-gen-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-gen-literal-names.html
language/expressions/class/fields-after-same-line-static-gen-static-computed-names.html
language/expressions/class/fields-after-same-line-static-gen-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-gen-static-literal-names.html
language/expressions/class/fields-after-same-line-static-gen-string-literal-names.html
language/expressions/class/fields-after-same-line-static-method-computed-names.html
language/expressions/class/fields-after-same-line-static-method-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-method-literal-names.html
language/expressions/class/fields-after-same-line-static-method-static-computed-names.html
language/expressions/class/fields-after-same-line-static-method-static-computed-symbol-names.html
language/expressions/class/fields-after-same-line-static-method-static-literal-names.html
language/expressions/class/fields-after-same-line-static-method-string-literal-names.html
language/expressions/class/fields-computed-name-propname-constructor.html
language/expressions/class/fields-computed-name-static-propname-constructor.html
language/expressions/class/fields-computed-name-static-propname-prototype.html
language/expressions/class/fields-computed-variable-name-propname-constructor.html
language/expressions/class/fields-computed-variable-name-static-propname-constructor.html
language/expressions/class/fields-computed-variable-name-static-propname-prototype.html
language/expressions/class/fields-multiple-stacked-definitions-computed-names.html
language/expressions/class/fields-multiple-stacked-definitions-computed-symbol-names.html
language/expressions/class/fields-multiple-stacked-definitions-literal-names.html
language/expressions/class/fields-multiple-stacked-definitions-static-computed-names.html
language/expressions/class/fields-multiple-stacked-definitions-static-computed-symbol-names.html
language/expressions/class/fields-multiple-stacked-definitions-static-literal-names.html
language/expressions/class/fields-multiple-stacked-definitions-string-literal-names.html
language/expressions/class/fields-new-no-sc-line-method-computed-names.html
language/expressions/class/fields-new-no-sc-line-method-computed-symbol-names.html
language/expressions/class/fields-new-no-sc-line-method-literal-names.html
language/expressions/class/fields-new-no-sc-line-method-static-computed-names.html
language/expressions/class/fields-new-no-sc-line-method-static-computed-symbol-names.html
language/expressions/class/fields-new-no-sc-line-method-static-literal-names.html
language/expressions/class/fields-new-no-sc-line-method-string-literal-names.html
language/expressions/class/fields-new-sc-line-gen-computed-names.html
language/expressions/class/fields-new-sc-line-gen-computed-symbol-names.html
language/expressions/class/fields-new-sc-line-gen-literal-names.html
language/expressions/class/fields-new-sc-line-gen-static-computed-names.html
language/expressions/class/fields-new-sc-line-gen-static-computed-symbol-names.html
language/expressions/class/fields-new-sc-line-gen-static-literal-names.html
language/expressions/class/fields-new-sc-line-gen-string-literal-names.html
language/expressions/class/fields-new-sc-line-method-computed-names.html
language/expressions/class/fields-new-sc-line-method-computed-symbol-names.html
language/expressions/class/fields-new-sc-line-method-literal-names.html
language/expressions/class/fields-new-sc-line-method-static-computed-names.html
language/expressions/class/fields-new-sc-line-method-static-computed-symbol-names.html
language/expressions/class/fields-new-sc-line-method-static-literal-names.html
language/expressions/class/fields-new-sc-line-method-string-literal-names.html
language/expressions/class/fields-regular-definitions-computed-names.html
language/expressions/class/fields-regular-definitions-computed-symbol-names.html
language/expressions/class/fields-regular-definitions-literal-names.html
language/expressions/class/fields-regular-definitions-static-computed-names.html
language/expressions/class/fields-regular-definitions-static-computed-symbol-names.html
language/expressions/class/fields-regular-definitions-static-literal-names.html
language/expressions/class/fields-regular-definitions-string-literal-names.html
language/expressions/class/fields-same-line-async-gen-computed-names.html
language/expressions/class/fields-same-line-async-gen-computed-symbol-names.html
language/expressions/class/fields-same-line-async-gen-literal-names.html
language/expressions/class/fields-same-line-async-gen-static-computed-names.html
language/expressions/class/fields-same-line-async-gen-static-computed-symbol-names.html
language/expressions/class/fields-same-line-async-gen-static-literal-names.html
language/expressions/class/fields-same-line-async-gen-string-literal-names.html
language/expressions/class/fields-same-line-async-method-computed-names.html
language/expressions/class/fields-same-line-async-method-computed-symbol-names.html
language/expressions/class/fields-same-line-async-method-literal-names.html
language/expressions/class/fields-same-line-async-method-static-computed-names.html
language/expressions/class/fields-same-line-async-method-static-computed-symbol-names.html
language/expressions/class/fields-same-line-async-method-static-literal-names.html
language/expressions/class/fields-same-line-async-method-string-literal-names.html
language/expressions/class/fields-same-line-gen-computed-names.html
language/expressions/class/fields-same-line-gen-computed-symbol-names.html
language/expressions/class/fields-same-line-gen-literal-names.html
language/expressions/class/fields-same-line-gen-static-computed-names.html
language/expressions/class/fields-same-line-gen-static-computed-symbol-names.html
language/expressions/class/fields-same-line-gen-static-literal-names.html
language/expressions/class/fields-same-line-gen-string-literal-names.html
language/expressions/class/fields-same-line-method-computed-names.html
language/expressions/class/fields-same-line-method-computed-symbol-names.html
language/expressions/class/fields-same-line-method-literal-names.html
language/expressions/class/fields-same-line-method-static-computed-names.html
language/expressions/class/fields-same-line-method-static-computed-symbol-names.html
language/expressions/class/fields-same-line-method-static-literal-names.html
language/expressions/class/fields-same-line-method-string-literal-names.html
language/expressions/class/fields-wrapped-in-sc-computed-names.html
language/expressions/class/fields-wrapped-in-sc-computed-symbol-names.html
language/expressions/class/fields-wrapped-in-sc-literal-names.html
language/expressions/class/fields-wrapped-in-sc-static-computed-names.html
language/expressions/class/fields-wrapped-in-sc-static-computed-symbol-names.html
language/expressions/class/fields-wrapped-in-sc-static-literal-names.html
language/expressions/class/fields-wrapped-in-sc-string-literal-names.html
language/statements/class/classelementname-abrupt-completion.html
language/statements/class/fields-after-same-line-gen-computed-names.html
language/statements/class/fields-after-same-line-gen-computed-symbol-names.html
language/statements/class/fields-after-same-line-gen-literal-names.html
language/statements/class/fields-after-same-line-gen-static-computed-names.html
language/statements/class/fields-after-same-line-gen-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-gen-static-literal-names.html
language/statements/class/fields-after-same-line-gen-string-literal-names.html
language/statements/class/fields-after-same-line-method-computed-names.html
language/statements/class/fields-after-same-line-method-computed-symbol-names.html
language/statements/class/fields-after-same-line-method-literal-names.html
language/statements/class/fields-after-same-line-method-static-computed-names.html
language/statements/class/fields-after-same-line-method-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-method-static-literal-names.html
language/statements/class/fields-after-same-line-method-string-literal-names.html
language/statements/class/fields-after-same-line-static-async-gen-computed-names.html
language/statements/class/fields-after-same-line-static-async-gen-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-async-gen-literal-names.html
language/statements/class/fields-after-same-line-static-async-gen-static-computed-names.html
language/statements/class/fields-after-same-line-static-async-gen-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-async-gen-static-literal-names.html
language/statements/class/fields-after-same-line-static-async-gen-string-literal-names.html
language/statements/class/fields-after-same-line-static-async-method-computed-names.html
language/statements/class/fields-after-same-line-static-async-method-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-async-method-literal-names.html
language/statements/class/fields-after-same-line-static-async-method-static-computed-names.html
language/statements/class/fields-after-same-line-static-async-method-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-async-method-static-literal-names.html
language/statements/class/fields-after-same-line-static-async-method-string-literal-names.html
language/statements/class/fields-after-same-line-static-gen-computed-names.html
language/statements/class/fields-after-same-line-static-gen-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-gen-literal-names.html
language/statements/class/fields-after-same-line-static-gen-static-computed-names.html
language/statements/class/fields-after-same-line-static-gen-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-gen-static-literal-names.html
language/statements/class/fields-after-same-line-static-gen-string-literal-names.html
language/statements/class/fields-after-same-line-static-method-computed-names.html
language/statements/class/fields-after-same-line-static-method-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-method-literal-names.html
language/statements/class/fields-after-same-line-static-method-static-computed-names.html
language/statements/class/fields-after-same-line-static-method-static-computed-symbol-names.html
language/statements/class/fields-after-same-line-static-method-static-literal-names.html
language/statements/class/fields-after-same-line-static-method-string-literal-names.html
language/statements/class/fields-computed-name-propname-constructor.html
language/statements/class/fields-computed-name-static-propname-constructor.html
language/statements/class/fields-computed-name-static-propname-prototype.html
language/statements/class/fields-computed-variable-name-propname-constructor.html
language/statements/class/fields-computed-variable-name-static-propname-constructor.html
language/statements/class/fields-computed-variable-name-static-propname-prototype.html
language/statements/class/fields-multiple-stacked-definitions-computed-names.html
language/statements/class/fields-multiple-stacked-definitions-computed-symbol-names.html
language/statements/class/fields-multiple-stacked-definitions-literal-names.html
language/statements/class/fields-multiple-stacked-definitions-static-computed-names.html
language/statements/class/fields-multiple-stacked-definitions-static-computed-symbol-names.html
language/statements/class/fields-multiple-stacked-definitions-static-literal-names.html
language/statements/class/fields-multiple-stacked-definitions-string-literal-names.html
language/statements/class/fields-new-no-sc-line-method-computed-names.html
language/statements/class/fields-new-no-sc-line-method-computed-symbol-names.html
language/statements/class/fields-new-no-sc-line-method-literal-names.html
language/statements/class/fields-new-no-sc-line-method-static-computed-names.html
language/statements/class/fields-new-no-sc-line-method-static-computed-symbol-names.html
language/statements/class/fields-new-no-sc-line-method-static-literal-names.html
language/statements/class/fields-new-no-sc-line-method-string-literal-names.html
language/statements/class/fields-new-sc-line-gen-computed-names.html
language/statements/class/fields-new-sc-line-gen-computed-symbol-names.html
language/statements/class/fields-new-sc-line-gen-literal-names.html
language/statements/class/fields-new-sc-line-gen-static-computed-names.html
language/statements/class/fields-new-sc-line-gen-static-computed-symbol-names.html
language/statements/class/fields-new-sc-line-gen-static-literal-names.html
language/statements/class/fields-new-sc-line-gen-string-literal-names.html
language/statements/class/fields-new-sc-line-method-computed-names.html
language/statements/class/fields-new-sc-line-method-computed-symbol-names.html
language/statements/class/fields-new-sc-line-method-literal-names.html
language/statements/class/fields-new-sc-line-method-static-computed-names.html
language/statements/class/fields-new-sc-line-method-static-computed-symbol-names.html
language/statements/class/fields-new-sc-line-method-static-literal-names.html
language/statements/class/fields-new-sc-line-method-string-literal-names.html
language/statements/class/fields-regular-definitions-computed-names.html
language/statements/class/fields-regular-definitions-computed-symbol-names.html
language/statements/class/fields-regular-definitions-literal-names.html
language/statements/class/fields-regular-definitions-static-computed-names.html
language/statements/class/fields-regular-definitions-static-computed-symbol-names.html
language/statements/class/fields-regular-definitions-static-literal-names.html
language/statements/class/fields-regular-definitions-string-literal-names.html
language/statements/class/fields-same-line-async-gen-computed-names.html
language/statements/class/fields-same-line-async-gen-computed-symbol-names.html
language/statements/class/fields-same-line-async-gen-literal-names.html
language/statements/class/fields-same-line-async-gen-static-computed-names.html
language/statements/class/fields-same-line-async-gen-static-computed-symbol-names.html
language/statements/class/fields-same-line-async-gen-static-literal-names.html
language/statements/class/fields-same-line-async-gen-string-literal-names.html
language/statements/class/fields-same-line-async-method-computed-names.html
language/statements/class/fields-same-line-async-method-computed-symbol-names.html
language/statements/class/fields-same-line-async-method-literal-names.html
language/statements/class/fields-same-line-async-method-static-computed-names.html
language/statements/class/fields-same-line-async-method-static-computed-symbol-names.html
language/statements/class/fields-same-line-async-method-static-literal-names.html
language/statements/class/fields-same-line-async-method-string-literal-names.html
language/statements/class/fields-same-line-gen-computed-names.html
language/statements/class/fields-same-line-gen-computed-symbol-names.html
language/statements/class/fields-same-line-gen-literal-names.html
language/statements/class/fields-same-line-gen-static-computed-names.html
language/statements/class/fields-same-line-gen-static-computed-symbol-names.html
language/statements/class/fields-same-line-gen-static-literal-names.html
language/statements/class/fields-same-line-gen-string-literal-names.html
language/statements/class/fields-same-line-method-computed-names.html
language/statements/class/fields-same-line-method-computed-symbol-names.html
language/statements/class/fields-same-line-method-literal-names.html
language/statements/class/fields-same-line-method-static-computed-names.html
language/statements/class/fields-same-line-method-static-computed-symbol-names.html
language/statements/class/fields-same-line-method-static-literal-names.html
language/statements/class/fields-same-line-method-string-literal-names.html
language/statements/class/fields-wrapped-in-sc-computed-names.html
language/statements/class/fields-wrapped-in-sc-computed-symbol-names.html
language/statements/class/fields-wrapped-in-sc-literal-names.html
language/statements/class/fields-wrapped-in-sc-static-computed-names.html
language/statements/class/fields-wrapped-in-sc-static-computed-symbol-names.html
language/statements/class/fields-wrapped-in-sc-static-literal-names.html
language/statements/class/fields-wrapped-in-sc-string-literal-names.html
language/statements/class/static-classelementname-abrupt-completion.html
```

Comments:

These tests depend on the features "[computed-property-names, generators, class-fields]". Both _computer-property-names_ and _class-fields_ are not supported yet in Firefox.

---
```
SyntaxError: redeclaration of let test262Let
language/global-code/script-decl-lex-lex.html
language/global-code/script-decl-var-collision.html
```
---
```
SyntaxError: redeclaration of non-configurable global property test262NonConfigurable
language/global-code/script-decl-lex-restricted-global.html
```
---
```
SyntaxError: redeclaration of var test262Var
language/global-code/script-decl-lex-var.html
```
---
```
SyntaxError: unexpected token: string literal
language/module-code/eval-rqstd-abrupt.html
language/module-code/eval-rqstd-once.html
language/module-code/eval-rqstd-order.html
language/module-code/eval-self-once.html
language/module-code/instn-once.html
language/module-code/instn-same-global.html
language/module-code/instn-uniq-env-rec.html
```
---
```
TypeError: can't prevent extensions on this proxy object
language/global-code/script-decl-func-err-non-extensible.html
language/global-code/script-decl-func.html
language/global-code/script-decl-lex.html
language/global-code/script-decl-var-err.html
language/global-code/script-decl-var.html
```
---
```
TypeError: cannot declare global binding `data1': property must be configurable or both writable and enumerable
language/global-code/script-decl-func-err-non-configurable.html
```
---
```
uncaught exception: Test262Error: #1: var __evaluated =  eval("for(count=0;;) {if (count===supreme)break;else count++; }"); does not lead to throwing exception
language/statements/for/S12.6.3_A9.1.html
```
---
```
uncaught exception: Test262Error: #1: var __evaluated =  eval("for(var count=0;;) {if (count===supreme)break;else count++; }"); does not lead to throwing exception
language/statements/for/S12.6.3_A9.html
```
---
```
uncaught exception: Test262Error: Binding is created but not initialized. Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/instn-named-bndng-dflt-cls.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«
language/expressions/template-literal/tv-null-character-escape-sequence.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object Object]», «[object Object]») to be true
language/expressions/super/realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«true», «false») to be true
language/expressions/assignment/fn-name-lhs-cover.html
language/expressions/assignment/fn-name-lhs-member.html
language/expressions/function/name.html
language/expressions/generators/name.html
```
---
```
uncaught exception: Test262Error: Expected a DummyError but got a Test262Error
language/expressions/assignment/S11.13.1_A7_T3.html
```
---
```
uncaught exception: Test262Error: Expected a DummyError but got a TypeError
language/expressions/postfix-decrement/S11.3.2_A6_T1.html
language/expressions/postfix-decrement/S11.3.2_A6_T2.html
language/expressions/postfix-increment/S11.3.1_A6_T1.html
language/expressions/postfix-increment/S11.3.1_A6_T2.html
language/expressions/prefix-decrement/S11.4.5_A6_T1.html
language/expressions/prefix-decrement/S11.4.5_A6_T2.html
language/expressions/prefix-increment/S11.4.4_A6_T1.html
language/expressions/prefix-increment/S11.4.4_A6_T2.html
```
---
```
uncaught exception: Test262Error: Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/instn-named-bndng-dflt-named.html
language/module-code/instn-named-bndng-dflt-star.html
language/module-code/namespace/internals/get-str-found-uninit.html
```
---
```
uncaught exception: Test262Error: Expected a TypeError but got a Test262Error
language/expressions/assignment/S11.13.1_A7_T1.html
language/expressions/assignment/S11.13.1_A7_T2.html
language/expressions/compound-assignment/S11.13.2_A7.10_T1.html
language/expressions/compound-assignment/S11.13.2_A7.10_T2.html
language/expressions/compound-assignment/S11.13.2_A7.11_T1.html
language/expressions/compound-assignment/S11.13.2_A7.11_T2.html
language/expressions/compound-assignment/S11.13.2_A7.1_T1.html
language/expressions/compound-assignment/S11.13.2_A7.1_T2.html
language/expressions/compound-assignment/S11.13.2_A7.2_T1.html
language/expressions/compound-assignment/S11.13.2_A7.2_T2.html
language/expressions/compound-assignment/S11.13.2_A7.3_T1.html
language/expressions/compound-assignment/S11.13.2_A7.3_T2.html
language/expressions/compound-assignment/S11.13.2_A7.4_T1.html
language/expressions/compound-assignment/S11.13.2_A7.4_T2.html
language/expressions/compound-assignment/S11.13.2_A7.5_T1.html
language/expressions/compound-assignment/S11.13.2_A7.5_T2.html
language/expressions/compound-assignment/S11.13.2_A7.6_T1.html
language/expressions/compound-assignment/S11.13.2_A7.6_T2.html
language/expressions/compound-assignment/S11.13.2_A7.7_T1.html
language/expressions/compound-assignment/S11.13.2_A7.7_T2.html
language/expressions/compound-assignment/S11.13.2_A7.8_T1.html
language/expressions/compound-assignment/S11.13.2_A7.8_T2.html
language/expressions/compound-assignment/S11.13.2_A7.9_T1.html
language/expressions/compound-assignment/S11.13.2_A7.9_T2.html
```
---
```
uncaught exception: Test262Error: Should not access the `next` method after the iteration prologue.
language/statements/for-of/iterator-next-reference.html
```
---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['1', '2', 'length', 'prototype', 'a', 'c', 'name'])` returns `true`
language/computed-property-names/class/static/method-number.html
```
---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['length', 'prototype', 'a', 'b', 'c', 'd', 'name'])` returns `true`
language/computed-property-names/class/static/method-string.html
```
---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['length', 'prototype', 'a', 'c', 'name'])` returns `true`
language/computed-property-names/class/static/method-symbol.html
```
---
```
uncaught exception: Test262Error: binding is created but not initialized Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/instn-iee-bndng-cls.html
language/module-code/instn-iee-bndng-const.html
language/module-code/instn-iee-bndng-let.html
language/module-code/instn-named-bndng-cls.html
language/module-code/instn-named-bndng-const.html
language/module-code/instn-named-bndng-dflt-expr.html
language/module-code/instn-named-bndng-let.html
```
---
```
uncaught exception: Test262Error: binding unmodified: local1 Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/namespace/internals/delete-exported-uninit.html
```
---
```
uncaught exception: Test262Error: hasOwnProperty: local1 Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/namespace/internals/get-own-property-str-found-uninit.html
```
---