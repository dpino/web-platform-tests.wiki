**Language**

IFrame:

* Distinct errors: 28
* Total files: 599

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
SyntaxError: import declarations may only appear at top level of a module
js/test262/language/module-code/eval-rqstd-abrupt.html
js/test262/language/module-code/eval-self-once.html                                     
js/test262/language/module-code/instn-iee-bndng-cls.html
js/test262/language/module-code/instn-iee-bndng-const.html                              
js/test262/language/module-code/instn-named-bndng-cls.html                              
js/test262/language/module-code/instn-star-ambiguous.html                               
js/test262/language/module-code/instn-star-iee-cycle.html
```

Comments:

The errors are false negatives. They don't happen if running the tests individually or running only the IFrame tests.

---

```
SyntaxError: import not found: default
js/test262/language/module-code/instn-named-bndng-dflt-cls.html                         
```

Comments:

The errors are false negatives. They don't happen if running the tests individually or running only the IFrame tests.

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

Comments:

This error is caused due to a not correct implementation of `evalScript`. The function adds a snippet of JavaScript code to a script element created on the fly and appended to `document.body`. The test checks whether `evalScript` launched a SyntaxError on adding the code. The issue is that in the implementation of `evalScript` appending an script element to `document.body` is a synchronous operation, however evaluation that code and returning a result is an asychronous operation.

I have explored other ways of implementing `evalScript`. I tried out `eshost` implementation, which didn't work to fix this case. I also implement a version that serializes the operations using a promise, but it didn't work either. One last thing I want to try is to rewrite the test using promises.

---
```
SyntaxError: redeclaration of non-configurable global property test262NonConfigurable
language/global-code/script-decl-lex-restricted-global.html
```

Comments:

See above.

---
```
SyntaxError: redeclaration of var test262Var
language/global-code/script-decl-lex-var.html
```

Comments:

See above.

---

```
TypeError: can't prevent extensions on this proxy object
language/global-code/script-decl-func-err-non-extensible.html
language/global-code/script-decl-func.html
language/global-code/script-decl-lex.html
language/global-code/script-decl-var-err.html
language/global-code/script-decl-var.html
```

Comments:

Original file: language/global-code/script-decl-func-err-non-extensible.js

```javascript
/*
esid: sec-globaldeclarationinstantiation
es6id: 15.1.8
description: >
  Declaration of function when there is no corresponding global property and
  the global object is non-extensible
info: |
  [...]
  9. Let declaredFunctionNames be a new empty List.
  10. For each d in varDeclarations, in reverse list order do
      a. If d is neither a VariableDeclaration or a ForBinding, then
         i. Assert: d is either a FunctionDeclaration or a
            GeneratorDeclaration.
         ii. NOTE If there are multiple FunctionDeclarations for the same name,
             the last declaration is used.
         iii. Let fn be the sole element of the BoundNames of d.
         iv. If fn is not an element of declaredFunctionNames, then
             1. Let fnDefinable be ? envRec.CanDeclareGlobalFunction(fn).
             2. If fnDefinable is false, throw a TypeError exception.

  8.1.1.4.16 CanDeclareGlobalFunction

  1. Let envRec be the global Environment Record for which the method was
     invoked.
  2. Let ObjRec be envRec.[[ObjectRecord]].
  3. Let globalObject be the binding object for ObjRec.
  4. Let existingProp be ? globalObject.[[GetOwnProperty]](N).
  5. If existingProp is undefined, return ? IsExtensible(globalObject).
---*/

var executed = false;

Object.preventExtensions(this);

assert.throws(TypeError, function() {
  $262.evalScript('executed = true; function test262() {}');
});

assert.sameValue(executed, false);
```

When running the test in a browser (Firefox, Chrome) a TypeError is launched in line:

```javacript
Object.preventExtensions(this);
```

---

```
TypeError: cannot declare global binding `data1': property must be configurable or both writable and enumerable
language/global-code/script-decl-func-err-non-configurable.html
```

Comments:

`assertThrows` cannot catch Error launched by `evalScript`.

---
```
uncaught exception: Test262Error: #1: var __evaluated =  eval("for(count=0;;) {if (count===supreme)break;else count++; }"); does not lead to throwing exception
language/statements/for/S12.6.3_A9.1.html
```

