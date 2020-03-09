## News

### March 9th, 2020 - Version 3.0.0

* JDK 11
* the latest JDBC drivers

### April 29th, 2018 - Version 2.7.2

Standalone SQLMEP/SQLMOP

* http://sql-processor.eu/sqlmeta.jar
* http://sql-processor.eu/sqlmodel.jar

Resolved issues

* Oracle 12
* PostgeSQL 10

### October 2nd, 2017 - Version 2.7.1

Standalone SQLMEP/SQLMOP

* http://sql-processor.eu/sqlmeta.jar
* http://sql-processor.eu/sqlmodel.jar

Resolved issues

* generated DAO API fixed  

### May 7th, 2017 - Version 2.7.0

Based on Xtext SDK 2.10 and Neon. Build system is again based on Maven and Tycho.

Standalone SQLMEP/SQLMOP

* http://sql-processor.eu/sqlmeta.jar
* http://sql-processor.eu/sqlmodel.jar

SQLMEP/SQLMOP for IDE (dropins)

* http://sql-processor.eu/plugins/org.sqlproc.meta-2.7.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.meta.ui-2.7.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.model-2.7.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.model.ui-2.7.0.jar

As a default the java.time.* attributes are generated instead of java.sql.* ones.
**All setters _setXYZ have been replaced with withXYZ ones.**

### September 26th, 2016 - Version 2.6.0 SNAP

Based on Xtext SDK 2.10 and Neon. Build system is again based on Maven and Tycho.

Standalone SQLMEP/SQLMOP

* http://sql-processor.eu/sqlmeta.jar
* http://sql-processor.eu/sqlmodel.jar

SQLMEP/SQLMOP for IDE (dropins)

* http://sql-processor.eu/plugins/org.sqlproc.meta_2.6.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.meta.ui_2.6.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.model_2.6.0.jar
* http://sql-processor.eu/plugins/org.sqlproc.model.ui_2.6.0.jar

**The next control directives have been changed: `pojo` to `is-pojo`, `table` to `is-table`, `procedure` to `is-procedure`, `function` to `is-function`.**

### September 16th, 2016 - Version 2.6.0 SNAP

Based on Xtext SDK 2.10 SNAP and upcoming Neon. Build system is again based on Maven and Tycho.

Standalone SQLMEP/SQLMOP

* http://sql-processor.eu/sqlmeta.jar
* http://sql-processor.eu/sqlmodel.jar

SQLMEP/SQLMOP for IDE (dropins)

* http://sql-processor.eu/plugins/org.sqlproc.meta-2.6.0-SNAPSHOT.jar
* http://sql-processor.eu/plugins/org.sqlproc.meta.ui-2.6.0-SNAPSHOT.jar
* http://sql-processor.eu/plugins/org.sqlproc.model-2.6.0-SNAPSHOT.jar
* http://sql-processor.eu/plugins/org.sqlproc.model.ui-2.6.0-SNAPSHOT.jar

### February 20th, 2016 - Version 2.5.1 SNAP

The prepared SQLEP plugins - SQLMEP and SQLMOP 2.5.1 support H2 database. For the sample please see https://github.com/hudec/sql-processor/tree/master/simple-samples/simple-h2.

### February 12th, 2016 - Version 2.5.0

The new SQLEP plugins - SQLMEP and SQLMOP 2.5.0 are ready and released. In this release the new method **getProcessingId** has been added to generated POJOs.

This realease is aligned with the SQLMP 3.1.5. For more info please see [SQLP 3.1.5 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-3.1.5-Tutorial).

### August 26th, 2015 - Version 2.4.2
The new SQLEP plugins - SQLMEP and SQLMOP 2.3.7 are ready and released. In this release there's a completely new way the indexes in POJO are generated. Also the indexes and constraints are now ordered. More info can be found in the upcoming [SQLEP 2.4.2 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.4.2-Tutorial). This release is aligned with SQLP 3.1.0.

### August 17th, 2015 - Version 2.3.7

The new SQLEP plugins - SQLMEP and SQLMOP 2.3.7 are ready and released. In this release just a couple of minor fixes are provided. For more info please see issues related to this release. 

