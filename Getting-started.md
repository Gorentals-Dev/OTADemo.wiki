# Basics
## Endpoint for direct testing
This demo POSTs requests to **https://uat-xml.gorentals.nz**. If you're using a tool such as Fiddler or Postman, you can POST directly to this API endpoint.

[Download the sample Postman collection](https://github.com/Gorentals-Dev/OTADemo/blob/master/GO%20Rentals%20XML.postman_collection.json) 

## XML Schema files  
All **[XSD files](https://github.com/gorentalsxml/OTADemo/tree/master/OTADemo/OTAXSD)** required to create a client implementation for integration with GO Rentals OTA XML are available in this demo project

## Requests
**Header**  
The following request headers must be specified when sending a POST to the server.

`Content-Type: application/xml`

`Accept-Encoding: gzip`

`Content-Encoding: gzip` **(optional)**



**Body**  
Request body compression is optional. If the `Content-Encoding: gzip` header is provided in the request, the request body must **be GZIP compressed**. The demo project contains an example of this.

## Responses
Responses will only be compressed if the request contained the `Accept-Encoding: gzip` header.  

# Authentication  

To authenticate requests, every request must contain your "Requestor ID" in the POS element. 

```XML
    <POS>
       <Source ISOCurrency="NZD">
           <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
       </Source>
    </POS>
```  

# API version
The latest version of the API is version 2. If you are creating a new implementation or updating an existing implementation, please use this version. 

The API version is specified by using the `ApiVersion` attribute in the XML request body. If the `ApiVersion` attribute is omitted or an unrecognised version is specified, the API will default to `ApiVersion="v1"`

**Example**
```XML
    <OTA_VehAvailRateRQ xmlns="http://www.opentravel.org/OTA/2003/05" 
                        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                        xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehAvailRateRQ.xsd" 
                        ApiVersion="v2">
```   

### Changes in version 2
|                       | Request       | Response      |
| --------------------- | ------------- | ------------- |
| OTA_Ping              | No change     | No change     |
| OTA_VehLocSearch      | No change     | No change     |
| OTA_VehAvailRate      | No change     | Bookable insurance options returned in the `<PricedCoverages>` element |
| OTA_VehRes            | Insurance booked by providing `<CoveragePref>` element | No change     |
| OTA_VehCancel         | Reservation ID is specified using the `UniqueID` element  | No change     |


