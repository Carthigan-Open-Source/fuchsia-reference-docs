


# hostViewRef method




    *[<Null safety>](https://dart.dev/null-safety)*




dynamic hostViewRef
()








## Implementation

```dart
static ViewRef hostViewRef() => ViewRef(
    reference: EventPair((_raw ??= MxStartupInfo.takeViewRef())
        .duplicate(ZX.RIGHT_SAME_RIGHTS)));
```







