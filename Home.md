Stravaig.Extensions.Logging.Diagnostics is a logger for use in tests so that the messages logged can be examined.

## Usage scenarios

* [[Logger injection to class under test]]
* [[Via a logger factory]]


## Examining the logs

### TestCaptureLogger
* GetLogs()
* GetLogEntriesWithExceptions()

### TestCaptureLoggerProvider
* GetCategories()
* GetAllLogEntries()
* GetAllLogEntriesWithExceptions()

### Rendering logs

* RenderLogs()
