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

## 1. Combine Runs + Offerings tables into Runs table ([[Issue #867|https://github.com/WISE-Community/WISE/issues/867]])

Change workgroups.offering_fk to workgroups.run_fk
```
alter table `workgroups` drop foreign key `FKEC8E502553AE0756`;

alter table `workgroups` 
change column `offering_fk` `run_fk` bigint(20) not null,
drop index `FKEC8E502553AE0756`,
add index `workgroupsRunIndex` (`run_fk` ASC);

alter table `workgroups` 
add constraint `workgroupsRunIdConstraint`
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
