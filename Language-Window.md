**Window**

* Distinct errors: 28
* Total files: 609

The error messages are the same as IFrame. However, it's reported that 10 tests more failed.

---

```
SyntaxError: export declarations may only appear at top level of a module
js/test262/language/module-code/eval-export-cls-semi.html
js/test262/language/module-code/eval-export-dflt-expr-in.html
js/test262/language/module-code/instn-iee-iee-cycle.html
js/test262/language/module-code/instn-local-bndng-export-cls.html
js/test262/language/module-code/parse-export-empty.html
```

Comments:

The test results are false negative. When running the tests individually they pass.

---

```
SyntaxError: import declarations may only appear at top level of a module
js/test262/language/module-code/instn-iee-bndng-gen.html
js/test262/language/module-code/instn-iee-bndng-var.html
js/test262/language/module-code/instn-named-star-cycle.html
js/test262/language/module-code/instn-star-props-dflt-keep-indirect.html
js/test262/language/module-code/instn-star-star-cycle.html
```

Comments:

I run `js/test262/language/module-code/instn-iee-bndng-gen.html` individually. It reported an error on Window. However, I commented both the Worker and SharedWorker tests and the Window test passed. So there might be something from Worker and SharedWorker tests that it's affecting the results of Window, specially in `module-code` tests, since it doesn't happen in other tests.