:warning: **Available from v1.2**

The category name of the log entry. If an ILogger<T> is used, the category name will be the name of `T`.

e.g.

```csharp
// logger is an ILogger<MyProject.HomeController>
logger.LogInformation("The home page was requested.");
```

and in the test:

```csharp
log.CategoryName.ShouldBe("MyProject.HomeController");
```

---

### See also

* [Shouldly Documentation](https://docs.shouldly.io)