# LineCountLayout

### Class information

`public class LineCountLayout extends ScrollView`

java.lang.Object

&#8618; android.view.View

&nbsp; &#8618; android.view.ViewGroup

&nbsp;&nbsp; &#8618; android.widget.FrameLayout

&nbsp;&nbsp;&nbsp; &#8618; android.widget.ScrollView 

&nbsp;&nbsp;&nbsp;&nbsp; &#8618; com.vic797.syntaxhighlight.LineCountLayout

A layout that allows to add a line counter strip to any view that extends from [EditText](https://developer.android.com/reference/android/widget/EditText.html)

### Summary

#### XML Attributes

|Attribute|Format|Function|
|---|---|---|
|stripColor|color|[setStripColor(@ColorInt int)](#setStripColor)|
|textColor|color|[setTextColor(@ColorInt int)](#setTextColor)|
|textSize|dimension|[setTextSize(float)](#setTextSize)|

#### Methods

* Inherited from [android.widget.ScrollView](https://developer.android.com/reference/android/widget/ScrollView.html)

#### Public methods

|Return|Method|Description|
|---|---|---|
|void|[attachEditText(EditText)](#attachEditText)|Attach an [EditText](https://developer.android.com/reference/android/widget/EditText.html)|
|int|[getTextColor()](#getTextColor)|Returns the text color of the line numbers|
|float|[getTextSize()](#getTextSize)|Returns the size of the text|
|int|[getStripColor()](#getStripColor)|Returns the background color of the line numbers|
|void|[setTextColor(int)](#setTextColor)|Set the color of the text|
|void|[setTextSize(float)](#setTextSize)|Set the size of the text|
|void|[setStripColor(int)](#setStripColor)|Set the background color of the line numbers|
|void|[update()](#update)|Updates the layout|


#### Public methods

#### <a name="attachEditText">attachEditText(@NonNull EditText editText)</a>

Attach an [EditText](https://developer.android.com/reference/android/widget/EditText.html) and attach a `TextWatcher`
to handle all the text updates.

##### Parameters

* editText: the [EditText](https://developer.android.com/reference/android/widget/EditText.html). Can not be `null`.

#### <a name="getTextColor">getTextColor()</a>

Returns the text color of the line numbers

##### Return
* a `@ColorInt` integer

#### <a name="getTextSize">getTextSize()</a>

Returns the size of the text

##### Return
* a float value

#### <a name="getStripColor">getStripColor()</a>

Returns the background color of the line numbers

##### Return
* a `@ColorInt` integer

#### <a name="setTextColor">setTextColor(@ColorInt int color)</a>

Set the color of the line numbers

##### Parameters
* color: an integer value that represents a color

#### <a name="setTextSize">setTextSize(float size)</a>

Set the size of the line numbers

##### Parameters
* size: the size of the text

#### <a name="setStripColor">setStripColor(@ColorInt int color)</a>

Set the background color of the line numbers

##### Parameters
* color: an integer value that represents a color

#### <a name="update">update()</a>

Redraw the entire layout

