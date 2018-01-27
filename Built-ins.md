Target browser: Firefox Nightly 60.0a1 (2018-01-26).

IFrame:
* Distinct errors: 78
* Total files: 688

```
ReferenceError: BigInt is not defined
built-ins/BigInt/asIntN/asIntN.html
built-ins/BigInt/asIntN/length.html
built-ins/BigInt/asIntN/name.html
built-ins/BigInt/asUintN/asUintN.html
built-ins/BigInt/asUintN/length.html
built-ins/BigInt/asUintN/name.html
built-ins/BigInt/length.html
built-ins/BigInt/name.html
built-ins/BigInt/parseInt/length.html
built-ins/BigInt/parseInt/mixed-case-signed.html
built-ins/BigInt/parseInt/mixed-case-unsigned.html
built-ins/BigInt/parseInt/name.html
built-ins/BigInt/parseInt/no-prototype.html
built-ins/BigInt/parseInt/prop-desc.html
built-ins/BigInt/parseInt/trailing-invalid-digit-lc.html
built-ins/BigInt/parseInt/trailing-invalid-digit-uc.html
built-ins/BigInt/parseInt/trailing-non-digit-and-digit.html
built-ins/BigInt/parseInt/trailing-non-digit-lc.html
built-ins/BigInt/parseInt/trailing-non-digit-uc.html
built-ins/BigInt/proto.html
built-ins/BigInt/prototype/constructor.html
built-ins/BigInt/prototype/prop-desc.html
built-ins/BigInt/prototype/proto.html
built-ins/BigInt/prototype/toString/length.html
built-ins/BigInt/prototype/toString/name.html
built-ins/BigInt/prototype/toString/prop-desc.html
built-ins/BigInt/prototype/valueOf/length.html
built-ins/BigInt/prototype/valueOf/name.html
built-ins/BigInt/prototype/valueOf/prop-desc.html
built-ins/BigInt/prototype/valueOf/this-value-invalid-object-throws.html
built-ins/BigInt/prototype/valueOf/this-value-invalid-primitive-throws.html
built-ins/DataView/prototype/setBigInt64/set-values-return-undefined.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
ReferenceError: BigInt64Array is not defined
built-ins/TypedArrays/BigInt64Array/BYTES_PER_ELEMENT.html
built-ins/TypedArrays/BigInt64Array/length.html
built-ins/TypedArrays/BigInt64Array/name.html
built-ins/TypedArrays/BigInt64Array/proto.html
built-ins/TypedArrays/BigInt64Array/prototype.html
built-ins/TypedArrays/BigInt64Array/prototype/BYTES_PER_ELEMENT.html
built-ins/TypedArrays/BigInt64Array/prototype/constructor.html
built-ins/TypedArrays/BigInt64Array/prototype/proto.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
ReferenceError: BigUint64Array is not defined
built-ins/TypedArrays/BigUint64Array/BYTES_PER_ELEMENT.html
built-ins/TypedArrays/BigUint64Array/length.html
built-ins/TypedArrays/BigUint64Array/name.html
built-ins/TypedArrays/BigUint64Array/proto.html
built-ins/TypedArrays/BigUint64Array/prototype.html
built-ins/TypedArrays/BigUint64Array/prototype/BYTES_PER_ELEMENT.html
built-ins/TypedArrays/BigUint64Array/prototype/constructor.html
built-ins/TypedArrays/BigUint64Array/prototype/proto.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
SyntaxError: identifier starts immediately after numeric literal
built-ins/BigInt/asIntN/arithmetic.html
built-ins/BigInt/asIntN/bigint-tobigint.html
built-ins/BigInt/asIntN/bits-toindex.html
built-ins/BigInt/asIntN/order-of-steps.html
built-ins/BigInt/asUintN/arithmetic.html
built-ins/BigInt/asUintN/bigint-tobigint.html
built-ins/BigInt/asUintN/bits-toindex.html
built-ins/BigInt/asUintN/order-of-steps.html
built-ins/BigInt/call-value-of-when-to-string-present.html
built-ins/BigInt/constructor-empty-string.html
built-ins/BigInt/constructor-from-binary-string.html
built-ins/BigInt/constructor-from-decimal-string.html
built-ins/BigInt/constructor-from-hex-string.html
built-ins/BigInt/constructor-from-octal-string.html
built-ins/BigInt/constructor-trailing-leading-spaces.html
built-ins/BigInt/issafeinteger-true.html
built-ins/BigInt/parseInt/all-decimal-digits.html
built-ins/BigInt/parseInt/arg-number.html
built-ins/BigInt/parseInt/arg-primitive-coercion.html
built-ins/BigInt/parseInt/arg-string-obj.html
built-ins/BigInt/parseInt/binary-negative.html
built-ins/BigInt/parseInt/binary.html
built-ins/BigInt/parseInt/decimal-negative.html
built-ins/BigInt/parseInt/hex-prefix-lc.html
built-ins/BigInt/parseInt/hex-prefix-uc.html
built-ins/BigInt/parseInt/hex.html
built-ins/BigInt/parseInt/leading-cr.html
built-ins/BigInt/parseInt/leading-ff.html
built-ins/BigInt/parseInt/leading-lf.html
built-ins/BigInt/parseInt/leading-ls.html
built-ins/BigInt/parseInt/leading-nbsp.html
built-ins/BigInt/parseInt/leading-ps.html
built-ins/BigInt/parseInt/leading-space.html
built-ins/BigInt/parseInt/leading-tab.html
built-ins/BigInt/parseInt/leading-vt.html
built-ins/BigInt/parseInt/leading-ws.html
built-ins/BigInt/parseInt/octal-prefix.html
built-ins/BigInt/parseInt/parseInt.html
built-ins/BigInt/parseInt/radix-boolean.html
built-ins/BigInt/parseInt/radix-int32.html
built-ins/BigInt/parseInt/radix-number-obj.html
built-ins/BigInt/parseInt/radix-primitive-coercion.html
built-ins/BigInt/parseInt/radix-string.html
built-ins/BigInt/parseInt/radix-undefined-or-null.html
built-ins/BigInt/parseInt/radix-undefined.html
built-ins/BigInt/parseInt/radix-zero.html
built-ins/BigInt/parseInt/trailing-code-point.html
built-ins/BigInt/prototype/Symbol.toStringTag.html
built-ins/BigInt/prototype/toString/radix-2-to-36.html
built-ins/BigInt/prototype/toString/radix-err.html
built-ins/BigInt/prototype/toString/string-is-code-units-of-decimal-digits-only.html
built-ins/BigInt/prototype/toString/thisbigintvalue-not-valid-throws.html
built-ins/BigInt/prototype/valueOf/return.html
built-ins/DataView/prototype/getBigInt64/return-value-clean-arraybuffer.html
built-ins/DataView/prototype/getBigInt64/return-values-custom-offset.html
built-ins/DataView/prototype/getBigInt64/return-values.html
built-ins/DataView/prototype/getBigInt64/to-boolean-littleendian.html
built-ins/DataView/prototype/getBigInt64/toindex-byteoffset.html
built-ins/DataView/prototype/getBigUint64/return-value-clean-arraybuffer.html
built-ins/DataView/prototype/getBigUint64/return-values-custom-offset.html
built-ins/DataView/prototype/getBigUint64/return-values.html
built-ins/DataView/prototype/getBigUint64/to-boolean-littleendian.html
built-ins/DataView/prototype/getBigUint64/toindex-byteoffset.html
built-ins/DataView/prototype/setBigInt64/detached-buffer.html
built-ins/DataView/prototype/setBigInt64/index-is-out-of-range.html
built-ins/DataView/prototype/setBigInt64/negative-byteoffset-throws.html
built-ins/DataView/prototype/setBigInt64/return-abrupt-from-tonumber-byteoffset-symbol.html
built-ins/DataView/prototype/setBigInt64/return-abrupt-from-tonumber-byteoffset.html
built-ins/DataView/prototype/setBigInt64/set-values-little-endian-order.html
built-ins/DataView/prototype/setBigInt64/to-boolean-littleendian.html
built-ins/DataView/prototype/setBigInt64/toindex-byteoffset.html
built-ins/JSON/stringify/bigint-order.html
built-ins/JSON/stringify/bigint-replacer.html
built-ins/JSON/stringify/bigint-tojson.html
built-ins/JSON/stringify/bigint.html
built-ins/Number/bigint-conversion.html
built-ins/Object/bigint.html
built-ins/Object/setPrototypeOf/bigint.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
SyntaxError: invalid identity escape in regular expression
built-ins/RegExp/property-escapes/character-class.html
built-ins/RegExp/property-escapes/generated/ASCII.html
built-ins/RegExp/property-escapes/generated/ASCII_Hex_Digit.html
built-ins/RegExp/property-escapes/generated/Alphabetic.html
built-ins/RegExp/property-escapes/generated/Any.html
built-ins/RegExp/property-escapes/generated/Assigned.html
built-ins/RegExp/property-escapes/generated/Bidi_Control.html
built-ins/RegExp/property-escapes/generated/Bidi_Mirrored.html
built-ins/RegExp/property-escapes/generated/Case_Ignorable.html
built-ins/RegExp/property-escapes/generated/Cased.html
built-ins/RegExp/property-escapes/generated/Changes_When_Casefolded.html
built-ins/RegExp/property-escapes/generated/Changes_When_Casemapped.html
built-ins/RegExp/property-escapes/generated/Changes_When_Lowercased.html
built-ins/RegExp/property-escapes/generated/Changes_When_NFKC_Casefolded.html
built-ins/RegExp/property-escapes/generated/Changes_When_Titlecased.html
built-ins/RegExp/property-escapes/generated/Changes_When_Uppercased.html
built-ins/RegExp/property-escapes/generated/Dash.html
built-ins/RegExp/property-escapes/generated/Default_Ignorable_Code_Point.html
built-ins/RegExp/property-escapes/generated/Deprecated.html
built-ins/RegExp/property-escapes/generated/Diacritic.html
built-ins/RegExp/property-escapes/generated/Emoji.html
built-ins/RegExp/property-escapes/generated/Emoji_Component.html
built-ins/RegExp/property-escapes/generated/Emoji_Modifier.html
built-ins/RegExp/property-escapes/generated/Emoji_Modifier_Base.html
built-ins/RegExp/property-escapes/generated/Emoji_Presentation.html
built-ins/RegExp/property-escapes/generated/Extender.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Cased_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Close_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Connector_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Control.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Currency_Symbol.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Dash_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Decimal_Number.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Enclosing_Mark.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Final_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Format.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Initial_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Letter_Number.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Line_Separator.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Lowercase_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Mark.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Math_Symbol.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Modifier_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Modifier_Symbol.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Nonspacing_Mark.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Number.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Open_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Other.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Other_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Other_Number.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Other_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Other_Symbol.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Paragraph_Separator.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Private_Use.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Punctuation.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Separator.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Space_Separator.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Spacing_Mark.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Surrogate.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Symbol.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Titlecase_Letter.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Unassigned.html
built-ins/RegExp/property-escapes/generated/General_Category_-_Uppercase_Letter.html
built-ins/RegExp/property-escapes/generated/Grapheme_Base.html
built-ins/RegExp/property-escapes/generated/Grapheme_Extend.html
built-ins/RegExp/property-escapes/generated/Hex_Digit.html
built-ins/RegExp/property-escapes/generated/IDS_Binary_Operator.html
built-ins/RegExp/property-escapes/generated/IDS_Trinary_Operator.html
built-ins/RegExp/property-escapes/generated/ID_Continue.html
built-ins/RegExp/property-escapes/generated/ID_Start.html
built-ins/RegExp/property-escapes/generated/Ideographic.html
built-ins/RegExp/property-escapes/generated/Join_Control.html
built-ins/RegExp/property-escapes/generated/Logical_Order_Exception.html
built-ins/RegExp/property-escapes/generated/Lowercase.html
built-ins/RegExp/property-escapes/generated/Math.html
built-ins/RegExp/property-escapes/generated/Noncharacter_Code_Point.html
built-ins/RegExp/property-escapes/generated/Pattern_Syntax.html
built-ins/RegExp/property-escapes/generated/Pattern_White_Space.html
built-ins/RegExp/property-escapes/generated/Quotation_Mark.html
built-ins/RegExp/property-escapes/generated/Radical.html
built-ins/RegExp/property-escapes/generated/Regional_Indicator.html
built-ins/RegExp/property-escapes/generated/Script_-_Adlam.html
built-ins/RegExp/property-escapes/generated/Script_-_Ahom.html
built-ins/RegExp/property-escapes/generated/Script_-_Anatolian_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_-_Arabic.html
built-ins/RegExp/property-escapes/generated/Script_-_Armenian.html
built-ins/RegExp/property-escapes/generated/Script_-_Avestan.html
built-ins/RegExp/property-escapes/generated/Script_-_Balinese.html
built-ins/RegExp/property-escapes/generated/Script_-_Bamum.html
built-ins/RegExp/property-escapes/generated/Script_-_Bassa_Vah.html
built-ins/RegExp/property-escapes/generated/Script_-_Batak.html
built-ins/RegExp/property-escapes/generated/Script_-_Bengali.html
built-ins/RegExp/property-escapes/generated/Script_-_Bhaiksuki.html
built-ins/RegExp/property-escapes/generated/Script_-_Bopomofo.html
built-ins/RegExp/property-escapes/generated/Script_-_Brahmi.html
built-ins/RegExp/property-escapes/generated/Script_-_Braille.html
built-ins/RegExp/property-escapes/generated/Script_-_Buginese.html
built-ins/RegExp/property-escapes/generated/Script_-_Buhid.html
built-ins/RegExp/property-escapes/generated/Script_-_Canadian_Aboriginal.html
built-ins/RegExp/property-escapes/generated/Script_-_Carian.html
built-ins/RegExp/property-escapes/generated/Script_-_Caucasian_Albanian.html
built-ins/RegExp/property-escapes/generated/Script_-_Chakma.html
built-ins/RegExp/property-escapes/generated/Script_-_Cham.html
built-ins/RegExp/property-escapes/generated/Script_-_Cherokee.html
built-ins/RegExp/property-escapes/generated/Script_-_Common.html
built-ins/RegExp/property-escapes/generated/Script_-_Coptic.html
built-ins/RegExp/property-escapes/generated/Script_-_Cuneiform.html
built-ins/RegExp/property-escapes/generated/Script_-_Cypriot.html
built-ins/RegExp/property-escapes/generated/Script_-_Cyrillic.html
built-ins/RegExp/property-escapes/generated/Script_-_Deseret.html
built-ins/RegExp/property-escapes/generated/Script_-_Devanagari.html
built-ins/RegExp/property-escapes/generated/Script_-_Duployan.html
built-ins/RegExp/property-escapes/generated/Script_-_Egyptian_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_-_Elbasan.html
built-ins/RegExp/property-escapes/generated/Script_-_Ethiopic.html
built-ins/RegExp/property-escapes/generated/Script_-_Georgian.html
built-ins/RegExp/property-escapes/generated/Script_-_Glagolitic.html
built-ins/RegExp/property-escapes/generated/Script_-_Gothic.html
built-ins/RegExp/property-escapes/generated/Script_-_Grantha.html
built-ins/RegExp/property-escapes/generated/Script_-_Greek.html
built-ins/RegExp/property-escapes/generated/Script_-_Gujarati.html
built-ins/RegExp/property-escapes/generated/Script_-_Gurmukhi.html
built-ins/RegExp/property-escapes/generated/Script_-_Han.html
built-ins/RegExp/property-escapes/generated/Script_-_Hangul.html
built-ins/RegExp/property-escapes/generated/Script_-_Hanunoo.html
built-ins/RegExp/property-escapes/generated/Script_-_Hatran.html
built-ins/RegExp/property-escapes/generated/Script_-_Hebrew.html
built-ins/RegExp/property-escapes/generated/Script_-_Hiragana.html
built-ins/RegExp/property-escapes/generated/Script_-_Imperial_Aramaic.html
built-ins/RegExp/property-escapes/generated/Script_-_Inherited.html
built-ins/RegExp/property-escapes/generated/Script_-_Inscriptional_Pahlavi.html
built-ins/RegExp/property-escapes/generated/Script_-_Inscriptional_Parthian.html
built-ins/RegExp/property-escapes/generated/Script_-_Javanese.html
built-ins/RegExp/property-escapes/generated/Script_-_Kaithi.html
built-ins/RegExp/property-escapes/generated/Script_-_Kannada.html
built-ins/RegExp/property-escapes/generated/Script_-_Katakana.html
built-ins/RegExp/property-escapes/generated/Script_-_Kayah_Li.html
built-ins/RegExp/property-escapes/generated/Script_-_Kharoshthi.html
built-ins/RegExp/property-escapes/generated/Script_-_Khmer.html
built-ins/RegExp/property-escapes/generated/Script_-_Khojki.html
built-ins/RegExp/property-escapes/generated/Script_-_Khudawadi.html
built-ins/RegExp/property-escapes/generated/Script_-_Lao.html
built-ins/RegExp/property-escapes/generated/Script_-_Latin.html
built-ins/RegExp/property-escapes/generated/Script_-_Lepcha.html
built-ins/RegExp/property-escapes/generated/Script_-_Limbu.html
built-ins/RegExp/property-escapes/generated/Script_-_Linear_A.html
built-ins/RegExp/property-escapes/generated/Script_-_Linear_B.html
built-ins/RegExp/property-escapes/generated/Script_-_Lisu.html
built-ins/RegExp/property-escapes/generated/Script_-_Lycian.html
built-ins/RegExp/property-escapes/generated/Script_-_Lydian.html
built-ins/RegExp/property-escapes/generated/Script_-_Mahajani.html
built-ins/RegExp/property-escapes/generated/Script_-_Malayalam.html
built-ins/RegExp/property-escapes/generated/Script_-_Mandaic.html
built-ins/RegExp/property-escapes/generated/Script_-_Manichaean.html
built-ins/RegExp/property-escapes/generated/Script_-_Marchen.html
built-ins/RegExp/property-escapes/generated/Script_-_Masaram_Gondi.html
built-ins/RegExp/property-escapes/generated/Script_-_Meetei_Mayek.html
built-ins/RegExp/property-escapes/generated/Script_-_Mende_Kikakui.html
built-ins/RegExp/property-escapes/generated/Script_-_Meroitic_Cursive.html
built-ins/RegExp/property-escapes/generated/Script_-_Meroitic_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_-_Miao.html
built-ins/RegExp/property-escapes/generated/Script_-_Modi.html
built-ins/RegExp/property-escapes/generated/Script_-_Mongolian.html
built-ins/RegExp/property-escapes/generated/Script_-_Mro.html
built-ins/RegExp/property-escapes/generated/Script_-_Multani.html
built-ins/RegExp/property-escapes/generated/Script_-_Myanmar.html
built-ins/RegExp/property-escapes/generated/Script_-_Nabataean.html
built-ins/RegExp/property-escapes/generated/Script_-_New_Tai_Lue.html
built-ins/RegExp/property-escapes/generated/Script_-_Newa.html
built-ins/RegExp/property-escapes/generated/Script_-_Nko.html
built-ins/RegExp/property-escapes/generated/Script_-_Nushu.html
built-ins/RegExp/property-escapes/generated/Script_-_Ogham.html
built-ins/RegExp/property-escapes/generated/Script_-_Ol_Chiki.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_Hungarian.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_Italic.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_North_Arabian.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_Permic.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_Persian.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_South_Arabian.html
built-ins/RegExp/property-escapes/generated/Script_-_Old_Turkic.html
built-ins/RegExp/property-escapes/generated/Script_-_Oriya.html
built-ins/RegExp/property-escapes/generated/Script_-_Osage.html
built-ins/RegExp/property-escapes/generated/Script_-_Osmanya.html
built-ins/RegExp/property-escapes/generated/Script_-_Pahawh_Hmong.html
built-ins/RegExp/property-escapes/generated/Script_-_Palmyrene.html
built-ins/RegExp/property-escapes/generated/Script_-_Pau_Cin_Hau.html
built-ins/RegExp/property-escapes/generated/Script_-_Phags_Pa.html
built-ins/RegExp/property-escapes/generated/Script_-_Phoenician.html
built-ins/RegExp/property-escapes/generated/Script_-_Psalter_Pahlavi.html
built-ins/RegExp/property-escapes/generated/Script_-_Rejang.html
built-ins/RegExp/property-escapes/generated/Script_-_Runic.html
built-ins/RegExp/property-escapes/generated/Script_-_Samaritan.html
built-ins/RegExp/property-escapes/generated/Script_-_Saurashtra.html
built-ins/RegExp/property-escapes/generated/Script_-_Sharada.html
built-ins/RegExp/property-escapes/generated/Script_-_Shavian.html
built-ins/RegExp/property-escapes/generated/Script_-_Siddham.html
built-ins/RegExp/property-escapes/generated/Script_-_SignWriting.html
built-ins/RegExp/property-escapes/generated/Script_-_Sinhala.html
built-ins/RegExp/property-escapes/generated/Script_-_Sora_Sompeng.html
built-ins/RegExp/property-escapes/generated/Script_-_Soyombo.html
built-ins/RegExp/property-escapes/generated/Script_-_Sundanese.html
built-ins/RegExp/property-escapes/generated/Script_-_Syloti_Nagri.html
built-ins/RegExp/property-escapes/generated/Script_-_Syriac.html
built-ins/RegExp/property-escapes/generated/Script_-_Tagalog.html
built-ins/RegExp/property-escapes/generated/Script_-_Tagbanwa.html
built-ins/RegExp/property-escapes/generated/Script_-_Tai_Le.html
built-ins/RegExp/property-escapes/generated/Script_-_Tai_Tham.html
built-ins/RegExp/property-escapes/generated/Script_-_Tai_Viet.html
built-ins/RegExp/property-escapes/generated/Script_-_Takri.html
built-ins/RegExp/property-escapes/generated/Script_-_Tamil.html
built-ins/RegExp/property-escapes/generated/Script_-_Tangut.html
built-ins/RegExp/property-escapes/generated/Script_-_Telugu.html
built-ins/RegExp/property-escapes/generated/Script_-_Thaana.html
built-ins/RegExp/property-escapes/generated/Script_-_Thai.html
built-ins/RegExp/property-escapes/generated/Script_-_Tibetan.html
built-ins/RegExp/property-escapes/generated/Script_-_Tifinagh.html
built-ins/RegExp/property-escapes/generated/Script_-_Tirhuta.html
built-ins/RegExp/property-escapes/generated/Script_-_Ugaritic.html
built-ins/RegExp/property-escapes/generated/Script_-_Vai.html
built-ins/RegExp/property-escapes/generated/Script_-_Warang_Citi.html
built-ins/RegExp/property-escapes/generated/Script_-_Yi.html
built-ins/RegExp/property-escapes/generated/Script_-_Zanabazar_Square.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Adlam.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Ahom.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Anatolian_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Arabic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Armenian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Avestan.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Balinese.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Bamum.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Bassa_Vah.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Batak.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Bengali.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Bhaiksuki.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Bopomofo.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Brahmi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Braille.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Buginese.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Buhid.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Canadian_Aboriginal.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Carian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Caucasian_Albanian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Chakma.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Cham.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Cherokee.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Common.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Coptic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Cuneiform.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Cypriot.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Cyrillic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Deseret.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Devanagari.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Duployan.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Egyptian_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Elbasan.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Ethiopic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Georgian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Glagolitic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Gothic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Grantha.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Greek.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Gujarati.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Gurmukhi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Han.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Hangul.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Hanunoo.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Hatran.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Hebrew.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Hiragana.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Imperial_Aramaic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Inherited.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Inscriptional_Pahlavi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Inscriptional_Parthian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Javanese.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Kaithi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Kannada.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Katakana.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Kayah_Li.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Kharoshthi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Khmer.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Khojki.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Khudawadi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Lao.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Latin.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Lepcha.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Limbu.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Linear_A.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Linear_B.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Lisu.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Lycian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Lydian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Mahajani.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Malayalam.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Mandaic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Manichaean.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Marchen.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Masaram_Gondi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Meetei_Mayek.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Mende_Kikakui.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Meroitic_Cursive.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Meroitic_Hieroglyphs.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Miao.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Modi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Mongolian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Mro.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Multani.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Myanmar.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Nabataean.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_New_Tai_Lue.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Newa.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Nko.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Nushu.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Ogham.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Ol_Chiki.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_Hungarian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_Italic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_North_Arabian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_Permic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_Persian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_South_Arabian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Old_Turkic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Oriya.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Osage.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Osmanya.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Pahawh_Hmong.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Palmyrene.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Pau_Cin_Hau.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Phags_Pa.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Phoenician.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Psalter_Pahlavi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Rejang.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Runic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Samaritan.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Saurashtra.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Sharada.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Shavian.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Siddham.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_SignWriting.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Sinhala.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Sora_Sompeng.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Soyombo.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Sundanese.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Syloti_Nagri.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Syriac.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tagalog.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tagbanwa.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tai_Le.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tai_Tham.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tai_Viet.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Takri.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tamil.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tangut.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Telugu.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Thaana.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Thai.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tibetan.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tifinagh.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Tirhuta.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Ugaritic.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Vai.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Warang_Citi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Yi.html
built-ins/RegExp/property-escapes/generated/Script_Extensions_-_Zanabazar_Square.html
built-ins/RegExp/property-escapes/generated/Sentence_Terminal.html
built-ins/RegExp/property-escapes/generated/Soft_Dotted.html
built-ins/RegExp/property-escapes/generated/Terminal_Punctuation.html
built-ins/RegExp/property-escapes/generated/Unified_Ideograph.html
built-ins/RegExp/property-escapes/generated/Uppercase.html
built-ins/RegExp/property-escapes/generated/Variation_Selector.html
built-ins/RegExp/property-escapes/generated/White_Space.html
built-ins/RegExp/property-escapes/generated/XID_Continue.html
built-ins/RegExp/property-escapes/generated/XID_Start.html
built-ins/RegExp/property-escapes/grammar-extensions.html
built-ins/RegExp/property-escapes/loose-matching.html
```

