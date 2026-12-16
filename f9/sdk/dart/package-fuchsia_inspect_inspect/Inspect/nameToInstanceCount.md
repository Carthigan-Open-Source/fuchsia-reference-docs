


# nameToInstanceCount property




    *[<Null safety>](https://dart.dev/null-safety)*


Map&lt;String, int> nameToInstanceCount
  
_<span class="feature read / write">read / write</span>_



<p>Maps an inspect instance name to the number of instantiations
of that inspector. Used to deduplicate requests for
similarly named inspectors.</p>



## Implementation

```dart
static Map<String, int> nameToInstanceCount = <String, int>{};
```







