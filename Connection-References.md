**The connections for OneDrive and Excel *MUST* use the same Microsoft account.**

These are the connections used in this solution. The latter three connections can be used across different solutions as they are general connectors. It may be wise not to use the first two connectors across different solutions as they preform specific and more intensive file operations in this solution. 

## 🔌 🛠️  Excel: PowerAutomate Admin Utility
Used to access Excel tables and rows from Excel files in the connected Mircosoft account's OneDrive. 

## 🔌 🛠️  OneDrive: PowerAutomate Admin Utility
Used to access files and folders in the connected Microsoft OneDrive account.

## 🔌 🛠️ Excel Script Connection
Used to access Excel scripts. This connection is separate from *Excel: PowerAutomate Admin Utility* as the scripts may be in a separate Microsoft account.

## 🔌 🛠️ Microsoft Dataverse Connection
General connection to Dataverse. Unlike with file/account-based connectors, everyone working on a project should be able to access all necessary items in the Dataverse, so we use this connection across all solutions. 

## 🔌 🛠️ RegEx Matching (Independent Publisher)
Power Automate does not natively support RegEx. As such, we use independent connectors to perform regular expression operations. This is a general connector used to access RegEx Matching actions. You only need one connection instance to access all actions so this connection can be used across all solutions. 