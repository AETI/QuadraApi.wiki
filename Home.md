# API Urls
### POST `api/token`
Post form encoded data in the format: 
`grant_type=password&userName=jdoe@fake.net&password=abc123`

When authentication is successful a token will be issued via json response:

```json
{
   "access_token":"fake-token-d75e2fc1-7b7d-44d8-8c3f-e6c508be6bef",
   "token_type":"bearer",
   "expires_in":1199
}
```

When authentication fails a json error will be returned.   If the account you attempt to authenticate with has [2 factor authentication](https://quadra.aeti-inc.com/webhelp/#t=YourAccount%2FSecurity%2FTwo-Factor_Authent.htm) enabled, api authentication will fail with the message:

```json
{
  "error": "The user requires two factor verification."
}
```

### GET `api/items`
Returns a full list of all Quadra Items along with all available columns based on the authenticated user's client account.

See [Results Data](#results-data) and [Data Fields](#data-fields) for more information on the returned data

### GET `api/otherexposures`
Returns a full list of all Quadra Other Exposures along with all available columns based on the authenticated user's client account.

See [Results Data](#results-data) and [Data Fields](#data-fields) for more information on the returned data

### GET `api/structures`
Returns a full list of all Quadra Structures along with all available columns based on the authenticated user's client account.

See [Results Data](#results-data) and [Data Fields](#data-fields) for more information on the returned data

### GET `api/vehicles`
Returns a full list of all Quadra Vehicles along with all available columns based on the authenticated user's client account.

See [Results Data](#results-data) and [Data Fields](#data-fields) for more information on the returned data


# Authentication

The Quadra API uses OAuth 2.0 tokens for authentication.   To obtain an access token the following access flow is employed:  

![Authentication](https://cloud.githubusercontent.com/assets/217296/7418052/d71f109a-ef38-11e4-937e-d39ad1cb32e1.png)

For more information on the OAuth 2.0 token process please [click here](http://oauthlib.readthedocs.org/en/latest/oauth2/grants/password.html)


# Results Data

When using the header `Accept application/json` an example of a single Quadra Item response is shown below:

```json
[ 
  { 
    "Account ID" : 12155,
    "Account Name" : "YOUR COMPANY",
    "Account Number" : null,
    "Account Status" : "ACTIVE",
    "Account Type" : "UNKNOWN",
    "City" : "MISHAWAKA",
    "Date Add Recorded" : "2014-03-18T13:21:15.74",
    "Date Added" : "2014-03-11T00:00:00",
    "Date Drop Recorded" : null,
    "Date Dropped" : null,
    "Item Description" : "DESCRIPTION",
    "Item ID" : 617,
    "Item Type" : "Contractors Equipment",
    "Item Value" : 20000.0,
    "Operation" : null,
    "Serial Number" : "",
    "State" : "IN",
    "Status" : null,
    "Street 2" : "",
    "Street 3" : "",
    "Street" : "636 W MC KINLEY AVE",
    "User" : "Guest user",
    "ZIP" : "46545"
  } 
]
```

When using the header `Accept application/xml` an example of the same single Quadra Item response is shown below:

```xml

<?xml version="1.0" encoding="UTF-8"?>
<DataTable xmlns="http://schemas.datacontract.org/2004/07/System.Data">
   <xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns="" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata" id="NewDataSet">
      <xs:element name="NewDataSet" msdata:IsDataSet="true" msdata:MainDataTable="Table" msdata:UseCurrentLocale="true">
         <xs:complexType>
            <xs:choice minOccurs="0" maxOccurs="unbounded">
               <xs:element name="Table">
                  <xs:complexType>
                     <xs:sequence>
                        <xs:element name="Item_x0020_ID" type="xs:int" minOccurs="0" />
                        <xs:element name="Status" type="xs:string" minOccurs="0" />
                        <xs:element name="Operation" type="xs:string" minOccurs="0" />
                        <xs:element name="Date_x0020_Added" type="xs:dateTime" minOccurs="0" />
                        <xs:element name="Date_x0020_Add_x0020_Recorded" type="xs:dateTime" minOccurs="0" />
                        <xs:element name="Account_x0020_ID" type="xs:int" minOccurs="0" />
                        <xs:element name="Account_x0020_Name" type="xs:string" minOccurs="0" />
                        <xs:element name="Account_x0020_Number" type="xs:string" minOccurs="0" />
                        <xs:element name="Account_x0020_Status" type="xs:string" minOccurs="0" />
                        <xs:element name="Account_x0020_Type" type="xs:string" minOccurs="0" />
                        <xs:element name="Item_x0020_Type" type="xs:string" minOccurs="0" />
                        <xs:element name="Item_x0020_Description" type="xs:string" minOccurs="0" />
                        <xs:element name="Item_x0020_Value" type="xs:decimal" minOccurs="0" />
                        <xs:element name="Serial_x0020_Number" type="xs:string" minOccurs="0" />
                        <xs:element name="Date_x0020_Dropped" type="xs:dateTime" minOccurs="0" />
                        <xs:element name="Date_x0020_Drop_x0020_Recorded" type="xs:dateTime" minOccurs="0" />
                        <xs:element name="User" type="xs:string" minOccurs="0" />
                        <xs:element name="Street" type="xs:string" minOccurs="0" />
                        <xs:element name="Street_x0020_2" type="xs:string" minOccurs="0" />
                        <xs:element name="Street_x0020_3" type="xs:string" minOccurs="0" />
                        <xs:element name="City" type="xs:string" minOccurs="0" />
                        <xs:element name="State" type="xs:string" minOccurs="0" />
                        <xs:element name="ZIP" type="xs:string" minOccurs="0" />
                     </xs:sequence>
                  </xs:complexType>
               </xs:element>
            </xs:choice>
         </xs:complexType>
      </xs:element>
   </xs:schema>
   <diffgr:diffgram xmlns:diffgr="urn:schemas-microsoft-com:xml-diffgram-v1" xmlns:msdata="urn:schemas-microsoft-com:xml-msdata">
      <NewDataSet xmlns="">
         <Table diffgr:id="Table1" msdata:rowOrder="0">
            <Item_x0020_ID>617</Item_x0020_ID>
            <Date_x0020_Added>2014-03-11T00:00:00-04:00</Date_x0020_Added>
            <Date_x0020_Add_x0020_Recorded>2014-03-18T13:21:15.74-04:00</Date_x0020_Add_x0020_Recorded>
            <Account_x0020_ID>12155</Account_x0020_ID>
            <Account_x0020_Name>YOUR COMPANY</Account_x0020_Name>
            <Account_x0020_Status>ACTIVE</Account_x0020_Status>
            <Account_x0020_Type>UNKNOWN</Account_x0020_Type>
            <Item_x0020_Type>Contractors Equipment</Item_x0020_Type>
            <Item_x0020_Description>DESCRIPTION</Item_x0020_Description>
            <Item_x0020_Value>20000.0000</Item_x0020_Value>
            <Serial_x0020_Number />
            <User>Guest user</User>
            <Street>636 W MC KINLEY AVE</Street>
            <Street_x0020_2 />
            <Street_x0020_3 />
            <City>MISHAWAKA</City>
            <State>IN</State>
            <ZIP>46545</ZIP>
         </Table>       
      </NewDataSet>
   </diffgr:diffgram>
</DataTable>

```

# Data Fields
The list of data fields returned vary by customer due to each customer's unique Account and Asset level user defined fields.   

The fields returned from each of the four asset methods are exactly the same as columns shown in the four asset modules within Quadra: 

![Columns](https://cloud.githubusercontent.com/assets/217296/7567986/3e742ab2-f7ce-11e4-8024-af737f7d3a78.png)
