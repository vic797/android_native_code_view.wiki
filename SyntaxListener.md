# SyntaxListener

### Interface definition

`public interface SyntaxListener`

This interface is a listener for the `SyntaxHighlighter`'s events.

#### Events

#### <a name="onLineClick">onLineClick(Editable editable, String text, int line)</a>

Called when a line is clicked. Is recommended to listen this event if `SyntaxHighlighter` is in read only mode.

##### Parameters

* ediable: the editable text of `SyntaxHighlighter` text
* text: the text of the line
* line: the clicked line number in base 0

#### <a name="onHighlightStart">onHighlightStart(Editable editable)</a>

Called when a highligh process has started

##### Parameters

* ediable: the editable text of `SyntaxHighlighter` text

#### <a name="onHighlightEnd">onHighlightEnd(Editable editable)</a>

Called when a highligh process has ended

##### Parameters 

* ediable: the editable text of `SyntaxHighlighter` text

#### <a name="onError">onError(Exception e)</a>

Called when an error happens

##### Parameters

* e: the exception