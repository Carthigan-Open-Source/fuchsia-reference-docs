
# claimMemoryComplete method

    *<Null safety>*


void claimMemoryComplete
()


<p>This method should be invoked as soon as the out-of-line object defined by
a call to the claimMemory() method has been fully read.</p>

## Implementation

```dart
void claimMemoryComplete() {
  _nextOutOfLineDepth--;
}
```


