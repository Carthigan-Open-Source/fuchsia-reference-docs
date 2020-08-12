
# dispose method



void dispose
()


<p>Releases native resources held by <code>SceneHost</code> object in Flutter engine.</p>

## Implementation

```dart
void dispose() {
  if (usePlatformView) {
    final args = <String, dynamic>{'viewId': viewId};
    _platformViewChannel.invokeMethod('View.dispose', args);
    onUnavailable?.call(this);
  } else {
    _sceneHost.dispose();
    _sceneHost = null;
  }
}
```


