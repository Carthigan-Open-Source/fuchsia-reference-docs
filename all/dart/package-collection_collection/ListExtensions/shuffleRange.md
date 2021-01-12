
# shuffleRange method

    *<Null safety>*


void shuffleRange
(int start, int end, [Random? random])


<p>Shuffle a range of elements.</p>

## Implementation

```dart
void shuffleRange(int start, int end, [Random? random]) {
  RangeError.checkValidRange(start, end, length);
  shuffle(this, start, end, random);
}
```


