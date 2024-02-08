### Setup LV & filesystem

```diff
$ fdisk /dev/sdb
$ fdisk -l
Disk /dev/sda: 53.6 GB, 53687091200 bytes
255 heads, 63 sectors/track, 6527 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes

   Device Boot      Start         End      Blocks   Id  System
/dev/sda1   *           1          13      104391   83  Linux
/dev/sda2              14        6524    52299607+  8e  Linux LVM

Disk /dev/sdb: 536.8 GB, 536870912000 bytes
255 heads, 63 sectors/track, 65270 cylinders
Units = cylinders of 16065 * 512 = 8225280 bytes

   Device Boot      Start         End      Blocks   Id  System
/dev/sdb1               1       65270   524281243+  8e  Linux LVM

$ pvcreate /dev/sdb1
 dev_is_mpath: failed to get device for 8:17
  Writing physical volume data to disk "/dev/sdb1"
  Physical volume "/dev/sdb1" successfully created
$ vgcreate dbvg /dev/sdb1
Volume group "dbvg" successfully created
$ lvcreate –L5G -n admin dbvg
$ mkfs.ext3 /dev/dbvg/admin
$ lvcreate –L20G -n arclog dbvg
$ mkfs.ext3 /dev/dbvg/arclog
$ lvcreate –L5G -n oracle dbvg
$ mkfs.ext3 /dev/dbvg/oracle
$ lvcreate –L300G -n oradata dbvg
$ mkfs.ext3 /dev/dbvg/oradata
$ lvcreate –L50G -n backup dbvg
$ mkfs.ext3 /dev/dbvg/backup

```
### directory & mount point

```diff
$ groupadd oinstall
$ useradd -g oinstall oracle
$ mkdir /opt/oracle
$ mkdir /backup
$ vi /etc/fstab
+ /dev/dbvg/backup        /backup                 ext3    defaults        1 0
+ /dev/dbvg/oracle        /opt/oracle             ext3    defaults        1 0
+ /dev/dbvg/oradata       /opt/oracle/oradata     ext3    defaults        1 0
+ /dev/dbvg/arclog        /opt/oracle/arclog      ext3    defaults        1 0
+ /dev/dbvg/admin         /opt/oracle/admin       ext3    defaults        1 0
$ mount -a 
$ cd /opt/oracle/;mkdir admin arclog flash_recovery_area oradata oraInventory product
$ mount -a 
$ chown -R oracle:oinstall /opt/oracle
$ df -h
Filesystem            Size  Used Avail Use% Mounted on
/dev/mapper/rootvg-lv_root
                       33G  5.5G   26G  18% /
/dev/sda1              99M   13M   81M  14% /boot
tmpfs                  16G     0   16G   0% /dev/shm
/dev/mapper/dbvg-backup
                      296G  191M  281G   1% /backup
/dev/mapper/dbvg-oracle
                       50G  180M   47G   1% /opt/oracle
/dev/mapper/dbvg-oradatadf -h
                     1008G  200M  957G   1% /opt/oracle/oradata
/dev/mapper/dbvg-arclog
                       50G  180M   47G   1% /opt/oracle/arclog/topprod
/dev/mapper/dbvg-admin
                      5.0G  139M  4.6G   3% /opt/oracle/admin
$ mkdir /opt/oracle/admin/${ORACLE_SID};cd /opt/oracle/admin/${ORACLE_SID}
$ mkdir adump  bdump  cdump  dpdump  pfile  udump


```


## Setup Oracle 

### prerequisite works

1. install dependency library

```
$ yum install binutils compat-libstdc++-296 elfutils-libelf gcc gcc-c++ glibc glibc-common glibc-devel glibc-headers libaio libgcc libgomp libstdc++ libstdc++-devel make sysstat compat-libstdc++-33 elfutils-libelf-devel elfutils-libelf-devel-static kernel-headers ksh libaio-devel unixODBC unixODBC-devel
```

2. config ulimits

```diff
$ vi /etc/security/limits.conf
+ oracle           soft    nproc           2047
+ oracle           hard    nproc           16384
+ oracle           soft    nofile          1024
+ oracle           hard    nofile          65536

```

3. setup oracle's profile 

