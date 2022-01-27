:warning: **Available from v1.2**

The properties attached to the log entry. If the log entry was created using the standard logger extensions this will be an `IReadOnlyDictionary<string, object>`, otherwise it will be null.

e.g.

```csharp
logger.LogInformation("Successfully processed {SuccessfulCount} out of {Total} items.");
```

and in the test:
```csharp
log.PropertiesDictionary["Total"].ShouldBe(24);
```

---

### See also

* [Shouldly Documentation](https://docs.shouldly.io)