Comments:

Tests require feature `["regexp-unicode-property-escapes"]`, which is not supported in target browser.

---
```
SyntaxError: invalid regexp group
built-ins/RegExp/lookBehind/alternations.html
built-ins/RegExp/lookBehind/back-references-to-captures.html
built-ins/RegExp/lookBehind/back-references.html
built-ins/RegExp/lookBehind/captures-negative.html
built-ins/RegExp/lookBehind/captures.html
built-ins/RegExp/lookBehind/do-not-backtrack.html
built-ins/RegExp/lookBehind/greedy-loop.html
built-ins/RegExp/lookBehind/misc.html
built-ins/RegExp/lookBehind/mutual-recursive.html
built-ins/RegExp/lookBehind/negative.html
built-ins/RegExp/lookBehind/nested-lookaround.html
built-ins/RegExp/lookBehind/simple-fixed-length.html
built-ins/RegExp/lookBehind/sliced-strings.html
built-ins/RegExp/lookBehind/start-of-line.html
built-ins/RegExp/lookBehind/sticky.html
built-ins/RegExp/lookBehind/variable-length.html
built-ins/RegExp/lookBehind/word-boundary.html
built-ins/RegExp/named-groups/functional-replace-global.html
built-ins/RegExp/named-groups/functional-replace-non-global.html
built-ins/RegExp/named-groups/groups-object.html
built-ins/RegExp/named-groups/groups-properties.html
built-ins/RegExp/named-groups/lookbehind.html
built-ins/RegExp/named-groups/non-unicode-malformed.html
built-ins/RegExp/named-groups/non-unicode-match.html
built-ins/RegExp/named-groups/non-unicode-property-names.html
built-ins/RegExp/named-groups/non-unicode-references.html
built-ins/RegExp/named-groups/string-replace-escaped.html
built-ins/RegExp/named-groups/string-replace-get.html
built-ins/RegExp/named-groups/string-replace-missing.html
built-ins/RegExp/named-groups/string-replace-numbered.html
built-ins/RegExp/named-groups/string-replace-unclosed.html
built-ins/RegExp/named-groups/string-replace-undefined.html
built-ins/RegExp/named-groups/unicode-match.html
built-ins/RegExp/named-groups/unicode-property-names.html
built-ins/RegExp/named-groups/unicode-references.html
```