### May 21th, 2015 - Version 2.3.0

The new SQLEP plugins - SQLMEP and SQLMOP 2.3.0 are ready and released. This release is aligned with the new SQLP 2.6.2 plugins. There are several enhancements in this version. More info can be found in the upcoming [SQLEP 2.3.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.3.0-Tutorial).

### May 3rd, 2015 - Version 2.2.0

The new SQLEP plugins - SQLMEP and SQLMOP 2.2.0 are ready and released. This release is aligned with the new SQLP 2.6.0 plugins. There's also one new control directive `metagen-sqltype-meta-type`. More info can be found in the upcoming [SQLEP 2.2.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.2.0-Tutorial).

### April 9th, 2015 - Version 2.1.2

The new SQLEP plugins - SQLMEP and SQLMOP 2.1.2 are ready and released. In this release just a couple of minor fixes are provided. For more info please see issues related to this release. 

### April 6th, 2015 - Version 2.1.1

The new SQLEP plugins - SQLMEP and SQLMOP 2.1.1 are ready and released. More info can be found in the upcoming [SQLEP 2.1.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.1.0-Tutorial).  

**Also SQLP 2.5.3 is ready and aligned with these new plugins.**

Download resources can be found on the [SQLEP home page](https://github.com/hudec/sql-processor-eclipse/wiki).

### March 4th, 2015 - Version 2.1.0 SNAP

The new SQLEP 2.1.0 Snapshot is ready. In this release just a couple of minor fixes are provided. For more info please see issues related to this release. 

**The new SQLEP plugins - SQLMEP and SQLMOP 2.1.0 Snaphost are ready.** More info can be found in the upcoming [SQLEP 2.1.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.1.0-Tutorial).  

Download resources can be found on the [SQLEP home page](https://github.com/hudec/sql-processor-eclipse/wiki).

### February 4th, 2015 - Version 2.0.0

The new experimental SQLEP 2.0.0 is ready and released. In this version the Xtend grammar has been completely rewritten (one of more steps to model APP). More info can be found in the upcoming [SQLEP 2.0.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-2.0.0-Tutorial).  

**This is the last SQLEP release. The new followers projects are**
* SQLMOP - SQL Processor Model Plugin, devoted to POJO, DAO and APP 
* SQLMEP - SQL Processor META Plugin, devoted to META SQL

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-2.0.0.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-2.0.0.jar]]

### January 15th, 2015 - Version 1.9.4

The new SQLEP 1.9.4 is ready and released. In this version there's a new control directive - `pojogen-enum-for-check-constraints`. More info can be found in the upcoming [SQLP 2.4.0 and SQLEP 1.9.4 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.4.0-and-SQLEP-1.9.4-Tutorial).  

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.9.4.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.9.4.jar]]

### September 14th, 2014 - Version 1.9.3

The SQLP version 1.9.3 is available. In this release just a couple of minor fixes is provided. For more info please see issues related to this release. 

### August 16th, 2014 - Version 1.9.2

The SQLEP 1.9.2 is ready and released. In this release the build system is dual, based on
* [Buckminster](http://www.eclipse.org/buckminster/)
* [Tycho](http://www.eclipse.org/tycho/)

**The completely new feature is the standalone SQLEP**. It it devoted to developers, which don't use STS.
It can be downloaded from [[http://sql-processor.eu/sqlep.jar]]. More info can be found at [SQLEP Standalone generator](https://github.com/hudec/sql-processor/wiki/SQLEP-standalone-generator).

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.9.2.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.9.2.jar]]


### August 11th, 2014 - Version 1.9.1

Due to the bug in the STS 3.5.1 regarding Maven projects the STS 1.9.0 won't be released. So the SQLEP 1.9.1 based on STS 3.6.0 is ready and released. More info can be found at [IDE Setup and Coding Standards](https://github.com/hudec/sql-processor/wiki/IDE-Setup-and-Coding-Standards).

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.9.1.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.9.1.jar]]

### June 6th, 2014 - Version 1.9.0 Snapshot

