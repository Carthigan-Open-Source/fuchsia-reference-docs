
# dispatchPointerEvent method

    *<Null safety>*

- @override

Future&lt;void> dispatchPointerEvent
(dynamic event)


<p>Dispatch pointer events for the child view.</p>

## Implementation

```dart
@override
Future<void> dispatchPointerEvent(PointerEvent event) async {
  return onPointerEvent?.call(this, event);
}
```


