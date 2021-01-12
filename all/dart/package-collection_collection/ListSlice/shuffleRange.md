
# shuffleRange method

    *<Null safety>*


void shuffleRange
(int start, int end, [Random? random])


<p>Shuffles a range of elements.</p>
<p>If <code>random</code> is omitted, a new instance of <code>Random</code> is used.</p>

## Implementation

```dart
void shuffleRange(int start, int end, [Random? random]) {
  if (source.length != _initialSize) {
    throw ConcurrentModificationError(source);
  }
  RangeError.checkValidRange(start, end, length);
  algorithms.shuffle(source, this.start + start, this.start + end, random);
}
```


