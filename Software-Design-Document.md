**[Software Design Document in google docs](https://docs.google.com/document/d/1V5W6jcn4-5M7eKdsL9D3jVWZHcqIp3KU3WDkqlqhMr4/edit)**

**Research Sample Management System**

**Statement of goals**

Develop a lightweight program or web application that allows our clients, David Kainer, Thomas Davis and more generally any researcher, the ability to enter, control and navigate their sample and process history. This involves primarily producing a program with CRUD functionality and viewability of sample sets and processes and ultimately will include the ability to view history and import and export data in files. This must result in a useful product that is simple to install and run, customisable, highly responsive and easy to use.

**Scenarios for MVP**

***Note: These scenarios were developed for an ideal MVP. Our current MVP includes most but not all features described, most notably missing the file menu, deletion of samples and nodes and options for processing data.***

*Please also note that these scenarios have been designed to represent functionality rather than UI design. The methods of using the functionality, e.g. left and right clicks, file menus, alert boxes, etc. are chosen for simplicity but are likely to change dependent on the limitations of UI frameworks, APIs, etc.*

*Scenario 1: starting a new project and creating and viewing the first empty sample set*

User downloads and installs the RSMS. They plan to collect some samples but before want to see where they will enter this data. They open the program and a screen with an empty editable log table and ‘File’ drop-down menu, which they click. They then select ‘New’, at which point a directory box appears, where they select the location where all the sample data will be stored in and then click ‘Create’. The log table disappears and a small circle (representing a node) appears, which they click, causing a 2x2 table to appear at the bottom of the screen, with one attribute in the top left box, “Sample ID”. They can click on and input text in all boxes but this one. They want to add more rows so they right click the table and select “Insert Rows”, typing “2” and clicking ok in the dialog box which appears. Two more rows are added to the table. It is also possible to insert and delete columns, which is done in a similar fashion and delete rows which will also delete any rows in other tables with this ID. When entering data, if a new String under the ‘Sample ID’ attribute is not unique from the ones above, a dialog-box will appear and ask the user to input a new value.

![]

![][1]

![][2]

![][3]

*Scenario 2: using the ‘File’ menu*

When the ‘File’ button is clicked, a menu containing functions ‘New’,’Open’, ‘Save’, ‘Save as’ and ’Exit’ shows up. The user can open saved projects through clicking the ‘Open’ option in the file menu. A file browser window will be opened to allow the user to select an existing project that they want to work with. When working with a project, the user can click the ‘save’ option in the file menu to overwrite the changes into the current project. Meanwhile, the user can also click ‘Save as’ to save the current project into a new project file with a different project name. The project will exit when the ‘Exit’ option is clicked and a warning message popup will appear asking whether they want to save their current work if it has not already been saved.

![][4]

![][5]

![][6]

*Scenario 3: viewing samples*

The ‘View samples’ option allows the user to both view and edit the samples in the clicked node. When left-clicked, a sub-frame at the bottom of the project window will show up, which contains a data table that holds all the samples in the current sample set node. The table is similar to an excel table where each row represents one sample and each column represents an attribute. The user can input and update all values other than the sample ID values which have been defined by the process that created this node (see scenario 4 and 5). It is to be noticed that the ‘View samples’ function can also be accomplished by left clicking the node as a shortcut.

![][7]

![][8]

*Processing samples*

When the user right clicks a created node (sample set), a menu will be opened which contains three functions: a) Process samples, b) Delete samples c) View samples. When the ‘Process Samples’ option is clicked, a menu will be shown, which contains a “New process” option and a list of any already defined processes.

*Scenario 4: processing samples with a new process*

If the process the user needs is not in the list, the user can create a new process with the ‘new’ option. After the ‘new’ option is clicked, a window appears with several options. At the top the name of the process must be given. On the left, the user must select the samples to process: all, selected (those that are checked in the displayed table) or a range of ID values. On the right, attributes of the new node can be defined. When the user clicks ok, a new node attached to the initially clicked node appears on the main display. When this new node is clicked, a table appears with the chosen ID’s and previously defined process attributes, with empty data fields. Only in these empty fields can text can be entered and updated. When the user clicks the new edge, a sub-frame at the bottom of the window will be shown with the attribute names of the process. The process will be saved to the list of the ‘Process sample’ menu.

