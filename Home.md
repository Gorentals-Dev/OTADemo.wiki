# GO Rentals XML integration demo 
[![Build status](https://grdev.visualstudio.com/GO%20Rentals/_apis/build/status/UAT-XML-Demo)](https://grdev.visualstudio.com/GO%20Rentals/_build/latest?definitionId=16)
## Overview

This project is intended as a demo to assist developers who are integrating with the GO Rentals OTA XML interface. It does NOT contain any Production data and is only for testing purposes. 

**An API test key is required for this demo and can be obtained be contacting the GO Rentals - Agents Team**

View the [LIVE DEMO](https://uat-xml-demo.gorentals.nz/)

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
This demo POSTs requests to https://uat-xml.gorentals.co.nz. If you're using a tool such as Fiddler, you can POST directly to this endpoint.
 
## XML Schema files  
All [XSD files](https://github.com/gorentalsxml/OTADemo/tree/master/OTADemo/OTAXSD) required to create a client interface for integration with GO Rentals OTA XML are available in this demo project

