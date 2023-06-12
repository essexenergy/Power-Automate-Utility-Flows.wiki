🚨🚨🚨**All flows are still under construction, so use your caution** 🚨🚨🚨

# Table of Contents
- Overview
- Conventions
- Getting Started
- Dependency Tree
- Connection References
     - 🔌 🛠️  Excel: PowerAutomate Admin Utility
     - 🔌 🛠️  OneDrive: PowerAutomate Admin Utility
     - 🔌 🛠️ Excel Script Connection
     - 🔌 🛠️ Microsoft Dataverse Connection
     - 🔌 🛠️ RegEx Matching (Independent Publisher)
- Flows
     - 🛠️ Copy file as a PDF
     - 🛠️ Ensure Valid Excel Table
     - 🛠️ Format Date
     - 🛠️ Get Excel Table Columns
     - 🛠️ Get Prop Names
     - 🛠️ Isolate Dollar Amount
     - 🛠️ Remove all Letters from String
     - 🛠️ Remove all Special Characters from String
     - 🛠️ Save Email as PDF
     - 🛠️ Validate Cheque Number

The purpose of this solution is to provide general [Power Automate](https://powerautomate.microsoft.com/en-ca/?cdn=disable) flows for actions that I have needed to use frequently. 

## Who is this for?
This solution includes flows that require a premium PowerAutomate account:
- 🛠️ Format Date
- 🛠️ Save Email as PDF

Moreover, all the Excel and OneDrive actions require a business account, so if you use a personal account, you cannot use any flows with a OneDrive or Excel connection (without modifying them and replacing the business actions with general ones). The following flows use OneDrive or Excel actions:
- 🛠️ Copy file as a PDF
- 🛠️ Ensure Valid Excel Table
- 🛠️ Get Excel Table Columns
- 🛠️ Get Prop Names
- 🛠️ Save Email as PDF

## Editing the Flows
If you use this solution, please note that editing the flows anywhere will cause it to be updated in ALL instances in the Environment. If you want to make minor changes in a flow without modifying its use throughout the environment, you can edit it and click **Save As** to create a new copy. You can edit the new copy instead of modifying the original. Of course, you can edit the original flow directly but use caution and take note of all of its uses to not destroy any existing functionality. 

## Connectors Used
We use the following Connectors:
- [OneDrive](https://learn.microsoft.com/en-us/connectors/onedriveforbusiness/)
- [Excel](https://learn.microsoft.com/en-us/connectors/excelonlinebusiness/)
- [Outlook](https://learn.microsoft.com/en-us/connectors/office365/)
- [RegEx Matching](https://learn.microsoft.com/en-us/connectors/regexmatchingip/)

We use many expressions in the flows:
- [List of Expression Functions](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference)
- [Introduction to Expressions](https://learn.microsoft.com/en-us/training/modules/introduction-expressions/)
