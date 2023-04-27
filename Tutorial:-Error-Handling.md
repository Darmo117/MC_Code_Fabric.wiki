Errors are special events that may occur during script execution. Errors can be caught from within scripts to be handled directly and resume normal execution afterwards. Uncaught errors will stop the script’s execution. Scripts can raise custom errors at any point.

# Catching errors
Errors can be caught with the try-except structure:
```
try
  # Code that may raise an error
except e then
  # Code that handles the error
end
```
The `try` block contains code that may raise some error that the `except` block will to catch. If an error is caught, it will be assigned to the variable of the `except` block (`e` in the above example). For internal errors, it will be a string containing the error message. For custom errors, it will be the object passed to the `error` function.

# Raising custom errors
Scripts can raise custom errors by using the [`error`](./User-Documentation:-Builtin-Functions#error) function. This function expects a single value that will be caught by eventual `except` blocks (see previous section). This value may be of any type, but most likely will be a string containing the reason for the error:
```
error("Oops, something went wrong!");
```