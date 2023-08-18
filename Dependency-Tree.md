This section defines the dependencies of each flow. The flow is bolded, and its dependencies are listed in the box below. If there is no box below the flow heading, then that flow has no dependencies. You must also import all its dependencies when adding a utility flow to another solution. For instance, if you wish to use **🛠️ Ensure Valid Excel Table** in another solution you must also add to the solution:
- 🔌 🛠️ Excel: PowerAutomate Admin Utility
- 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
- 🛠️ Get Excel Table Columns
- 🛠️ Get Prop Names
- 🔌 🛠️ Excel Script Connection
- 🛠️ 🌳 ENVIRONMENT

# Tree

## 🛠️ Determine Currency ID
<pre>
├── 🛠️ Remove all Special Characters from String
└── 🛠️ Remove all Whitespace from String
</pre>

## 🛠️ Create CSV
<pre>
├── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
├── 🛠️ 🌳 ENVIRONMENT
└── 🛠️ Get Prop Names/
    └── 🔌 🛠️ Excel Script Connection
</pre>

## 🛠️ Archive Files
<pre>
├── 🔌 🛠️ Desktop Connection
└── 💻 ZIP Folder*
</pre>
**From [💻 Desktop Flows](https://github.com/essexenergy/Power-Automate-Desktop-Flows)*

## 🛠️ Process Email Content
<pre>
├── 🛠️ Copy file as a PDF
│   ├── 🛠️ 🌳 ENVIRONMENT
│   └── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
├── 🛠️ Get Prop Names
│   └── 🔌 🛠️ Excel Script Connection
└── 🛠️ Save Email as PDF
    └── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
</pre>

## **🛠️ Copy file as a PDF**
<pre>
├── 🛠️ 🌳 ENVIRONMENT
└── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
</pre>


##  **🛠️ Ensure Valid Excel Table**
<pre>
├── 🛠️ 🌳 ENVIRONMENT
├── 🔌 🛠️ Excel: PowerAutomate Admin Utility
├── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
└── 🛠️ Get Excel Table Columns
    └── 🛠️ Get Prop Names
        ├── 🛠️ 🌳 ENVIRONMENT
        └── 🔌 🛠️ Excel Script Connection
</pre>


## **🛠️ Format Date**
<pre>
├── 🔌 🛠️ RegEx Matching (Independent Publisher)
└── 🛠️ Remove all Special Characters from String
</pre>


## **🛠️ Get Excel Table Columns**
<pre>
├── 🔌 🛠️ Excel: PowerAutomate Admin Utility
├── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
├── 🛠️ 🌳 ENVIRONMENT
└── 🛠️ Get Prop Names
    └── 🔌 🛠️ Excel Script Connection
</pre>


## **🛠️ Get Prop Names**
<pre>
└── 🔌 🛠️ Excel Script Connection
</pre>



## **🛠️ Isolate Dollar Amount**
<pre>
├── 🛠️ Remove all Letters from String
└── 🛠️ Remove all Special Characters from String
</pre>


## **🛠️ Remove all Letters from String**
<pre>
No dependencies
</pre>


## **🛠️ Remove all Special Characters from String**
<pre>
No dependencies
</pre>

## 🛠️ 🌳 ENVIRONMENT
<pre>
No dependencies
</pre>

## 🛠️ Binary Search
<pre>
No dependencies
</pre>

## **🛠️ Remove all Whitespace from String**
<pre>
No dependencies
</pre>


## **🛠️ Save Email as PDF**
<pre>
├── 🛠️ 🌳 ENVIRONMENT
└── 🔌 🛠️ OneDrive: PowerAutomate Admin Utility
</pre>


## **🛠️ Validate Cheque Number**
<pre>
├── 🛠️ Remove all Letters from String
└── 🛠️ Remove all Special Characters from String
</pre>