Comments:

Tests require feature `["regexp-lookbehind"]`, which is not supported in target browser.

---
```
SyntaxError: invalid regular expression flag s
built-ins/RegExp/dotall/with-dotall-unicode.html
built-ins/RegExp/dotall/with-dotall.html
built-ins/RegExp/prototype/dotAll/this-val-regexp.html
built-ins/RegExp/prototype/flags/return-order.html
built-ins/RegExp/prototype/flags/this-val-regexp.html
```

Comments:

Tests require feature  `["regexp-dotall"]`, which is not supported in target browser.

---
```
SyntaxError: missing ) after argument list
built-ins/BigInt/constructor-from-string-syntax-errors.html
built-ins/BigInt/value-of-throws.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
TypeError: Function.prototype.toString called on incompatible object
built-ins/GeneratorFunction/proto-from-ctor-realm.html
```
---
```
TypeError: join method called on incompatible Float64ArrayPrototype
built-ins/TypedArrays/buffer-arg-proto-from-ctor-realm-sab.html
built-ins/TypedArrays/buffer-arg-proto-from-ctor-realm.html
built-ins/TypedArrays/length-arg-proto-from-ctor-realm.html
built-ins/TypedArrays/no-args-proto-from-ctor-realm.html
built-ins/TypedArrays/object-arg-proto-from-ctor-realm.html
built-ins/TypedArrays/typedarray-arg-proto-from-ctor-realm.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
TypeError: toString method called on incompatible Object
built-ins/Date/proto-from-ctor-realm-one.html
built-ins/Date/proto-from-ctor-realm-two.html
built-ins/Date/proto-from-ctor-realm-zero.html
```
---
```
uncaught exception: Test262Error: $0x Expected a SyntaxError but got a ReferenceError
built-ins/BigInt/parseInt/empty.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: $0x radix 2 Expected a SyntaxError but got a ReferenceError
built-ins/BigInt/parseInt/empty-with-radix.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: %FunctionPrototype%.arguments getter/setter are both %ThrowTypeError% Expected SameValue(«function get arguments() {
built-ins/Function/prototype/restricted-property-arguments.html
```

