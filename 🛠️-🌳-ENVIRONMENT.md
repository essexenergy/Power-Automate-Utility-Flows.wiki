Sets parameters that will be used across utility flows.

## Inputs
**No inputs.**

## Outputs

**Rocket PDF API Key (String):** In Save Email as PDF we upload any emails that include images embedded in the email body to RocketPDF. If we cannot connect to RocketPDf or the conversion fails, then we can still convert the email to PDF but any embedded images would not be visible. 

**Temp Folder (string):** OneDrive folder path where temporary file operations are preformed. The fiolder does not have to be an existing folder, if the folder does not exist then it will be created

**Purge Temp Folder Files After Days (Integer):** A garbage collector flow deletes any files in the Temp Folder after it has been in the folder for the indicated number of days

## Sample

### Outputs
**Rocket PDF API Key** `fusefvweytf1627263-234423fgfgrg`

**Temp Folder** `/Temp`

**Purge Temp Folder Files After Days** `1`

## Dependencies
**No dependencies.**


## Conception
[Visio Flowchart]()
![Flowchart Image]()