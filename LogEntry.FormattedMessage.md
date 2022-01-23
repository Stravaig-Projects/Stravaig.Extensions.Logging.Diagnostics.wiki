The `FormattedMessage` is the message that has been formatted with the placeholders filled in.

e.g.

```csharp
// orderId = 123
// errorCode = "E00CD01"
logger.LogWarning(
  "Order {orderId} failed. Payment processor error code is {errorCode}.",
  orderId,
  errorCode);
```

in the test
```csharp
log.FormattedMessage.ShouldBe("Order 123 failed. Payment processor error code is E00CD01.");
```

### See also

* [Shouldly Documentation](https://docs.shouldly.io)