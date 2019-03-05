Podium uses standard python module [logging](https://docs.python.org/3.6/library/logging.html) for logging messages. Default podium setting for logging is that all log messages inside podium are logged to stderr at warning or higer level if not configured. 
More information about logging in Python can be found in references.

# Setting up custom logging
We recommend using configuration file to configure podium logging. 

## Writing configuration file
In this chapter we will describe one example of configuration file that can be used in podium. 

```
[loggers]
keys=root,takepod
```
Loggers section defines all loggers that are configured in this file. Root logger is neccessary. 
Note: there shouldn't be space after comma because it will be included in the logger name. 
Logger description is defined in loggers_loggerName section. For example for root logger in loggers_root section.

```
[handlers]
keys=consoleHandler,fileHandler
```
Handlers section defines all handlers used in the configuration file. Handler description is then defined in handlers_handleName section.

```
[formatters]
keys=takepodFormatter
```
Formatters section defines all formatters used in the configuration file.

```
[logger_root]
level=DEBUG
handlers=consoleHandler

[logger_takepod]
level=DEBUG
handlers=fileHandler
qualname=takepod
propagate=0
```
This two sections define root and takepod loggers. Root logger uses consoleHandler for logging on console and takepod uses fileHandler to log to file defined in fileHandler section.

```
[handler_consoleHandler]
class=StreamHandler
level=DEBUG
formatter=takepodFormatter
args=(sys.stdout,)

[handler_fileHandler]
class=FileHandler
level=DEBUG
formatter=takepodFormatter
args=("takepod.log",)
```
This two section define two different logging handlers. First handler is a stream handler that outputs log messages to stdout and second is a file handler that outputs log messages to takepod.log file.

```
[formatter_takepodFormatter]
format=%(asctime)s - %(levelname)s - %(pathname)s - %(funcName)s - linenum %(lineno)d - %(message)s
```
Given section defines formatter that defines format string by using variables defined in Python logging module documentation.

## Loading configuration
When you have configuration file ready you need to load configuration file by following command:
```
logging.config.fileConfig(fname='logging.ini', disable_existing_loggers=False)
```
Where fname defines configuration file name and disable existing loggers is a flag that can disable loggers defined by other functions and third party module loggers.

# Adding logging statements to podium
In podium we use module level loggers defined by ```_LOGGER = logging.getLogger(__name__)```, developer can add his logger on class level but must be careful, because classes that have logger as a instance variable cannot be pickled unless user defines custom __getstate__ and __setstate__ methods. 
If you want to remove your log messages from code when running python optimized code read https://logbook.readthedocs.io/en/stable/performance.html.

# Logging while testing
By default takepod logging while testing in podium is set to allow only critical level messages to show. This is set because we didn't want logs to interfere with test outputs. If you need to see log messages while testing because some of the tests is failing, you can do that by changing file `test/__init__.py` and commenting out or changing line `LOGGER.setLevel(logging.CRITICAL)`

# References:
1. Python documentation [https://docs.python.org/3.6/library/logging.html](https://docs.python.org/3.6/library/logging.html)
2. Logging cookbook [https://docs.python.org/3/howto/logging-cookbook.html](https://docs.python.org/3/howto/logging-cookbook.html)
3. Practical example on which Podium logging implementation is based upon [https://realpython.com/python-logging/](https://realpython.com/python-logging/)