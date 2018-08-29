# GO Rentals XML integration demo 

## Overview

This project is intended as a demo to assist developers who are integrating with the GO Rentals OTA XML interface. It does NOT contain any Production data and is only for testing purposes. 

**An API test key is required for this demo and can be obtained be contacting the GO Rentals - Agents Team**

View the **[LIVE DEMO](https://uat-xml-demo.gorentals.nz/)**
View the getting started guide for implementing your own client solution


Go Rentals supports a subset of the messages specified in the OTA 2013B specification. 

* OTA_PingRQ
* OTA_PingRS
* OTA_VehLocSearchRQ
* OTA_VehLocSearchRS
* OTA_VehAvailRateRQ
* OTA_VehAvailRateRS
* OTA_VehResRQ
* OTA_VehResRS
* OTA_VehCancelRQ
* OTA_VehCancelRS
* OTA_ErrorRS

## Endpoints for direct testing
This demo POSTs requests to **https://uat-xml.gorentals.nz**. If you're using a tool such as Fiddler, you can POST directly to this API endpoint.
 
## XML Schema files  
All **[XSD files](https://github.com/gorentalsxml/OTADemo/tree/master/OTADemo/OTAXSD)** required to create a client implementation for integration with GO Rentals OTA XML are available in this demo project

## API Version
The latest version of the API is version 2. If you are creating a new implementation or updating an existing implementation, please use the latest version.

API version is specified by using the ApiVersion attribute in the XML request body. 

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