Comments:

Original test: language/statements/for/S12.6.3_A9.1.js

```javascript
// Copyright 2009 the Sputnik authors.  All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
info: >
    The result of evaluating "for( ExpNoIn;Exp;Exp)" loop is returning
    (normal, evalValue, empty)
es5id: 12.6.3_A9.1
description: Using eval
---*/

var supreme, count;
supreme=5;

//////////////////////////////////////////////////////////////////////////////
//CHECK#
try {
    var __evaluated =  eval("for(count=0;;) {if (count===supreme)break;else count++; }");
    if (__evaluated !== void 0) {
        $ERROR('#1: __evaluated === 4. Actual:  __evaluated ==='+ __evaluated  );
    }
} catch (e) {
    $ERROR('#1: var __evaluated =  eval("for(count=0;;) {if (count===supreme)break;else count++; }"); does not lead to throwing exception');
}
```
When running the test in Firefox the result of __evaluated is !== 0, so the _then_ branch is taken throwing an error that is caught by the `catch` statement and reported. 

When running the test in Chrome it runs as expected.

---
```
uncaught exception: Test262Error: #1: var __evaluated =  eval("for(var count=0;;) {if (count===supreme)break;else count++; }"); does not lead to throwing exception
language/statements/for/S12.6.3_A9.html
```

Comments:

The tests works as expected in Chrome.

---
```
uncaught exception: Test262Error: Binding is created but not initialized. Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/instn-named-bndng-dflt-cls.html
```

Comments:

Original test:

```javascript
// Copyright (C) 2016 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
description: >
    Imported binding reflects state of exported default binding ("anonymous"
    class declaration)
esid: sec-moduledeclarationinstantiation
info: |
    [...]
    17. For each element d in lexDeclarations do
        a. For each element dn of the BoundNames of d do
           i. If IsConstantDeclaration of d is true, then
              [...]
           ii. Else,
               1. Perform ! envRec.CreateMutableBinding(dn, false).
           iii. If d is a GeneratorDeclaration production or a
                FunctionDeclaration production, then
                1. Let fo be the result of performing InstantiateFunctionObject
                   for d with argument env.
                2. Call envRec.InitializeBinding(dn, fo).
    [...]

    14.5 Class Definitions

    Syntax

    ClassDeclaration[Yield, Default]:

        class BindingIdentifier[?Yield] ClassTail[?Yield]
        [+Default] class ClassTail[?Yield]
flags: [module]
---*/

assert.throws(ReferenceError, function() {
  typeof C;
}, 'Binding is created but not initialized.');

export default class {};
import C from './instn-named-bndng-dflt-cls.js';

```

The tests expects that a ReferenceError is thrown when checking for `typeof C`. At the time of the check module C should be imported but not initialized yet. This doesn't seem to be the case though.

```

```

---
```
uncaught exception: Test262Error: Expected SameValue(«
language/expressions/template-literal/tv-null-character-escape-sequence.html
```

Comments:

```javascript
// Copyright (C) 2014 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
es6id: 11.8.6.1
description: Template values of the null character escape sequence
info: >
    The TV of TemplateCharacter :: \ EscapeSequence is the SV of
    EscapeSequence.
    The TRV of EscapeSequence :: 0 is the code unit value 0x0030.
---*/

var calls = 0;

(function(s) {
  calls++;
  assert.sameValue(s[0], '^@');
  assert.sameValue(s.raw[0], '\\0');
})`\0`;
assert.sameValue(calls, 1);
```

Error also happens when running the test in Chrome, however the error message is more meaningful:

```javascript
Uncaught Test262Error: Expected SameValue(«», «�») to be true
```

It seems the error is in the line that checks whether \0 is equals to ^@:

```javascript
  assert.sameValue(s[0], '^@');
```

The other check works OK.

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

Comments:

