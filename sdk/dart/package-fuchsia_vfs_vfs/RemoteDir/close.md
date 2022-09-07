


# close method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

void close
()

_<span class="feature override">override</span>_



<p>Close this node and all of its bindings and children.</p>



## Implementation

```dart
@override
void close() {
  if (!_isClosed) {
    _proxy.ctrl.close();
    _isClosed = true;
  }
}
```







