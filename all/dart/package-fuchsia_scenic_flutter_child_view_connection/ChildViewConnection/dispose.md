
# dispose method



void dispose
()


<p>Releases native resources held by <code>SceneHost</code> object in Flutter engine.</p>

## Implementation

```dart
void dispose() {
  _sceneHost.dispose();
  _sceneHost = null;
}
```


