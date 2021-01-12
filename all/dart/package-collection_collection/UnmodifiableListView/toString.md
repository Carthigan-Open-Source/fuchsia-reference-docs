
# toString method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L587)
    *<Null safety>*


String toString
()
_inherited_

<p>Returns a string representation of this object.</p>

## Implementation

```dart
String toString() => IterableBase.iterableToFullString(this, '[', ']');
```


