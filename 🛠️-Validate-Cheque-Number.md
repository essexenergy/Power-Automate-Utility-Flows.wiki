Normalizes **Extracted Cheque Number**. Removes zero padding and isolates the numeric value. 

## Inputs

**Extracted Cheque Number *(string)*** - raw cheque number value.

## Outputs

**Cheque Number *(string)*** - normalized cheque number value. 

**Status Code *(Integer)*** - Indicates the state of the flow on termination.

 0: Success

-1: Trigger variable format not supported

-2: Failure in the normalization process

## Dependencies

**No dependencies.**

## Sample
### Sample Inputs
**Extracted Cheque Number**
`EFT000004707845219`

### Sample Outputs
**Cheque Number**
`4707845219`

**Status Code**
`0`
