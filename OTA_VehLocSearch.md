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
            <LocationDetail Code="AKL" Name="Auckland City Depot" CodeContext="IATA" ExtendedLocationCode="37">
                <Address>
                    <AddressLine>165 Beach Road</AddressLine>
                    <AddressLine>Auckland City</AddressLine>
                    <AddressLine>Auckland</AddressLine>
                    <AddressLine>1010</AddressLine>
                    <CityName>Auckland</CityName>
                    <CountryName Code="NZ">New Zealand</CountryName>
                </Address>
                <Telephone>
                    <PhoneNumber>+6499741598</PhoneNumber>
                </Telephone>
                <AdditionalInfo>
                    <OperationSchedules>
                        <OperationSchedule>
                            <OperationTimes>
                                <OperationTime Start="8:00 AM" End="5:00 PM" Mon="true" Tue="true" Weds="true" Thur="true" Fri="true" Sat="true" Sun="true" />
                            </OperationTimes>
                        </OperationSchedule>
                    </OperationSchedules>
                </AdditionalInfo>
            </LocationDetail>
            <VehLocSearchCriterion>
                <Position Latitude="-36.849923" Longitude="174.774226" />
            </VehLocSearchCriterion>
        </VehMatchedLoc>
        <VehMatchedLoc>
            <LocationDetail Code="AKL" Name="Auckland Domestic Airport" CodeContext="IATA" ExtendedLocationCode="32">
                <Address>
                    <AddressLine>3 Joseph Hammond Place</AddressLine>
                    <AddressLine>Auckland Airport</AddressLine>
                    <AddressLine>Mangere</AddressLine>
                    <AddressLine>Auckland 2022</AddressLine>
                    <CityName>Auckland</CityName>
                    <CountryName Code="NZ">New Zealand</CountryName>
                </Address>
                <Telephone>
                    <PhoneNumber>+6499741598</PhoneNumber>
                </Telephone>
                <AdditionalInfo>
                    <Shuttle>Available on request using the GO Rentals Mobile App or calling +64 9 974 1598</Shuttle>
                    <OperationSchedules>
                        <OperationSchedule>
                            <OperationTimes>
                                <OperationTime Start="7:30 AM" End="6:00 PM" Mon="true" Tue="true" Weds="true" Thur="true" Fri="true" Sat="true" Sun="true" />
                            </OperationTimes>
                        </OperationSchedule>
                    </OperationSchedules>
                </AdditionalInfo>
            </LocationDetail>
            <VehLocSearchCriterion>
                <Position Latitude="-36.997301" Longitude="174.784808" />
            </VehLocSearchCriterion>
        </VehMatchedLoc>
    </VehMatchedLocs>
</OTA_VehLocSearchRS>
```

| Field | Description |
| --- | --- |
| Success | Present if the request was successfully processed |
| Errors | May be present if the request contained validation errors |
| LocationDetail.Code | IATA Code of the location |
| LocationDetail.CodeContext | Always "IATA" |
| LocationDetail.Name | GO Rentals location name |
| LocationDetail.ExtendedLocationCode | GO Rentals location unique ID |
| LocationDetail.Address | Full physical address including all AddressLines, city, postal code, country |
| LocationDetail.Telephone.PhoneNumber | Contact phone number  |
| LocationDetail.AdditionalInfo.OperationSchedules.OperationSchedule.OperationTimes.OperationTime | Operating hours with Start/End times and active days |
| LocationDetail.AdditionalInfo.Shuttle | Shuttle availability info (only for locations with shuttle) |
| VehLocSearchCriterion.Position | Latitude/Longitude of the GO Rentals location |





