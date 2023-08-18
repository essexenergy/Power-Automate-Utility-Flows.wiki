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

### Sample Outputs

## Dependencies

**No dependencies.**

## Conception

[Visio Flowchart]()
![Flowchart Image]()