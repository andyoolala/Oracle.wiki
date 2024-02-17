## Apply Oracle Patch

### Upgrade OPatch software
1. replace files under $ORACLE_HOME/OPatch/
```
$ cp -r /root/software/Oracle10g_v10205/patch_10205/p6880880_102000_LINUX/ /opt/oracle/source/
$ chown -R oracle:oinstall /opt/oracle/source/
$ rm -rf /opt/oracle/product/10.2.0.db_1/OPatch/*
$ cp -r /opt/oracle/source/p6880880_102000_LINUX/OPatch/* /opt/oracle/product/10.2.0.db_1/OPatch/
```
2. set permissions
```
$ chown -R oracle:oinstall /opt/oracle/product/10.2.0.db_1/OPatch/*
$ chmod u+x /opt/oracle/product/10.2.0.db_1/OPatch/opatch
```
### get command's help

```
$ su - oracle
$ $ORACLE_HOME/OPatch/opatch -help
Invoking OPatch 10.2.0.5.1

Oracle Interim Patch Installer version 10.2.0.5.1
Copyright (c) 2007, Oracle Corporation.  All rights reserved.


Usage: opatch [ -help ] [ -r[eport] ] [ command ]

            command := apply
                       lsinventory
                       napply
                       nrollback
                       rollback
                       query
                       version
                       prereq
                       util

<global_arguments> := -help       Displays the help message for the command.
                       -report     Print the actions without executing.

example:
   'opatch -help'
   'opatch apply -help'
   'opatch lsinventory -help'
   'opatch napply -help'
   'opatch nrollback -help'
   'opatch rollback -help'
   'opatch prereq -help'
   'opatch util -help'

OPatch succeeded.
```


###  Apply patches

```
$ cp -r /root/software/Oracle10g_v10205/patch_10205/p12419392_10205_Linux-x86-64/  /opt/oracle/source/
$ chown -R oracle:oinstall /opt/oracle/source/
$ su - oracle
$ cd /opt/oracle/source/p12419392_10205_Linux-x86-64/12419392
$ $ORACLE_HOME/OPatch/opatch apply
```

### check applied patches
```
$ su - oracle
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

