##  Description 
The OpenTravel Ping message is used to test basic connectivity by sending a request containing some user specified text. If successful, the same text will to be returned back in the response message.

Endpoint: **https://{apiurl}/OTA_Ping**

### OTA_PingRQ  
```XML
    <?xml version="1.0" encoding="UTF-8" ?>
    <OTA_PingRQ xmlns="http://www.opentravel.org/OTA/2003/05"
                xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_PingRQ.xsd">
      <EchoData>Test Ping</EchoData>
    </OTA_PingRQ>
```

|Field|Required|Description|
|:------|:---------|:------------|
|EchoData element|Yes|This value will be returned in the response.|


### OTA_PingRS  
```XML
    <?xml version="1.0"?>
    <OTA_PingRS xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                xmlns:xsd="http://www.w3.org/2001/XMLSchema">
      <Success />
      <EchoData>Test Ping</EchoData>
    </OTA_PingRS>  
```
|Field|Description|
|:------|:------------|
|Success element|Present if request was successful.|
|Errors element|May be present if the request contained validation errors.|
|EchoData element|Value as provided in the request.|




