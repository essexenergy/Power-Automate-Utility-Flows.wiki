## Initial Setup
1. Download the solution ZIP file: [Utilities_1_0_0_1.zip](https://github.com/ArianaAvdoulosEPL/Power-Automate-Utility-Flows/blob/main/Utilities_1_0_0_1.zip)
2. Download the Excel scripts. 
3. Import the solution into your Power Automate environment. For help importing solutions, see: [Import a solution](https://learn.microsoft.com/en-us/power-automate/import-flow-solution)
4. Set connection references. 
- The **🔌 🛠️  Excel: PowerAutomate Admin Utility** and **🔌 🛠️  OneDrive: PowerAutomate Admin Utility** *MUST* be connected to the same account. 
- The **🔌 🛠️ Excel Script Connection** should be saved to an account that can access the Excel scripts. 
5. Edit the flow **🛠️ 🌳 ENVIRONMENT** and update the variables to match your Environment

## Using Flows
These flows can only be used independently or as child flows of other flows in the Dataverse. See [Call Child Flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows) to learn about Child Flows. If the flow doesn't run as a child flow, then check that the flow is **NOT** set to **provide run-only users**. To do this:
1. Go to the flow details page
2. Under **Run only users** click **Edit**
3. The flow connections will be listed with a dropdown to change the connector. Ensure that no connectors are set to **provide run-only users**

When using a utility flow as a child flow in a new solution, adding that flow to the new solution is good practice. When adding a utility flow to a new solution, you must add *ALL* of its dependencies. See the [Dependency Tree](https://github.com/ArianaAvdoulosEPL/Power-Automate-Utility-Flows/wiki/Dependency-Tree) page to determine a flow's dependencies.

## Common Import Problem
Even with all the steps above completed, sometimes Power Automate provides an error because it cannot set the library value in some Excel and OneDrive actions. To fix this issue, you must go into the flows and manually select a library for each Excel and OneDrive action. The following flows use OneDrive or Excel actions:
- 🛠️ Copy file as a PDF
- 🛠️ Ensure Valid Excel Table
- 🛠️ Get Excel Table Columns
- 🛠️ Get Prop Names
- 🛠️ Save Email as PDF
- 🛠️ Create CSV