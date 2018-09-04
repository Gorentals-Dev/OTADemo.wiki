##  Description 
The OpenTravel Vehicle Cancel message pair is intended for cancelling an existing vehicle reservation. This message pair assumes a vehicle reservation exist. 

Endpoint: **https://{apiurl}/OTA_VehCancel**

### OTA_VehCancelRQ - Version 1 

	<?xml version="1.0" encoding="UTF-8"?>
	<OTA_VehCancelRQ
		xmlns="http://www.opentravel.org/OTA/2003/05"
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehResRQ.xsd">
	<POS>
	    <Source>
	    <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
	    </Source>
	</POS>
		<VehCancelRQCore>
			<RentalId>GO RENTALS RESERVATION NUMBER</RentalId>
		</VehCancelRQCore>
	</OTA_VehCancelRQ>


|Field|Required|Description|
|:------|:---------|:------------|
|RequestorID.ID with RequesterID.ID_Context="GORENTALS"	|Yes|	The unique GUID for each agent provided by GO Rentals.|
|RequestorID.ID with RequesterID.ID_Context="ClientReferenceNumber"||	The unique reference number/chars string provided by the Agent for the requested.|
|VehCancelRQCore.RentalId |Yes|	The Reservation number need to cancel.|

**Note:** Previous versions of the API contained VehCancelRQCore.RentailId. Both RentalId and RentailId are accepted.

### OTA_VehCancelRQ - Version 2

    <?xml version="1.0" encoding="UTF-8"?>
    <OTA_VehCancelRQ xmlns="http://www.opentravel.org/OTA/2003/05" 
                     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
                     xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_VehCancelRQ.xsd" 
                     ApiVersion="v2">
    <POS>
        <Source>
        <RequestorID Type="16" ID="YOUR_REQUESTOR_ID_PROVIDED_BY_GORENTALS" ID_Context="GORENTALS" />
        </Source>
    </POS>
    <VehCancelRQCore>
        <UniqueID ID="GO RENTALS RESERVATION NUMBER" Type="8"/>
    </VehCancelRQCore>
    </OTA_VehCancelRQ>

|Field|Required|Description|
|:------|:---------|:------------|
|RequestorID.ID with RequesterID.ID_Context="GORENTALS"	|Yes|	The unique GUID for each agent provided by GO Rentals.|
|RequestorID.ID with RequesterID.ID_Context="ClientReferenceNumber"||	The unique reference number/chars string provided by the Agent for the requested.|
|VehCancelRQCore.UniqueID.ID	|Yes|	The Reservation number need to cancel.|
|VehCancelRQCore.UniqueID.Type	|Yes|	Always Type="8".|

### OTA_VehCancelRS  

	<?xml version="1.0" encoding="UTF-8"?>
	<OTA_VehCancelRS 
			xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
			xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
		<Success />
		<Warnings />
		<Errors />
	</OTA_VehCancelRS>

|Field|Description|
|:------|:------------|
|Success element|Present if request was successfully processed.|
|Errors element|May be present if the request contained validation errors.|
|Warnings element|May be present if the request contained validation request.|




