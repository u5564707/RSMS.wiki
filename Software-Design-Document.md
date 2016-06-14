**[Software Design Document in google docs](https://docs.google.com/document/d/1V5W6jcn4-5M7eKdsL9D3jVWZHcqIp3KU3WDkqlqhMr4/edit)**

**Research Sample Management System**

**Statement of goals**

Develop a lightweight program or web application that allows our clients, David Kainer, Thomas Davis and more generally any researcher, the ability to enter, control and navigate their sample and process history. This involves primarily producing a program with CRUD functionality and viewability of sample sets and processes and ultimately will include the ability to view history and import and export data in files. This must result in a useful product that is simple to install and run, customisable, highly responsive and easy to use.

**Scenarios for MVP**

***Note: These scenarios were developed for an ideal MVP. Our current MVP includes most but not all features described, most notably missing the file menu, deletion of samples and nodes and options for processing data.***

*Please also note that these scenarios have been designed to represent functionality rather than UI design. The methods of using the functionality, e.g. left and right clicks, file menus, alert boxes, etc. are chosen for simplicity but are likely to change dependent on the limitations of UI frameworks, APIs, etc.*

*Scenario 1: starting a new project and creating and viewing the first empty sample set*

User downloads and installs the RSMS. They plan to collect some samples but before want to see where they will enter this data. They open the program and a screen with an empty editable log table and ‘File’ drop-down menu, which they click. They then select ‘New’, at which point a directory box appears, where they select the location where all the sample data will be stored in and then click ‘Create’. The log table disappears and a small circle (representing a node) appears, which they click, causing a 2x2 table to appear at the bottom of the screen, with one attribute in the top left box, “Sample ID”. They can click on and input text in all boxes but this one. They want to add more rows so they right click the table and select “Insert Rows”, typing “2” and clicking ok in the dialog box which appears. Two more rows are added to the table. It is also possible to insert and delete columns, which is done in a similar fashion and delete rows which will also delete any rows in other tables with this ID. When entering data, if a new String under the ‘Sample ID’ attribute is not unique from the ones above, a dialog-box will appear and ask the user to input a new value.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/1.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/2.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/3.png)
![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/4.png)

*Scenario 2: using the ‘File’ menu*

When the ‘File’ button is clicked, a menu containing functions ‘New’,’Open’, ‘Save’, ‘Save as’ and ’Exit’ shows up. The user can open saved projects through clicking the ‘Open’ option in the file menu. A file browser window will be opened to allow the user to select an existing project that they want to work with. When working with a project, the user can click the ‘save’ option in the file menu to overwrite the changes into the current project. Meanwhile, the user can also click ‘Save as’ to save the current project into a new project file with a different project name. The project will exit when the ‘Exit’ option is clicked and a warning message popup will appear asking whether they want to save their current work if it has not already been saved.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/5.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/6.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/7.png)

*Scenario 3: viewing samples*

The ‘View samples’ option allows the user to both view and edit the samples in the clicked node. When left-clicked, a sub-frame at the bottom of the project window will show up, which contains a data table that holds all the samples in the current sample set node. The table is similar to an excel table where each row represents one sample and each column represents an attribute. The user can input and update all values other than the sample ID values which have been defined by the process that created this node (see scenario 4 and 5). It is to be noticed that the ‘View samples’ function can also be accomplished by left clicking the node as a shortcut.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/8.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/9.png)

*Processing samples*

When the user right clicks a created node (sample set), a menu will be opened which contains three functions: a) Process samples, b) Delete samples c) View samples. When the ‘Process Samples’ option is clicked, a menu will be shown, which contains a “New process” option and a list of any already defined processes.

*Scenario 4: processing samples with a new process*

If the process the user needs is not in the list, the user can create a new process with the ‘new’ option. After the ‘new’ option is clicked, a window appears with several options. At the top the name of the process must be given. On the left, the user must select the samples to process: all, selected (those that are checked in the displayed table) or a range of ID values. On the right, attributes of the new node can be defined. When the user clicks ok, a new node attached to the initially clicked node appears on the main display. When this new node is clicked, a table appears with the chosen ID’s and previously defined process attributes, with empty data fields. Only in these empty fields can text can be entered and updated. When the user clicks the new edge, a sub-frame at the bottom of the window will be shown with the attribute names of the process. The process will be saved to the list of the ‘Process sample’ menu.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/10.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/11.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/12.png)

*Scenario 5: processing samples with an existing process*

If the user decides to select a pre-saved process, the name of the process can be clicked. A similar window appears as when creating a process, the only difference being process name and attributes are shown but cannot be edited. When the user selects the samples to process and clicks ok, a new node attached to the initially clicked node appears on the main display. When this new node is clicked, a table appears with the chosen ID’s and previously defined process attributes, with empty data fields. Only in these empty fields can text can be entered and updated.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/13.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/14.png)

*Scenario 6: viewing a process*

After a process is created, the user can left click the process edge, and a sub-frame containing the attributes of the selected process will show up at the bottom of the project window.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/15.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/16.png)

*Scenario 7: deleting sample sets*

When the user selects ‘Delete sample set’ when right-clicking a node, the current node, its child nodes, and the process which generate them will all be deleted. Thus, a warning message which asks the user to confirm their action will show up.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/17.png)
![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/19.png)
*Scenario 8: deleting samples*

A menu with two options appears when right-clicking a table that is not the root node, delete a row or delete multiple selected rows. When the user selects ‘Delete Selected Rows’ the current sample and any samples processed from it will all be deleted. Thus, a warning message which asks the user to confirm their action will show up.

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/19.png)

![alt text](https://github.com/u5564707/RSMS/blob/master/wiki/pics/20.png)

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