```diff
$>su – oracle
$>vi .bash_profile
export PATH

+ ORACLE_HOME=/opt/oracle/product/10.2.0.db_1;export ORACLE_HOME
+ ORACLE_BASE=/opt/oracle;export ORACLE_BASE
+ ORACLE_SID=topprod;export ORACLE_SID
+ NLS_LANG="AMERICAN_AMERICA.AL32UTF8";export NLS_LANG
+ NLS_DATE_FORMAT='RRRR/MM/DD';export NLS_DATE_FORMAT
+ LD_LIBRARY_PATH=$ORACLE_HOME/lib:$LD_LIBARY_PATH;export LD_LIBRARY_PATH
+ PATH=$ORACLE_HOME/bin:$HOME:$PATH;export PATH 

```

### Install Oracle software

1. edit response file

```diff

$ mkdir -p /opt/oracle/source/database;cd /opt/oracle/source/database
$ cp -r /root/software/Oracle10g_v10205/linux_amd64/database/* .
$ chown -R oracle:oinstall /opt/oracle
$ su - oracle
$ cd /opt/oracle/source/database/response
$ cp standard.rsp standard_andy.rsp
$ vi standard_andy.rsp
+ UNIX_GROUP_NAME=oinstall
+ ORACLE_HOME=/opt/oracle/product/10.2.0.db_1
+ ORACLE_HOME_NAME=OraDb10g_home1
+ ORACLE_HOSTNAME=${HOSTNAME}
+ s_nameForDBAGrp=oinstall
+ s_nameForOPERGrp=oinstall
+ s_dbSid=${ORACLE_SID}

```

2. install oracle in silent mode

```diff
$ cd /opt/oracle/source/database
$ vi install/oraparam.ini
+ Linux=redhat-3,redhat-5,SuSE-9,redhat-4,UnitedLinux-1.0,asianux-1,asianux-2
$ ./runInstaller -silent -noconfig -responseFile /opt/oracle/source/database/response/standard_andy.rsp
Installation in progress (Thu Feb 08 16:34:49 CST 2024)
...............................................................  10% Done.
...............................................................  20% Done.
...............................................................  30% Done.
...............................................................  40% Done.
...............................................................  50% Done.
..............................................                   57% Done.
Install successful

Linking in progress (Thu Feb 08 16:35:28 CST 2024)
...                                                              57% Done.
Link successful

Setup in progress (Thu Feb 08 16:36:09 CST 2024)
.........................                                       100% Done.
Setup successful
Starting to execute configuration assistants
The following configuration assistants have not been run. This can happen for following reasons - either root.sh is to be run before config or Oracle Universal Installer was invoked with the -noConfig option.
--------------------------------------
The "/opt/oracle/product/10.2.0.db_1/cfgtoollogs/configToolFailedCommands" script contains all commands that failed, were skipped or were cancelled. This file may be used to run these configuration assistants outside of OUI. Note that you may have to update this script with passwords (if any) before executing the same.
The "/opt/oracle/product/10.2.0.db_1/cfgtoollogs/configToolAllCommands" script contains all commands to be executed by the configuration assistants. This file may be used to run the configuration assistants outside of OUI. Note that you may have to update this script with passwords (if any) before executing the same.

--------------------------------------
WARNING:A new inventory has been created in this session. However, it has not yet been registered as the central inventory of this system.
To register the new inventory please run the script '/opt/oracle/oraInventory/orainstRoot.sh' with root privileges.
If you do not register the inventory, you may not be able to update or patch the products you installed.

The following configuration scripts
/opt/oracle/product/10.2.0.db_1/root.sh
need to be executed as root for configuring the system. If you skip the execution of the configuration tools, the configuration will not be complete and the product wont function properly. In order to get the product to function properly, you will be required to execute the scripts and the configuration tools after exiting the OUI.

The installation of Oracle Database 10g was successful.
Please check '/opt/oracle/oraInventory/logs/silentInstall2024-02-08_04-34-42PM.log' for more details.

$ su - root
$ cd /opt/oracle/oraInventory
$ ./orainstRoot.sh
$ cd /opt/oracle/product/10.2.0.db_1/
$ ./root.sh
Enter the full pathname of the local bin directory: [/usr/local/bin]: /usr/local/.packages/local/bin
```
