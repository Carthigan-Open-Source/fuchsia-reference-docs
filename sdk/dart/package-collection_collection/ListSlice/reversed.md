
# reversed property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L585)
    *<Null safety>*


Iterable&lt;E> reversed
  
_inherited_

<p>Returns an <code>Iterable</code> of the objects in this list in reverse order.</p>

## Implementation

```dart
Iterable<E> get reversed => ReversedListIterable<E>(this);
```