Comments:

```javascript
// Copyright (C) 2015 Caitlin Potter. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*--- 
description: Intrinsic %FunctionPrototype% has poisoned own property "arguments"
includes:
  - propertyHelper.js
es6id: 8.2.2 S12, 9.2.7
---*/

var FunctionPrototype = Function.prototype;

assert.sameValue(FunctionPrototype.hasOwnProperty('arguments'), true, 'The result of %FunctionPrototype%.hasOwnProperty("arguments") is true');
var descriptor = Object.getOwnPropertyDescriptor(FunctionPrototype, 'arguments');
assert.sameValue(typeof descriptor.get, 'function', '%FunctionPrototype%.arguments is an accessor property');
assert.sameValue(typeof descriptor.set, 'function', '%FunctionPrototype%.arguments is an accessor property');
assert.sameValue(descriptor.get, descriptor.set, '%FunctionPrototype%.arguments getter/setter are both %ThrowTypeError%');

assert.throws(TypeError, function() {
  return FunctionPrototype.arguments;
});

assert.throws(TypeError, function() {
  FunctionPrototype.arguments = {};
});

verifyNotEnumerable(FunctionPrototype, 'arguments');
verifyConfigurable(FunctionPrototype, 'arguments');
```

The test runs OK in Chrome.

---
```
uncaught exception: Test262Error: %FunctionPrototype%.caller getter/setter are both %ThrowTypeError% Expected SameValue(«function get caller() {
built-ins/Function/prototype/restricted-property-caller.html
```

