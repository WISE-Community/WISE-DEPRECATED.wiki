# Table of Contents
* [Release Schedule](#release-schedule)<br/>
* [Download](#download)<br/>
* [Notes](#notes)<br/>
* [Major Changes](#major-changes)<br/>
* [Minor Changes](#minor-changes)<br/>
* [Updating Instructions](#updating-instructions)

# Release Schedule 

v5.3.1 Released Feb 1, 2017 [[Announcement|https://groups.google.com/forum/#!topic/wise-dev/eqRZm0zEhYw]]<br/>

# Download 

[[Downloads are available at wise5.org|http://wise5.org]]

# Notes 

[[WISE5 Goals|https://docs.google.com/document/d/1N0Yj3KJH4sKELc9ZgXv6IgFWR3d_A3o9cOEv4xFVags/edit]] Read WISE5's goals.

[[WISE5 Design Doc and Notes|https://github.com/WISE-Community/WISE/wiki/WISE5-Design-Documentation-and-Notes]] Read this to get an overview of what's new in WISE5.

This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.5.x with java 1.8 (as of Feb. 2017)

# Major Changes

# Minor Changes


# Updating Instructions 
(for people upgrading from v5.3)

## Add supportedLocales to wise.properties
(in wise.properties file:
supportedLocales=en,ar,zh_TW,zh_CN,nl,fr,de,he,it,ja,ko,pt,es,th,tr

## 1. Run queries to update database 

MySQL:
<pre>
1. Add localNotebookItemId and notebookItemId columns to annotations table
alter table annotations add localNotebookItemId varchar(30) null after studentWorkId;
alter table annotations add notebookItemId int(11) null after localNotebookItemId;

alter table annotations
    add constraint FK_lklpu3fwsovjhx5wqsjlah0ov
    foreign key (notebookItemId)
    references notebookItems (id);   

2. Insert new translator role
insert into granted_authorities (authority, OPTLOCK) values ("ROLE_TRANSLATOR",0)

3. Update the language field for 'en_US' users
update user_details set language='en' where language='en_US';
</pre>

