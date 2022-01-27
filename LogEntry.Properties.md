The properties attached to the log entry. If the log entry was created using the standard logger extensions this will be an `IReadOnlyList<KeyValuePair<string, object>>`, otherwise it will be null.

e.g.

```csharp
logger.LogInformation("Successfully processed {SuccessfulCount} out of {Total} items.");
```

and in the test:
```csharp
log.Properties.First(kvp => kvp.Key == "Total").Value.ShouldBe(24);
```

From v1.2 there is an easier way to get access to these properties, via [[`PropertiesDictionary`|LogEntry.PropertyDictionary]]

---

### See also

* [Shouldly Documentation](https://docs.shouldly.io)