This operation determines the ISO4217 currency code and associated currency symbol given an identifier. The types of identifiers checked are:
- ISO4217 currency code
- Country name
- Country name (short)
- 2-letter abbreviation
- 3-letter abbreviation
- Country Code Alpha-2

This operation supports the identification for:
- GBP
- USD
- CAD
- KR
- EUR

If the currency code cannot be determined, XXX is returned as the currency code. XXX is the ISO4217 code for unknown currency.  

## Inputs

**Currency ID *(String)* :** The identifer that is used to determine the ISO4217 code.

**Default Currency ID *(String)* *(optional)* :** The currency returned if the currency id extracted is invalid. By default this value is set to XXX.

## Outputs

**Currency Code *(String)* :** Verified ISO4217 currency code.

**Currency Symbol *(String)* :** Symbol used to represent the currency. 

**Status Code *(Integer)* :** Indicates the state of the flow on termination.

0: Success

-1: Currency ID could not be validated.

## Sample
### Sample Inputs
**Currency ID**
`Canadian`

**Default Currency ID**
*Unset*

### Sample Outputs
**Currency Code** `CAD`

**Currency Symbol** `$`

**Status Code** `0`

## Dependencies

**🛠️ Remove all Whitespace from String**'

**🛠️ Remove all Special Characters from String**

## Conception

[Visio Flowchart]()
![Flowchart Image]()