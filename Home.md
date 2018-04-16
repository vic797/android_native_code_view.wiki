# Native Syntax Highlighter for Android

This library allows you to highlight syntax in an Android Native way using `Spannable`.
A different way than other syntax highlighters that use a `WebView` with a Javascript library.

Features:
* Optimized: set the spans only in the current line, in a region or in the entire view.
* Personalization: Add your own rules using JSON. They can be loaded from a JSON string or a JSON file in assets or in the external storage.
* Read Only: use it as a `TextView`
* Any number of rules: add all the rules that you want (could affect the performance)

By default this library does not include any syntax; you can create your own syntax files using JSON or by
adding the `Syntax` rules by code.

## Example

> **Note:** this example is for an `Activity` but you can use it in a `Frament`

Add to your layout a `LineCountLayout` and set inside a `SyntaxHighlighter`:

```xml
<com.vic797.syntaxhighlight.LineCountLayout
    app:numberSize="15sp"
    android:id="@+id/line_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <com.vic797.syntaxhighlight.SyntaxHighlighter
        android:id="@+id/edit_text"
        android:padding="5dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />

</com.vic797.syntaxhighlight.LineCountLayout>
```

Then implement the `SyntaxListener` in your `Activity`.

And finally set your `onCreate` method in your `Activity`:

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);

    //Get the LineCountLayout instance
    LineCountLayout layout = findViewById(R.id.line_layout);

    //Get the SyntaxHighlighter instance
    SyntaxHighlighter editText = findViewById(R.id.edit_text);

    //Add the syntax rule from a JSON file in assets
    editText.addSyntax(getAssets(), "java.json");

    //Attach the view to the LineCountLayout
    layout.attachEditText(editText);

    //Activate the highlight process
    editText.startHighlight(false);
}
```

## Tips

1. You can add the syntax rules from any variation of `addSyntax`:

* `SyntaxHighlighter#addSyntax(Syntax...)`
* `SyntaxHighlighter#addSyntax(int, String)`
* `SyntaxHighlighter#addSyntax(String)`
* `SyntaxHighlighter#addSyntax(File)`
* `SyntaxHighlighter#addSyntax(AssetManager, String)`

2. To stop the `SyntaxHighlighter` from setting spans call `SyntaxHighlighter#stopHighlight(boolean, boolean)`.

3. If you call `SyntaxHighlighter#startHighlight(boolean)` with `true` it will color all the text, if you send `false` as the parameter it will only color the visible region.


