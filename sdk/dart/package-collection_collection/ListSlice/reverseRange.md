
# reverseRange method

    *<Null safety>*


void reverseRange
(int start, int end)


<p>Reverses a range of elements.</p>

## Implementation

```dart
void reverseRange(int start, int end) {
  RangeError.checkValidRange(start, end, length);
  source.reverseRange(this.start + start, this.start + end);
}
```


