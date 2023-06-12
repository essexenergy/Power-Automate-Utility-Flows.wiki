Normalizes the input amount. Removes any non-numeric values and ensures the amount has two decimal points. Removes the currency signs:

| Symbol | Name   |
|--------|--------|
| $      | dollar |
| €      | euro   |

## Inputs

******************Amount (string)****************** - A string holding a numerical amount

## Outputs

**Amount *(string)*** - Normalized version of input **Amount.**

**Status Code *(Integer)*** - Indicates the state of the flow on termination.

 0: Success

-1: Could not normalize amount.

## Dependencies

**Child Flows**

🛠️ Remove all Letters from String

## Sample
### Sample Inputs
**Amount**
`$52,031.78 USD`

### Sample Outputs
**Amount**
`52031.78`

**Status Code**
`0`

## Conception

[Visio Flowchart](/Visio%20Flowcharts/Isolate%20Dollar%20Amount.vsdx)
![Flowchart Image](./README_pics/Visio_Images/Concept_Isolate_Dollar_Amount.jpg)
