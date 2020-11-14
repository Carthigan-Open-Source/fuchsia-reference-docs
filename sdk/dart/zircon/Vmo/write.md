
# write method

    *<Null safety>*


int write
(ByteData data, [int vmoOffset = 0])



## Implementation

```dart
int write(ByteData data, [int vmoOffset = 0]) {
  if (handle == null) {
    return ZX.ERR_INVALID_ARGS;
  }

  return System.vmoWrite(handle!, vmoOffset, data);
}
```