```javascript
// Copyright (C) 2015 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
es6id: 12.14.4
description: Left-hand side as a CoverParenthesizedExpression
info: >
    AssignmentExpression[In, Yield] :
        LeftHandSideExpression[?Yield] = AssignmentExpression[?In, ?Yield]

    1. If LeftHandSideExpression is neither an ObjectLiteral nor an
       ArrayLiteral, then
       [...]
       e. If IsAnonymousFunctionDefinition(AssignmentExpression) and
          IsIdentifierRef of LeftHandSideExpression are both true, then

          i. Let hasNameProperty be HasOwnProperty(rval, "name").
          ii. ReturnIfAbrupt(hasNameProperty).
          iii. If hasNameProperty is false, perform SetFunctionName(rval,
               GetReferencedName(lref)).
---*/

var fn;

(fn) = function() {};

assert.sameValue(Object.hasOwnProperty.call(fn, 'name'), false);
```

The assert statement expects `fn` doesn't have a property called `name` defined but that's not the case. The test also fails in Chrome.

---
```
uncaught exception: Test262Error: Expected a DummyError but got a Test262Error
language/expressions/assignment/S11.13.1_A7_T3.html
```

Comments:

Original source:

```javascript
// Copyright (C) 2015 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
info: Assignment Operator evaluates its operands from left to right.
description: >
    The left-hand side expression is evaluated before the right-hand side.
    Left-hand side expression is MemberExpression: base[prop]. Evaluating
    ToPropertyKey(prop) throws an error.
---*/

function DummyError() { }

assert.throws(DummyError, function() {
  var base = {};
  var prop = {
    toString: function() {
      throw new DummyError();
    }
  };
  var expr = function() {
    $ERROR("right-hand side expression evaluated");
  };

  base[prop] = expr();
});
```

On evaluation expression, `base[prop] = expr();` the test expects to coerce `prop` to a string which should throw a DummyError, however it seems the cast doesn't happen. Since `expr()` is evaluated instead, a Test262Error is thrown instead.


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

Comments:

Original source:

```javascript
// Copyright (C) 2015 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
info: Operator x-- evaluates its reference expression once.
description: >
    The operand expression is evaluated exactly once. Operand expression is
    MemberExpression: base[prop]. base is the null value.
---*/

function DummyError() { }

assert.throws(DummyError, function() {
  var base = null;
  var prop = function() {
    throw new DummyError();
  };

  base[prop()]--;
});

assert.throws(TypeError, function() {
  var base = null;
  var prop = {
    toString: function() {
      $ERROR("property key evaluated");
    }
  };

  base[prop]--;
});
```

The test expects that the evaluation of `prop()` in the expression `base[prop()]` is evaluated before `base` is dereferenced. However that doesn't seem to be the case. Variable `base` is evaluated first. Since `base` is null but is treated as an object a `TypeError` is thrown.
---
```
uncaught exception: Test262Error: Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/instn-named-bndng-dflt-named.html
language/module-code/instn-named-bndng-dflt-star.html
language/module-code/namespace/internals/get-str-found-uninit.html
```

Comments:

Original source:

```javascript
// Copyright (C) 2016 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
description: >
    An ImportClause may contain both an ImportedDefaultBinding and NamedImports
esid: sec-imports
info: |
    Syntax

    ImportClause:
      ImportedDefaultBinding
      NameSpaceImport
      NamedImports
      ImportedDefaultBinding , NameSpaceImport
      ImportedDefaultBinding , NamedImports
flags: [module]
---*/

assert.throws(ReferenceError, function() {
  typeof x;
});

assert.sameValue(y, undefined);

export default 3;
export var attr;
import x, { attr as y } from './instn-named-bndng-dflt-named.js';
```

The test expects that the evaluation of `typeof x` throws a `ReferenceError`, however not exception is thrown at all. Evaluating a non-existing variable in JavaScript throws a `ReferenceError`, but when `typeof` evaluates a non-existent variable it doesn't throw a `ReferenceError`, not even in strict mode.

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

Comments:

Original source: 

```javascript
// Copyright (C) 2015 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
info: Assignment Operator evaluates its operands from left to right.
description: >
    The left-hand side expression is evaluated before the right-hand side.
    Left-hand side expression is MemberExpression: base[prop]. base is the
    null value.
---*/

function DummyError() { }

assert.throws(DummyError, function() {
  var base = null;
  var prop = function() {
    throw new DummyError();
  };
  var expr = function() {
    $ERROR("right-hand side expression evaluated");
  };

  base[prop()] = expr();
});

assert.throws(TypeError, function() {
  var base = null;
  var prop = {
    toString: function() {
      $ERROR("property key evaluated");
    }
  };
  var expr = function() {
    $ERROR("right-hand side expression evaluated");
  };

  base[prop] = expr();
});

```

