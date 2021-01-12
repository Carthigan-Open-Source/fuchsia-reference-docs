
# join method

    *<Null safety>*

- @override

String join
([String separator = ''])
_inherited_

<p>Converts each element to a <code>String</code> and concatenates the strings.</p>
<p>Iterates through elements of this iterable,
converts each one to a <code>String</code> by calling <code>Object.toString</code>,
and then concatenates the strings, with the
<code>separator</code> string interleaved between the elements.</p>

## Implementation

```dart
@override
String join([String separator = '']) => _base.join(separator);
```


