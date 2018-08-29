
## Endpoints for direct testing
This demo POSTs requests to **https://uat-xml.gorentals.nz**. If you're using a tool such as Fiddler, you can POST directly to this API endpoint.
 
## XML Schema files  
All **[XSD files](https://github.com/gorentalsxml/OTADemo/tree/master/OTADemo/OTAXSD)** required to create a client implementation for integration with GO Rentals OTA XML are available in this demo project

## Requests
### Header
The following request headers must be specified when sending a POST to the server.

`Content-Type: application/xml`

`Content-Encoding: gzip`

`Accept-Encoding: gzip`

### Body
**The request body must be GZIP compressed**. The demo project contains an example of this.

## Responses
Responses will only be compressed if the request contained the `Accept-Encoding: gzip` header.

