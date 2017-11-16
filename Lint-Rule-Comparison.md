This is a comparison of scss-lint rules recommended by Sass Guidelines with similar stylelint rules and not a direct comparison of scss-lint rules with stylelint rules. scss-lint does an excellent job of linting .scss files. Stylelint also has the ability to lint .scss files and with the help of stylelint-scss, it can match a lot of the linter rules from scss-lint.

| scss-lint rule used in Sass Guidelines | Equivalent lint rules in stylelint |
| --------------------------- | ----------------------- |
| **[BangFormat][]** *enabled*<br>**`space_before_bang`**<br>`true`<br><br>**`space_after_bang`**<br>`false` | **[declaration-bang-space-before][] / [declaration-bang-space-after][]**<br>**`declaration-bang-space-before`**<br>`always`<br><br>**`declaration-bang-space-after`**<br>`never` |
| **[BemDepth][]** *enabled*<br>**`max_elements`** <br>*`1`* | - |
| **[BorderZero][]** *enabled*<br>**`convention`**<br>`zero` | **[declaration-property-value-blacklist][]**<br> `"/^border/": ["none"]` |
| **[ColorKeyword][]** *enabled* | **[color-named][]** `never` |
| **[DebugStatement][]** *enabled*<br> | **[at-rule-blacklist][]** `["debug"]` |
| **[DeclarationOrder][]** *enabled*<br><br><br><br><br><br> | **[declaration-block-properties-order][]**<br>`alphabetical`<br><br> **Plugin: [stylelint-order][stylelint-order]**<br>**[order/order][]**<br>```
[
 +        "custom-properties",
 +        "dollar-variables",
 +        {
 +          "type": "at-rule",
 +          "name": "extend"
 +        },
 +        {
 +          "type": "at-rule",
 +          "name": "include",
 +          "hasBlock": false
 +        },
 +        "declarations",
 +        {
 +          "type": "at-rule",
 +          "hasBlock": true
 +        },
 +        {
 +          "type": "at-rule",
 +          "name": "include",
 +          "hasBlock": true
 +        },
 +        {
 +          "type": "rule",
 +          "selector": "/^&:\\w/"
 +        },
 +        {
 +          "type": "rule",
 +          "selector": "/^&::\\w/"
 +        },
 +        "rules"
 +      ]
```|
| **[DisableLinterReason][]** *enabled*<br> | **[stylelint-disable-reason][]** `always-before` |
| **[ElsePlacement][]** *enabled*<br>**`style`**<br>`same_line` | - |
| **[EmptyLineBetweenBlocks][]** *enabled*<br>**`ignore_single_line_blocks`**<br>`true`<br><br><br><br><br><br><br> | **[rule-nested-empty-line-before][]** / **[rule-non-nested-empty-line-before][]**<br>`always-multi-line`<br><br>**`except`**<br>`first-nested`<br><br>**`ignore`**<br>`after-comment` |
| **[EmptyRule][]** *enabled* | **[block-no-empty][]** `true` |
| **[FinalNewline][]** *enabled*<br>**`present`**<br>`true` | **[no-missing-end-of-source-newline][]** <br><br>`true`<br> |
| **[HexLength][]** *enabled*<br>**`style`**<br>`short` | **[color-hex-length][]**<br><br>`short` |
| **[HexNotation][]** *enabled*<br>**`style`**<br>`lowercase` | **[color-hex-case][]**<br><br>`lower` |
| **[HexValidation][]** *enabled*<br> | **[color-no-invalid-hex][]** `true` |
| **[IdSelector][]** *enabled* | **[selector-no-id][]** `true` |
| **[ImportPath][]** *enabled*<br>**`leading_underscore`**<br>`false`<br><br>**`filename_extension`**<br>`false` | **Plugin: [stylelint-scss][stylelint-scss]**<br>**[at-import-no-partial-leading-underscore][]**<br>`true`<br><br>**[at-import-partial-extension-blacklist][]**<br>`["scss"]`<br> |
| **[Indentation][]** *enabled*<br>**`allow_non_nested_indentation`**<br>`true`<br><br>**`character`**<br>`space`<br><br>**`width`**<br>`2` | **[indentation][stylelint-indentation]**<br>-<br>-<br><br><br>`number`<br><br><br>`2` |
| **[LeadingZero][]** *enabled*<br>**`style`**<br>`include_zero` | **[number-leading-zero][]**<br><br>`always` |
| **[NameFormat][]** *enabled*<br>**`allow_leading_underscore`**<br>`true`<br><br>**`convention`**<br>`hyphenated_lowercase` | **Plugin: [stylelint-scss][stylelint-scss]<br> [scss/at-function-pattern][], [scss/at-mixin-pattern][], [scss/dollar-variable-pattern][]**<br><br><br>`^[a-z]+([a-z0-9-]+[a-z0-9]+)?$`  |
| **[NestingDepth][]** *enabled*<br>**`max_depth`**<br>`number` `1` | **[max-nesting-depth][]**<br><br>`1` |
| **[PlaceholderInExtend][]** *enabled*<br> | **Plugin: [stylelint-scss][stylelint-scss]**<br>**[scss/at-extend-no-missing-placeholder][]**<br>`true` |
| **[PrivateNamingConvention][]** *enabled*<br>**`prefix`**<br>`_` | - |
| **[PropertySpelling][]** *enabled*<br> **`extra_properties`**<br>`[]` | **[property-no-unknown][]** <br> **`ignoreProperties`**<br>`[]` |
| **[PseudoElement][]** *enabled*<br><br> | **[selector-pseudo-element-colon-notation][]** `double`<br>**[selector-pseudo-element-no-unknown][]** `true` |
| **[QualifyingElement][]** *enabled*<br>**`allow_element_with_attribute`**<br>`false`<br><br>**`allow_element_with_class`**<br>`false`<br><br>**`allow_element_with_id`**<br>`false` | **[selector-no-qualifying-type][]** `true`<br><br><br><br><br><br><br><br><br> |
| **[SelectorDepth][]** *enabled*<br>**`max_depth`**<br>`3` | **[selector-max-compound-selectors][]**<br><br>`3` |
| **[SelectorFormat][]** *enabled*<br>**`convention`**<br>`hyphenated_lowercase`<br><br>**`class_convention`**<br>`^(?:u|is|has)\-[a-z][a-zA-Z0-9]*$|^(?!u|is|has)[a-zA-Z][a-zA-Z0-9]*(?:\-[a-z][a-zA-Z0-9]*)?(?:\-\-[a-z][a-zA-Z0-9]*)?$`<br><br><br><br><br> | **[selector-class-pattern][]**<br><br><br><br>`^(?:u|is|has)\-[a-z][a-zA-Z0-9]*$|^(?!u|is|has)[a-zA-Z][a-zA-Z0-9]*(?:\-[a-z][a-zA-Z0-9]*)?(?:\-\-[a-z][a-zA-Z0-9]*)?$`<br><br>**Plugin: [stylelint-scss][stylelint-scss]**<br>**[scss/percent-placeholder-pattern][]**<br>`^[a-z]+([a-z0-9-]+[a-z0-9]+)?$` |
| **[Shorthand][]** *enabled*<br> | **[shorthand-property-no-redundant-values][]** `true` |
| **[SingleLinePerProperty][]** *enabled*<br>**`allow_single_line_rule_sets`**<br>`false`<br><br> | **[declaration-block-semicolon-newline-after][]**<br>`always`<br>**[declaration-block-single-line-max-declarations]**<br>`1` |
| **[SingleLinePerSelector][]** *enabled*<br> | **[selector-list-comma-newline-after][]** `always` |
| **[SpaceAfterComma][]** *enabled*<br><br><br><br> | **[function-comma-space-after][]**<br>`always-single-line`<br>*Stylelint does not detect issues with commas within a mixin* |
| **[SpaceAfterPropertyColon][]** *enabled*<br>**`style`**<br>`one_space` | **[declaration-colon-space-after][]**<br><br>`always-single-line` |
| **[SpaceAfterPropertyName][]** *enabled*<br> | **[declaration-colon-space-before][]** `never` |
| **[SpaceAfterVariableColon][]** *enabled*<br>**`style`**<br>`at_least_one_space` | **Plugin: [stylelint-scss][stylelint-scss]**<br>**[scss/dollar-variable-colon-space-after][]** `always`<br><br> |
| **[SpaceAfterVariableName][]** *enabled*| **Plugin: [stylelint-scss][stylelint-scss]**<br>**[scss/dollar-variable-colon-space-before][]** `never`|
| **[SpaceAroundOperator][]** *enabled*<br>**`style`**<br>`one_space`<br><br><br> | - <br> stylelint has function-calc-no-unspaced-operator but stylelint does not currently support checking the space around operator inside of scss specific code<br>[Issue logged with stylelint-scss](https://github.com/kristerkari/stylelint-scss/issues/20) |
| **[SpaceBeforeBrace][]** *enabled*<br>**`allow_single_line_padding`**<br>`true`<br><br>**`style`**<br>`space` | **[block-opening-brace-space-before][]**<br>-<br><br><br><br><br> `always` |
| **[SpaceBetweenParens][]** *enabled*<br>**`spaces`**<br> `0` | **[function-parentheses-space-inside][]**<br><br>`never` |
| **[StringQuotes][]** *enabled*<br>**`style`**<br>`single_quotes` | **[string-quotes][]**<br><br>`single` |
| **[TrailingSemicolon][]** *enabled*<br><br> | **[declaration-block-trailing-semicolon][]** `always`<br>**[declaration-block-semicolon-space-before][]** `never` |
| **[TrailingZero][]** *enabled*<br> | **[number-no-trailing-zeros][]** `true` |
| **[UnnecessaryMantissa][]** *enabled*<br> | **[number-no-trailing-zeros][]** `true` |
| **[UnnecessaryParentReference][]** *enabled*<br><br> | **Plugin: [stylelint-scss][selector-no-redundant-nesting-selector]**<br>**[selector-no-redundant-nesting-selector][]** `true` |
| **[UrlQuotes][]** *enabled*<br> | **[function-url-quotes][]** `always`|
| **[VendorPrefix][]** *enabled*<br><br><br><br><br>**`identifier_list`**<br>`base`| **[property-no-vendor-prefix][]** `true` <br> **[selector-no-vendor-prefix][]** `true` <br>**[media-feature-name-no-vendor-prefix][]** `true` <br>**[at-rule-no-vendor-prefix][]** `true` <br>**[value-no-vendor-prefix][]** `true`<br><br><br> |
| **[ZeroUnit][]** *enabled*<br> | **[length-zero-no-unit][]** `true` | 

<!--lint enable maximum-line-length no-html table-pipe-alignment
table-cell-padding-->

[scss-lint]: https://github.com/brigade/scss-lint

[bangformat]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#bangformat
[bemdepth]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#bemdepth
[borderzero]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#borderzero
[chainedclasses]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#chainedclasses
[colorkeyword]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#colorkeyword
[colorvariable]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#colorvariable
[comment]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#comment
[compass-linters]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#compass-linters
[debugstatement]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#debugstatement
[declarationorder]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#declarationorder
[disablelinterreason]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#disablelinterreason
[duplicateproperty]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#duplicateproperty
[elseplacement]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#elseplacement
[emptylinebetweenblocks]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#emptylinebetweenblocks
[emptyrule]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#emptyrule
[extenddirective]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#extenddirective
[finalnewline]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#finalnewline
[hexlength]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexlength
[hexnotation]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexnotation
[hexvalidation]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexvalidation
[idselector]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#idselector
[importantrule]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#importantrule
[importpath]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#importpath
[indentation]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#indentation
[leadingzero]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#leadingzero
[mergeableselector]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#mergeableselector
[nameformat]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#nameformat
[nestingdepth]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#nestingdepth
[placeholderinextend]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#placeholderinextend
[privatenamingconvention]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#privatenamingconvention
[propertycount]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#propertycount
[propertysortorder]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#propertysortorder
[propertyspelling]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#propertyspelling
[propertyunits]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#propertyunits
[pseudoelement]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#pseudoelement
[qualifyingelement]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#qualifyingelement
[selectordepth]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#selectordepth
[selectorformat]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#selectorformat
[shorthand]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#shorthand
[singlelineperproperty]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#singlelineperproperty
[singlelineperselector]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#singlelineperselector
[spaceaftercomma]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftercomma
[spaceafterpropertycolon]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceafterpropertycolon
[spaceafterpropertyname]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceafterpropertyname
[spaceaftervariablecolon]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftervariablecolon
[spaceaftervariablename]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftervariablename
[spacearoundoperator]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacearoundoperator
[spacebeforebrace]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacebeforebrace
[spacebetweenparens]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacebetweenparens
[stringquotes]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#stringquotes
[trailingsemicolon]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#trailingsemicolon
[trailingwhitespace]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#trailingwhitespace
[trailingzero]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#trailingzero
[transitionall]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#transitionall
[unnecessarymantissa]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#unnecessarymantissa
[unnecessaryparentreference]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#unnecessaryparentreference
[urlformat]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#urlformat
[urlquotes]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#urlquotes
[variableforproperty]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#variableforproperty
[vendorprefix]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#vendorprefix
[zerounit]: https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#zerounit

[declaration-bang-space-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-bang-space-before/README.md
[declaration-bang-space-after]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-bang-space-after/README.md
[color-named]: https://github.com/stylelint/stylelint/blob/master/src/rules/color-named/README.md
[at-rule-blacklist]: https://github.com/stylelint/stylelint/blob/master/src/rules/at-rule-blacklist/README.md
[declaration-use-variable]: https://github.com/sh-waqar/stylelint-declaration-use-variable
[declaration-property-value-blacklist]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-property-value-blacklist/README.md
[scss/at-extend-no-missing-placeholder]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-extend-no-missing-placeholder/README.md
[property-no-unknown]: https://github.com/stylelint/stylelint/blob/master/src/rules/property-no-unknown/README.md
[stylelint-scss]: https://github.com/kristerkari/stylelint-scss
[at-import-partial-extension-blacklist]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-import-partial-extension-blacklist/README.md
[at-import-no-partial-leading-underscore]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-import-no-partial-leading-underscore/README.md
[selector-no-redundant-nesting-selector]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/selector-no-redundant-nesting-selector/README.md
[declaration-block-properties-order]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-properties-order/README.md
[stylelint-disable-reason]: https://github.com/stylelint/stylelint/blob/master/src/rules/stylelint-disable-reason/README.md
[declaration-block-no-duplicate-properties]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-no-duplicate-properties/README.md
[rule-nested-empty-line-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/rule-nested-empty-line-before/README.md
[rule-non-nested-empty-line-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/rule-non-nested-empty-line-before/README.md
[block-no-empty]: https://github.com/stylelint/stylelint/blob/master/src/rules/block-no-empty/README.md
[no-missing-end-of-source-newline]: https://github.com/stylelint/stylelint/blob/master/src/rules/no-missing-end-of-source-newline/README.md
[color-hex-length]: https://github.com/stylelint/stylelint/blob/master/src/rules/color-hex-length/README.md
[color-hex-case]: https://github.com/stylelint/stylelint/blob/master/src/rules/color-hex-case/README.md
[color-no-invalid-hex]: https://github.com/stylelint/stylelint/blob/master/src/rules/color-no-invalid-hex/README.md
[selector-no-id]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-id/README.md
[declaration-no-important]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-no-important/README.md
[stylelint-indentation]: https://github.com/stylelint/stylelint/blob/master/src/rules/indentation/README.md
[scss/at-function-pattern]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-function-pattern/README.md
[scss/at-mixin-pattern]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-mixin-pattern/README.md
[scss/dollar-variable-colon-space-after]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-colon-space-after/README.md
[scss/dollar-variable-colon-space-before]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-colon-space-before/README.md
[scss/dollar-variable-pattern]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-pattern/README.md
[number-leading-zero]: https://github.com/stylelint/stylelint/blob/master/src/rules/number-leading-zero/README.md
[no-duplicate-selectors]: https://github.com/stylelint/stylelint/blob/master/src/rules/no-duplicate-selectors/README.md
[max-nesting-depth]: https://github.com/stylelint/stylelint/blob/master/src/rules/max-nesting-depth/README.md
[declaration-block-properties-order]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-properties-order/README.md
[concentric]: https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/concentric.txt
[recess]: https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/recess.txt
[smacss]: https://github.com/brigade/scss-lint/blob/master/data/property-sort-orders/smacss.txt
[unit-whitelist]: https://github.com/stylelint/stylelint/blob/master/src/rules/unit-whitelist/README.md
[declaration-property-unit-whitelist]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-property-unit-whitelist/README.md
[selector-pseudo-element-colon-notation]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-pseudo-element-colon-notation/README.md
[selector-pseudo-element-no-unknown]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-pseudo-element-no-unknown/README.md
[selector-no-qualifying-type]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-qualifying-type/README.md
[selector-max-compound-selectors]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-max-compound-selectors/README.md
[selector-class-pattern]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-class-pattern/README.md
[selector-id-pattern]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-id-pattern/README.md
[scss/percent-placeholder-pattern]: https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/percent-placeholder-pattern/README.md
[shorthand-property-no-redundant-values]: https://github.com/stylelint/stylelint/blob/master/src/rules/shorthand-property-no-redundant-values/README.md
[declaration-block-semicolon-newline-after]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-semicolon-newline-after/README.md
[declaration-block-single-line-max-declarations]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-single-line-max-declarations/README.md
[selector-list-comma-newline-after]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-list-comma-newline-after/README.md
[function-comma-space-after]: https://github.com/stylelint/stylelint/blob/master/src/rules/function-comma-space-after/README.md
[declaration-colon-space-after]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-colon-space-after/README.md
[declaration-colon-space-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-colon-space-before/README.md
[block-opening-brace-space-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/block-opening-brace-space-before/README.md
[function-parentheses-space-inside]: https://github.com/stylelint/stylelint/blob/master/src/rules/function-parentheses-space-inside/README.md
[string-quotes]: https://github.com/stylelint/stylelint/blob/master/src/rules/string-quotes/README.md
[declaration-block-trailing-semicolon]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-trailing-semicolon/README.md
[declaration-block-semicolon-space-before]: https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-semicolon-space-before/README.md
[no-eol-whitespace]: https://github.com/stylelint/stylelint/blob/master/src/rules/no-eol-whitespace/README.md
[number-no-trailing-zeros]: https://github.com/stylelint/stylelint/blob/master/src/rules/number-no-trailing-zeros/README.md
[function-url-quotes]: https://github.com/stylelint/stylelint/blob/master/src/rules/function-url-quotes/README.md
[property-no-vendor-prefix]: https://github.com/stylelint/stylelint/blob/master/src/rules/property-no-vendor-prefix/README.md
[selector-no-vendor-prefix]: https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-vendor-prefix/README.md
[media-feature-name-no-vendor-prefix]: https://github.com/stylelint/stylelint/blob/master/src/rules/media-feature-name-no-vendor-prefix/README.md
[at-rule-no-vendor-prefix]: https://github.com/stylelint/stylelint/blob/master/src/rules/at-rule-no-vendor-prefix/README.md
[value-no-vendor-prefix]: https://github.com/stylelint/stylelint/blob/master/src/rules/value-no-vendor-prefix/README.md
[length-zero-no-unit]: https://github.com/stylelint/stylelint/blob/master/src/rules/length-zero-no-unit/README.md