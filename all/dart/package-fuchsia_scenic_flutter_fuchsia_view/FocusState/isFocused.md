


# isFocused method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;bool> isFocused
()





<p>Gets the current focus state of the root viewRef.</p>



## Implementation

```dart
Future<bool> isFocused() async =>
    await FuchsiaViewsService.instance.platformViewChannel
        .invokeMethod('View.focus.getCurrent') as bool;
```







