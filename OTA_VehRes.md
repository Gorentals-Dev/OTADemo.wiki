##  Description 
The OpenTravel Vehicle Reservation message pair is intended for creation a vehicle reservation, based on the results of a simple availability search. This message pair assumes the customer has already performed a vehicle availability search and has found a specific vehicle class for the requested date range.

Endpoint: **https://{apiurl}/OTA_VehRes**

### OTA_VehResRQ  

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
		</VehResRQCore>
		<VehResRQInfo>
			<ArrivalDetails TransportationCode="14" Number="118">
				<OperatingCompany>NZ</OperatingCompany>
			</ArrivalDetails> 
		</VehResRQInfo>
	</OTA_VehResRQ>


|Field|Required|Description|
|:------|:---------|:------------|
|RequestorID.ID with RequesterID.ID_Context="GORENTALS"	|Yes|	The unique GUID for each agent provided by GO Rentals.|
|RequestorID.ID with RequesterID.ID_Context="ClientReferenceNumber"	||	The unique reference number/chars string provided by the Agent for the requested Reservation. Eg, OrderID etc.|
|PickUpLocation.ExtendedLocationCode	|Yes|	The unique Pick Up location code as returned by the ‘OTA_VehLocSearchRS’ message.|
|ReturnLocation.ExtendedLocationCode	|Yes|	The unique Return location code as returned by the ‘OTA_VehLocSearchRS’ message.|
|VehRentalCore.PickUpDateTime	|Yes|	Vehicle Pick Up Date & Time.|
|VehRentalCore.ReturnDateTime	|Yes|	Vehicle Return Date & Time.|
|PersonName.NamePrefix element	|Yes|	Title of the person making the booking|
|PersonName.GivenName element	|Yes|	Given name of the person making the booking.|
|PersonName.Surname element	|Yes|	Surname of the person making the booking.|
|Telephone.PhoneTechType	||	Refer to OpenTravel Code List Phone Technology Type (PTT).|
|Telephone.CountryAccessCode	||	International country access code.|
|Telephone.AreaCityCode	||	Code assigned for telephones in a specific region, city, or area.|
|Telephone.PhoneNumber	|Yes|	Telephone number of the person making the booking. This may also contain the country access code and area code.|
|Email element	|Yes|	Email address of the person making the booking.|
|Email.EmailType	||	Refer to OpenTravel Code List Email Address Type (EAT).|
|CitizenCountryName.Code	||	Country of the person making the booking. 2 Digit ISO 3166 code.|
|DriverType.Age	|Yes|	Age of the driver to determine if the driver is over 25. If this not available, then a representative dummy value should be provided.|
|VehPref.Code	|Yes|	Requested vehicle SIPP code. This is returned by the ‘OTA_VehAvailRateRS’ message.|
|Flight Information Element	||	Arrival flight information|
|ArrivalDetails.TransportationCode	||	Refer to OpenTravel Code List Transportation Code (TRP). – Set to “14”|
|ArrivalDetails.Number	||	Flight Number|
|ArrivalDetails. OperatingCompany	||	Airline Code|

### Booking insurance (Version 2 only)
	<VehResRQ>
		<VehAvailRQInfo>
			<CoveragePrefs>
				<CoveragePref CoverageType="242" />
			</CoveragePrefs>
		</VehAvailRQInfo>
	</VehResRQ>

|Field|Required|Description|
|:------|:---------|:------------|
|CoveragePref.CoverageType	|No| 240 = Basic; 241 = Assured; 242 = Peace of mind|

### OTA_VehResRS  

	<?xml version="1.0" encoding="UTF-8"?>
	<OTA_VehResRS 
	xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<Success />
		<VehResRSCore>
			<VehReservation>
				<Customer>
					<Primary>
					<PersonName>
						<Surname>Bloggs</Surname>
						<GivenName>Joe</GivenName>
					</PersonName>
					</Primary>
				</Customer>
				<VehSegmentCore>
					<ConfID Type="16" ID="298094" />
					<VehRentalCore PickUpDateTime="2014-10-12T07:00:00" ReturnDateTime="2014-11-05T09:30:00">
						<PickUpLocation LocationCode="AKL" CodeContext="IATA" ExtendedLocationCode="31" />
						<ReturnLocation LocationCode="CHC" CodeContext="IATA" ExtendedLocationCode="13" />
					</VehRentalCore>
					<Vehicle TransmissionType="Manual" PassengerQuantity="5" BaggageQuantity="2">
						<VehMakeModel Name="Toyota Yaris 1300 MANUAL" Code="ECMR" />
					</Vehicle>
					<RentalRate>
						<RateDistance Unlimited="true" />
						<VehicleCharges>
							<VehicleCharge CurrencyCode="NZD" Amount="731.85" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="1">
								<Calculation UnitCharge="29.75" UnitName="Day" Quantity="24.6" />
							</VehicleCharge>
							<VehicleCharge CurrencyCode="NZD" Amount="200" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="2" />
						</VehicleCharges>
					</RentalRate>
					<PricedEquips>
						<PricedEquip>
							<Equipment EquipType="10">
							<Description>Snow chains</Description>
							</Equipment>
							<Charge CurrencyCode="NZD" Amount="35" TaxInclusive="true" IncludedInRate="true">
							<Calculation UnitCharge="35" UnitName="Unit" Quantity="1" />
							</Charge>
						</PricedEquip>
					</PricedEquips>
					<Fees />
					<TotalCharge RateTotalAmount="966.85" EstimatedTotalAmount="966.85" CurrencyCode="NZD" />
				</VehSegmentCore>
			</VehReservation>
		</VehResRSCore>
	</OTA_VehResRS>


When booking insurance as part of the reservation, the VehicleCharges element will contain an additional VehicleCharge element with Purpose="4" (Coverage).

### Booking insurance (Version 2 only)
          <VehicleCharges>
            <VehicleCharge CurrencyCode="NZD" Amount="280" TaxInclusive="true" GuaranteedInd="true" IncludedInRate="true" Purpose="4">
              <Calculation UnitCharge="20" UnitName="Day" Quantity="14" />
            </VehicleCharge>
          </VehicleCharges>


|Field|Description|
|:------|:------------|
|PickUpLocation.ExtendedLocationCode|The unique Pick Up location code as returned by the "OTA_VehLocSearchRS" message.
|ReturnLocation.ExtendedLocationCode|Confirmed The unique Return location code as returned by the "OTA_VehLocSearchRS" message.
|VehRentalCore.PickUpDateTime|Confirmed Vehicle Pick Up Date & Time
|VehRentalCore.ReturnDateTime|Confirmed Vehicle Return Date & Time
|PersonName.GivenName element|Given name of the person making the booking.
|PersonName.Surname element|Surname of the person making the booking.
|VehSegmentCore.ConfID.Type|Always "16" (Reference). OTA UniqueId Type (UIT)
|VehSegmentCore.ConfID.ID|A confirmation number by which this reservation can be uniquely identified.
|Vehicle.VehMakeModel.Name|Confirmed vehicle make/model name. This is returned by the "OTA_VehAvailRateRS" message.
|Vehicle.VehMakeModel.Code|Confirmed vehicle SIPP code. This is returned by the "OTA_VehAvailRateRS" message.
|TotalCharge.RateTotalAmount|Confirmed Total rental charges.
|TotalCharge.EstimatedTotalAmount|Confirmed Total rental charges.
|TotalCharge.CurrencyCode|Currency of the returned amount.




