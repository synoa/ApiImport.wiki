## Success

If everything is right you should get response like this with just the `1` in Response

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns1="urn:Magento" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:SOAP-ENC="http://schemas.xmlsoap.org/soap/encoding/" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    <SOAP-ENV:Body>
        <ns1:apiImportImportEntitiesResponse>
            <result SOAP-ENC:arrayType="xsd:int[1]" xsi:type="ns1:apiImportImportEntitiesResultArray">
                <item xsi:type="xsd:int">1</item>
            </result>
        </ns1:apiImportImportEntitiesResponse>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

## Failure

If there was an error there will be an response like 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
    <SOAP-ENV:Body>
        <SOAP-ENV:Fault>
            <faultcode>102</faultcode>
            <faultstring>There were 1 errors during the import process.Please be aware that valid entities were still imported.</faultstring>
        </SOAP-ENV:Fault>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
</class>
```

You can check the errors in the [[Log File|Log]].