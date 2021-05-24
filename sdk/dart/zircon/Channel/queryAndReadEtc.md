
# queryAndReadEtc method

    *<Null safety>*


[ReadEtcResult](../../zircon/ReadEtcResult-class.md) queryAndReadEtc
()



## Implementation

```dart
ReadEtcResult queryAndReadEtc() {
  if (handle == null) {
    return const ReadEtcResult(ZX.ERR_INVALID_ARGS);
  }
  return System.channelQueryAndReadEtc(handle!);
}
```


