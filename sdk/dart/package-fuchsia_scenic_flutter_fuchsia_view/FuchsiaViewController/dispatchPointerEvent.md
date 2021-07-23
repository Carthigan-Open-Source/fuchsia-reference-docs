


# dispatchPointerEvent method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

Future&lt;void> dispatchPointerEvent
(dynamic event)





<p>Dispatch pointer events for the child view. This MUST NOT be called
directly.</p>



## Implementation

```dart
@override
Future<void> dispatchPointerEvent(PointerEvent event) async {
  return onPointerEvent?.call(this, event);
}
```







