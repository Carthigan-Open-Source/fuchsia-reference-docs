
# isNotEmpty property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L44)
    *<Null safety>*


bool isNotEmpty
  
_inherited_

<p>Returns true if there is at least one element in this collection.</p>
<p>May be computed by checking if <code>iterator.moveNext()</code> returns <code>true</code>.</p>

## Implementation

```dart
bool get isNotEmpty => length != 0;
```


