
# LogRecord constructor




LogRecord([Level](../../package-logging_logging/Level-class.md) level, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) message, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) loggerName, [[Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) error, [StackTrace](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/StackTrace-class.html) stackTrace, [Zone](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Zone-class.html) zone, [Object](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Object-class.html) object])


## Implementation

```dart
LogRecord(this.level, this.message, this.loggerName,
    [this.error, this.stackTrace, this.zone, this.object])
    : time = DateTime.now(),
      sequenceNumber = LogRecord._nextNumber++;
```


