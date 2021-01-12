
# reverse&lt;E> function

    *<Null safety>*


void reverse
&lt;E>(List&lt;E> elements, [int start = 0, int? end])

<p>Reverses a list, or a part of a list, in-place.</p>

## Implementation

```dart
void reverse<E>(List<E> elements, [int start = 0, int? end]) {
  end = RangeError.checkValidRange(start, end, elements.length);
  _reverse<E>(elements, start, end);
}
```