On the second, assert the evaluation of the statement `base[prop] = expr();` evaluates `expr()` before `base[prop]`. The evaluation of `expr()` throws an Test262Error. The test tries to prove that evaluation of assignments statements work left-to-right, but it seems right hand side expression are evaluated first.

---
```
uncaught exception: Test262Error: Should not access the `next` method after the iteration prologue.
language/statements/for-of/iterator-next-reference.html
```

Comments:

Original source: 

```javascript
// Copyright (C) 2013 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
esid: sec-getiterator
description: >
    The iterator's `next` method should be accessed only once with each
    iteration as per the `GetIterator` abstract operation (7.4.1).
features: [Symbol.iterator, for-of]
---*/

var iterable = {};
var iterator = {};
var iterationCount = 0;
var loadNextCount = 0;

iterable[Symbol.iterator] = function() {
  return iterator;
};

function next() {
  if (iterationCount) return { done: true };
  return { value: 45, done: false };
}
Object.defineProperty(iterator, 'next', {
  get() { loadNextCount++; return next; },
  configurable: true
});

for (var x of iterable) {
  assert.sameValue(x, 45);

  Object.defineProperty(iterator, 'next', {
    get: function() {
      throw new Test262Error(
          'Should not access the `next` method after the iteration prologue.');
    }
  });
  iterationCount++;
}
assert.sameValue(iterationCount, 1);
assert.sameValue(loadNextCount, 1);
```

The tests also fails in Chrome. Apparently `next()` is accessed on each iteration.

---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['1', '2', 'length', 'prototype', 'a', 'c', 'name'])` returns `true`
language/computed-property-names/class/static/method-number.html
```

Comments:

Original source: 

```javascript
/ Copyright (C) 2014 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
es6id: 12.2.5
description: >
    In a class, static computed property method names can be a number
includes: [compareArray.js]
---*/
class C {
  static a() { return 'A'; }
  static [1]() { return 'B'; }
  static c() { return 'C'; }
  static [2]() { return 'D'; }
}
assert.sameValue(C.a(), 'A', "`C.a()` returns `'A'`. Defined as `static a() { return 'A'; }`");
assert.sameValue(C[1](), 'B', "`C[1]()` returns `'B'`. Defined as `static [1]() { return 'B'; }`");
assert.sameValue(C.c(), 'C', "`C.c()` returns `'C'`. Defined as `static c() { return 'C'; }`");
assert.sameValue(C[2](), 'D', "`C[2]()` returns `'D'`. Defined as `static [2]() { return 'D'; }`");
assert(
  compareArray(Object.keys(C), []),
  "`compareArray(Object.keys(C), [])` returns `true`"
);
assert(
  compareArray(Object.getOwnPropertyNames(C), ['1', '2', 'length', 'prototype', 'a', 'c', 'name']),
  "`compareArray(Object.getOwnPropertyNames(C), ['1', '2', 'length', 'prototype', 'a', 'c', 'name'])` returns `true`"
);
```

I think the error message is wrong. It says:

