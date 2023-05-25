# All Inclusive package

This will demonstrate how the All Inclusive package is included in the VehAvailRateRS and how to include it when posting the VehResRQ request.

## VehAvail elements

Each VehAvail element represents an available vehicle class for the provided search criteria.
The All Inclusive Package provides the following for a one off cost of NZD$23 / hire day* for hires 1 day – 20 days in length.

If the hire is 21 days or longer, the All-Inclusive package is NZD$20 / hire day.
* GO Peace of mind insurance cover -NZD Excess for drivers over age 25. Age 21-24 is determined on VehMakeModel.Code
* Tyre and Windscreen cover
* Child seats / Booster seats / Baby Capsules if required
* Snow chains
* Roof Racks (Selected vehicles only)
* GPS navigation system

```XML
<VehAvail>
  <VehAvailCore Status="Available">
    <Vehicle>
      <VehMakeModel Name="Toyota Yaris" Code="ECMR" />
      <PictureURL>http://www.gorentals.co.nz/i/car-details/GROUP-1M-VEHICLE-PHOTO-XML.jpg</PictureURL>
    </Vehicle>
    <RentalRate>
      <RateDistance Unlimited="true"/>
      <VehicleCharges>
        <VehicleCharge CurrencyCode="NZD" Amount="280" TaxInclusive="true" GuaranteedInd="true" IncludedInRate=”true” Purpose="1">
          <Calculation UnitCharge="40" UnitName="Day" Quantity="7" />
        </VehicleCharge>

        <!--Charge for All Inclusive-->
        <VehicleCharge CurrencyCode="NZD" Amount="154" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="83" />
          <Calculation UnitCharge="22" UnitName="Day" Quantity="7" />
        </VehicleCharges>

        <VehicleCharge CurrencyCode="NZD" Amount="0" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="2" />
        </VehicleCharges>

        <!--Rate Qualifier for All Inclusive-->
        <RateQualifier RateQualifier="All Inclusive Package" />
    </RentalRate>
    <TotalCharge RateTotalAmount="934" EstimatedTotalAmount="934" CurrencyCode="NZD" />
    <PricedEquips>
        See details below
    </PricedEquips>
    <Fees />
  </VehAvailCore>
  <VehAvailInfo>
       <PricedCoverages>
          See details below
       </PricedCoverages>
  </VehAvailInfo>
</VehAvail>
```


|Field|Description|
|-|-|
|VehAvailCore.Status | Vehicle status is always 'Available'. Unavailable vehicles are not returned.|
|VehMakeModel.Name | Vehicle model name. |
|VehMakeModel.Code | Vehicle SIPP code. |
|PictureURL element | Vehicle picture. |
|RateDistance.Unlimited	| Always 'True'. No mileage/kilometer restriction. |
|VehicleCharge.CurrencyCode | Currency of the returned amount. |
|VehicleCharge.Amount | Amount for that charge. |
|VehicleCharge.TaxInclusive | Always 'True'. Tax always included. |
|VehicleCharge.GauranteedInd | Always 'True'. A guarantee payment or hold is required. |
|VehicleCharge.Purpose | OTA Vehicle Charge Purpose Type (VCP). |
|VehicleCharge.IncludedInRate | Indicates if this charge is included in the TotalCharge. |
|Calculation.UnitCharge | Charge per unit (used with UnitName e.g. $35 per Day). |
|Calculation.UnitName | Charge unit e.g. Day. |
|Calculation.Quantity | Charge quantity (used with UnitName e.g.  30 Days). |
|TotalCharge.RateTotalAmount | Total rental charges. |
|TotalCharge.EstimatedTotalAmount | Total rental charges. |
|TotalCharge.CurrencyCode | Currency of the returned amount. |
|Fees element | Not used. All charges appear as VehicleCharge elements. |
|RateQualifier Element | Used for the All Inclusive Package. |


## OTA_VehRes
The OpenTravel Vehicle Reservation message pair is intended for creation a vehicle reservation, based on the results of a simple availability search. This message pair assumes the customer has already performed a vehicle availability search and has found a specific vehicle class for the requested date range.

Requests should be posted to: **[URL:PORT]/OTA_VehRes**


## OTA_VehResRQ

