Errors returned by the service will be standard http error codes, normally accompanied with a JSON error information object.

Example:

    {
    "error-code": 1813,
    "description": "This logon method is not granted for you",
    "type": "E1813_LogonMethodNotAllowedException"
    }

Normally, error codes represent a single error and should be localized in the client application. However, the description field might contain additional data (in English) and it is recommended that the description is logged and also visible to the user to improve support.
