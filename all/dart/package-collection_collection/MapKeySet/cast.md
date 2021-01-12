
# cast&lt;T> method

    *<Null safety>*

- @override

Set&lt;T> cast
&lt;T>()


<p>Provides a view of this iterable as an iterable of <code>R</code> instances.</p>
<p>If this iterable only contains instances of <code>R</code>, all operations
will work correctly. If any operation tries to access an element
that is not an instance of <code>R</code>, the access will throw instead.</p>
<p>When the returned iterable creates a new object that depends on
the type <code>R</code>, e.g., from <a href="../../package-collection_collection/MapKeySet/toList.md">toList</a>, it will have exactly the type <code>R</code>.</p>

## Implementation

```dart
@override
Set<T> cast<T>() {
  if (this is MapKeySet<T>) {
    return this as MapKeySet<T>;
  }
  return Set.castFrom<E, T>(this);
}
```


