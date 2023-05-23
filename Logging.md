## Using the logger
To use the build-in SLF4J logger just add a static variable to your class.

```
public class MyClass
{
    private static final Logger logger = LoggerFactory.getLogger(MyClass.class);
    ...
```

This variable can than be used to log messages inside the class:

```
logger.info("Starting MyClass::main");
```

## Log Level
The possible log levels are:
* TRACE
* DEBUG
* INFO
* WARN
* ERROR
* FATAL
* OFF

## Configure logging
Logging can be configured using the [application.properties](../../blob/main/src/main/resources/application.properties) file. The following example will set the log level for the application to INFO:
```
logging.level.root=INFO
```
But the log level can be configured per package if desired. 