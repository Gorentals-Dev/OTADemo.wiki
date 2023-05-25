##  Description 
The OpenTravel Vehicle Location Search message pair provides for a search of vendor locations based on input criteria. 

Endpoint: **https://{apiurl}/OTA_VehLocSearch**

### OTA_VehLocSearchRQ  
```XML
    <?xml version="1.0" encoding="UTF-8" ?>
    <OTA_VehLocSearchRQ xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                        xmlns="http://www.opentravel.org/OTA/2003/05"
                        xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehLocSearchRQ.xsd">
      <POS>
        <Source>
          <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
        </Source>
      </POS>
      <VehLocSearchCriterion ExactMatch="true" ImportanceType="Mandatory">
        <Address>
          <CityName>Auckland</CityName>
          <CountryName Code ="NZ" />
        </Address>
      </VehLocSearchCriterion>
    </OTA_VehLocSearchRQ>
```

|Field|Required|Description|
|:------|:---------|:------------|
|CityName|No|The city name you are searching for.|
|CountryName.Code|No|The country code you are searching for.|


### OTA_VehLocSearchRS  
```XML
	<?xml version="1.0"?>
	<OTA_VehLocSearchRS xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
			    xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
			    xmlns="http://www.opentravel.org/OTA/2003/05">
	<Success />
	<VehMatchedLocs>
		<VehMatchedLoc>
		<LocationDetail Code="AKL" Name="Auckland Depot" CodeContext="IATA" ExtendedLocationCode="5">
			<Address>
			<CityName>Auckland</CityName>
			<CountryName Code="NZ">New Zealand</CountryName>
			</Address>
		</LocationDetail>
		<VehLocSearchCriterion>
			<Position Latitude="174.790120" Longitude="-37.002332" />
		</VehLocSearchCriterion>
		</VehMatchedLoc>
		<VehMatchedLoc>
		<LocationDetail Code="CHC" Name="Christchurch International Airport" CodeContext="IATA" ExtendedLocationCode="13">
			<Address>
			<CityName>Christchurch</CityName>
			<CountryName Code="NZ">New Zealand</CountryName>
			</Address>
		</LocationDetail>
		<VehLocSearchCriterion>
			<Position Latitude="172.546053" Longitude="-43.483144" />
		</VehLocSearchCriterion>
		</VehMatchedLoc>
	</VehMatchedLocs>
	</OTA_VehLocSearchRS>
```
|Field|Description|
|:------|:------------|
|Success element|	Present if request was successfully processed.|
|Errors element|	May be present if the request contained validation errors.|
|LocationDetail.Code|	IATA Code of location.|
|LocationDetail.CodeContext|	Always "IATA".|
|LocationDetail.Name|	Go Rentals location name.|
|LocationDetail.ExtendedLocationCode|	Go Rentals location unique id (to be used for all other requests).|
|LocationDetail.Address element|	City name, Country code, Country name.|
|VehLocSearchCriterion.Position element|	Latitude/Longitude of the GO Rentals location.|






