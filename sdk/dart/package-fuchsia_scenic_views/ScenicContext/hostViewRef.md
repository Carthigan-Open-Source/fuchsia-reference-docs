
# hostViewRef method

    *<Null safety>*


dynamic hostViewRef
()



## Implementation

```dart
static ViewRef hostViewRef() => ViewRef(
    reference: EventPair((_raw ??= StartupContext.fromStartupInfo().viewRef)
        ?.duplicate(ZX.RIGHT_SAME_RIGHTS)));
```


