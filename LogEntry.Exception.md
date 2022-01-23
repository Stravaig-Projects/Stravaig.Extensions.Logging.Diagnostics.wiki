The Properties on `LogEntry` are:

### Exception

The exception that was passed into the logger.

e.g.

```csharp
// Code being tested
try
{
  // Do stuff
  if (badThingHappens)
    throw new ApplicationException("The application broke!");
}
catch(ApplicationException ex)
{
  logger.LogInformation(ex, "Something went wrong!");
}
```

```csharp
// In the test
log.Exception.ShouldBeOfType<ApplicationException>();
log.Exception.Message.ShouldBe("The application broke!");
```

### See also

* [Shouldly Documentation](https://docs.shouldly.io)