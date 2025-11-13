_**HOW TO CREATE A MATERILIZED VIEW**_:

_**TERMINAL 1:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Nov 13 22:02:28 2025
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 13 22:03:26 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1543500144 bytes
Fixed Size                  8896880 bytes
Variable Size             956301312 bytes
Database Buffers          570425344 bytes
Redo Buffers                7876608 bytes
Database mounted.
Database opened.
SQL>

_**TERMINAL 2:**_

login as: oracle
    ┌──────────────────────────────────────────────────────────────────────┐
    │                 • MobaXterm Personal Edition v25.3 •                 │
    │               (SSH client, X server and network tools)               │
    │                                                                      │
    │ ⮞ SSH session to oracle@192.168.31.105                               │
    │   • Direct SSH      :  ✓                                             │
    │   • SSH compression :  ✓                                             │
    │   • SSH-browser     :  ✓                                             │
    │   • X11-forwarding  :  ✓  (remote display is forwarded through SSH)  │
    │                                                                      │
    │ ⮞ For more info, ctrl+click on help or visit our website.            │
    └──────────────────────────────────────────────────────────────────────┘

Last login: Thu Nov 13 22:03:06 2025 from anirbanbasak.lan
[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus scott/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Nov 13 22:04:39 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Thu Nov 13 2025 21:26:32 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "SCOTT"
SQL> select * from dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> create view d_dept as select * from dept;

View created.

SQL> set line 200 pages 200
SQL> /
create view d_dept as select * from dept
            *
ERROR at line 1:
ORA-00955: name is already used by an existing object


SQL> select * from tab;

TNAME                                                                                                         TABTYPE CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
DEPT                                                                                                          TABLE
EMP                                                                                                           TABLE
BONUS                                                                                                         TABLE
SALGRADE                                                                                                      TABLE
EMP_V                                                                                                         VIEW
D_DEPT                                                                                                        VIEW

6 rows selected.

SQL> col tname for a20
SQL> col tabtype for a20
SQL> /

TNAME                TABTYPE               CLUSTERID
-------------------- -------------------- ----------
DEPT                 TABLE
EMP                  TABLE
BONUS                TABLE
SALGRADE             TABLE
EMP_V                VIEW
D_DEPT               VIEW

6 rows selected.

SQL> select * from d_dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> create materialized view m_d_dept as select * from dept;

Materialized view created.

SQL> select * from m_d_dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> update dept set loc='JAPAN' where deptno=20;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       JAPAN
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> select * from d_dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       JAPAN
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> select * from m_d_dept;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       DALLAS
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> exec dbms_mview.refresh('M_D_DEPT');

PL/SQL procedure successfully completed.

SQL> SELECT * FROM DEPT;

    DEPTNO DNAME          LOC
---------- -------------- -------------
        10 ACCOUNTING     NEW YORK
        20 RESEARCH       JAPAN
        30 SALES          CHICAGO
        40 OPERATIONS     BOSTON

SQL> select * from emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLEN                          SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> create view e_emp as select * from emp;

View created.

SQL> set line 200 pages 200
SQL> select * from tab;

TNAME                TABTYPE               CLUSTERID
-------------------- -------------------- ----------
DEPT                 TABLE
EMP                  TABLE
BONUS                TABLE
SALGRADE             TABLE
EMP_V                VIEW
D_DEPT               VIEW
M_D_DEPT             TABLE
E_EMP                VIEW

8 rows selected.

SQL> select * from e_emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLEN                          SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> create materialized view m_e_emp as select * from emp;

Materialized view created.

SQL> select * from m_e_emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLEN                          SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> update emp set ename='ALLENEX' where empno=7499;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> select * from e_emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> select * from m_e_emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLEN                          SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> exec dbms_mview.refresh('M_E_EMP');

PL/SQL procedure successfully completed.

SQL> SELECT * FROM M_E_EMP;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.


SQL>  CREATE MATERIALIZED VIEW emp_mv1 BUILD IMMEDIATE REFRESH FORCE ON commit ENABLE QUERY REWRITE AS SELECT
  2  deptno,SUM(sal) AS sal_by_dept FROM emp GROUP BY deptno;

Materialized view created.

SQL> select * from emp_mv1;

    DEPTNO SAL_BY_DEPT
---------- -----------
        30        9400
        10        8750
        20       11075

SQL> CREATE MATERIALIZED VIEW emp_mv2 BUILD IMMEDIATE REFRESH FORCE ON commit ENABLE QUERY REWRITE AS SELECT*
  2  FROM EMP;

Materialized view created.

SQL> select * from emp;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> select * from emp_mv2;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH                          CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.

SQL> update emp_mv2 set ename='SMITH' where empno=7369;
update emp_mv2 set ename='SMITH' where empno=7369
       *
ERROR at line 1:
ORA-01732: data manipulation operation not legal on this view


SQL>  update emp_mv2 set ename='SMITHEX' where empno=7369;
 update emp_mv2 set ename='SMITHEX' where empno=7369
        *
ERROR at line 1:
ORA-01732: data manipulation operation not legal on this view


SQL>  update emp set ename='SMITHZ' where empno=7369;

1 row updated.

SQL> commit;

Commit complete.

SQL> select * from emp_mv2;

     EMPNO ENAME                          JOB              MGR HIREDATE         SAL       COMM     DEPTNO
---------- ------------------------------ --------- ---------- --------- ---------- ---------- ----------
      7369 SMITHZ                         CLERK           7902 17-DEC-80       1000                    20
      7499 ALLENEX                        SALESMAN        7698 20-FEB-81       1600        300         30
      7521 WARD                           SALESMAN        7698 22-FEB-81       1250        500         30
      7566 JONES                          MANAGER         7839 02-APR-81       2975                    20
      7654 MARTIN                         SALESMAN        7698 28-SEP-81       1250       1400         30
      7698 BLAKE                          MANAGER         7839 01-MAY-81       2850                    30
      7782 CLARK                          MANAGER         7839 09-JUN-81       2450                    10
      7788 SCOTT                          ANALYST         7566 19-APR-87       3000                    20
      7839 KING                           PRESIDENT            17-NOV-81       5000                    10
      7844 TURNER                         SALESMAN        7698 08-SEP-81       1500          0         30
      7876 ADAMS                          CLERK           7788 23-MAY-87       1100                    20
      7900 JAMES                          CLERK           7698 03-DEC-81        950                    30
      7902 FORD                           ANALYST         7566 03-DEC-81       3000                    20
      7934 MILLER                         CLERK           7782 23-JAN-82       1300                    10

14 rows selected.



