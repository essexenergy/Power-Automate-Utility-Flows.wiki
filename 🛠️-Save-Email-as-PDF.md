Formats an email into a PDF and saves the resultant PDF file at a given path. The following email fields are formatted in the PDF.

- Recipients
- Sender
- Date Received
- Email Subject
- Email Body
- Number of Attachments

**Note:** We do not include attachments because there is a [limit on the size of the PDF](https://learn.microsoft.com/en-us/connectors/onedriveforbusiness/) that can be created. To avoid exceeding the size limit, we omit any attachments. 

## Inputs

**Temp Path *(String)*** - The OneDrive location where temp file ops will be performed.

**Email *(JSON)*** – The email body returned when using the Power Automate automated flow event [“When a new email arrives”.](https://learn.microsoft.com/en-us/power-automate/email-triggers)

## Outputs

**Status Code *(integer)*** – Indicates the state of the flow on termination.

 0: Success

-1: Invalid trigger input(s)


**File Content *(data URI)*** – The content of the email. The content will ALWAYS be returned with PDF [mime type](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types).

## Dependencies

**Connection References**

🔌 🛠️ PowerAutomate Admin Utility: OneDrive Connection

## Sample
### Sample Inputs
*

### Sample Outputs

## Conception

[Visio Flowchart](/Visio%20Flowcharts/Save%20Email%20as%20PDF.vsdx)
![Flowchart Image](./README_pics/Visio_Images/Concept_Save_Email_as_PDF.jpg)