The new experimental SQLEP 1.9.0 is ready and released. This version is the first step to the final version 2.0.0. The Java code has been moved do Xtend. The build system has been moved to Buckminster.

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.9.0-SNAPSHOT.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.9.0-SNAPSHOT.jar]]

### May 30th, 2014 - Version 1.8.1

The SQLEP 1.8.1 is ready and released. Some bugs fixes are provided. For more info please see issues related to this release.

The SQLEP can be downloaded from P2 repository or directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.8.1.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.8.1.jar]]


### May 20th, 2014 - Version 1.8.0

The SQLEP 1.8.0 is ready and released. **For this release the new STS 3.5.0 and Java 7 are required.** (More info can be found at [IDE Setup and Coding Standards](https://github.com/hudec/sql-processor/wiki/IDE-Setup-and-Coding-Standards).

This version is devoted to SQLP 2.3.0. The main new feature is ID generators support.

More info can be found in the [SQLP 2.3.0 and SQLEP 1.8.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.3.0-and-SQLEP-1.8.0-Tutorial).  

As obvious SQLEP can be taken from M2 repository or it can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.8.0.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.8.0.jar]]

### May 10th, 2014 - Version 1.8.0 Snapshot updated

The main goals are

* database MSSQL reverse engineering is fully supported
* a new simple sample based on MSSQL can be found at [simple-mssql](https://github.com/hudec/sql-processor/tree/master/simple-samples/simple-mssql)
* ID generators can be generated instead of sequences or identities

More info can be found in the upcoming [SQLP 2.3.0 and SQLEP 1.8.0 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.3.0-and-SQLEP-1.8.0-Tutorial).  

### April 21th, 2014 - Version 1.8.0 Snapshot

The SQLEP 1.8.0 Snapshot is ready and released. **For this release the new STS 3.5.0 and Java 7 are required.** For more info please see [IDE Setup and Coding Standards](https://github.com/hudec/sql-processor/wiki/IDE Setup and Coding Standards)

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.8.0-SNAPSHOT.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.8.0-SNAPSHOT.jar]]

### April 19th, 2014 - Version 1.7.9

The SQLEP 1.7.9 is ready and released. Some bugs fixes are provided. For more info please see issues related to this release. **This is the last release for STS 3.2.0.** Only the minor bugs were fixed in this release.

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.9.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.9.jar]]

### January 15th, 2014 - Version 1.7.9 Snapshot

The SQLEP 1.7.9 Snapshot is ready and released. Some bugs fixes are provided.

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.9-SNAPSHOT.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.9-SNAPSHOT.jar]]

### December 27th, 2013
The tutorial [SQLP 2.2.6 and SQLEP 1.7.8 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.6-and-SQLEP-1.7.8-Tutorial) is ready.

### December 10th, 2013 - Version 1.7.8

The SQLEP 1.7.8 is ready and released. Some bugs fixes are provided.  More details can be found in the upcoming [SQLP 2.2.6 and SQLEP 1.7.8 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.6-and-SQLEP-1.7.8-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.8.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.8.jar]]


### November 30th, 2013 - Version 1.7.7

The SQLEP 1.7.7 is ready and released. Some bugs fixes are provided.  More details can be found in the upcoming [SQLEP 1.7.7 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.7-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.7.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.7.jar]]

### November 12th, 2013 - Version 1.7.6

The SQLEP 1.7.6 is ready and released. Some bugs fixes are provided.  More details can be found in the upcoming [SQLEP 1.7.6 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.6-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.6.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.6.jar]]

### November 3rd, 2013 - Version 1.7.5

The SQLEP 1.7.5 is ready and released. More details can be found in the upcoming [SQLEP 1.7.5 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.5-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.5.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.5.jar]]

### October 20th, 2013 - Version 1.7.4

The SQLEP 1.7.4 is ready and released. Some bugs fixes related to the Informix db are provided. Also new control directives, DAO and POJO grammar enhancement are provided. More details can be found in the upcoming [SQLEP 1.7.4 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.4-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.4.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.4.jar]]

### August 25th, 2013

The new tutorial [SQLEP 1.7.3 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.3-Tutorial) is ready.

### August 13th, 2013 - Version 1.7.3

