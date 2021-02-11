
# hashCode property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/object.dart#L92)
    *<Null safety>*


int hashCode
  
_inherited_

<p>The hash code for this object.</p>
<p>A hash code is a single integer which represents the state of the object
that affects <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md">operator ==</a> comparisons.</p>
<p>All objects have hash codes.
The default hash code represents only the identity of the object,
the same way as the default <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md">operator ==</a> implementation only considers objects
equal if they are identical (see <code>identityHashCode</code>).</p>
<p>If <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md">operator ==</a> is overridden to use the object state instead,
the hash code must also be changed to represent that state.</p>
<p>Hash codes must be the same for objects that are equal to each other
according to <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md">operator ==</a>.
The hash code of an object should only change if the object changes
in a way that affects equality.
There are no further requirements for the hash codes.
They need not be consistent between executions of the same program
and there are no distribution guarantees.</p>
<p>Objects that are not equal are allowed to have the same hash code,
it is even technically allowed that all instances have the same hash code,
but if clashes happen too often, it may reduce the efficiency of hash-based
data structures like <code>HashSet</code> or <code>HashMap</code>.</p>
<p>If a subclass overrides <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/hashCode.md">hashCode</a>, it should override the
<a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/operator_equals.md">operator ==</a> operator as well to maintain consistency.</p>

## Implementation

```dart
external int get hashCode;
```