Comments:

```javascript
// Copyright (C) 2015 Caitlin Potter. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*--- 
description: Intrinsic %FunctionPrototype% has poisoned own property "caller"
includes:
  - propertyHelper.js
es6id: 8.2.2 S12, 9.2.7
---*/

var FunctionPrototype = Function.prototype;

assert.sameValue(FunctionPrototype.hasOwnProperty('caller'), true, 'The result of %FunctionPrototype%.hasOwnProperty("caller") is true');

var descriptor = Object.getOwnPropertyDescriptor(FunctionPrototype, 'caller');
assert.sameValue(typeof descriptor.get, 'function', '%FunctionPrototype%.caller is an accessor property');
assert.sameValue(typeof descriptor.set, 'function', '%FunctionPrototype%.caller is an accessor property');
assert.sameValue(descriptor.get, descriptor.set, '%FunctionPrototype%.caller getter/setter are both %ThrowTypeError%');

assert.throws(TypeError, function() {
  return FunctionPrototype.caller;
});

assert.throws(TypeError, function() {
  FunctionPrototype.caller = {};
});

verifyNotEnumerable(FunctionPrototype, 'caller');
verifyConfigurable(FunctionPrototype, 'caller');
```

The test returns the following error:

```
uncaught exception: Test262Error: %FunctionPrototype%.caller getter/setter are both %ThrowTypeError% Expected SameValue(«function get caller() { [native code] }», «function set caller() { [native code] }») to be true
```

