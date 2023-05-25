# Using CURL to POST gzip request

### 1.  Create an XML file containing the following (body copied from https://uat-xml-demo.gorentals.nz/ ) :

```XML
<?xml version="1.0" encoding="utf-8" ?>
<OTA_PingRQ xmlns="http://www.opentravel.org/OTA/2003/05" 
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
            xsi:schemaLocation="http://www.opentravel.org/OTA/2003/05 OTA_PingRQ.xsd">
  <EchoData>Test Ping</EchoData>
</OTA_PingRQ>
```

### 2.  Compress the xml file using any gzip compression tool e.g. tar, 7-zip:

tar -cvzf ping.xml.gz ping.xml

### 3.  Send the compressed request to the API using CURL:

curl -XPOST -H "Content-Type: application/xml" -H "Accept-Encoding: gzip" -H "Content-Encoding: gzip" --data-binary @ping.xml.gz https://uat-xml.gorentals.nz/OTA_Ping
