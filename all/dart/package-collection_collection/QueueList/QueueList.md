
# QueueList&lt;E> constructor

    *<Null safety>*



QueueList&lt;E>([int? initialCapacity])

<p>Creates an empty queue.</p>
<p>If <code>initialCapacity</code> is given, prepare the queue for at least that many
elements.</p>

## Implementation

```dart
QueueList([int? initialCapacity])
    : this._init(_computeInitialCapacity(initialCapacity));
```


