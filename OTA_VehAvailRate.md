##  Description 
The OpenTravel Vehicle Availability with Rates message pair is intended for a simple availability search. This message pair assumes the customer has already performed a location search and has found a specific rental branch. 

Endpoint: **https://{apiurl}/OTA_VehAvailRate**

### OTA_VehAvailRateRQ  
```XML
	<?xml version="1.0" encoding="UTF-8"?>
	<OTA_VehAvailRateRQ xmlns="http://www.opentravel.org/OTA/2003/05"
			    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
			    xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehAvailRateRQ.xsd">
	   <POS>
		<Source>
		   <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
		</Source>
	   </POS>
	   <VehAvailRQCore>
		<VehRentalCore PickUpDateTime="2014-10-01T07:00:00" ReturnDateTime="2014-10-30T19:00:00">
		   <PickUpLocation ExtendedLocationCode="31" />
		   <ReturnLocation ExtendedLocationCode="13" />
		</VehRentalCore>
	        <DriverType Age="26"/>
	   </VehAvailRQCore>
	</OTA_VehAvailRateRQ>
```

|Field|Required|Description|
|:------|:---------|:------------|
|PickUpLocation.ExtendedLocationCode|Yes|The unique Pick Up location code as returned by the OTA_VehLocSearchRS message.|
|ReturnLocation.ExtendedLocationCode|Yes|The unique Return location code as returned by the OTA_VehLocSearchRS message.|
|VehRentalCore.PickUpDateTime|Yes|Vehicle Pick Up Date & Time.|
|VehRentalCore.ReturnDateTime|Yes|Vehicle Return Date & Time.|
|DriverType.Age||Age of the driver. Affects insurance Excess amount. If not provided, Age over 25 is assumed.|


### OTA_VehAvailRateRS
```XML
	<?xml version="1.0"?>
	<OTA_VehAvailRateRS xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
			    xmlns:xsd="http://www.w3.org/2001/XMLSchema" TimeStamp="2014-07-17T14:25:46.0077493+07:00">
	   <Success />
	   <VehAvailRSCore>
		<VehRentalCore PickUpDateTime="2014-10-01T07:00:00" ReturnDateTime="2014-10-30T19:00:00" OneWayIndicator="true">
		   <PickUpLocation ExtendedLocationCode="31" />
		   <ReturnLocation ExtendedLocationCode="13" />
		</VehRentalCore>
		<VehVendorAvails>
		   <VehVendorAvail>
			<VehAvails>
			   <VehAvail>
				See details below
			   </VehAvail>
			</VehAvails>
		   </VehVendorAvail>
		</VehVendorAvails>
	   </VehAvailRSCore>
```
|Field|Description|
|:------|:------------|
|Success element|Present if request was successfully processed.|
|Errors  element|May be present if the request contained validation errors.|
|VehAvails element|Contains available vehicles as individual VehAvail elements.|


### VehAvail elements   

Each VehAvail element represents an available vehicle class for the provided search criteria.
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
			<VehicleCharge CurrencyCode="NZD" Amount="1207.5" TaxInclusive="true" GuaranteedInd="true" IncludedInRate=”true” Purpose="1">
			   <Calculation UnitCharge="35" UnitName="Day" Quantity="30" />
			</VehicleCharge>
			<VehicleCharge CurrencyCode="NZD" Amount="200" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="2" />
		   </VehicleCharges>
		</RentalRate>
		<TotalCharge RateTotalAmount="1407.5" EstimatedTotalAmount="1407.5" CurrencyCode="NZD" />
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
|:------|:------------|
|VehAvailCore.Status|Vehicle status is always "Available". Unavailable vehicles are not returned.|
|VehMakeModel.Name|Vehicle model name.|
|VehMakeModel.Code|Vehicle SIPP code.|
|PictureURL element|Vehicle picture.|
|RateDistance.Unlimited|Always "True". No mileage/kilometer restriction.|
|VehicleCharge.CurrencyCode|Currency of the returned amount.|
|VehicleCharge.Amount|Amount for that charge.|
|VehicleCharge.TaxInclusive|Always "True". Tax always included.|
|VehicleCharge.GauranteedInd|Always "True". A guarantee payment or hold is required.|
|VehicleCharge.Purpose|OTA Vehicle Charge Purpose Type (VCP).|
|VehicleCharge.IncludedInRate|Indicates if this charge is included in the TotalCharge.|
|Calculation.UnitCharge|Charge per unit (used with UnitName e.g. $35 per Day).|
|Calculation.UnitName|Charge unit e.g. Day.|
|Calculation.Quantity|Charge quantity (used with UnitName e.g.  30 Days).|
|TotalCharge.RateTotalAmount|Total rental charges.|
|TotalCharge.EstimatedTotalAmount|Total rental charges.|
|TotalCharge.CurrencyCode|Currency of the returned amount.|
|Fees element|Not used. All charges appear as VehicleCharge elements.|


### PricedEquips element 

