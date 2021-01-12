
# ListSlice&lt;E> constructor

    *<Null safety>*



ListSlice&lt;E>(List&lt;E> source, int start, int end)

<p>Creates a slice of <code>source</code> from <code>start</code> to <code>end</code>.</p>

## Implementation

```dart
ListSlice(this.source, this.start, int end)
    : length = end - start,
      _initialSize = source.length {
  RangeError.checkValidRange(start, end, source.length);
}
```