The SQLEP version 1.7.3 is ready and released. More details can be found in the upcoming [SQLEP 1.7.3 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLEP-1.7.3-Tutorial).

 The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.3.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.3.jar]]

or from P2 repository.

### July 13th, 2013 - Version 1.7.2

The SQLEP version 1.7.2 is ready and released. In this release just a couple of minor fixes is provided. For more info please see issues related to this release.

### June 28th, 2013 - Version 1.7.2 Snapshot

The SQLEP 1.7.2 snapshot is ready. The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.2-SNAPSHOT.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.2-SNAPSHOT.jar]]

### June 24th, 2013 - Version 1.7.1

The SQLEP version 1.7.1 is ready and released. More details can be found in the upcoming [SQLP 2.2.2 and SQLEP 1.7.1 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.2-and-SQLEP-1.7.1-Tutorial).

### June 10th, 2013 - Version 1.7.1 Snapshot

The SQLEP 1.7.1 snapshot is ready. The SQLEP can be downloaded directly from

* [[http://sql-processor.eu/plugins/org.sqlproc.dsl-1.7.1-SNAPSHOT.jar]]
* [[http://sql-processor.eu/plugins/org.sqlproc.dsl.ui-1.7.1-SNAPSHOT.jar]]

More details can be found in the upcoming [SQLP 2.2.2 and SQLEP 1.7.1 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.2-and-SQLEP-1.7.1-Tutorial).

### June 3rd, 2013

The new tutorial [SQLP 2.2.1 and SQLEP 1.7 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.1-and-SQLEP-1.7-Tutorial) is ready.

### May 31th, 2013 - Version 1.7.0

The SQLEP version 1.7.0 is ready and released. More details can be found in the upcoming [SQLP 2.2.1 and SQLEP 1.7 Tutorial](https://github.com/hudec/sql-processor/wiki/SQLP-2.2.1-and-SQLEP-1.7-Tutorial).

### May 14th, 2013

The new tutorial [SQLP 2.2.0 and SQLEP 1.6 Tutorial](https://github.com/hudec/sql-processor/wiki/Sqlp-2.2.0-and-sqlep-1.6-tutorial) is ready.

### May 10th, 2013 - Version 1.6.0

The SQLEP version 1.6.0 is ready and released. The main goals are

* extended POJO grammar for enums
* generate enums from database column constrains. It can be seen at [[https://github.com/hudec/sql-processor/blob/master/simple-samples/simple-hsqldb/src/main/resources/pojo.qry]]
* extended POJO grammar for annotations (an experimental feature). It can be seen at [[https://github.com/hudec/sql-processor/blob/master/sql-samples/catalog-jpa/business/src/main/resources/pojo.qry]] 

More details can be found in the upcoming [SQLP 2.2.0 and SQLEP 1.6 Tutorial](https://github.com/hudec/sql-processor/wiki/Sqlp-2.2.0-and-sqlep-1.6-tutorial).

### April 13th, 2013

The new tutorial [SQLP 2.1.1 and SQLEP 1.5 Tutorial](https://github.com/hudec/sql-processor/wiki/Sqlp-2.1.1-and-sqlep-1.5-tutorial) is ready.

### April 10th, 2013

The SQLP and SQLEP code and sites have been split 
* SQLP [[https://github.com/hudec/sql-processor]]
* SQLEP [[https://github.com/hudec/sql-processor-eclipse]]

### April 9th, 2013 - Version 1.5.0

The SQLEP version 1.5.0 is ready and released. The main goals are

* the pojogen generates POJOs based on DB procedures and functions
* the metagen generates META SQL statements based on DB procedures and functions
* the daogen generates DAOs based on DB procedures and functions
* supported databases: Oracle, HSQLDB, MySQL, PostgreSQL, Informix, DB2
* Archetypes updated, JDBC and Spring stack
* Simple samples updated for all supported databases

More details can be found in the upcoming [SQLP 2.1.1 and SQLEP 1.5 Tutorial](https://github.com/hudec/sql-processor/wiki/Sqlp-2.1.1-and-sqlep-1.5-tutorial).

### The older news can be found at [Older News](https://github.com/hudec/sql-processor/wiki#news)
 