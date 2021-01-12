
# UnmodifiableSetView&lt;E>.empty constructor

    *<Null safety>*


const
UnmodifiableSetView&lt;E>.empty()

<p>An unmodifiable empty set.</p>
<p>This is the same as <code>UnmodifiableSetView(Set())</code>, except that it
can be used in const contexts.</p>

## Implementation

```dart
const factory UnmodifiableSetView.empty() = EmptyUnmodifiableSet<E>;
```


