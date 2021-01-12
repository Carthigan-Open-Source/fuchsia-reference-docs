
# isEmpty property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L94)
    *<Null safety>*


bool isEmpty
  
_inherited_

<p>Returns <code>true</code> if there are no elements in this collection.</p>
<p>May be computed by checking if <code>iterator.moveNext()</code> returns <code>false</code>.</p>

## Implementation

```dart
@pragma("vm:prefer-inline")
bool get isEmpty => length == 0;
```


