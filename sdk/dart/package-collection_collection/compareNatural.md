
# compareNatural function

    *<Null safety>*


int compareNatural
(String a, String b)

<p>Compares strings <code>a</code> and <code>b</code> according to <a href="https://en.wikipedia.org/wiki/Natural_sort_order">natural sort ordering</a>.</p>
<p>A natural sort ordering is a lexical ordering where embedded
numerals (digit sequences) are treated as a single unit and ordered by
numerical value.
This means that <code>"a10b"</code> will be ordered after <code>"a7b"</code> in natural
ordering, where lexical ordering would put the <code>1</code> before the <code>7</code>, ignoring
that the <code>1</code> is part of a larger number.</p>
<p>Example:
The following strings are in the order they would be sorted by using this
comparison function:</p>
<pre class="language-dart"><code>"a", "a0", "a0b", "a1", "a01", "a9", "a10", "a100", "a100b", "aa"
</code></pre>

## Implementation

```dart
int compareNatural(String a, String b) {
  for (var i = 0; i < a.length; i++) {
    if (i >= b.length) return 1;
    var aChar = a.codeUnitAt(i);
    var bChar = b.codeUnitAt(i);
    if (aChar != bChar) {
      return _compareNaturally(a, b, i, aChar, bChar);
    }
  }
  if (b.length > a.length) return -1;
  return 0;
}
```


