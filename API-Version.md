## API Version
The latest version of the API is version 2. If you are creating a new implementation or updating an existing implementation, please use this version. 

The API version is specified by using the `ApiVersion` attribute in the XML request body. If the `ApiVersion` attribute is omitted or an unrecognised version is specified, the API will default to `ApiVersion="v1"`

**Example**

`<OTA_VehAvailRateRQ xmlns="http://www.opentravel.org/OTA/2003/05" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehAvailRateRQ.xsd" ApiVersion="v2">`
   

### Changes in version 2
|                       | Request       | Response      |
| --------------------- | ------------- | ------------- |
| OTA_Ping              | No change     | No change     |
| OTA_VehLocSearch      | No change     | No change     |
| OTA_VehAvailRate      | No change     | Bookable insurance options returned in the `<PricedCoverages>` element |
| OTA_VehRes            | Insurance booked by providing `<CoveragePref>` element | no change     |
| OTA_VehCancel         | No change     | No change     |


