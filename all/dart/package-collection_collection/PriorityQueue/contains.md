
# contains method

    *<Null safety>*


bool contains
(E object)


<p>Checks if <code>object</code> is in the queue.</p>
<p>Returns true if the element is found.</p>
<p>Uses the <code>Object.==</code> of elements in the queue to check
for whether they are equal to <code>object</code>.
Equal objects objects must have the same priority
according to the <code>comparison</code> function.
That is, if <code>a == b</code> then <code>comparison(a, b) == 0</code>.
If that is not the case, this check might fail to find
an object.</p>

## Implementation

```dart
bool contains(E object);
```


