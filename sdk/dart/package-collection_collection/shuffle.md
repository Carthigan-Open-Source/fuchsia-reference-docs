
# shuffle function

    *<Null safety>*


void shuffle
(List elements, [int start = 0, int? end, Random? random])

<p>Shuffles a list randomly.</p>
<p>A sub-range of a list can be shuffled by providing <code>start</code> and <code>end</code>.</p>
<p>If <code>start</code> or <code>end</code> are omitted,
they default to the start and end of the list.</p>
<p>If <code>random</code> is omitted, it defaults to a new instance of <code>Random</code>.</p>

## Implementation

```dart
void shuffle(List elements, [int start = 0, int? end, Random? random]) {
  random ??= Random();
  end ??= elements.length;
  var length = end - start;
  while (length > 1) {
    var pos = random.nextInt(length);
    length--;
    var tmp1 = elements[start + pos];
    elements[start + pos] = elements[start + length];
    elements[start + length] = tmp1;
  }
}
```


