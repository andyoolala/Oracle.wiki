## Upgrade Oracle software

### Upgrade to version 10.2.0.5

```diff
$ cp -r /root/software/Oracle10g_v10205/patch_10205/p8202632_10205_Linux /opt/oracle/source/
$ chown -R oracle:oinstall /opt/oracle/source/p8202632_10205_Linux/
$ su - oracle
$ cd /opt/oracle/source/p8202632_10205_Linux/Disk1/response
$ cp patchset.rsp patchset_andyj.rsp
$ vi patchset_andyj.rsp
+ UNIX_GROUP_NAME=oinstall
+ ORACLE_HOME=/opt/oracle/product/10.2.0.db_1
+ ORACLE_HOME_NAME=OraDb10g_home1
+ DECLINE_SECURITY_UPDATES=true
$ cd /opt/oracle/source/p8202632_10205_Linux/Disk1
$ ./runInstaller –silent –responseFile /opt/oracle/source/p8202632_10205_Linux/Disk1/response/patchset_andyj.rsp
# run on gui

$ su - root
$ /opt/oracle/product/10.2.0.db_1/root.sh
Running Oracle 10g root.sh script...

The following environment variables are set as:
    ORACLE_OWNER= oracle
    ORACLE_HOME=  /opt/oracle/product/10.2.0.db_1

Enter the full pathname of the local bin directory: [/usr/local/bin]:
The file "dbhome" already exists in /usr/local/bin.  Overwrite it? (y/n)
[n]: y
   Copying dbhome to /usr/local/bin ...
The file "oraenv" already exists in /usr/local/bin.  Overwrite it? (y/n)
[n]: y
   Copying oraenv to /usr/local/bin ...
The file "coraenv" already exists in /usr/local/bin.  Overwrite it? (y/n)
[n]: y
   Copying coraenv to /usr/local/bin ...

Entries will be added to the /etc/oratab file as needed by
Database Configuration Assistant when a database is created
Finished running generic part of root.sh script.
Now product-specific root actions will be performed.


```


### Apply Oracle Patch


1. Upgrade OPatch software
```
$ cp -r /root/software/Oracle10g_v10205/patch_10205/p6880880_102000_LINUX/ /opt/oracle/source/
$ chown -R oracle:oinstall /opt/oracle/source/
$ rm -rf /opt/oracle/product/10.2.0.db_1/OPatch/*
$ cp -r /opt/oracle/source/p6880880_102000_LINUX/OPatch/* /opt/oracle/product/10.2.0.db_1/OPatch/
$ chown -R oracle:oinstall /opt/oracle/product/10.2.0.db_1/OPatch/*
$ chmod u+x /opt/oracle/product/10.2.0.db_1/OPatch/opatch
```


2. Opatch Apply to current version
```
$ cp -r /root/software/Oracle10g_v10205/patch_10205/p12419392_10205_Linux-x86-64/  /opt/oracle/source/
$ chown -R oracle:oinstall /opt/oracle/source/
$ su - oracle
$ cd /opt/oracle/source/p12419392_10205_Linux-x86-64/12419392
$ $ORACLE_HOME/OPatch/opatch apply
$ $ORACLE_HOME/OPatch/opatch lsinventory -patch
Invoking OPatch 10.2.0.5.1

Oracle Interim Patch Installer version 10.2.0.5.1
Copyright (c) 2010, Oracle Corporation.  All rights reserved.


Oracle Home       : /opt/oracle/product/10.2.0.db_1
Central Inventory : /opt/oracle/oraInventory
   from           : /etc/oraInst.loc
OPatch version    : 10.2.0.5.1
OUI version       : 10.2.0.5.0
OUI location      : /opt/oracle/product/10.2.0.db_1/oui
Log file location : /opt/oracle/product/10.2.0.db_1/cfgtoollogs/opatch/opatch2023-06-28_17-54-05PM.log

Patch history file: /opt/oracle/product/10.2.0.db_1/cfgtoollogs/opatch/opatch_history.txt

Lsinventory Output file location : /opt/oracle/product/10.2.0.db_1/cfgtoollogs/opatch/lsinv/lsinventory2023-06-28_17-54-05PM.txt

--------------------------------------------------------------------------------
Interim patches (1) :

Patch  12419392     : applied on Wed Jun 28 17:53:43 CST 2023
Unique Patch ID:  13794201
   Created on 29 May 2011, 22:29:59 hrs PST8PDT
   Bugs fixed:
     6402302, 10269717, 10327190, 8865718, 10017048, 9024850, 8394351, 8546356
     9360157, 9770451, 9020537, 9772888, 8664189, 10091698, 12551710, 7519406
     10132870, 8771916, 9109487, 10173237, 10068982, 8350262, 11792865
     11724962, 11725006, 9184754, 8544696, 9320130, 7026523, 8277300, 9726739
     8412426, 12419392, 6651220, 9150282, 9659614, 9949948, 10327179, 8882576
     7612454, 9711859, 9714832, 10248542, 9952230, 9469117, 9952270, 8660422
     10324526, 12419258, 9713537, 10010310, 9390484, 9963497, 12551700
     12551701, 10249537, 12551702, 12551703, 8211733, 12551704, 9548269
     12551705, 12551706, 9337325, 12551707, 7602341, 12551708, 9308296
     10157402, 11737047



--------------------------------------------------------------------------------
```
