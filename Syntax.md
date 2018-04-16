# Syntax

### Class information

`public final class Syntax`

java.lang.Object

&#8618; com.vic797.syntaxhighlight.Syntax

Syntax rules for `SyntaxHighlighter`.

#### Constructor

#### Syntax(@ColorInt int color, String regex)

Creates an instance of `Syntax` with a color and a regular expression

##### Parameters

* color: an integer value that represents a color
* regex: a regular expression

#### Public methods

|Return|Method|Description|
|---|---|---|
|int|[getBackgroundColor()](#getBackgroundColor)|Get the background color|
|int|[getColor()](#getColor)|Get the foreground color|
|@SpanStyle int|[getFormatFlag()](#getFormatFlag)|Return the current format flag
|String|[getRegex()](#getRegex)|Get the regular expression|
|Syntax|[setBackgroundColor(int)](#setBackgroundColor)|Set a background color|
|Syntax|[setFormatFlag(@SpanStyle int)](#setFormatFlag_int)|Set the format flag as the style|
|Syntax|[setFormatFlag(String)](#setFormatFlag_String)|Set the format flag as the style from a string value|

#### Public methods

#### <a name="getBackgroundColor">getBackgroundColor()</a>

Get the background color for the span

##### Returns

an integer value that represents a color

#### <a name="getColor">getColor()</a>

Get the text color for the span

##### Returns

an integer value that represents a color

#### <a name="getFormatFlag">getFormatFlag()</a>

Returns the current format flag for the rule

##### Returns

Any of the possible values in the `StyleSpan` interface

#### <a name="getRegex">getRegex()</a>

Get the regular expression used for the span

##### Returns
a regular expression

#### <a name="setBackgroundColor">setBackgroundColor(@ColorInt int color)</a>

Set a background color for the span

##### Parameters

* color: an integer value that represents a color

#### <a name="setFormatFlag_int">setFormatFlag(@SpanStyle int)</a>

Set a format flag from a value in the `SpanStyle` interface

#### <a name="setFormatFlag_String">setFormatFlag(String)</a>

Set a format flag from a string representation.

##### Possible values

Any of: `normal`, `bold`, `italic` or`bold|italic`
