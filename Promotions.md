## Promotions in search results
If a special rate code applies, the VehAvailRateRS will return multiple rates per Vehicle type. 
The first object will return the standard rate and the second the promotion rate. The promotional rate is identified by the RateQualifier element.

### OTA_VehAvailRateRS 

```XML
<RentalRate>
    <RateDistance Unlimited="true" />
    <VehicleCharges>
        <VehicleCharge CurrencyCode="NZD" Amount="1290" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="1">
            <Calculation UnitCharge="43" UnitName="Day" Quantity="30" />
        </VehicleCharge>
        <VehicleCharge CurrencyCode="NZD" Amount="150" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="2" />
        <VehicleCharge CurrencyCode="NZD" Amount="35" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="82" />
        <VehicleCharge CurrencyCode="NZD" Amount="6" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="64" />
    </VehicleCharges>
    <RateQualifier VendorRateID="RateCode" /> <!-- 🔥 important line -->
</RentalRate>
```
## Creating a reservation for a promotion
When submitting a VehResRQ for a promotion Rate, the request must include the RateQualifier.

### OTA_VehResRQ
```XML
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
            <Email>joe.bloggs@test.co.nz</Email>
            <CitizenCountryName Code="NZ"/>
        </Primary>
    </Customer>
    <DriverType Age="29"/>
    <VehPref>
        <VehMakeModel Code="ECMR"/>
    </VehPref>
    <RateQualifier VendorRateID="RateCode"/><!-- 🔥 important line -->
    <SpecialEquipPrefs>
        <SpecialEquipPref EquipType="10" Quantity="1"/>
    </SpecialEquipPrefs>
</VehResRQCore>
```