# DelayedTextWatcher

### Class definition

`public abstract class DelayedTextWatcher implements TextWatcher`

This class helps to optimize the highlighting process of `SyntaxHighlighter` by delaying the `TextWatcher#afterTextChanged(Editable)` by a specific time (by default 1 second (1000 milliseconds)) and raising an event. This class uses a `Timer` that is restarted every time that `TextWatcher#afterTextChanged(Editable)` is called to prevent lag.

> **Note:** this class is one effort to prevent lag while typing. If you have a better solution then let me know.

### Summary

#### Constructors

#### DelayedTextWatcher()

Creates a new instance and sets the delay to 1 second (1000 milliseconds)

#### DelayedTextWatcher(long)

Creates a new instance and sets the delay to a specific time

#### Methods

* Implemented from [TextWatcher](https://developer.android.com/reference/android/text/TextWatcher.html)

#### <a name="textChanged">abstract void textChanged(Editable edtable)</a>

When the `TextWatcher#afterTextChanged(Editable)` event is called a `Timer` is reseted and delayed to an amout of time. This method is called when that timer is over.

##### Parameters

* editable: the editable text received in `TextWatcher#afterTextChanged(Editable)`.