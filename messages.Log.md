# messages.Log
This class provides methods to format log message headers with different severity levels and apply ANSI escape codes for colorization.

Log message headers can be `[INFO]`, `[WARN]`, or `[FATAL]`, each with its associated color.

## Methods
- **info()**
    - returns string `[INFO]`
    - text color: white
    - should be used to follow informational log messages
- **warn()**
    - returns string `[WARN]`
    - text color: yellow
    - should be used to follow warning log messages to alert users/developers about potential issues.
- **fatal()**
    - returns string `[FATAL]`
    - text color: red
    - should be used to follow critical log message indicating severe issues that may prevent the program from functioning correctly.
    - up to the developer whether to exit after `[FATAL]` logs or not

## Note:
- This class does not provide any way to interrupt the process; it only returns formatted log message headers with text color
- This class uses ANSI escape codes for colorizing log message headers.