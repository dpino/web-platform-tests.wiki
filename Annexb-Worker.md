## Worker

* Distinct errors: 7
* Total files: 37

There are 4 errors more respect IFrame.

---
```
TypeError: initialBV is not a function
language/eval-code/indirect/global-block-decl-eval-global-block-scoping.html
language/eval-code/indirect/global-if-decl-else-decl-a-eval-global-block-scoping.html
language/eval-code/indirect/global-if-decl-else-decl-b-eval-global-block-scoping.html
language/eval-code/indirect/global-if-decl-else-stmt-eval-global-block-scoping.html
language/eval-code/indirect/global-if-decl-no-else-eval-global-block-scoping.html
language/eval-code/indirect/global-if-stmt-else-decl-eval-global-block-scoping.html
language/eval-code/indirect/global-switch-case-eval-global-block-scoping.html
language/eval-code/indirect/global-switch-dflt-eval-global-block-scoping.html
```

Comments:

Original source: _annexB/language/eval-code/indirect/global-block-decl-eval-global-block-scoping.js_

```
// This file was procedurally generated from the following sources:
// - src/annex-b-fns/eval-global-block-scoping.case
// - src/annex-b-fns/eval-global/indirect-block.template
/*---
description: A block-scoped binding is created (Block statement in eval code containing a function declaration)
esid: sec-web-compat-evaldeclarationinstantiation
es6id: B.3.3.3
flags: [generated, noStrict]
info: |
    13.2.14 Runtime Semantics: BlockDeclarationInstantiation

    [...]
    4. For each element d in declarations do
       a. For each element dn of the BoundNames of d do
          i. If IsConstantDeclaration of d is true, then
             [...]
          ii. Else,
              2. Perform ! envRec.CreateMutableBinding(dn, false).

       b. If d is a GeneratorDeclaration production or a FunctionDeclaration
          production, then
          i. Let fn be the sole element of the BoundNames of d.
          ii. Let fo be the result of performing InstantiateFunctionObject for
              d with argument env.
          iii. Perform envRec.InitializeBinding(fn, fo). 
---*/
var initialBV, currentBV;

(0,eval)(
  '{ function f() { initialBV = f; f = 123; currentBV = f; return "decl"; } }'
);

f();

assert.sameValue(
  initialBV(),
  'decl',
  'Block-scoped binding value is function object at execution time'
);
assert.sameValue(currentBV, 123, 'Block-scoped binding is mutable');
assert.sameValue(
  f(),
  'decl',
  'Block-scoped binding is independent of outer var-scoped binding'
);
```

The test complains it cannot find function `initialBV`. I think the problem has to do with the resolution of the global scope (window) inside workers. I have noticed that all the tests that have global on its name fail when run in a Worker context.

---
```
uncaught exception: Test262Error: Expected SameValue(«first declaration», «second declaration») to be true
language/eval-code/indirect/global-block-decl-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-if-decl-else-decl-a-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-if-decl-else-decl-b-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-if-decl-else-stmt-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-if-decl-no-else-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-if-stmt-else-decl-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-switch-case-eval-global-existing-block-fn-update.html
language/eval-code/indirect/global-switch-dflt-eval-global-existing-block-fn-update.html
```

---
```
uncaught exception: Test262Error: Expected a TypeError but got a Error
language/expressions/yield/star-iterable-return-emulates-undefined-throws-when-called.html
language/statements/for-of/iterator-close-return-emulates-undefined-throws-when-called.html
```

Comments:

The test depends on IsHTMLDDA which is not available in a Worker context since it returns `document.all` and the DOM is not available in Workers.

---
```
uncaught exception: Test262Error: obj should have an own property f
language/eval-code/direct/global-block-decl-eval-global-init.html
language/eval-code/direct/global-if-decl-else-decl-a-eval-global-init.html
language/eval-code/direct/global-if-decl-else-decl-b-eval-global-init.html
language/eval-code/direct/global-if-decl-else-stmt-eval-global-init.html
language/eval-code/direct/global-if-decl-no-else-eval-global-init.html
language/eval-code/direct/global-if-stmt-else-decl-eval-global-init.html
language/eval-code/direct/global-switch-case-eval-global-init.html
language/eval-code/direct/global-switch-dflt-eval-global-init.html
language/global-code/block-decl-global-init.html
language/global-code/if-decl-else-decl-a-global-init.html
language/global-code/if-decl-else-decl-b-global-init.html
language/global-code/if-decl-else-stmt-global-init.html
language/global-code/if-decl-no-else-global-init.html
language/global-code/if-stmt-else-decl-global-init.html
language/global-code/switch-case-global-init.html
language/global-code/switch-dflt-global-init.html
```

Comments:

See `TypeError: initialBV is not a function`.

## Strict mode

There are no differences respect non-strict mode.