```
Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['1', '2', 'length', 'prototype', 'a', 'c', 'name'])` returns `true`
```

When it should says "returns `false`", because `compareArray` checks whether two arrays are equal and `assert` throws an Test262Error when the expression evaluated is false.

Leaving that aside, the issue with the test is the array comparison. `Object.getOwnPropertyNames()` return the following array: `['1', '2', 'prototype', 'a', 'c', 'length', 'name']`. The test expects to find an array with the same values but in a different order. To fix the test the array should be sorted before comparing it (or make `compareArray` independent of array order).

---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['length', 'prototype', 'a', 'b', 'c', 'd', 'name'])` returns `true`
language/computed-property-names/class/static/method-string.html
```

See `language/computed-property-names/class/static/method-number.html`.

---
```
uncaught exception: Test262Error: `compareArray(Object.getOwnPropertyNames(C), ['length', 'prototype', 'a', 'c', 'name'])` returns `true`
language/computed-property-names/class/static/method-symbol.html
```

See `language/computed-property-names/class/static/method-number.html`.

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

See `language/module-code/instn-named-bndng-dflt-cls.html`.

---
```
uncaught exception: Test262Error: binding unmodified: local1 Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/namespace/internals/delete-exported-uninit.html
```

See `language/module-code/instn-named-bndng-dflt-cls.html`.

---
```
uncaught exception: Test262Error: hasOwnProperty: local1 Expected a ReferenceError to be thrown but no exception was thrown at all
language/module-code/namespace/internals/get-own-property-str-found-uninit.html
```

Comments:

Original source: 

```javascript
// Copyright (C) 2016 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
esid: sec-module-namespace-exotic-objects-getownproperty-p
description: >
    Behavior of the [[GetOwnProperty]] internal method with a string argument
    describing an uninitialized binding
info: |
    1. If Type(P) is Symbol, return OrdinaryGetOwnProperty(O, P).
    2. Let exports be the value of O's [[Exports]] internal slot.
    3. If P is not an element of exports, return undefined.
    4. Let value be ? O.[[Get]](P, O).
flags: [module]
features: [let]
---*/

import * as ns from './get-own-property-str-found-uninit.js';

assert.throws(ReferenceError, function() {
  Object.prototype.hasOwnProperty.call(ns, 'local1');
}, 'hasOwnProperty: local1');
assert.throws(ReferenceError, function() {
  Object.getOwnPropertyDescriptor(ns, 'local1');
}, 'getOwnPropertyDescriptor: local1');

assert.throws(ReferenceError, function() {
  Object.prototype.hasOwnProperty.call(ns, 'renamed');
}, 'hasOwnProperty: renamed');
assert.throws(ReferenceError, function() {
  Object.getOwnPropertyDescriptor(ns, 'renamed');
}, 'getOwnPropertyDescriptor: renamed');

assert.throws(ReferenceError, function() {
  Object.prototype.hasOwnProperty.call(ns, 'indirect');
}, 'hasOwnProperty: indirect');
assert.throws(ReferenceError, function() {
  Object.getOwnPropertyDescriptor(ns, 'indirect');
}, 'getOwnPropertyDescriptor: indirect');

assert.throws(ReferenceError, function() {
  Object.prototype.hasOwnProperty.call(ns, 'default');
}, 'hasOwnProperty: default');
assert.throws(ReferenceError, function() {
  Object.getOwnPropertyDescriptor(ns, 'default');
}, 'getOwnPropertyDescriptor: default');

export let local1 = 23;
let local2 = 45;
export { local2 as renamed };
export { local1 as indirect } from './get-own-property-str-found-uninit.js';
export default null;
```

The test expects a ReferenceError is thrown on evaluating the expression:

```javascript
assert.throws(ReferenceError, function() {
  Object.prototype.hasOwnProperty.call(ns, 'local1');
}, 'hasOwnProperty: local1');
```

However, checking that an object has an own property defined doesn't throw a `ReferenceError`.

## Strict mode

There's one extra error.

```
too much recursion
js/test262/language/statements/try/tco-catch-finally.html
js/test262/language/statements/try/tco-catch.html
js/test262/language/statements/try/tco-finally.html
```

// Copyright (C) 2016 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
description: Statement within statement is a candidate for tail-call optimization.
esid: static-semantics-hasproductionintailposition
flags: [onlyStrict]
features: [tail-call-optimization]
includes: [tcoHelper.js]
---*/

Comments:

Original source: _js/test262/language/statements/try/tco-catch-finally.js_

```javascript
var callCount = 0;
(function f(n) {
  if (n === 0) {
    callCount += 1
    return;
  }
  try { } catch (err) { } finally {
    return f(n - 1);
  }
}($MAX_ITERATIONS));
assert.sameValue(callCount, 1);
```

On running the test in Chrome it fails with a different error message:

```
Uncaught RangeError: Maximum call stack size exceeded
```

$MAX_ITERATIONS is a variable defined in `tcoHelper`. It has a value of 100000.