Apparently the error is in the following line:

```javascript
assert.sameValue(descriptor.get, descriptor.set, '%FunctionPrototype%.caller getter/setter are both %ThrowTypeError%');
```

The test expects that both `descriptor.get` and `descriptor.set` are equals, but they're not.

---
```
uncaught exception: Test262Error: -0 Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/Set/key-is-minus-zero.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: -1 Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/key-is-lower-than-zero.html
built-ins/TypedArrays/internals/Set/key-is-out-of-bounds.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: 0 Expected a SyntaxError but got a ReferenceError
built-ins/BigInt/parseInt/radix-37.html
built-ins/BigInt/parseInt/radix-one.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: 0 Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/HasProperty/detached-buffer-realm.html
built-ins/TypedArrays/internals/HasProperty/detached-buffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: 0.1 Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/key-is-not-integer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: 1.1 Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/HasProperty/key-is-not-integer.html
built-ins/TypedArrays/internals/Set/key-is-not-integer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: DataView access at index -1 should throw Expected a RangeError but got a TypeError
built-ins/DataView/prototype/getBigInt64/negative-byteoffset-throws.html
built-ins/DataView/prototype/getBigUint64/negative-byteoffset-throws.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: DataView access at index Infinity should throw Expected a RangeError but got a TypeError
built-ins/DataView/prototype/getBigInt64/detached-buffer-after-toindex-byteoffset.html
built-ins/DataView/prototype/getBigInt64/index-is-out-of-range.html
built-ins/DataView/prototype/getBigUint64/detached-buffer-after-toindex-byteoffset.html
built-ins/DataView/prototype/getBigUint64/index-is-out-of-range.html
built-ins/DataView/prototype/setBigInt64/detached-buffer-after-toindex-byteoffset.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Expected SameValue(«/(?:)/», «/(?:)/») to be true
built-ins/RegExp/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«0», «0») to be true
built-ins/Number/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«2e+1», «3e+1») to be true
built-ins/Number/prototype/toExponential/return-values.html
```

Comments:

Apparently the error is in the following line:

```javascript
assert.sameValue((25).toExponential(0), "3e+1");
```

On printing out `(25).toExponential(0)` on target browser the following result is returned:

```
(25).toExponential(0)
"2e+1"
```

The test runs OK in Chrome.

---
```
uncaught exception: Test262Error: Expected SameValue(«Error», «Error») to be true
built-ins/Error/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object ArrayBuffer]», «[object ArrayBuffer]») to be true
built-ins/ArrayBuffer/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object ArrayBuffer]», «[object ArrayBuffer]») to be true (Testing with Float64Array.)
built-ins/TypedArrays/typedarray-arg-other-ctor-buffer-ctor-custom-species-proto-from-ctor-realm.html
built-ins/TypedArrays/typedarray-arg-same-ctor-buffer-ctor-species-custom-proto-from-ctor-realm.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: Expected SameValue(«[object DataView]», «[object DataView]») to be true
built-ins/DataView/proto-from-ctor-realm-sab.html
built-ins/DataView/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object Map]», «[object Map]») to be true
built-ins/Map/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object Object]», «[object Object]») to be true
built-ins/Function/prototype/bind/proto-from-ctor-realm.html
built-ins/Object/proto-from-ctor.html
built-ins/Proxy/defineProperty/desc-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object Promise]», «[object Promise]») to be true
built-ins/Promise/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object Set]», «[object Set]») to be true
built-ins/Set/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object SharedArrayBuffer]», «[object SharedArrayBuffer]») to be true
built-ins/SharedArrayBuffer/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object WeakMap]», «[object WeakMap]») to be true
built-ins/WeakMap/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«[object WeakSet]», «[object WeakSet]») to be true
built-ins/WeakSet/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«false», «false») to be true
built-ins/Boolean/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«function
built-ins/Function/prototype/toString/line-terminator-normalisation-CR-LF.html
built-ins/Function/prototype/toString/line-terminator-normalisation-CR.html
```

Comments:

First test `line-terminator-normalisation-CR-LF.html` doesn't contain CR characters while it's comparing strings terminated with \n with strings terminated in \r\n.

