# Table of Contents
* [Release Schedule](#release-schedule)<br/>
* [Download](#download)<br/>
* [General Notes](#general-notes)<br/>
* [Major Goals](#major-goals)<br/>
* [Major Changes](#major-changes)<br/>
* [Minor Changes](#minor-changes)<br/>
* [Updating Instructions](#updating-instructions)

# Release Schedule 

v5.3.1 Released May 5, 2017 [[Announcement|https://groups.google.com/forum/#!topic/wise-dev/8YBomj01Irw]]<br/>

# Download 

[[Downloads are available at wise5.org|http://wise5.org]]

# General Notes 

In this release, the Authoring Tool got a makeover and now looks and behaves similar to the Student and Teacher tools.

This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.5.x with java 1.8+ (as of May 2017)

[[WISE5 Goals|https://docs.google.com/document/d/1N0Yj3KJH4sKELc9ZgXv6IgFWR3d_A3o9cOEv4xFVags/edit]] and 
[[WISE5 Design Doc and Notes|https://github.com/WISE-Community/WISE/wiki/WISE5-Design-Documentation-and-Notes]] 

# Major Goals
1. Redesign AT, make it easier for people to use
2. Add xAPI support and more event logging to AT and CM
3. CM grade-by-student view design improvement
4. Add support for outside scoring systems besides CRater (python/R)

# Major Changes
## Student VLE 
- Updated the node numbering for projects so that it handles numbering steps in a branch path better

## Classroom Monitor

## Authoring Tool
- Redesigned to match look and feel of student and teacher tools
- Modified WISELink so authors can link to a component inside a node. #827
- Improved branch authoring by adding default values and fixing bugs related to constraints.

# Minor Changes
## Student VLE 
- Added the latest component state timestamp to the student status #814
- Concept Map Component: Removed the 'Reset' and 'Add to Notebook' buttons in the grading view
- Draw Component: Implemented importing Concept Map work as a background image to a Draw component
- Added the submit counter to the student work for some components. Also added the max submit field for those components.

## Classroom Monitor/Grading Tool
- We now calculate the project max score by adding up the scores for a single path instead of all the paths. Made changes to make sure the max score for a student and the max score for a project only look at active nodes and components. #824

## Authoring Tool
- Indent steps in branch paths #820

## Portal
- Retrieve latest global WISE version and recent commits to GitHub asynchronously. #807, #830
- Permission changes: only users with admin_role can give/revoke admin_roles. Nobody can revoke admin user's role or change admin user's password.
- Protect inputs from dependency injection in forgot account forms for teachers and students

## Misc. 
- Updated dependencies: Spring 4.3.4->4.3.8, SpringSecurity 4.2.0->4.2.2, Hibernate 5.0.10->5.0.12
- Added OpenResponse E2E tests. Added more to CM E2E tests.
- Traditional Chinese translations by @ntnuwise and Frank
- Added Greek (locale "el") language support

# Updating Instructions 
(for people upgrading from v5.4)

1. Edit wise.properties. Open wise.properties, and <br/>
  1a. change "hibernate.dialect=org.wise.util.MySQL5MyISAMDialect" to "hibernate.dialect=org.hibernate.dialect.MySQL5Dialect" <br/>
  1b. add "hibernate.dialect.storage_engine=innodb" <br/>
  1c. add "c3p0.initialPoolSize=10" <br/>

See wise_sample.properties for example.
```
(in wise.properties, if using MySQL):
...
hibernate.dialect=org.hibernate.dialect.MySQL5Dialect <- this used to be org.wise.util.MySQL5MyISAMDialect 
...

(in wise.properties, if using HSQLDB):
...
hibernate.dialect=org.hibernate.dialect.HSQLDialect  <- this used to be org.wise.util.MySQL5MyISAMDialect
...


(in wise.properties, if using MySQL or HSQLDB):
...
c3p0.initialPoolSize=10        <- add this line
...
hibernate.dialect.storage_engine=innodb               <- add this line
...
```

2. Create new achievements table
```
create table achievements (
    id int unsigned not null auto_increment,
    runId bigint null,
    workgroupId bigint null,
    achievementId varchar(64) not null,
    type varchar(32) not null,
    data text not null,
    achievementTime datetime not null,
    primary key (id),
    index runIdIndex (runId),
    index workgroupIdIndex (workgroupId)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

alter table achievements
    add constraint achievements_to_runs_fk
    foreign key (runId)
    references runs (id);
	
alter table achievements
    add constraint achievements_to_workgroups_fk
    foreign key (workgroupId)
    references wiseworkgroups (id);	
```

3. Add projects.modulePath column and insert existing values in modules.moduleUrl into projects.modulePath. 
```
alter table `projects` add column `modulePath` varchar(255) not null after `projecttype`;

update projects p
    inner join modules m
      on p.curnit_fk = m.id
set p.modulePath = m.moduleUrl
where p.id >= 1;
```

(Optional: drop projects.curnit_fk column)
```
alter table `projects` 
drop foreign key `FKC479187A7F08E576`;

alter table `projects` 
drop column `curnit_fk`,
drop index `FKC479187A7F08E576` ;
```

(Optional: drop modules and curnits tables)
```
drop table modules;
drop table curnits;
```

4. Add portal.projectMetadataSettings column and insert default value
```
ALTER TABLE `portal` ADD COLUMN `projectMetadataSettings` TEXT NULL AFTER `settings`;

UPDATE `portal` SET `projectMetadataSettings`='{"fields":[{"name":"Title","key":"title","type":"input"},{"name":"Summary","key":"summary","type":"textarea"},{"name":"Language","key":"language","type":"radio","choices":["English","Chinese (Simplified)","Chinese (Traditional)","Dutch","German","Greek","Hebrew","Japanese","Korean","Portuguese","Spanish","Thai","Turkish"]},{"name":"Subject","key":"subject","type":"radio","choices":["Life Science","Physical Science","Earth Science","General Science","Biology","Chemistry","Physics","Other"]},{"name":"Time Required to Complete Project","key":"time","type":"input"},{"name":"Supported Devices","key":"supportedDevices","type":"checkbox","choices":["PC","Tablet"]}],"i18n":{"lifeScience":{"en":"Life Science","ja":"ライフサイエンス"},"earthScience":{"en":"Earth Science","ja":"地球科学"},"physicalScience":{"en":"Physical Science","ja":"物理科学","es":"ciencia física"}}}' WHERE `id`='1';
```

If you see this error when running the UPDATE portal query above

```
ERROR 1366 (HY000): Incorrect string value: '\xE3\x83\xA9\xE3\x82\xA4...' for column 'projectMetadataSettings' at row 1
```

You may need to run this query

```
ALTER TABLE portal CONVERT TO CHARACTER SET utf8 COLLATE utf8_general_ci;
```

and then try running the UPDATE portal query above again.

5. Merge values in project_metadata columns to projects.metadata field as JSON string
Add metadata column:
```
alter table `projects` add column `metadata` mediumtext null after `owner_fk`;
```

Make sure that you don't have any projects with a null name, or the script will fail.
```
select * from projects where name is null;
# if you see any projects with a null name, set it appropriately.
```

Run the "mergetProjectMetadata" Java method (in AdminUtilsController) to put existing metadata in project_metadata table into the new projects.metadata column as JSON string

```
Log into WISE as admin -> click on MergeProjectMetadata link. This will run the mergetProjectMetadata method and import existing project_metadata values into projects.metadata column.
```

(Optional: drop project_metadata table)
```
drop table project_metadata;
```

6. Rename index names to remove duplicates
```
ALTER TABLE `annotations` 
DROP INDEX `runIdIndex` ,
ADD INDEX `annotationsRunIdIndex` (`runId` ASC);

ALTER TABLE `annotations` 
DROP INDEX `toWorkgroupIdIndex` ,
ADD INDEX `annotationsToWorkgroupIdIndex` (`toWorkgroupId` ASC);

ALTER TABLE `events` 
DROP INDEX `runIdIndex` ,
ADD INDEX `eventsRunIdIndex` (`runId` ASC);

ALTER TABLE `events` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `eventsWorkgroupIdIndex` (`workgroupId` ASC);

ALTER TABLE `ideabasket` 
DROP INDEX `runIdAndWorkgroupIdIndex` ,
ADD INDEX `ideabasketRunIdAndWorkgroupIdIndex` (`runId` ASC, `workgroupId` ASC);

ALTER TABLE `node` 
DROP INDEX `runIdIndex` ,
ADD INDEX `nodeRunIdIndex` (`runId` ASC);

ALTER TABLE `notebookItems` 
DROP INDEX `runIdIndex` ,
ADD INDEX `notebookItemsRunIdIndex` (`runId` ASC);

ALTER TABLE `notebookItems` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `notebookItemsWorkgroupIdIndex` (`workgroupId` ASC);

ALTER TABLE `notification` 
DROP INDEX `runIdIndex` ,
ADD INDEX `notificationRunIdIndex` (`runId` ASC);

ALTER TABLE `notification` 
DROP INDEX `toWorkgroupIdIndex` ,
ADD INDEX `notificationToWorkgroupIdIndex` (`toWorkgroupId` ASC);

ALTER TABLE `notification` 
DROP INDEX `fromWorkgroupIdIndex` ,
ADD INDEX `notificationFromWorkgroupIdIndex` (`fromWorkgroupId` ASC);

ALTER TABLE `runstatus` 
DROP INDEX `runIdIndex` ,
ADD INDEX `runstatusRunIdIndex` (`runId` ASC);

ALTER TABLE `studentAssets` 
DROP INDEX `runIdIndex` ,
ADD INDEX `studentAssetsRunIdIndex` (`runId` ASC);

ALTER TABLE `studentAssets` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `studentAssetsWorkgroupIdIndex` (`workgroupId` ASC);

ALTER TABLE `studentstatus` 
DROP INDEX `runIdIndex` ,
ADD INDEX `studentstatusRunIdIndex` (`runId` ASC);

ALTER TABLE `studentstatus` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `studentstatusWorkgroupIdIndex` (`workgroupId` ASC);

ALTER TABLE `studentWork` 
DROP INDEX `runIdIndex` ,
ADD INDEX `studentWorkRunIdIndex` (`runId` ASC);

ALTER TABLE `studentWork` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `studentWorkWorkgroupIdIndex` (`workgroupId` ASC);

ALTER TABLE `userinfo` 
DROP INDEX `workgroupIdIndex` ,
ADD INDEX `userinfoWorkgroupIdIndex` (`workgroupId` ASC);
```