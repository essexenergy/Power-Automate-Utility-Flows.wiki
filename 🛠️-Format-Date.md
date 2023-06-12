Manipulates a date string into a new format.

## Inputs

**Extracted Date *(string)*** - A date string.

**Format *(string)*** - The output format of **Extracted Date**

## Outputs

**Date *(string)*** - **Extracted Date** in the format indicated by **Format.**

**Status Code *(Integer)*** - Indicates the state of the flow on termination.

 0: Success

-1: Invalid trigger variable(s).

## Dependencies

**Connection Reference**

🔌 🛠️ RegEx Matching (Independent Publisher)

## Sample 
### Sample Inputs
**Format**
`ddMMyyyy`

**Extracted Date**
` JUL 18, 2021`

### Sample Outputs
**Date**
`18072021`

**Status Code**
`0`

## Conception
[Flowchart](./Visio%20Flowcharts/Validate%20Date.vsdx)
![Flowchart Image](./README_pics/Visio_Images/Concept_Validate_Date.jpg)