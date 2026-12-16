


# close method




    *[<Null safety>](https://dart.dev/null-safety)*




void close
()





<p>Closes root directory</p>



## Implementation

```dart
void close() {
  if (_isClosed) {
    return;
  }
  _root.close();
  _isClosed = true;
}
```







