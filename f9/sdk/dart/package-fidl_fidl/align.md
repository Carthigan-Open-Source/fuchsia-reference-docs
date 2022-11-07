


# align function










int align
(int size)






## Implementation

```dart
int align(int size) => (size + _kAlignmentMask) & ~_kAlignmentMask;
```







