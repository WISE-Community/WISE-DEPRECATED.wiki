# Table of Contents
* [Release Schedule](#release-schedule)<br/>
* [Download](#download)<br/>
* [General Notes](#general-notes)<br/>
* [Major Goals](#major-goals)<br/>
* [Major Changes](#major-changes)<br/>
* [Minor Changes](#minor-changes)<br/>
* [Updating Instructions](#updating-instructions)

# Release Schedule 

5.5.1 Target July 2017<br/>
5.5.2 Target August 2017<br/>
5.6 Target September 2017<br/>

# Download 

[[Downloads are available at wise5.org|http://wise5.org]]

# General Notes 

This release requires Tomcat 8.0.x and and java 7+ to work with WebSockets. WISE@Berkeley is using Tomcat 8.5.x with java 1.8+ (as of June 2017)

[[WISE5 Goals|https://docs.google.com/document/d/1N0Yj3KJH4sKELc9ZgXv6IgFWR3d_A3o9cOEv4xFVags/edit]] and 
[[WISE5 Design Doc and Notes|https://github.com/WISE-Community/WISE/wiki/WISE5-Design-Documentation-and-Notes]] 

# Major Goals
1. Improve AT UI/UX, make it easier for teachers to use
2. Simplify Project Library, add better support for teachers to share projects
3. Simplify Server codebase and remove unused database tables

# Major Changes
## Student VLE 

## Classroom Monitor

## Authoring Tool

## Portal

# Minor Changes
## Student VLE 

## Classroom Monitor/Grading Tool

## Authoring Tool

## Portal

## Misc. 


# Updating Instructions 
(for people upgrading from v5.5)

## 0. Make backups

Backup your database, curriculum directory, and wise.properties, in case something goes wrong, you can revert back.

## 1. Ensure that you are running InnoDB engine, not MyISAM.
We moved from MyISAM tables to InnoDB tables in 5.5. If you see problems as you perform queries below, it may be that your tables are still in MyISAM. To convert a specific table from MyISAM to InnoDB, run this mysql query:
```
alter table TABLE_NAME engine=InnoDB;
```

If you have many tables in MyISAM, you may want to run a single query to convert them all to InnoDB. See this page https://stackoverflow.com/questions/3856435/how-to-convert-all-tables-from-myisam-into-innodb

## 2. Combine Runs + Offerings tables into Runs table ([[Issue #867|https://github.com/WISE-Community/WISE/issues/867]])

Change workgroups.offering_fk to workgroups.run_fk
```
alter table `workgroups` drop foreign key `FKEC8E502553AE0756`;

alter table `workgroups` 
change column `offering_fk` `run_fk` bigint(20) not null,
drop index `FKEC8E502553AE0756`,
add index `workgroupsRunIndex` (`run_fk` ASC);

alter table `workgroups` 
add constraint `workgroupsRunFK`
  foreign key (`run_fk`)
  references `runs` (`id`);
```

Drop foreign key from run.id = offering.id
```
alter table `runs` drop foreign key `FK3597481834F8D3`;
```

Change runs.id to be auto-increment
```
set foreign_key_checks=0;
alter table `runs` change column `id` `id` bigint(20) not null auto_increment;
set foreign_key_checks=1;
```

Drop the offerings table (optional)
```
drop table offerings;
```


## 3. Combine Workgroups + WISEWorkgroups tables into Workgroups table ([[Issue #868|https://github.com/WISE-Community/WISE/issues/868]])

Add isTeacherWorkgroup column to workgroup table and update values from wiseworkgroup.isTeacherWorkgroup to workgroup.isTeacherWorkgroup
```
alter table workgroups add column isTeacherWorkgroup bit(1);
update workgroups w, wiseworkgroups ww set w.isTeacherWorkgroup = ww.is_teacher_workgroup where w.id=ww.id;
```

Add period column to workgroup table and update values from wiseworkgroup.period to workgroup.period
```
alter table workgroups add column period bigint(20) null;
alter table workgroups add index workgroupsPeriodIndex (period ASC);
alter table workgroups add constraint workgroupsPeriodForeignKey foreign key (period) references groups (id);
update workgroups w, wiseworkgroups ww set w.period = ww.period where w.id=ww.id;
```

Change the foreign keys and index from achievements.workgroup column from wiseworkgroup to workgroup
```
alter table achievements drop index workgroupIdIndex;
alter table achievements drop foreign key achievements_to_workgroups_fk;

alter table achievements add index achievementsWorkgroupIdIndex (workgroupId ASC);
alter table achievements add constraint achievementsWorkgroupIdFkConstraint foreign key (workgroupId)
references workgroups (id);
```

Change the foreign keys and index from annotations.fromWorkgroup and annotations.toWorkgroup columns from wiseworkgroup to workgroup
```
alter table annotations add constraint annotationsToWorkgroupIdFkConstraint foreign key (toWorkgroupId) references workgroups (id);
alter table annotations add index annotationsToWorkgroupIdIndex (toWorkgroupId ASC);
alter table annotations add constraint annotationsFromWorkgroupIdFkConstraint foreign key (fromWorkgroupId)
references workgroups (id);
alter table annotations add index annotationsFromWorkgroupIdIndex (fromWorkgroupId ASC);
```

Change the foreign keys and index from notification.fromWorkgroup and notification.toWorkgroup columns from wiseworkgroup to workgroup
```
alter table notification add constraint notificationToWorkgroupIdFkConstraint foreign key (toWorkgroupId)
references workgroups (id);
alter table notification add index notificationToWorkgroupIdIndex (toWorkgroupId ASC);
alter table notification add constraint notificationFromWorkgroupIdFkConstraint foreign key (fromWorkgroupId)
references workgroups (id);
alter table notification add index notificationFromWorkgroupIdIndex (fromWorkgroupId ASC);
```

Add foreign key constraints to events.workgroupId column to point to workgroup table
```
    alter table events
        add constraint eventsWorkgroupIdFkConstraint
        foreign key (workgroupId)
        references workgroups (id);
```

Add foreign key constraints to notebookItems.workgroupId column to point to workgroup table
```
    alter table notebookItems
        add constraint notebookItemsWorkgroupIdFkConstraint
        foreign key (workgroupId)
        references workgroups (id);
```

Add foreign key constraints to studentWork.workgroupId column to point to workgroup table
```
    alter table notebookItems
        add constraint notebookItemsWorkgroupIdFkConstraint
        foreign key (workgroupId)
        references workgroups (id);
```

Drop wiseworkgroups table (optional)
```
drop table wiseworkgroups
```

## 4. Add the runId and workgroupId columns to the Events table
```
ALTER TABLE `wise_database`.`events` 
CHANGE COLUMN `runId` `runId` BIGINT(20) NULL DEFAULT NULL ,
CHANGE COLUMN `workgroupId` `workgroupId` BIGINT(20) NULL DEFAULT NULL ,
ADD COLUMN `projectId` BIGINT(20) NULL DEFAULT NULL AFTER `workgroupId`,
ADD COLUMN `userId` BIGINT(20) NULL DEFAULT NULL AFTER `projectId`;

ALTER TABLE `wise_database`.`events` 
ADD INDEX `eventsProjectIdIndex` (`projectId` ASC),
ADD INDEX `eventsUserIdIndex` (`userId` ASC);
```