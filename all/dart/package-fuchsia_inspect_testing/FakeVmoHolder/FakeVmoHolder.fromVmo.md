
# FakeVmoHolder.fromVmo constructor




FakeVmoHolder.fromVmo([Vmo](../../zircon/Vmo-class.md) vmo, {[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) retries: 1024})

<p>Snapshots and loads a real VMO in this holder.</p>

## Implementation

```dart
factory FakeVmoHolder.fromVmo(Vmo vmo, {int retries = 1024}) {
  while (retries &gt; 0) {
    retries--;

    &#47;&#47; Spin until we find an even generation count (no concurrent update).
    var headerData = vmo.read(16);
    if (headerData.status != 0 ||
        headerData.bytes.getInt64(8, Endian.little) % 2 != 0) {
      continue;
    }

    &#47;&#47; Read the entire VMO.
    var sizeResult = vmo.getSize();
    if (sizeResult.status != 0) {
      continue;
    }

    var size = sizeResult.size;
    var fullData = vmo.read(size);
    if (fullData.status != 0) {
      continue;
    }

    &#47;&#47; Read the header again, and check that the generation counts match.
    &#47;&#47; This means we have a consistent snapshot.
    var headerDataAfter = vmo.read(16);
    if (headerDataAfter.status != 0 ||
        headerData.bytes.getInt64(8, Endian.little) !=
            headerDataAfter.bytes.getInt64(8, Endian.little)) {
      continue;
    }

    return FakeVmoHolder.usingData(fullData.bytes);
  }

  return null;
}
```


