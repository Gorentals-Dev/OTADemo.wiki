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

