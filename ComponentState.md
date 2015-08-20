# Summary
ComponentState is a Workgroup's work for a specific Component. A Workgroup can save multiple ComponentStates for the same Component, which are called revisions.

# Schema Definition
    create table componentStates (
        id integer not null auto_increment,
        clientSaveTime datetime not null,
        componentId varchar(30) not null,
        componentType varchar(30) not null,
        isAutoSave bit not null,
        nodeId varchar(30) not null,
        serverSaveTime datetime not null,
        studentData mediumtext not null,
        periodId bigint not null,
        runId bigint not null,
        workgroupId bigint not null,
        primary key (id)
    ) ENGINE=MyISAM DEFAULT CHARSET=utf8;

* id: unique id for this ComponentState
* clientSaveTime: client timestamp when this ComponentState was saved
* componentId: id of the component this ComponentState is for
* componentType: type of the component this ComponentState is for. e.g. "OpenResponse", "Draw"
* isAutoSave: true iff save was not specifically requested by client (e.g. interval save)
* nodeId: id of the node this ComponentState is for
* serverSaveTime: server timestamp when this ComponentState was saved in db
* studentData: string representation of work for this ComponentState
* periodId: id of the period that this ComponentState was created for (id of period of workgroup who created this ComponentState)
* runId: id of the run that this ComponentState was created for (id of run of workgroup who created this ComponentState)
* workgroupId: id of the workgroup that created this ComponentState
