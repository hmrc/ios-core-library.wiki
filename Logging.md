## LogService
Base protocol that custom log services must be adhere too.
```swift
public protocol LogService {
    func nonFatal(error: Error)
    func info(message: String)
    func debug(log: String)
}
```

## ConsoleLogService
A default LogService implementation that logs out to the console when called.

## ConfigurableLogService
Sets up `LogService` classes