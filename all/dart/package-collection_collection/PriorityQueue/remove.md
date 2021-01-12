
# remove method

    *<Null safety>*


bool remove
(E element)


<p>Removes an element of the queue that compares equal to <code>element</code>.</p>
<p>Returns true if an element is found and removed,
and false if no equal element is found.</p>
<p>If the queue contains more than one object equal to <code>element</code>,
only one of them is removed.</p>
<p>Uses the <code>Object.==</code> of elements in the queue to check
for whether they are equal to <code>element</code>.
Equal objects objects must have the same priority
according to the <code>comparison</code> function.
That is, if <code>a == b</code> then <code>comparison(a, b) == 0</code>.
If that is not the case, this check might fail to find
an object.</p>

## Implementation

```dart
bool remove(E element);
```


