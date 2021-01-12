
# whereNotNull method

    *<Null safety>*


Iterable&lt;T> whereNotNull
()


<p>The non-<code>null</code> elements of this <code>Iterable</code>.</p>
<p>Returns an iterable which emits all the non-<code>null</code> elements
of this iterable, in their original iteration order.</p>
<p>For an <code>Iterable&lt;X?&gt;</code>, this method is equivalent to <code>.whereType&lt;X&gt;()</code>.</p>

## Implementation

```dart
Iterable<T> whereNotNull() sync* {
  for (var element in this) {
    if (element != null) yield element;
  }
}
```


