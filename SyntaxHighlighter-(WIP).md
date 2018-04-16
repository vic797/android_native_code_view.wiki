# SyntaxHighlighter

### Class information
`public class SyntaxHighlighter extends AppCompatEditText`

java.lang.Object

&#8618; android.view.View

&nbsp;&nbsp;&#8618; android.widget.TextView

&nbsp;&nbsp;&nbsp;&nbsp;&#8618; android.widget.EditText

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8618; android.support.v7.widget.AppCompatEditText  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&#8618; com.vic797.syntaxhighlight.SyntaxHighlighter

This class allows you to highlight syntax in an Android Native way using spans.

#### Features:
* Optimized: set the spans only in the current line, in a region or in the entire view.
* Personalization: Add your own rules using JSON. They can be loaded from a JSON string or a JSON file in assets or in the external storage.
* Read Only: use as a `TextView`
* Any number of rules: add all the rules that you want (could affect the performance)

By default this library does not include any syntax; you can create your own syntax files using JSON or by
adding the `Syntax` rules by code.

> **Known bug:** Lag while editing with a lot of visible spans

### XML Attributes

* Inherited from [android.support.v7.widget.AppCompatEditText](https://developer.android.com/reference/android/support/v7/widget/AppCompatEditText.html)

|Attribute|Format|Function|
|---|---|---|
|highlightCurrentLine|boolean|[highlightCurrentLine(boolean)](#highlightCurrentLine)|
|highlightLinks|boolean|[highlightLinks(boolean)](#highlightLinks)|
|stripLineColor|color|[stripLineColor(int)](#stripLineColor)|
|stripLinesInReadOnlyMode|boolean|[stripLinesInReadOnlyMode(boolean)](#stripLinesInReadOnlyMode)|
|readonly|boolean|[setReadonly(boolean)](#setReadonly)|

### Methods

* Inherited from [android.support.v7.widget.AppCompatEditText](https://developer.android.com/reference/android/support/v7/widget/AppCompatEditText.html)

|Return|Method|Description|
|---|---|---|
|void|[addMultiLineComment(String, String, int)](#addMultiLineComment)|Add a rule for multiple line comments|
|void|[addSingleLineComment(String, int)](#addSingleLineComment)|Add a rule for single line comments|
|void|[addSyntax(Syntax...)](#addSyntax_Syntax)|Add a group of syntax rules|
|void|[addSyntax(@ColorInt int, String)](#addSyntax_int_String)|Add a single rule|
|void|[addSyntax(String)](#addSyntax_String)|Add a rule from a JSON string|
|void|[addSyntax(File)](#addSyntax_File)|Read a JSON file|
|void|[addSyntax(AssetManager, String)](#addSyntax_AssetManager_String)|Add syntax from a file in `assets`|
|void|[clear()](#clear)|Clears all the spans|
|void|[enableHorizontalScroll(boolean)](#enableHorizontalScroll)|Enable the horizontal scroll|
|int|[getCurrentLine()](#getCurrentLine)|Returns the current line|
|@ColorInt int|[getStripColor()](#getStripColor)|Get the current highlight color|
|boolean|[isHighlightCurrentLine()](#isHighlightCurrentLine)|A indicator is drawed on the current line|
|boolean|[isHighlighting()](#isHighlighting)|Returns true if [startHighlight(boolean)](#startHighlight) has been called|
|boolean|[isStripLinesInReadOnly()](#isStripLinesInReadOnly)|Check if the strip pattern is enabled|
|void|[highlightLinks(boolean)](#highlightLinks)|Use `Linkify` on the links|
|void|[setListener(SyntaxListener)](#setListener)|Set a listener for the highlight events|
|void|[setReadonly(boolean)](#setReadonly)|Set the view in read only mode|
|void|[removeAllRules()](#removeAllRules)|Remove all the syntax rules|
|void|[removeSyntax(Syntax)](#removeSyntax_Syntax)|Remove a syntax entry|
|void|[removeSyntax(int)](#removeSyntax)|Remove a syntax entry from an index|
|void|[setHighlightCurrentLine(boolean)](#setHighlightCurrentLine)|Highlight the current line|
|void|[setStripColor(int)](#setStripColor)|Set a color for the line hightlight|
|void|[setStripLinesInReadOnly(boolean)](#setStripLinesInReadOnly)|Set a alternated pattern in read only mode|
|void|[startHighlight(boolean)](#startHighlight)|Start the highlighter **Must be called!**|
|void|[stopHighlight(boolean, boolean)](#stopHighlight)|Stop the highlighter|
|void|[updateRegion(int, int)](#updateRegion)|Update a region of lines|
|void|[updateVisibleRegion()](#updateVisibleRegion)|Updates the spans in the visible lines|