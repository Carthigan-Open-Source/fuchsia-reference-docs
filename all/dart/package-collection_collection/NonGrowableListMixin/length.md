
# length property

    *<Null safety>*


int length
  
_inherited_

<p>The number of objects in this list.</p>
<p>The valid indices for a list are <code>0</code> through <code>length - 1</code>.</p>

## Implementation

```dart
int get length;
```

length=
(int newLength)  
_override_

<p>Throws an <code>UnsupportedError</code>;
operations that change the length of the list are disallowed.</p>

## Implementation

```dart
@override
set length(int newLength) => _throw();
```

