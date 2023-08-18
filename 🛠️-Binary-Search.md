Searches for an item in a list. Returns the item if found and an empty string otherwise.

## Inputs
**Find *(string)* -** The value being searched for

**List *([])* -** Array being searched. the items in the array can be of any type.

**On Property *(string)* *(optional)* -** If you are searching for a property value in an object in the array. Indicate the name of the property

**Case Sensitive *(bool)* *(optional)* -** Indicates if the match is case sensitive or not

## Outputs

**Is Matched *(boolean)* -** Indicates if a match was found

**Match *(string)* -** value matched in array with find. If you are searching by property, then the whole object is returned

**Status Code *(int)* -** Indicates the state of the flow on termination

0: success

-1: Could not sort

-2: Could not set bounds

-3: Search failed

-4: Setting outputs failed

## Sample
### Sample Inputs
**Find** `MyCity ST`

**On Property** `city_state`

**Case Sensitive** `false`

**List**
```json
[
  {
    "location": "123 Road Dr",
    "city_state": "MyCity ST",
    "phone": "555-555-5555",
    "distance": "1"
  },
  {
    "location": "876 Avenue Crt",
    "city_state": "Belle River ON",
    "phone": "555-867-5309",
    "distance": "0"
  },
  {
    "location": "346 Kim St",
    "city_state": "Vancouver BC",
    "phone": "555-986-5309",
    "distance": "4"
  },
  {
    "location": "754 First Rd",
    "city_state": "Montreal QB",
    "phone": "555-456-5309",
    "distance": "3"
  },
  {
    "location": "234 West Dr",
    "city_state": "Halifax NS",
    "phone": "123-867-5309",
    "distance": "2"
  }
]
```
### Sample Outputs

**Match**
```
{"location":"123 Road Dr","city_state":"MyCity ST","phone":"555-555-5555","distance":"1"}
```

**Is Matched** `True`

**Status Code** `0`


## Dependencies

**No dependencies.**

## Conception

[Visio Flowchart]()
![Flowchart Image]()