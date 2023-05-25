##  Description 
The standard OTA_ErrorRS message is designed to accommodate errors that result from the parser, or from validation, before reaching the server.

### OTA_ErrorRS  
```XML
    <?xml version="1.0" encoding="UTF-8" ?>
    <OTA_ErrorRS Version="3.000" ErrorCode="Malformed" ErrorMessage="Some Message"/>
```
|Field|Description|
|:------|:------------|
|ErrorCode|Indicates the error type.|
|ErrorMessage|A textual description to provide more information about the specific error.|
|Version|The OpenTravel message version indicated by a decimal value.|




