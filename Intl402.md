**Intl402**

IFrame:
* Distinct errors: 3
* Total files: 5

```
uncaught exception: Test262Error: Expected SameValue(«true», «false») to be true
intl402/Collator/prototype/compare/compare-function-name.html
intl402/DateTimeFormat/prototype/format/format-function-name.html
intl402/NumberFormat/prototype/format/format-function-name.html
```

---

```
uncaught exception: Test262Error: Formatted value for 123.44500, en-US-u-nu-arab and options {"useGrouping":false,"minimumSignificantDigits":3,"maximumSignificantDigits":5} is ١٢٣٫٤٥; expected ١٢٣٫٤٤.
intl402/NumberFormat/prototype/format/11.3.2_TRP.html
```

---

```
uncaught exception: Test262Error: Formatted value for 12344501000000000000000000000000000, en-US-u-nu-arab and options {"useGrouping":false,"minimumIntegerDigits":3,"minimumFractionDigits":1,"maximumFractionDigits":3} is ١٢٣٤٤٥٠١٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٠٫٠; expected ١٢٣٤٤٥٠١٠٠٠٠٠٠٠٠٠٤٨٧٨١٥٤٤٤٦٧٨٣١١٩٣٦٫٠.
intl402/NumberFormat/prototype/format/11.3.2_TRF.html
```