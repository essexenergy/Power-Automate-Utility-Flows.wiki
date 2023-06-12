Gets the property names in a JSON object and returns them in a stringified JSON array.

## Inputs

Object (JSON) - A stringified array of property names belonging to the inputted object.

## Outputs

**Prop Names (String [ ])** - A stringified array of property names belonging to the inputted object. If an error occurs, then an empty array will be returned.

**Status Code (Integer)** – The flow status on termination.

 0: Success

-1: property names could not be ascertained.

## Dependencies

**Connection References**

🔌 🛠️ Excel Script Connection

## Sample
### Sample Inputs
**Object**
```
{
  "@odata.etag": "",
  "ItemInternalId": "ab7e6264-9455-4c74-80d0-fc181370e306",
  "Vendor Id": "a",
  "Vendor Name": "d",
  "Date": "f",
  "Invoice Number": "fr",
  "Apply Amount": "r",
  "Cheque Number": "y",
  "Chequebook Id": "y",
  "Amount": "yqq",
  "File": "t",
  "Needs Review": "True"
}
```

### Sample Outputs
**Prop Names**
```
[
  "@odata.etag",
  "ItemInternalId",
  "Vendor Id",
  "Vendor Name",
  "Date",
  "Invoice Number",
  "Apply Amount",
  "Cheque Number",
  "Chequebook Id",
  "Amount",
  "File",
  "Needs Review"
]
```

**Status Code** 
`0`

## Conception

[Visio Flowchart](/Visio%20Flowcharts/Get%20Prop%20Names.vsdx)
![Flowchart Image](./README_pics/Visio_Images/)