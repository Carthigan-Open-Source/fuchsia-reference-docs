
# slice method

    *<Null safety>*


[ListSlice](../../package-collection_collection/ListSlice-class.md)&lt;E> slice
(int start, [int? end])


<p>A fixed length view of a range of this list.</p>
<p>The view is backed by this this list, which must not
change its length while the view is being used.</p>
<p>The view can be used to perform specific whole-list
actions on a part of the list.
For example, to see if a list contains more than one
"marker" element, you can do:</p>
<pre class="language-dart"><code class="language-dart">someList.slice(someList.indexOf(marker) + 1).contains(marker)
</code></pre>

## Implementation

```dart
ListSlice<E> slice(int start, [int? end]) {
  end = RangeError.checkValidRange(start, end, length);
  var self = this;
  if (self is ListSlice) return self.slice(start, end);
  return ListSlice<E>(this, start, end);
}
```


