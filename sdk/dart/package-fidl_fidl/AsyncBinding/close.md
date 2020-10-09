
# close method



void close
([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) statusCode])


<p>Close the bound channel.</p>
<p>This function does nothing if the object is not bound.</p>

## Implementation

```dart
void close([int statusCode]) {
  if (isBound) {
    if (statusCode != null) {
      _writeEpitaph(statusCode);
    }
    _reader.close();
    _impl = null;

    state = InterfaceState.closed;
  }
}
```


