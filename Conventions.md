These are a list of conventions used in creating the flows and a brief explanation of why it is done.

# Ⅰ. Define Trigger Inputs as Trigger Variables.

![Define Trigger Inputs as Trigger Variables Example](./README_pics/Define_Trigger%20Inputs_as_Trigger_Variables.png)

Power Automate references trigger inputs by their index, although you can give a name. For example, in the above photo, *File Content* is at index 0, and the *File Name* is at index 2. Suppose you delete some inputs or change their order in any way. Any references to the inputs in expressions will have to update. Needing to update references is only a concern when referencing trigger inputs in expressions rather than variables. As such, it is best to have an intermediate step where you attribute the trigger input directly to a variable. To be concise, when defining variables whose value comes from the trigger, *Trigger:* is always prepended to the variable name.

# Ⅱ. Add a Note Describing the Intended use of a Variable on Initialization

![Add a Note Describing the Intended use of a Variable on Initialization Example](./README_pics/Add_a_Note_Describing_the_Intended_use_of_a_Variable_on_Initialization.png)

Adding a note at the initialization allows any maintainers (including yourself, in case you forget) to understand the purpose of a variable immediately without needing to analyze the flow to ascertain its meaning.

# Ⅲ. Add all Expressions to a Note.

![Add all Expressions to a Note Example](./README_pics/Add_all_Expressions_to_a_Note.png)

Power Automate hides the arguments of an expression, only showing the expression identifier. For instance, you can only see *or* in the expression above. Furthermore, when expanded, the input box for the expression is small, so the expression's end usually gets cut off. In the photo above, you can see that the end of the expression is cut off in the text box. By putting the expression in the note, anyone can see the contents of the expression without expanding it and simply glancing at it.

# Ⅳ. Define Actions at a High-Level Using Scopes and Then Drill Down to More Specific Actions.

![Define Actions at a High-Level Using Scopes and Then Drill Down to More Specific Actions Example](./README_pics//Define_Actions_at_a_High_Level_Using_Scopes_GOOD.png)

Starting at a high-level abstraction and drilling down allows maintainers to quickly understand the function of the flow and each step of it by glancing over it. Compare the above photo with the one below. The image below is the same flow but without the scopes used. The one above should seem significantly more straightforward. Furthermore, it is helpful for you as you are developing the code. This way, you can quickly outline the process and fill in the logic later. 

![Example of Not using Scopes](./README_pics//Define_Actions_at_a_High_Level_Using_Scopes_BAD.png)

# Ⅴ. Change the Action Name to Better Describe It but Do Not Remove the Default Action Name

![Change the Action Name to Better Describe It but Do Not Remove the Default Action Name Example](./README_pics/Do_Not_Remove_the_Default_Name_GOOD.png)

Actions can be identified using their names. When instantiated into the flow, the Action has its name as a default name. Users can rename the Action however they wish, but I implore you **not**
 to remove the default Action name. Including the default name in the Action lets the maintainer know precisely what each Action is performed. The photo above shows that "Create a share link by path" is being used. Below, you can still understand what Action is being performed, but it would need to be clear what base action was used.

![Removing the Default Name](./README_pics/Do_Not_Remove_the_Default_Name_BAD.png)

As you may notice from the image above, I have used the convention:

```
Default Name: Specific descriptor
```

# Ⅵ. Avoid Using the Compose Action

![Compose](./README_pics//Avoid_Using_the_Compose_Action.png)

The Compose action should only be used for comments, as a data preview, or as a placeholder. The value of the Compose action is tied to its name, so if you change the name of the Compose for any reason (ex: better fitting name, incorrect spelling), then you must also change every instance using the former name to the new name. Use variables instead. 

# Ⅶ. Handle Exceptions in the Flow

![Handle Exceptions in the Flow Example](./README_pics//Handle_Exceptions_in_the_Flow.png)

The parent flow will timeout when there is an error in a child flow. This makes it difficult to ascertain the source of the error and slows the entire flow. To handle exceptions, create *terminations*/*Return to PowerApps* actions that run on error instead of allowing the flow to error.

# Ⅷ. Use Version Control Software to Maintain Flows

Power Automate solutions can be downloaded and uploaded to version control software. For this project, I have used GitHub. Version control software easily allows users to return to previous versions if needed for any reason.

# Ⅸ. Use Labels to Group Items Together

Each Utility flow is prefixed by 🛠️ and all Connection References are prefixed by 🔌 🛠️. The 🛠️ symbol is the solution label, and the 🔌 sign indicates the item is a Connection Reference. Power Automate groups items by alphabetical order; as such, all objects sharing the same label appear together in a list. This groups utility flows and connection references together. Moreover, when adding an item to a different solution, you can tell what solution the item was originally from by its label. For this reason, I also recommend adding the label as a prefix to the solution's display name. 

# Ⅻ. Define Connection References for Each Solution

While the **🛠️ Utilities** solution includes connection references for Excel and OneDrive, I would advise against using them in other flows solutions. These connection references encapsulate the utility flows to a single connection location; you could also change the location of utility operations by changing these few connection references. Suppose you use these connections in other solutions and want to change them in one solution. In that case, it is time-consuming as you need to create another connection for that solution and replace each instance. Creating dedicated connections for solutions allows you to avoid this mishap. I also caution against using a different connection reference for each flow; fewer connections will enable you to manage them more easily. Moreover, most operations done in a solution take place in a single connection environment. In essence, create different connection references for each flow, but do not create more connection references than needed in a solution. 

# ⅫⅠ. Include a Definition on Each Flow

At the start of each flow, I include a Compose action named **📢 DEFINITION** that explains the flow:
- Purpose
- Inputs
- Outputs
- Dependancies
