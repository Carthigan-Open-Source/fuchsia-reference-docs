
# reverseRange method

    *<Null safety>*


void reverseRange
(int start, int end)


<p>Reverses the elements in a range of the list.</p>

## Implementation

```dart
void reverseRange(int start, int end) {
  RangeError.checkValidRange(start, end, length);
  while (start < --end) {
    var tmp = this[start];
    this[start] = this[end];
    this[end] = tmp;
    start += 1;
  }
}
```


