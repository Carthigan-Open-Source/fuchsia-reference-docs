
# shuffle method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L362)
    *<Null safety>*


void shuffle
([Random? random])
_inherited_

<p>Shuffles the elements of this list randomly.</p>

## Implementation

```dart
void shuffle([Random? random]) {
  random ??= Random();
  if (random == null) throw "!"; // TODO(38493): The `??=` should promote.

  int length = this.length;
  while (length > 1) {
    int pos = random.nextInt(length);
    length -= 1;
    var tmp = this[length];
    this[length] = this[pos];
    this[pos] = tmp;
  }
}
```


