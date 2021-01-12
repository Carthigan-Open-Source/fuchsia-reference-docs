
# join method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L366)
    *<Null safety>*


String join
([String separator = ""])
_inherited_

<p>Converts each element to a <code>String</code> and concatenates the strings.</p>
<p>Iterates through elements of this iterable,
converts each one to a <code>String</code> by calling <code>Object.toString</code>,
and then concatenates the strings, with the
<code>separator</code> string interleaved between the elements.</p>

## Implementation

```dart
String join([String separator = ""]) {
  Iterator<E> iterator = this.iterator;
  if (!iterator.moveNext()) return "";
  StringBuffer buffer = StringBuffer();
  if (separator == null || separator == "") {
    do {
      buffer.write(iterator.current.toString());
    } while (iterator.moveNext());
  } else {
    buffer.write(iterator.current.toString());
    while (iterator.moveNext()) {
      buffer.write(separator);
      buffer.write(iterator.current.toString());
    }
  }
  return buffer.toString();
}
```