The seconds test is an error created while importing the tests. There were 262 tests containing CR characters (\r). Since that caused trouble in some tests, the script converts \r characters to \n characters which had a colateral effect on this tests.

AP: The script should not change \r characters in this tests.

---
```
uncaught exception: Test262Error: Expected SameValue(«function () {
built-ins/Function/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«function Array() {
built-ins/Proxy/apply/arguments-realm.html
built-ins/Proxy/construct/arguments-realm.html
```
---
```
uncaught exception: Test262Error: Expected SameValue(«gimuy», «gimsuy») to be true
built-ins/RegExp/prototype/flags/get-order.html
```

Comments:

Tests require feature  `["regexp-dotall"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Expected SameValue(«true», «false») to be true
built-ins/Promise/all/resolve-element-function-name.html
built-ins/Promise/executor-function-name.html
built-ins/Promise/reject-function-name.html
built-ins/Promise/resolve-function-name.html
built-ins/Proxy/revocable/revocation-function-name.html
built-ins/ThrowTypeError/name.html
```

Comments:

```javascript
// Copyright (C) 2015 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
es6id: 25.4.4.1.2
description: The `name` property of Promise.all Resolve Element functions
info: >
  A promise resolve function is an anonymous built-in function.

  17 ECMAScript Standard Built-in Objects:
    Every built-in Function object, including constructors, that is not
    identified as an anonymous function has a name property whose value
    is a String.
---*/

var resolveElementFunction;
var thenable = {
  then: function(fulfill) {
    resolveElementFunction = fulfill;
  }
};
function NotPromise(executor) {
  executor(function(){}, function(){});
}
NotPromise.resolve = function(v) { return v; };
Promise.all.call(NotPromise, [thenable]);

assert.sameValue(Object.prototype.hasOwnProperty.call(resolveElementFunction, "name"), false);
```

The assert condition expects that `resolveElementFunction` has no own property `name`, but that's not true.

The test also fails in Chrome.

---
```
uncaught exception: Test262Error: Expected SameValue(«», «») to be true
built-ins/Array/proto-from-ctor-realm.html
built-ins/String/proto-from-ctor-realm.html
```
---
```
uncaught exception: Test262Error: Expected a RangeError but got a RangeError
built-ins/Array/length/define-own-prop-length-overflow-realm.html
```
---
```
uncaught exception: Test262Error: Expected a RangeError but got a ReferenceError
built-ins/BigInt/infinity-throws-rangeerror.html
built-ins/BigInt/nan-throws-rangeerror.html
built-ins/BigInt/negative-infinity-throws.rangeerror.html
built-ins/BigInt/non-integer-rangeerror.html
built-ins/BigInt/out-of-bounds-integer-rangeerror.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Expected a ReferenceError but got a ReferenceError
built-ins/Function/internals/Construct/derived-this-uninitialized-realm.html
```
---
```
uncaught exception: Test262Error: Expected a SyntaxError but got a ReferenceError
built-ins/BigInt/parseInt/arg-boolean.html
built-ins/BigInt/parseInt/arg-undefined-null.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Expected a Test262Error but got a TypeError
built-ins/DataView/prototype/setBigInt64/detached-buffer-after-bigint-value.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Expected a TypeError but got a ReferenceError
built-ins/BigInt/new-target-throws.html
built-ins/BigInt/parseInt/not-constructor.html
built-ins/BigInt/prototype/toString/prototype-call.html
built-ins/TypedArrays/BigInt64Array/prototype/not-typedarray-object.html
built-ins/TypedArrays/BigUint64Array/prototype/not-typedarray-object.html
```
---
```
uncaught exception: Test262Error: Expected a TypeError but got a Test262Error (Testing with Float64Array.)
built-ins/TypedArray/prototype/every/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/filter/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/forEach/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/map/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/reduce/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/reduceRight/callbackfn-detachbuffer.html
built-ins/TypedArray/prototype/some/callbackfn-detachbuffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: Expected a TypeError but got a TypeError
built-ins/Function/internals/Call/class-ctor-realm.html
built-ins/Function/internals/Construct/derived-return-val-realm.html
built-ins/Proxy/apply/trap-is-not-callable-realm.html
built-ins/Proxy/construct/trap-is-not-callable-realm.html
built-ins/Proxy/defineProperty/null-handler-realm.html
built-ins/Proxy/defineProperty/targetdesc-configurable-desc-not-configurable-realm.html
built-ins/Proxy/defineProperty/targetdesc-not-compatible-descriptor-not-configurable-target-realm.html
built-ins/Proxy/defineProperty/targetdesc-not-compatible-descriptor-realm.html
built-ins/Proxy/defineProperty/targetdesc-undefined-not-configurable-descriptor-realm.html
built-ins/Proxy/defineProperty/targetdesc-undefined-target-is-not-extensible-realm.html
built-ins/Proxy/defineProperty/trap-is-not-callable-realm.html
built-ins/Proxy/deleteProperty/trap-is-not-callable-realm.html
built-ins/Proxy/get/trap-is-not-callable-realm.html
built-ins/Proxy/getOwnPropertyDescriptor/result-type-is-not-object-nor-undefined-realm.html
built-ins/Proxy/getOwnPropertyDescriptor/trap-is-not-callable-realm.html
built-ins/Proxy/getPrototypeOf/trap-is-not-callable-realm.html
built-ins/Proxy/has/trap-is-not-callable-realm.html
built-ins/Proxy/isExtensible/trap-is-not-callable-realm.html
built-ins/Proxy/ownKeys/return-not-list-object-throws-realm.html
built-ins/Proxy/ownKeys/trap-is-not-callable-realm.html
built-ins/Proxy/preventExtensions/trap-is-not-callable-realm.html
built-ins/Proxy/set/trap-is-not-callable-realm.html
built-ins/Proxy/setPrototypeOf/trap-is-not-callable-realm.html
```
---
```
uncaught exception: Test262Error: Expected a TypeError to be thrown but no exception was thrown at all
built-ins/ArrayBuffer/prototype/byteLength/detached-buffer.html
built-ins/Function/internals/Construct/base-ctor-revoked-proxy.html
```

Comments:

