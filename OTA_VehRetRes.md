## Description

The OTA_VehRetRes endpoint is used to retrieve an existing vehicle reservation that was previously created using the OTA_VehRes endpoint.
This endpoint returns the same reservation details that are provided in the OTA_VehResRS response, provided that a valid identifier is supplied.

Endpoint: **https://{apiurl}/OTA_VehRetRes**

### OTA_VehRetResRQ

```XML
<?xml version="1.0" encoding="UTF-8"?>
<OTA_VehRetResRQ xmlns="http://www.opentravel.org/OTA/2003/05"
                 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                 xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehRetResRQ.xsd">
    <POS>
        <Source>
            <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS"/>
        </Source>
        <Source>
            <RequestorID Type="16" ID="YOUR_AGENT_BOOKING_REF_NUMBER" ID_Context="ClientReferenceNumber"/>
        </Source>
    </POS>
    <VehRetResRQCore>
        <UniqueID ID="1807699" Type="16"/>
    </VehRetResRQCore>
</OTA_VehRetResRQ>
```

|Field|Required|Description|
|:------|:---------|:------------|
|RequestorID.ID with RequesterID.ID_Context="GORENTALS"|Yes|The unique GUID for each agent provided by GO Rentals.|
|RequestorID.ID with RequesterID.ID_Context="ClientReferenceNumber"|Yes|The unique GUID for each agent provided by GO Rentals.|
|UniqueID.ID with Type="16"| |The booking confirmation number provided by GO Rentals.|
|UniqueID.ID with Type="38"| |The unique reference number/chars string provided by the Agent at booking time.|

**NOTE:** UniqueID.ID is always required with either Type="16" OR Type="38"

### OTA_VehRetResRS

```XML
<?xml version="1.0" encoding="utf-8"?>
<OTA_VehRetResRS xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                 xmlns:xsd="http://www.w3.org/2001/XMLSchema"
                 TimeStamp="2025-12-17T23:57:10.4922893+13:00"
                 Target="Production"
                 Version="3.005"
                 RetransmissionIndicator="false">
    <Success />
    <VehRetResRSCore>
        <VehReservation ReservationStatus="Confirmed">
            <Customer>
                <Primary>
                    <PersonName>
                        <GivenName>Joe</GivenName>
                        <Surname>Bloggs</Surname>
                    </PersonName>
                </Primary>
            </Customer>
            <VehSegmentCore>
                <ConfID Type="16" ID="1807699" ID_Context="GORENTALS" />
                <VehRentalCore OneWayIndicator="false"
                               PickUpDateTime="2026-06-21T10:00:00"
                               ReturnDateTime="2026-06-29T10:00:00">
                    <PickUpLocation LocationCode="ZQN" CodeContext="IATA" ExtendedLocationCode="26" />
                    <ReturnLocation LocationCode="ZQN" CodeContext="IATA" ExtendedLocationCode="26" />
                </VehRentalCore>
                <Vehicle TransmissionType="Automatic" PassengerQuantity="5" BaggageQuantity="2">
                    <VehMakeModel Name="Suzuki Swift Hybrid or similar 1200 AUTO" Code="EDAH" />
                    <PictureURL>https://images.gorentals.nz/cars/GROUP-1H-XML.jpg</PictureURL>
                </Vehicle>
                <RentalRate>
                    <RateDistance Unlimited="true" />
                    <VehicleCharges>
                        <VehicleCharge CurrencyCode="NZD" Amount="520.00" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="1">
                            <Calculation UnitCharge="65.00" UnitName="Day" Quantity="8" />
                        </VehicleCharge>
                        <VehicleCharge CurrencyCode="NZD" Amount="20.00" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="false" Purpose="64" />
                        <VehicleCharge CurrencyCode="NZD" Amount="24.00" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="false" Purpose="86">
                            <Calculation UnitCharge="3" UnitName="Day" Quantity="8.00" />
                        </VehicleCharge>
                    </VehicleCharges>
                </RentalRate>
                <TotalCharge RateTotalAmount="520.00" EstimatedTotalAmount="564.00" CurrencyCode="NZD" />
            </VehSegmentCore>
        </VehReservation>
    </VehRetResRSCore>
</OTA_VehRetResRS>
```
|Field|Description|
|:------|:------------|
|VehReservation.ReservationStatus| The current status of the booking. |

All other parts of VehReservation should match the VehRes response at the time of booking.
See [VehRes](https://github.com/Gorentals-Dev/OTADemo/wiki/OTA_VehRes#ota_vehresrs) for details