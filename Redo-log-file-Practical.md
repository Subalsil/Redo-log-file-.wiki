[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? jit
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Sep 28 12:43:27 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1010823200 bytes
Fixed Size		    9142304 bytes
Variable Size		  264241152 bytes
Database Buffers	  734003200 bytes
Redo Buffers		    3436544 bytes
Database mounted.
Database opened.
SQL> set lin 200 pages 200
SQL> col member for a60
SQL> select * from v$logfile;

    GROUP# STATUS  TYPE    MEMBER							IS_	CON_ID
---------- ------- ------- ------------------------------------------------------------ --- ----------
	 4	   ONLINE  /u01/app/oracle/oradata/JIT/redo04.log			NO	     0
	 5	   ONLINE  /u01/app/oracle/oradata/JIT/redo05.log			NO	     0
	 6	   ONLINE  /u01/app/oracle/oradata/JIT/redo06.log			NO	     0

SQL> select * from v$log;

    GROUP#    THREAD#  SEQUENCE#      BYTES  BLOCKSIZE	  MEMBERS ARC STATUS	       FIRST_CHANGE# FIRST_TIM NEXT_CHANGE# NEXT_TIME	  CON_ID
---------- ---------- ---------- ---------- ---------- ---------- --- ---------------- ------------- --------- ------------ --------- ----------
	 4	    1	      27  419430400	   512		1 NO  CURRENT		     2150551 28-SEP-26	 1.8447E+19		       0
	 5	    1	      24  419430400	   512		1 YES INACTIVE		     2150523 28-SEP-26	    2150530 28-SEP-26	       0
	 6	    1	      25  419430400	   512		1 YES INACTIVE		     2150530 28-SEP-26	    2150547 28-SEP-26	       0

SQL> alter system switch logfile;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> SELECT GROUP#, THREAD#, SEQUENCE#, BYTES/1024/1024 AS SIZE_MB,MEMBERS, STATUS
  2  FROM V$LOG
  3  ORDER BY GROUP#;

    GROUP#    THREAD#  SEQUENCE#    SIZE_MB    MEMBERS STATUS
---------- ---------- ---------- ---------- ---------- ----------------
	 4	    1	      30	400	     1 CURRENT
	 5	    1	      28	400	     1 INACTIVE
	 6	    1	      29	400	     1 INACTIVE

SQL> SELECT GROUP#, MEMBER, STATUS FROM V$LOGFILE ORDER BY GROUP#;

    GROUP# MEMBER							STATUS
---------- ------------------------------------------------------------ -------
	 4 /u01/app/oracle/oradata/JIT/redo04.log
	 5 /u01/app/oracle/oradata/JIT/redo05.log
	 6 /u01/app/oracle/oradata/JIT/redo06.log

SQL> ALTER DATABASE ADD LOGFILE GROUP 7 ('/u01/app/oracle/oradata/JIT/redo07.log') SIZE 200M;

Database altered.

SQL> ALTER DATABASE ADD LOGFILE GROUP 8 ('/u01/app/oracle/oradata/JIT/redo08.log') SIZE 200M;

Database altered.

SQL> ALTER DATABASE ADD LOGFILE GROUP 9 ('/u01/app/oracle/oradata/JIT/redo09.log') SIZE 200M;

Database altered.

SQL> SELECT GROUP#, MEMBER, STATUS FROM V$LOGFILE ORDER BY GROUP#;

    GROUP# MEMBER							STATUS
---------- ------------------------------------------------------------ -------
	 4 /u01/app/oracle/oradata/JIT/redo04.log
	 5 /u01/app/oracle/oradata/JIT/redo05.log
	 6 /u01/app/oracle/oradata/JIT/redo06.log
	 7 /u01/app/oracle/oradata/JIT/redo07.log
	 8 /u01/app/oracle/oradata/JIT/redo08.log
	 9 /u01/app/oracle/oradata/JIT/redo09.log

6 rows selected.

SQL> ALTER DATABASE ADD LOGFILE MEMBER '/u01/app/oracle/oradata/JIT/redo09a.log' TO GROUP 9;

Database altered.

SQL> SELECT GROUP#, MEMBER, STATUS FROM V$LOGFILE ORDER BY GROUP#;

    GROUP# MEMBER							STATUS
---------- ------------------------------------------------------------ -------
	 4 /u01/app/oracle/oradata/JIT/redo04.log
	 5 /u01/app/oracle/oradata/JIT/redo05.log
	 6 /u01/app/oracle/oradata/JIT/redo06.log
	 7 /u01/app/oracle/oradata/JIT/redo07.log
	 8 /u01/app/oracle/oradata/JIT/redo08.log
	 9 /u01/app/oracle/oradata/JIT/redo09.log
	 9 /u01/app/oracle/oradata/JIT/redo09a.log			INVALID

7 rows selected.

SQL> alter database drop logfile member '/u01/app/oracle/oradata/JIT/redo09a.log';

Database altered.

SQL> SELECT GROUP#, MEMBER, STATUS FROM V$LOGFILE ORDER BY GROUP#;

    GROUP# MEMBER							STATUS
---------- ------------------------------------------------------------ -------
	 4 /u01/app/oracle/oradata/JIT/redo04.log
	 5 /u01/app/oracle/oradata/JIT/redo05.log
	 6 /u01/app/oracle/oradata/JIT/redo06.log
	 7 /u01/app/oracle/oradata/JIT/redo07.log
	 8 /u01/app/oracle/oradata/JIT/redo08.log
	 9 /u01/app/oracle/oradata/JIT/redo09.log

6 rows selected.

SQL> SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB, STATUS from v$log ORDER BY GROUP#;

    GROUP#    SIZE_MB STATUS
---------- ---------- ----------------
	 4	  400 CURRENT
	 5	  400 INACTIVE
	 6	  400 INACTIVE
	 7	  200 UNUSED
	 8	  200 UNUSED
	 9	  200 UNUSED

6 rows selected.

SQL> alter database drop logfile group 5;

Database altered.

SQL> alter database drop logfile group 6;

Database altered.

SQL> SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB, STATUS from v$log ORDER BY GROUP#;

    GROUP#    SIZE_MB STATUS
---------- ---------- ----------------
	 4	  400 CURRENT
	 7	  200 UNUSED
	 8	  200 UNUSED
	 9	  200 UNUSED

SQL> alter system switch logfile;

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> /

System altered.

SQL> SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB, STATUS from v$log ORDER BY GROUP#;

    GROUP#    SIZE_MB STATUS
---------- ---------- ----------------
	 4	  400 CURRENT
	 7	  200 INACTIVE
	 8	  200 INACTIVE
	 9	  200 INACTIVE

SQL> alter system switch logfile;

System altered.

SQL> SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB, STATUS from v$log ORDER BY GROUP#;

    GROUP#    SIZE_MB STATUS
---------- ---------- ----------------
	 4	  400 INACTIVE
	 7	  200 CURRENT
	 8	  200 INACTIVE
	 9	  200 INACTIVE

SQL> alter database drop logfile group 4;

Database altered.

SQL> SELECT GROUP#, BYTES/1024/1024 AS SIZE_MB, STATUS from v$log ORDER BY GROUP#;

    GROUP#    SIZE_MB STATUS
---------- ---------- ----------------
	 7	  200 CURRENT
	 8	  200 INACTIVE
	 9	  200 INACTIVE

SQL> SELECT GROUP#, SEQUENCE#,BYTES/1024/1024 AS SIZE_MB,MEMBERS, STATUS FROM V$LOG ORDER BY GROUP#;

    GROUP#  SEQUENCE#	 SIZE_MB    MEMBERS STATUS
---------- ---------- ---------- ---------- ----------------
	 7	   35	     200	  1 CURRENT
	 8	   32	     200	  1 INACTIVE
	 9	   33	     200	  1 INACTIVE

SQL>   
