
# close method

    *<Null safety>*


void close
()


<p>Closes the underlying channel.</p>

## Implementation

```dart
void close() {
  _channel?.close();
  _channel = null;
}
```