```javascript
// Copyright (C) 2016 the V8 project authors. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.
/*---
es6id: 24.1.4.1
esid: sec-get-arraybuffer.prototype.bytelength
description: Returns 0 if the buffer is detached
info: >
  24.1.4.1 get ArrayBuffer.prototype.byteLength

  1. Let O be the this value.
  ...
  4. If IsDetachedBuffer(O) is true, throw a TypeError exception.
  ...
includes: [detachArrayBuffer.js]
---*/

var ab = new ArrayBuffer(1);

$DETACHBUFFER(ab);

assert.throws(TypeError, function() {
  ab.byteLength;
});
```

Assert expects a `TypeError` to be thrown but no exception is thrown when accessing `ab.byteLength`. Other tests that use the function `DETACHBUFFER` work OK (for instance, `built-ins/DataView/prototype/buffer/detached-buffer.html`), so it's not an issue of wrong implementation of the test262 API.

The test also fails in Chrome.

Regarding `built-ins/Function/internals/Construct/base-ctor-revoked-proxy.html`, the test works OK in Chrome.

---
```
uncaught exception: Test262Error: Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/detached-buffer-realm.html
built-ins/TypedArrays/internals/Get/detached-buffer-realm.html
built-ins/TypedArrays/internals/GetOwnProperty/detached-buffer-realm.html
built-ins/TypedArrays/internals/GetOwnProperty/detached-buffer.html
built-ins/TypedArrays/internals/Set/detached-buffer-realm.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: Expected true but got false (Testing with Float32Array.)
built-ins/TypedArray/prototype/slice/bit-precision.html
```

Comments:

Target browser does not support 'Float32Array'.

---
```
uncaught exception: Test262Error: Let dotAll be ToBoolean(? Get(R, "dotAll")) Expected a Test262Error to be thrown but no exception was thrown at all
built-ins/RegExp/prototype/flags/rethrow.html
```

Comments:

Tests require feature  `["regexp-dotall"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: OrdinaryGet was called! Ref: 9.1.8.1 3.c (Testing with Float64Array.)
built-ins/TypedArrays/internals/Get/key-is-not-integer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: Single leading U+180E Expected a SyntaxError but got a ReferenceError
built-ins/BigInt/parseInt/leading-u180e.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: Throws TypeError on valid numeric index if instance has a detached buffer Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/detached-buffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: ToNumber runs before ToInteger(index) Expected a Test262Error to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/Set/tonumber-value-throws.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: arguments.get Expected SameValue(«function() {
built-ins/ThrowTypeError/unique-per-realm-function-proto.html
```

Comments:

```javascript
// Copyright (C) 2016 André Bargull. All rights reserved.
// This code is governed by the BSD license found in the LICENSE file.

/*---
esid: sec-%throwtypeerror%
description: >
  %ThrowTypeError% is defined once for each realm.
info: >
  %ThrowTypeError% ( )

  The %ThrowTypeError% intrinsic is an anonymous built-in function
  object that is defined once for each realm.
---*/

var ThrowTypeError = Object.getOwnPropertyDescriptor(function(){ "use strict"; return arguments; }(), "callee").get;

// Test with Function.prototype.arguments and Function.prototype.caller properties.
var argumentsDesc = Object.getOwnPropertyDescriptor(Function.prototype, "arguments");
var callerDesc = Object.getOwnPropertyDescriptor(Function.prototype, "caller");

assert.sameValue(ThrowTypeError, argumentsDesc.get, "arguments.get");
assert.sameValue(ThrowTypeError, argumentsDesc.set, "arguments.set");
assert.sameValue(ThrowTypeError, callerDesc.set, "caller.set");
assert.sameValue(ThrowTypeError, callerDesc.get, "caller.get");
```

The tests returns the following error:

```
uncaught exception: Test262Error: arguments.get Expected SameValue(«function() { [native code] }», «function get arguments() { [native code] }») to be true
```

The test fails on evaluating the expression:

```javascript
assert.sameValue(ThrowTypeError, argumentsDesc.get, "arguments.get");
```

The string literals returned by `ThrowTypeError` and `argumentsDesc.get` are not equals.

---
```
uncaught exception: Test262Error: defineProperty returns false Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/key-is-minus-zero.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: detaching a ArrayBuffer during defining an element of a typed array viewing it should throw Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/tonumber-value-detached-buffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: detaching a ArrayBuffer during setting an element of a typed array viewing it should throw Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/Set/tonumber-value-detached-buffer.html
```
---
```
uncaught exception: Test262Error: dotAll: string Expected SameValue(«», «s») to be true
built-ins/RegExp/prototype/flags/coercion-dotall.html
```

Comments:

Tests require feature  `["regexp-dotall"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: numericIndex == length Expected SameValue(«true», «false») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/DefineOwnProperty/key-is-greater-than-last-index.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: obj should have an own property BigInt
built-ins/BigInt/prop-desc.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: obj should have an own property BigInt64Array
built-ins/TypedArrays/BigInt64Array/prop-desc.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: obj should have an own property BigUint64Array
built-ins/TypedArrays/BigUint64Array/prop-desc.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: returns true with inherited key [1000000000000000000000] Expected SameValue(«false», «true») to be true (Testing with Float64Array.)
built-ins/TypedArrays/internals/HasProperty/key-is-not-canonical-index.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: setBigInt64(-1.5, poisoned) Expected a RangeError but got a TypeError
built-ins/DataView/prototype/setBigInt64/index-check-before-value-conversion.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: setBigInt64(100, poisoned) Expected a Test262Error but got a TypeError
built-ins/DataView/prototype/setBigInt64/range-check-after-value-conversion.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.

---
```
uncaught exception: Test262Error: throws a TypeError getting a value from the detached buffer Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArray/prototype/find/predicate-may-detach-buffer.html
built-ins/TypedArray/prototype/findIndex/predicate-may-detach-buffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: valid numeric index Expected a TypeError to be thrown but no exception was thrown at all (Testing with Float64Array.)
built-ins/TypedArrays/internals/Get/detached-buffer.html
built-ins/TypedArrays/internals/Set/detached-buffer.html
```

Comments:

Target browser does not support 'Float64Array'.

---
```
uncaught exception: Test262Error: valueOf Expected a Test262Error but got a TypeError
built-ins/DataView/prototype/getBigInt64/return-abrupt-from-tonumber-byteoffset.html
built-ins/DataView/prototype/getBigUint64/return-abrupt-from-tonumber-byteoffset.html
built-ins/DataView/prototype/setBigInt64/return-abrupt-from-tobigint-value.html
```

Comments:

Tests require feature  `["BigInt"]`, which is not supported in target browser.