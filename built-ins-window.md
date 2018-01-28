**Window**

* Distinct errors: 54
* Total files: 623

There's one error more respect IFrame results.

---

```
SyntaxError: unterminated string literal
js/test262/built-ins/String/prototype/replace/S15.5.4.11_A2_T10.html

```
Comments:

It's a false negative. When running the test individually it runs OK for Window, both strict and non-strict modes. The test fail for Worker and SharedWorker agents though.