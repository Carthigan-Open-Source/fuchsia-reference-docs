
# closeHandles method



void closeHandles
()



## Implementation

```dart
void closeHandles() {
  if (handles != null) {
    for (int i = 0; i &lt; handles.length; ++i) {
      handles[i].close();
    }
  }
}
```


