
# Logger constructor

    *<Null safety>*



Logger(String name)

<p>Singleton constructor. Calling <code>new Logger(name)</code> will return the same
actual instance whenever it is called with the same string name.</p>

## Implementation

```dart
factory Logger(String name) =>
    _loggers.putIfAbsent(name, () => Logger._named(name));
```