```XML
<?xml version="1.0" encoding="UTF-8"?>
<OTA_VehResRQ
  xmlns="http://www.opentravel.org/OTA/2003/05"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehResRQ.xsd">
  <POS>
    <Source>
      <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
</Source>
    <Source>
      <RequestorID Type="16" ID="YOUR_AGENT_BOOKING_REF_NUMBER" ID_Context="ClientReferenceNumber" />
</Source>
  </POS>
  <VehResRQCore>
    <VehRentalCore PickUpDateTime="2014-10-12T07:00:00" ReturnDateTime="2014-11-05T09:30:00">
      <PickUpLocation ExtendedLocationCode="31" />
      <ReturnLocation ExtendedLocationCode="13" />
    </VehRentalCore>
    <Customer>
      <Primary>
        <PersonName>
          <NamePrefix>Mr</NamePrefix>
          <GivenName>Joe</GivenName>
          <Surname>Bloggs</Surname>
        </PersonName>
        <Telephone PhoneNumber="5257231"/>
        <Email>joe.bloggs@gorentals.co.nz</Email>
        <CitizenCountryName Code="NZ"/>
      </Primary>
    </Customer>
    <DriverType Age="29"/>
    <VehPref>
      <VehMakeModel Code="ECMR"/>
    </VehPref>
    <SpecialEquipPrefs>
       <SpecialEquipPref EquipType="10" Quantity="1"/>
    </SpecialEquipPrefs>
   <RateQualifier RatePeriod="Package"></RateQualifier> // Optional – Do not include if not applicable
  </VehResRQCore>
 <VehResRQInfo>
  <ArrivalDetails TransportationCode="14" Number="118">
   <OperatingCompany>NZ</OperatingCompany>
  </ArrivalDetails> 
 </VehResRQInfo>
</OTA_VehResRQ>

```

| Field                                                               |          | Description                                                                                                                           |
|---------------------------------------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------|
| RequestorID.ID with RequesterID.ID_Context="GORENTALS               | Required | The unique GUID for each agent provided by GO Rentals.                                                                                |
| RequestorID.ID with RequesterID.ID_Context=" ClientReferenceNumber” | Optional | The unique reference number/chars string provided by the Agent for the requested Reservation. Eg, OrderID etc.                        |
| PickUpLocation.ExtendedLocationCode                                 | Required | The unique Pick Up location code as returned by the ‘OTA_VehLocSearchRS’ message.                                                     |
| ReturnLocation.ExtendedLocationCode                                 | Required | The unique Return location code as returned by the ‘OTA_VehLocSearchRS’ message.                                                      |
| VehRentalCore.PickUpDateTime                                        | Required | Vehicle Pick Up Date & Time.                                                                                                          |
| VehRentalCore.ReturnDateTime                                        | Required | Vehicle Return Date & Time.                                                                                                           |
| PersonName.NamePrefix element                                       | Required | Title of the person making the booking                                                                                                |
| PersonName.GivenName element                                        | Required | Given name of the person making the booking.                                                                                          |
| PersonName.Surname element                                          | Required | Surname of the person making the booking.                                                                                             |
| Telephone.PhoneTechType                                             |          | Refer to OpenTravel Code List Phone Technology Type (PTT).                                                                            |
| Telephone.CountryAccessCode                                         |          | International country access code.                                                                                                    |
| Telephone.AreaCityCode                                              |          | Code assigned for telephones in a specific region, city, or area.                                                                     |
| Telephone.PhoneNumber                                               | Required | Telephone number of the person making the booking. This may also contain the country access code and area code.                       |
| Email element                                                       | Required | Email address of the person making the booking.                                                                                       |
| Email.EmailType                                                     |          | Refer to OpenTravel Code List Email Address Type (EAT).                                                                               |
| CitizenCountryName.Code                                             |          | Country of the person making the booking. 2 Digit ISO 3166 code.                                                                      |
| DriverType.Age                                                      | Required | Age of the driver to determine if the driver is over 25. If this not available, then a representative dummy value should be provided. |
| VehPref.Code                                                        | Required | Requested vehicle SIPP code. This is returned by the ‘OTA_VehAvailRateRS’ message.                                                    |
| Flight Information Element                                          | Optional | Arrival flight information                                                                                                            |
| ArrivalDetails.TransportationCode                                   | Optional | Refer to OpenTravel Code List Transportation Code (TRP). – Set to “14”                                                                |
| ArrivalDetails.Number                                               | Optional | Flight Number                                                                                                                         |
| ArrivalDetails. OperatingCompany                                    | Optional | Airline Code                                                                                                                          |
| RateQualifier.RatePeriod                                            | Optional | “Package” Use to add the All Inclusive package                                                                                        |
























































































































































































































































































































































































































































































































































































































































































































































































































































































