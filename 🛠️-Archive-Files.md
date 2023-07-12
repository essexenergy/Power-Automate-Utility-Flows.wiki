This flow saves an array of files to a zip file. We can only pass up to 2097151 bytes, so this process may return multiple ZIP files. 

## Inputs

******************Files (JSON[])****************** - A stringified JSON array. Once parsed, the array contains JSON objects, and each object represents a file to save to the ZIP folder. Each object has the following properties:
- **FileContent *(base64 string)*** - The file content converted to base64.
- **FileName *(string)*** - file name to archive with the extension.

## Outputs

**ZIP Files *(string[])*** - Stringified JSON array of string. As there is a limit on file size, we can pass; as such, we may return multiple zip files with the files saved across them. Each entry in the array would be a data URI of type zip. 

**Status Code *(Integer)*** - Indicates the state of the flow on termination.

 0: Success

-4: Failed to chunk files.

-5: Failed to ZIP

## Dependencies

**Child Flows**

💻 ZIP Folder Online*

**Connection References**

🔌 💻 Machine Connection*

**These items have been added from [💻 Desktop Flows](https://github.com/ArianaAvdoulosEPL/Power-Automate-Desktop-Flows)*


