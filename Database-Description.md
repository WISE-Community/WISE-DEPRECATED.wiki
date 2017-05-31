The following is an outline and description of the database tables created during the standard installation of WISE.

# Database Diagram

The diagram below provides a visual overview of the WordPress database and the relations between the tables created during the WISE standard installation. The Table Overview below includes additional details on the tables and columns.  WISE4 tables have been omitted for simplicity.

![WISE5 ER Diagram](https://raw.githubusercontent.com/wiki/WISE-Community/WISE/images/WISE5_only_ER_diagram.png)
[(Download diagram)](https://raw.githubusercontent.com/wiki/WISE-Community/WISE/images/WISE5_only_ER_diagram.png "Download diagram")

# Table Overview

This section is the overview of all the tables created during the WISE standard installation. It is followed by specific information of what is in each table.

Table Name    | Description   | Relevant Area(s) of WISE User Interface
------------- | ------------- | -----
acl_class | Classes of access control list, used to define different classes to control access to. ex: "Run", "Project" | Sharing projects and runs 
acl_entry | Entries of access control list, where each row specifies who has access to what object. | Sharing projects and runs 
acl_object_identity | Instances of acl_class of access control list, where each row is an instance of a run or project that we're controlling access to. Ex: "Run 12", "Project 59" | Sharing projects and runs 
acl_sid | The owners of the access control list, where each row specifies the user. | Sharing projects and runs 
annotations | Scores, comments, auto-scores, auto-comments on students' work. | Teacher > Grading Tool<br/>Student > Feedback from teacher<br/>Student > auto-scored items 
announcements | Teacher's announcements to the class are stored in this table. | Teacher > Announcements<br/>Student > Announcements 


# Table Details