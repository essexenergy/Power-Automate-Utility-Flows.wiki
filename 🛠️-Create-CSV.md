Creates a CSV file and returns a data uri for the file.

## Inputs
**Data *(JSON[])* -** An array of json objects. Each object indicates a row in the CSV. Each property represents a column.

**Columns *(JSON[])* *(optional)* -** An array of objects, by default all columns are included. If this value is enetered, then it indicates the columns to include. Each object is in the form:
```json
{
  "columnName": "string",
  "defaultValue": "string"
}
```
The default value is used if the data object does not contain a property with the columnName

## Outputs

**File *(dataUri)* -** dataUri for the resultant CSV file

**Status Code *(int)* -** indicates the state of the flow on termination.

0: success

-1: Could not normalize data

## Sample
### Sample Inputs
**Data**
```json
 [
    {
      "name": "Molecule Man",
      "age": 29,
      "secretIdentity": "Dan Jukes",
      "powers": ["Radiation resistance", "Turning tiny", "Radiation blast"]
    },
    {
      "name": "Madame Uppercut",
      "age": 39,
      "secretIdentity": "Jane Wilson",
      "powers": [
        "Million tonne punch",
        "Damage resistance",
        "Superhuman reflexes"
      ]
    },
    {
      "name": "Eternal Flame",
      "age": 1000000,
      "secretIdentity": "Unknown",
      "powers": [
        "Immortality",
        "Heat Immunity",
        "Inferno",
        "Teleportation",
        "Interdimensional travel"
      ]
    }
  ]
```

**Columns**
```json
[
  {
    "columnName": "name",
    "defaultValue": "Unknown"
  },
  {
    "columnName": "genre",
    "defaultValue": "Super Hero"
  },
  {
    "columnName": "secretIdentity",
    "defaultValue": "Unknown"
  }
]
```
### Sample Outputs
**Status Code** `0`
**File** 
```
data:text/plain;charset=utf-8;base64,bmFtZSxnZW5yZSxzZWNyZXRJZGVudGl0eQ0KTW9sZWN1bGUgTWFuLFN1cGVyIEhlcm8sRGFuIEp1a2VzDQpNYWRhbWUgVXBwZXJjdXQsU3VwZXIgSGVybyxKYW5lIFdpbHNvbg0KRXRlcm5hbCBGbGFtZSxTdXBlciBIZXJvLFVua25vd24NCg==
```

## Dependencies

**🔌 🛠️ OneDrive: PowerAutomate Admin Utility**

**🛠️ 🌳 ENVIRONMENT**

**🛠️ Get Prop Names**

## Conception

[Visio Flowchart]()
![Flowchart Image]()