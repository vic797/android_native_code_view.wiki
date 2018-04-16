# JSON Structure

`SyntaxHiglight` defines the following constants that can be used in a syntax JSON:

```java

private static final String JSON_RULES = "rules";
private static final String JSON_SYNTAX = "syntax_";
private static final String JSON_REGEX = "regex";
private static final String JSON_COLOR = "color";
private static final String JSON_BACKCOLOR = "backcolor";
private static final String JSON_BEGIN = "begin";
private static final String JSON_END = "end";
private static final String JSON_COMMENT_SINGLE = "comment_single";
private static final String JSON_COMMENT_MULTI = "comment_multiple";
private static final String JSON_STYLE = "style";

```

## Specification

* `rules`: expects an integer value. Must match with the count of `syntax_` objects.
* `syntax_`: expects a number after the underscore. Must be in the range of 1 and the value in the `rules` object.
* `regex`: a regular expression. Must only be a child of a `syntax_` object.
* `color`: a hexadecimal color value for the foreground. Can be a child of `syntax_`, `comment_single` or `comment_multiple` objects.
* `backcolor`: a hexadecimal color value for the background. Can be a child of `syntax_`, `comment_single` or `comment_multiple` objects.
* `begin`: the usage depends of its parent:
  * as a child of `comment_single` indicates how the string must start to match as a single line comment.
  * as a child of `comment_multiple` indicates the first secuence of charaters used in a multiple line comment.
* `end`: must be a child of `comment_multiple`. Indicates the last secuence of charaters used in a multiple line comment.
* `style`: indicates the style of the span; the possible values are: `normal`, `bold`, `italic` and `bold|italic`. Can be a child of `syntax_`, `comment_single` or `comment_multiple` objects.

## Example

This JSON sets the rules for Java syntax:

```json
{
  "comment_single": {
    "begin":"//",
    "color":"#757575"
  },
  "comment_multiple": {
    "begin":"/*",
    "end":"*/",
    "color":"#757575"
  },
  "rules":5,
  "syntax_1":{
    "regex":"\\b(a(bstract|ssert)|c(ontinue|a(tch|se)|har|lass|onst)|f(or|inal(ly)?|loat)|n(ew|ative)|s(witch|ort|t(atic|rictfp)|uper|ynchronized)|d(efault|ouble)|goto|p(ackage|r(ivate|otected)|ublic)|b(oolean|reak|yte)|do|i(f|m(plements|port)|n(t(erface)?|stanceof))|t(h(is)|hrows?|r(ansient|y))|e(lse|num|xtends)|return|vo(id|latile)|long|while)\\b",
    "color":"#0000ff"
  },
  "syntax_2":{
    "regex":"\\(|\\)|\\[|\\]|:|;|\\.|\\||;|\\&|\\{|\\}",
    "color":"#b71c1c"
  },
  "syntax_3":{
    "regex":"@\\w+",
    "color":"#b87333"
  },
  "syntax_4":{
    "regex":"\\b\\d+[\\.]?\\d*([eE]\\-?\\d+)?[lLdDfF]?\\b|\\b0x[a-fA-F\\d]+\\b",
    "color":"#f4511e",
    "style":"italic"
  },
  "syntax_5":{
    "regex":"(\\\"(.*)\\\"|\\\'(.*)\\\')",
    "color":"#ff0000"
  }
}
```