The PricedEquips element contains several PricedEquip elements. Each PricedEquip element represents an optional accessory available with that vehicle class.
```XML
	<PricedEquip Required="false">
		<Equipment EquipType="13">
			<Description>Navigational system</Description>
		</Equipment>
		<Charge CurrencyCode="NZD" Amount="112" TaxInclusive="true" IncludedInRate="false">
			<Calculation UnitCharge="8" UnitName="Day" Quantity="30" />
		</Charge>
	</PricedEquip>
	<PricedEquip Required="false">
		<Equipment EquipType="4">
			<Description>Ski rack</Description>
		</Equipment>
		<Charge CurrencyCode="NZD" Amount="35" TaxInclusive="true" IncludedInRate="false">
			<Calculation UnitCharge="35" UnitName="Unit" Quantity="1" MaxQuantity="1" />
		</Charge>
	</PricedEquip> 
```

|Field|Description|
|:------|:------------|
|PricedEquip.Required|Always "False". Indicates is this accessory is compulsory.|
|Equipment.EquipType|Refer to OpenTravel Code List Equipment Type (EQP).|
|Description|Description of accessory.|
|Charge.CurrencyCode|Currency of the returned amount.|
|Charge.Amount|Amount for that charge.|
|Charge.TaxInclusive|Always "True". Tax always included.|
|Charge.IncludedInRate|Indicates if this charge is included in the TotalCharge.|
|Calculation.UnitCharge|Charge per unit (used with UnitName e.g. $35 per Day).|
|Calculation.UnitName|Charge unit e.g. Day.|
|Calculation.Quantity|Charge quantity (used with UnitName e.g.  30 Days).|


### PricedCoverages element - Version 1

The PricedCoverages element contains several PricedCoverage elements. Each PricedCoverage element represents an insurance option for that vehicle class. 

**Note: Bookings always include insurance.**
```XML
	<PricedCoverages>
		<PricedCoverage>
			<Coverage CoverageType="7" />
			<Charge TaxInclusive="true" Description="Collision damage waiver" IncludedInRate="true" />
			<Deductible CurrencyCode="NZD" Amount="3500" />
		</PricedCoverage>
		<PricedCoverage>
			<Coverage CoverageType="48" />
			<Charge TaxInclusive="true" Description="Theft protection" IncludedInRate="true" />
			<Deductible CurrencyCode="NZD" Amount="3500" />
		</PricedCoverage>
		<PricedCoverage>
			<Coverage CoverageType="63" />
			<Charge TaxInclusive="true" Description="Third party liability" IncludedInRate="true" />
			<Deductible CurrencyCode="NZD" Amount="3500" />
		</PricedCoverage>
	</PricedCoverages>   
```

|Field|Description|
|:------|:------------|
|Coverage.CoverageType|Refer to OpenTravel Code List Vehicle Coverage Type (VCT).|
|Charge.Description|Description of the insurance type.|
|Charge.TaxInclusive|Always "True". Tax always included.|
|Charge.IncludedInRate|Indicates if this charge is included in the TotalCharge.|
|Deductible.CurrencyCode|Currency of the returned amount.|
|Deductible.Amount|Insurance excess amount.|


### PricedCoverages element - Version 2

The PricedCoverages element contains several PricedCoverage elements. Each PricedCoverage element represents an insurance option for that vehicle class. 

**Note: Bookings always include insurance.**
```XML
    <PricedCoverages>
        <PricedCoverage>
            <Coverage CoverageType="240" Code="LDW"/> <!--Basic-->
            <Charge Amount="0" CurrencyCode="NZD" IncludedInRate="true" IncludedInEstTotalInd="true">
                <Calculation UnitCharge="0" UnitName="Day" Quantity="8" />
            </Charge>
            <Deductible Amount="2500" CurrencyCode="NZD" />
        </PricedCoverage>
        <PricedCoverage>
            <Coverage CoverageType="241" Code="LDW"/> <!--Assured-->
            <Charge Amount="160" CurrencyCode="NZD" IncludedInRate="false" IncludedInEstTotalInd="false">
                <Calculation UnitCharge="20" UnitName="Day" Quantity="8" />
            </Charge>
            <Deductible Amount="350" CurrencyCode="NZD" />
        </PricedCoverage>
        <PricedCoverage>
            <Coverage CoverageType="242" Code="LDW"/> <!--Peace Of Mind-->
            <Charge Amount="240" CurrencyCode="NZD" IncludedInRate="false" IncludedInEstTotalInd="false">
                <Calculation UnitCharge="30" UnitName="Day" Quantity="8" />
            </Charge>
            <Deductible Amount="0" CurrencyCode="NZD" />
        </PricedCoverage>
    </PricedCoverages>
```

|Field|Description|
|:------|:------------|
|Coverage.CoverageType| 240 = Basic; 241 = Assured; 242 = Peace Of Mind |
|Charge.Description|Description of the insurance type.|
|Charge.TaxInclusive|Always "True". Tax always included.|
|Charge.IncludedInRate|Indicates if this charge is included in the TotalCharge.|
|Deductible.CurrencyCode|Currency of the returned amount.|
|Deductible.Amount|Insurance excess amount.|