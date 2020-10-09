
# setViewProperties method



void setViewProperties
({[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable: true, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) hitTestable: true})


<p>Sets properties on the remote Scene represented by this connection.</p>
<p>Called by <code>ChildViewRenderBox2</code> when the <code>focusable</code> and <code>hitTestable</code>
properties are changed.</p>

## Implementation

```dart
void setViewProperties({bool focusable = true, bool hitTestable = true}) {
  final args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
  };
  _platformViewChannel.invokeMethod('View.update', args);
}
```


