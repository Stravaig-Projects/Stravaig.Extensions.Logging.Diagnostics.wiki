Stravaig.Extensions.Logging.Diagnostics is a logger for use in tests so that the messages logged can be examined.

## Usage scenarios

* [[Logger injection to class under test]]
* [[Setting up a LoggerFactory]]
* [[Using a LoggerFactory with a static class]]
* [[Setting up a WepApplicationFactory to use the Capture Logger]]


## Principal Classes

### LogEntry

* [[CategoryName|LogEntry.CategoryName]]
* [[Exception|LogEntry.Exception]]
* [[FormattedMessage|LogEntry.FormattedMessage]]
* [[LogLevel|LogEntry.LogLevel]]
* [[OriginalMessage|LogEntry.OriginalMessage]]
* [[Properties|LogEntry.Properties]]
* [[PropertyDictionary|LogEntry.PropertyDictionary]]
* [[Sequence|LogEntry.Sequence]]
* [[TimestampLocal|LogEntry.TimestampLocal]]
* [[TimestampUtc|LogEntry.TimestampUtc]]

### TestCaptureLogger
* [[GetLogs()|TestCaptureLogger.GetLogs]]
* [[GetLogEntriesWithExceptions()|TestCaptureLogger.GetLogEntriesWithExceptions]]

### TestCaptureLoggerProvider
* GetCategories()
* GetAllLogEntries()
* GetAllLogEntriesWithExceptions()

### Rendering logs

* RenderLogs()