![][9]

![][10]

![][11]

*Scenario 5: processing samples with an existing process*

If the user decides to select a pre-saved process, the name of the process can be clicked. A similar window appears as when creating a process, the only difference being process name and attributes are shown but cannot be edited. When the user selects the samples to process and clicks ok, a new node attached to the initially clicked node appears on the main display. When this new node is clicked, a table appears with the chosen ID’s and previously defined process attributes, with empty data fields. Only in these empty fields can text can be entered and updated.

![][12]

![][13]

*Scenario 6: viewing a process*

After a process is created, the user can left click the process edge, and a sub-frame containing the attributes of the selected process will show up at the bottom of the project window.

![][14]

![][15]

*Scenario 7: deleting sample sets*

When the user selects ‘Delete sample set’ when right-clicking a node, the current node, its child nodes, and the process which generate them will all be deleted. Thus, a warning message which asks the user to confirm their action will show up.

![][16]

![][17]

*Scenario 8: deleting samples*

A menu with two options appears when right-clicking a table that is not the root node, delete a row or delete multiple selected rows. When the user selects ‘Delete Selected Rows’ the current sample and any samples processed from it will all be deleted. Thus, a warning message which asks the user to confirm their action will show up.

![][18]

![][19]

**Scenarios for future releases**

-   Export sample, sample set and process data

-   Split-screen mode so you can view samples in two different nodes, side by side (would be very useful for a user).

-   Create new process based on existing one

-   Undo delete sample set

-   Copy data when processing

**Other possible scenarios for future releases**

-   Delete process attributes

-   Autocomplete for text fields

-   Merge nodes

**Milestones**

Semester A, week 13: MVP developed, including:

-   CRUD for entire sample sets

-   CRUD for specific samples within sets

-   View sample sets

-   View samples within sample sets

-   Define processes

-   'Process' a sample or sample set to produce outputs

Semester B, week 7: Final product developed and deployed including:

-   Optimise MVP

-   Export sample, sample set and process data

-   Create new process based on existing one

-   Undo delete sample set

Semester B, week 13: Product deployed, with:

-   Split-screen mode so you can view samples in two different nodes, side by side (would be very useful for a user).

-   Copy data when processing

-   Any other requested features

<!-- -->

-   All features functioning as expected

-   All requirements met

-   All, if any, bugs fixed

  []: media/image18.png{width="6.192708880139983in" height="2.9410181539807523in"}
  [1]: media/image13.png{width="5.901042213473316in" height="2.934854549431321in"}
  [2]: media/image06.png{width="6.171875546806649in" height="2.8655129046369203in"}
  [3]: media/image35.png{width="6.182292213473316in" height="2.788695319335083in"}
  [4]: media/image38.png{width="5.848958880139983in" height="2.960583989501312in"}
  [5]: media/image15.png{width="6.128278652668416in" height="2.932292213473316in"}
  [6]: media/image37.png{width="5.723958880139983in" height="2.826140638670166in"}
  [7]: media/image39.png{width="5.556597769028872in" height="3.3956988188976376in"}
  [8]: media/image36.png{width="5.588542213473316in" height="3.340751312335958in"}
  [9]: media/image30.png{width="6.956193132108487in" height="3.2552088801399823in"}
  [10]: media/image21.png{width="6.494792213473316in" height="2.6456419510061244in"}
  [11]: media/image31.png{width="4.880208880139983in" height="2.831344050743657in"}
  [12]: media/image19.png{width="6.813896544181977in" height="3.088542213473316in"}
  [13]: media/image26.png{width="6.444382108486439in" height="2.6406255468066493in"}
  [14]: media/image24.png{width="6.961399825021872in" height="3.8593755468066493in"}
  [15]: media/image34.png{width="6.807879483814523in" height="3.7031255468066493in"}
  [16]: media/image23.png{width="6.935636482939633in" height="3.2864588801399823in"}
  [17]: media/image16.png{width="6.536458880139983in" height="2.7689884076990374in"}
  [18]: media/image05.png{width="6.463542213473316in" height="2.8761209536307963in"}
  [19]: media/image10.png{width="6.836411854768154in" height="2.6302088801399823in"}