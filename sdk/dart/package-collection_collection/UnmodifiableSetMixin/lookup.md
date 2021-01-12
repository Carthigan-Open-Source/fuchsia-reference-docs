
# lookup method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/set.dart#L195)
    *<Null safety>*


E? lookup
(Object? object)
_inherited_

<p>If an object equal to <code>object</code> is in the set, return it.</p>
<p>Checks whether <code>object</code> is in the set, like <a href="../../package-collection_collection/UnmodifiableSetMixin/contains.md">contains</a>, and if so,
returns the object in the set, otherwise returns <code>null</code>.</p>
<p>If the equality relation used by the set is not identity,
then the returned object may not be <em>identical</em> to <code>object</code>.
Some set implementations may not be able to implement this method.
If the <a href="../../package-collection_collection/UnmodifiableSetMixin/contains.md">contains</a> method is computed,
rather than being based on an actual object instance,
then there may not be a specific object instance representing the
set element.</p>

## Implementation

```dart
E? lookup(Object? object);
```


