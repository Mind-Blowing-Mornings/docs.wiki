### Logging
Ensure who did, what & when are logged by default at info level, refer auth.service.ts for creating a logger and how to use it. 

* Logging should be conditional to check if the required log level is enabled
* Debug all user inputs, helps in early stages of development
* All errors should be logged
* All validation outcomes if invalid should be logged
* All privacy critical data should be masked

    (`const sensitiveFields = ['password'];`)Add additional masking fields in logger.service.ts