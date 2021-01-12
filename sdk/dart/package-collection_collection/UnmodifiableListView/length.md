
# length property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/collections.dart#L21)
    *<Null safety>*


int length
  
_override_

<p>The number of objects in this list.</p>
<p>The valid indices for a list are <code>0</code> through <code>length - 1</code>.</p>

## Implementation

```dart
int get length => _source.length;
```

length=
(int newLength)  
_inherited_

<p>This operation is not supported by an unmodifiable list.</p>

## Implementation

```dart
set length(int newLength) {
  throw new UnsupportedError(
      "Cannot change the length of an unmodifiable list");
}
```

