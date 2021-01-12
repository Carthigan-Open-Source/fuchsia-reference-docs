
# operator [] method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/collections.dart#L23)
    *<Null safety>*


E operator []
(int index)
_override_

<p>Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.</p>

## Implementation

```dart
E operator [](int index) => _source.elementAt(index);
```


