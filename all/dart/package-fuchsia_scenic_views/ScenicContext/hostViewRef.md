
# hostViewRef method

    *<Null safety>*


dynamic hostViewRef
()



## Implementation

```dart
static ViewRef hostViewRef() => ViewRef(
    reference: EventPair((_raw ??= MxStartupInfo.takeViewRef())
        .duplicate(ZX.RIGHT_SAME_RIGHTS)));
```


