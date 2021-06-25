
# isFocused method

    *<Null safety>*


Future&lt;bool> isFocused
()


<p>Gets the current focus state of the root viewRef.</p>

## Implementation

```dart
Future<bool> isFocused() async =>
    await FuchsiaViewsService.instance.platformViewChannel
        .invokeMethod('HostView.getCurrentFocusState') as bool;
```


