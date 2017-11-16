This is a comparison of scss-lint rules recommended by Sass Guidelines with similar stylelint rules and not a direct comparison of scss-lint rules with stylelint rules. scss-lint does an excellent job of linting .scss files. Stylelint also has the ability to lint .scss files and with the help of stylelint-scss, it can match a lot of the linter rules from scss-lint.

<table>
<thead>
<tr>
<th>scss-lint rule used in Sass Guidelines</th>
<th>Equivalent lint rules in stylelint</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#bangformat">BangFormat</a></strong> <em>enabled</em><br><strong><code>space_before_bang</code></strong><br><code>true</code><br><br><strong><code>space_after_bang</code></strong><br><code>false</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-bang-space-before/README.md">declaration-bang-space-before</a> / <a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-bang-space-after/README.md">declaration-bang-space-after</a></strong><br><strong><code>declaration-bang-space-before</code></strong><br><code>always</code><br><br><strong><code>declaration-bang-space-after</code></strong><br><code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#bemdepth">BemDepth</a></strong> <em>enabled</em><br><strong><code>max_elements</code></strong> <br><em><code>1</code></em>
</td>
<td>-</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#borderzero">BorderZero</a></strong> <em>enabled</em><br><strong><code>convention</code></strong><br><code>zero</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-property-value-blacklist/README.md">declaration-property-value-blacklist</a></strong><br> <code>"/^border/": ["none"]</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#colorkeyword">ColorKeyword</a></strong> <em>enabled</em>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/color-named/README.md">color-named</a></strong> <code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#debugstatement">DebugStatement</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/at-rule-blacklist/README.md">at-rule-blacklist</a></strong> <code>["debug"]</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#declarationorder">DeclarationOrder</a></strong> <em>enabled</em><br><br><br><br><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-properties-order/README.md">declaration-block-properties-order</a></strong><br><code>alphabetical</code><br><br> <strong>Plugin: <a href="https://github.com/hudochenkov/stylelint-order">stylelint-order</a></strong><br><a href="https://github.com/hudochenkov/stylelint-order/blob/master/rules/order/README.md">order/order</a></strong>
<br>
<pre>
[
  [
    "custom-properties",
    "dollar-variables",
    {
      "type": "at-rule",
      "name": "extend"
    },
    {
      "type": "at-rule",
      "name": "include",
      "hasBlock": false
    },
    "declarations",
    {
      "type": "at-rule",
      "hasBlock": true
    },
    {
      "type": "at-rule",
      "name": "include",
      "hasBlock": true
    },
    {
      "type": "rule",
      "selector": "/^&:\\w/"
    },
    {
      "type": "rule",
      "selector": "/^&::\\w/"
    },
    "rules"
  ]
]
</pre>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#disablelinterreason">DisableLinterReason</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/stylelint-disable-reason/README.md">stylelint-disable-reason</a></strong> <code>always-before</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#elseplacement">ElsePlacement</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>same_line</code>
</td>
<td>-</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#emptylinebetweenblocks">EmptyLineBetweenBlocks</a></strong> <em>enabled</em><br><strong><code>ignore_single_line_blocks</code></strong><br><code>true</code><br><br><br><br><br><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/rule-nested-empty-line-before/README.md">rule-nested-empty-line-before</a></strong> / <strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/rule-non-nested-empty-line-before/README.md">rule-non-nested-empty-line-before</a></strong><br><code>always-multi-line</code><br><br><strong><code>except</code></strong><br><code>first-nested</code><br><br><strong><code>ignore</code></strong><br><code>after-comment</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#emptyrule">EmptyRule</a></strong> <em>enabled</em>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/block-no-empty/README.md">block-no-empty</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#finalnewline">FinalNewline</a></strong> <em>enabled</em><br><strong><code>present</code></strong><br><code>true</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/no-missing-end-of-source-newline/README.md">no-missing-end-of-source-newline</a></strong> <br><br><code>true</code><br>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexlength">HexLength</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>short</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/color-hex-length/README.md">color-hex-length</a></strong><br><br><code>short</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexnotation">HexNotation</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>lowercase</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/color-hex-case/README.md">color-hex-case</a></strong><br><br><code>lower</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#hexvalidation">HexValidation</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/color-no-invalid-hex/README.md">color-no-invalid-hex</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#idselector">IdSelector</a></strong> <em>enabled</em>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-id/README.md">selector-no-id</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#importpath">ImportPath</a></strong> <em>enabled</em><br><strong><code>leading_underscore</code></strong><br><code>false</code><br><br><strong><code>filename_extension</code></strong><br><code>false</code>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss">stylelint-scss</a></strong><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-import-no-partial-leading-underscore/README.md">at-import-no-partial-leading-underscore</a></strong><br><code>true</code><br><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-import-partial-extension-blacklist/README.md">at-import-partial-extension-blacklist</a></strong><br><code>["scss"]</code><br>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#indentation">Indentation</a></strong> <em>enabled</em><br><strong><code>allow_non_nested_indentation</code></strong><br><code>true</code><br><br><strong><code>character</code></strong><br><code>space</code><br><br><strong><code>width</code></strong><br><code>2</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/indentation/README.md">indentation</a></strong><br>-<br>-<br><br><br><code>number</code><br><br><br><code>2</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#leadingzero">LeadingZero</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>include_zero</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/number-leading-zero/README.md">number-leading-zero</a></strong><br><br><code>always</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#nameformat">NameFormat</a></strong> <em>enabled</em><br><strong><code>allow_leading_underscore</code></strong><br><code>true</code><br><br><strong><code>convention</code></strong><br><code>hyphenated_lowercase</code>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss">stylelint-scss</a><br> <a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-function-pattern/README.md">scss/at-function-pattern</a>, <a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-mixin-pattern/README.md">scss/at-mixin-pattern</a>, <a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-pattern/README.md">scss/dollar-variable-pattern</a></strong><br><br><br><code>^[a-z]+([a-z0-9-]+[a-z0-9]+)?$</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#nestingdepth">NestingDepth</a></strong> <em>enabled</em><br><strong><code>max_depth</code></strong><br><code>number</code> <code>1</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/max-nesting-depth/README.md">max-nesting-depth</a></strong><br><br><code>1</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#placeholderinextend">PlaceholderInExtend</a></strong> <em>enabled</em><br>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss">stylelint-scss</a></strong><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/at-extend-no-missing-placeholder/README.md">scss/at-extend-no-missing-placeholder</a></strong><br><code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#privatenamingconvention">PrivateNamingConvention</a></strong> <em>enabled</em><br><strong><code>prefix</code></strong><br><code>_</code>
</td>
<td>-</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#propertyspelling">PropertySpelling</a></strong> <em>enabled</em><br> <strong><code>extra_properties</code></strong><br><code>[]</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/property-no-unknown/README.md">property-no-unknown</a></strong> <br> <strong><code>ignoreProperties</code></strong><br><code>[]</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#pseudoelement">PseudoElement</a></strong> <em>enabled</em><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-pseudo-element-colon-notation/README.md">selector-pseudo-element-colon-notation</a></strong> <code>double</code><br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-pseudo-element-no-unknown/README.md">selector-pseudo-element-no-unknown</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#qualifyingelement">QualifyingElement</a></strong> <em>enabled</em><br><strong><code>allow_element_with_attribute</code></strong><br><code>false</code><br><br><strong><code>allow_element_with_class</code></strong><br><code>false</code><br><br><strong><code>allow_element_with_id</code></strong><br><code>false</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-qualifying-type/README.md">selector-no-qualifying-type</a></strong> <code>true</code><br><br><br><br><br><br><br><br><br>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#selectordepth">SelectorDepth</a></strong> <em>enabled</em><br><strong><code>max_depth</code></strong><br><code>3</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-max-compound-selectors/README.md">selector-max-compound-selectors</a></strong><br><br><code>3</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#selectorformat">SelectorFormat</a></strong> <em>enabled</em><br><strong><code>convention</code></strong><br><code>hyphenated_lowercase</code><br><br><strong><code>class_convention</code></strong><br>`^(?:u</td>
<td>is</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#shorthand">Shorthand</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/shorthand-property-no-redundant-values/README.md">shorthand-property-no-redundant-values</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#singlelineperproperty">SingleLinePerProperty</a></strong> <em>enabled</em><br><strong><code>allow_single_line_rule_sets</code></strong><br><code>false</code><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-semicolon-newline-after/README.md">declaration-block-semicolon-newline-after</a></strong><br><code>always</code><br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-single-line-max-declarations/README.md">declaration-block-single-line-max-declarations</a></strong><br><code>1</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#singlelineperselector">SingleLinePerSelector</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-list-comma-newline-after/README.md">selector-list-comma-newline-after</a></strong> <code>always</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftercomma">SpaceAfterComma</a></strong> <em>enabled</em><br><br><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/function-comma-space-after/README.md">function-comma-space-after</a></strong><br><code>always-single-line</code><br><em>Stylelint does not detect issues with commas within a mixin</em>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceafterpropertycolon">SpaceAfterPropertyColon</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>one_space</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-colon-space-after/README.md">declaration-colon-space-after</a></strong><br><br><code>always-single-line</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceafterpropertyname">SpaceAfterPropertyName</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-colon-space-before/README.md">declaration-colon-space-before</a></strong> <code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftervariablecolon">SpaceAfterVariableColon</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>at_least_one_space</code>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss">stylelint-scss</a></strong><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-colon-space-after/README.md">scss/dollar-variable-colon-space-after</a></strong> <code>always</code><br><br>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spaceaftervariablename">SpaceAfterVariableName</a></strong> <em>enabled</em>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss">stylelint-scss</a></strong><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/dollar-variable-colon-space-before/README.md">scss/dollar-variable-colon-space-before</a></strong> <code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacearoundoperator">SpaceAroundOperator</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>one_space</code><br><br><br>
</td>
<td>- <br> stylelint has function-calc-no-unspaced-operator but stylelint does not currently support checking the space around operator inside of scss specific code<br><a href="https://github.com/kristerkari/stylelint-scss/issues/20">Issue logged with stylelint-scss</a>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacebeforebrace">SpaceBeforeBrace</a></strong> <em>enabled</em><br><strong><code>allow_single_line_padding</code></strong><br><code>true</code><br><br><strong><code>style</code></strong><br><code>space</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/block-opening-brace-space-before/README.md">block-opening-brace-space-before</a></strong><br>-<br><br><br><br><br> <code>always</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#spacebetweenparens">SpaceBetweenParens</a></strong> <em>enabled</em><br><strong><code>spaces</code></strong><br> <code>0</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/function-parentheses-space-inside/README.md">function-parentheses-space-inside</a></strong><br><br><code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#stringquotes">StringQuotes</a></strong> <em>enabled</em><br><strong><code>style</code></strong><br><code>single_quotes</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/string-quotes/README.md">string-quotes</a></strong><br><br><code>single</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#trailingsemicolon">TrailingSemicolon</a></strong> <em>enabled</em><br><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-trailing-semicolon/README.md">declaration-block-trailing-semicolon</a></strong> <code>always</code><br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/declaration-block-semicolon-space-before/README.md">declaration-block-semicolon-space-before</a></strong> <code>never</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#trailingzero">TrailingZero</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/number-no-trailing-zeros/README.md">number-no-trailing-zeros</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#unnecessarymantissa">UnnecessaryMantissa</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/number-no-trailing-zeros/README.md">number-no-trailing-zeros</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#unnecessaryparentreference">UnnecessaryParentReference</a></strong> <em>enabled</em><br><br>
</td>
<td>
<strong>Plugin: <a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/selector-no-redundant-nesting-selector/README.md">stylelint-scss</a></strong><br><strong><a href="https://github.com/kristerkari/stylelint-scss/blob/master/src/rules/selector-no-redundant-nesting-selector/README.md">selector-no-redundant-nesting-selector</a></strong> <code>true</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#urlquotes">UrlQuotes</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/function-url-quotes/README.md">function-url-quotes</a></strong> <code>always</code>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#vendorprefix">VendorPrefix</a></strong> <em>enabled</em><br><br><br><br><br><strong><code>identifier_list</code></strong><br><code>base</code>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/property-no-vendor-prefix/README.md">property-no-vendor-prefix</a></strong> <code>true</code> <br> <strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/selector-no-vendor-prefix/README.md">selector-no-vendor-prefix</a></strong> <code>true</code> <br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/media-feature-name-no-vendor-prefix/README.md">media-feature-name-no-vendor-prefix</a></strong> <code>true</code> <br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/at-rule-no-vendor-prefix/README.md">at-rule-no-vendor-prefix</a></strong> <code>true</code> <br><strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/value-no-vendor-prefix/README.md">value-no-vendor-prefix</a></strong> <code>true</code><br><br><br>
</td>
</tr>
<tr>
<td>
<strong><a href="https://github.com/brigade/scss-lint/blob/master/lib/scss_lint/linter/README.md#zerounit">ZeroUnit</a></strong> <em>enabled</em><br>
</td>
<td>
<strong><a href="https://github.com/stylelint/stylelint/blob/master/src/rules/length-zero-no-unit/README.md">length-zero-no-unit</a></strong> <code>true</code>
</td>
</tr>
</tbody>
</table>