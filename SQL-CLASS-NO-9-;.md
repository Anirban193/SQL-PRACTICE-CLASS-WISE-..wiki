CREATION OF TABLES IN ORACLE SQL ;

SQL> select employee_id,first_name,last_name,salary,department_id from employees where(department_id,
  2  salary) in (select department_id,max(salary) from employees group by department_id);

SQL> col EMPLOYEE_ID for 99999
SQL> col FIRST_NAME for a15
SQL> col  LAST_NAME for a15
SQL> col salary for 99999
SQL> col DEPARTMENT_ID for 99999
SQL> set line 150 pages 150
SQL> /

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY DEPARTMENT_ID
----------- --------------- --------------- ------ -------------
	121 Adam	    Fripp	      8200	      50
	203 Susan	    Mavris	      6500	      40
	205 Shelley	    Higgins	     12008	     110
	100 Steven	    King	     24000	      90
	114 Den 	    Raphaely	     11000	      30
	204 Hermann	    Baer	     10000	      70
	200 Jennifer	    Whalen	      4400	      10
	201 Michael	    Hartstein	     13000	      20
	103 Alexander	    Hunold	      9000	      60
	108 Nancy	    Greenberg	     12008	     100
	145 John	    Russell	     14000	      80

11 rows selected.

SQL> 

SQL> select employee_id as empno,first_name,last_name,concat(Rpad(first_name,length(first_name)+1),
  2  last_name) "Full Name",salary,department_id from employees,(select department_id deptno,max(salary)
  3  sal from employees group by department_id) where department_id=deptno and salary=sal;

SQL> col empno for 99999
SQL> col "Full Name" for a20
SQL> col first_name for a15
SQL> col last_name for a15
SQL> col salary for 99999
SQL> col department_id for 99999
SQL> set line 200 pages 200
SQL> /

 EMPNO FIRST_NAME      LAST_NAME       Full Name	    SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ------ -------------
   100 Steven	       King	       Steven King	     24000	      90
   103 Alexander       Hunold	       Alexander Hunold       9000	      60
   108 Nancy	       Greenberg       Nancy Greenberg	     12008	     100
   114 Den	       Raphaely        Den Raphaely	     11000	      30
   121 Adam	       Fripp	       Adam Fripp	      8200	      50
   145 John	       Russell	       John Russell	     14000	      80
   200 Jennifer        Whalen	       Jennifer Whalen	      4400	      10
   201 Michael	       Hartstein       Michael Hartstein     13000	      20
   203 Susan	       Mavris	       Susan Mavris	      6500	      40
   204 Hermann	       Baer	       Hermann Baer	     10000	      70
   205 Shelley	       Higgins	       Shelley Higgins	     12008	     110

11 rows selected.

SQL> 
SQL> select * from babai;

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60
     4	    12000 Rakesh	  Sangvi		     52
     5	    16000 Tapan 	  Dey			     54
     6	    12500 Sanjay	  Mukherjee		     58

SQL> insert into babai values(2,14000,'Raj','Dutta',59);

1 row created.

SQL> select * from babai;

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60
     4	    12000 Rakesh	  Sangvi		     52
     5	    16000 Tapan 	  Dey			     54
     6	    12500 Sanjay	  Mukherjee		     58
     2	    14000 Raj		  Dutta 		     59

6 rows selected.

SQL> alter table babai rename column empno to empid;

Table altered.

SQL> select * from babai;

     EMPID	  SAL FIRST_NAME      LAST_NAME       DEPARTMENT_NO
---------- ---------- --------------- --------------- -------------
	 2	10000 Raj	      Das			 50
	 3	15000 Amit	      Roy			 60
	 4	12000 Rakesh	      Sangvi			 52
	 5	16000 Tapan	      Dey			 54
	 6	12500 Sanjay	      Mukherjee 		 58
	 2	14000 Raj	      Dutta			 59

6 rows selected.

SQL> delete from babai;

6 rows deleted.

SQL> select * from babai;

no rows selected

SQL> SQL> alter table babai add commission_pct number(5);

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPID													    NUMBER(5)
 SAL													    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(25)
 DEPARTMENT_NO												    NUMBER(4)
 COMMISSION_PCT 											    NUMBER(5)

SQL> drop table babai;

Table dropped.

SQL> desc babai
ERROR:
ORA-04043: object babai does not exist


SQL> select * from babai;
select * from babai
              *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> desc emp         
ERROR:
ORA-04043: object emp does not exist


SQL> create table emp
  2  (
  3  empid number(4),
  4  ename varchar2(30) not null,
  5  salary number(8,2),
  6  hire_date date,
  7  deptno number(4)
  8  constar
  9  
SQL> create table emp
  2  (
  3  empid number(4),
  4   ename varchar2(30) not null,
  5  salary number(8,2),
  6  hire_date date,
  7  deptno number(4),
  8  constraint emp_prim primary key(empid)
  9  ); 

Table created.

SQL> desc emp
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPID													   NOT NULL NUMBER(4)
 ENAME													   NOT NULL VARCHAR2(30)
 SALARY 												    NUMBER(8,2)
 HIRE_DATE												    DATE
 DEPTNO 												    NUMBER(4)

SQL> col name for a15
SQL> col null for a15
SQL> col type for a15
SQL> set line 200 pages 200
SQL> desc emp
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPID													   NOT NULL NUMBER(4)
 ENAME													   NOT NULL VARCHAR2(30)
 SALARY 												    NUMBER(8,2)
 HIRE_DATE												    DATE
 DEPTNO 												    NUMBER(4)

SQL> select EMPID,ENAME,SALARY,HIRE_DATE,DEPTNO from emp;

no rows selected

SQL> insert into emp(empid,ename,salary,hire_date,deptno) values (1,'Sam',5000,to_date('12-05-2024',
  2  'dd-mm-yyyy'),50);

1 row created.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50

SQL> insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
  2  'dd-mm-yyyy'),&eptno);
Enter value for no: 2
Enter value for name: Raj
Enter value for salary: 5500
Enter value for date: 14-6-2024
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (2,'Raj',5500,to_date('14-6-2024',
Enter value for eptno: 52
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),52)

1 row created.

SQL> /     
Enter value for no: 3
Enter value for name: Ashoke
Enter value for salary: 6000
Enter value for date: 15-7-2023
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (3,'Ashoke',6000,to_date('15-7-2023',
Enter value for eptno: 54
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),54)

1 row created.

SQL> /
Enter value for no: 4
Enter value for name: Steven
Enter value for salary: 4500
Enter value for date: 24-11-2025
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (4,'Steven',4500,to_date('24-11-2025',
Enter value for eptno: 58
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),58)

1 row created.

SQL> /
Enter value for no: 5
Enter value for name: Raj
Enter value for salary: 5200
Enter value for date: 13-6-2024
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (5,'Raj',5200,to_date('13-6-2024',
Enter value for eptno: 55
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),55)

1 row created.

SQL> /
Enter value for no: 6
Enter value for name: Sumit
Enter value for salary: 6500
Enter value for date: 15-9-2023
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (6,'Sumit',6500,to_date('15-9-2023',
Enter value for eptno: 56
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),56)

1 row created.

SQL> /
Enter value for no: 7
Enter value for name: Gautam
Enter value for salary: 420
Enter value for date: 24-05-2025
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (7,'Gautam',420,to_date('24-05-2025',
Enter value for eptno: 60
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),60)

1 row created.

SQL> /
Enter value for no: 8
Enter value for name: Christopher
Enter value for salary: 6200
Enter value for date: 24-11-2024
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (8,'Christopher',6200,to_date('24-11-2024',
Enter value for eptno: 62
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),62)

1 row created.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			     420 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62

8 rows selected.

SQL> insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
  2  'dd-mm-yyyy'),&eptno);
Enter value for no: 9
Enter value for name: Soumyo
Enter value for salary: 5500
Enter value for date: 10-06-2023
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (9,'Soumyo',5500,to_date('10-06-2023',
Enter value for eptno: 62
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),62)

1 row created.

SQL> commit; 

Commit complete.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			     420 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62
	 9 Soumyo			    5500 10-JUN-23	   62

9 rows selected.

SQL> commit;

Commit complete.

TERMINAL 2

[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus hr/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Tue Sep 30 11:55:35 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Tue Sep 30 2025 09:41:39 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select * from emp;

no rows selected

SQL> desc emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPID					   NOT NULL NUMBER(4)
 ENAME					   NOT NULL VARCHAR2(30)
 SALARY 					    NUMBER(8,2)
 HIRE_DATE					    DATE
 DEPTNO 					    NUMBER(4)

SQL> select * from emp;

     EMPID ENAME			      SALARY HIRE_DATE	   DEPTNO
---------- ------------------------------ ---------- --------- ----------
	 1 Sam					5000 12-MAY-24	       50
	 2 Raj					5500 14-JUN-24	       52
	 3 Ashoke				6000 15-JUL-23	       54
	 4 Steven				4500 24-NOV-25	       58
	 5 Raj					5200 13-JUN-24	       55
	 6 Sumit				6500 15-SEP-23	       56
	 7 Gautam				 420 24-MAY-25	       60
	 8 Christopher				6200 24-NOV-24	       62
	 9 Soumyo				5500 10-JUN-23	       62

9 rows selected.

UNTIL AND UNLESS WE FIRE COMMIT STATEMENT TO SAVE ANY RECORDS CREATED IN ANY TABLE IN ONE TERMINAL WE WONT BE ABLE TO VIEW IT IN ANY OTHER TERMINAL.

SQL> insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
  2  'dd-mm-yyyy'),&eptno);
Enter value for no: 9
Enter value for name: Soumyo
Enter value for salary: 5500
Enter value for date: 10-06-2023
old   1: insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
new   1: insert into emp(empid,ename,salary,hire_date,deptno) values (9,'Soumyo',5500,to_date('10-06-2023',
Enter value for eptno: 62
old   2: 'dd-mm-yyyy'),&eptno)
new   2: 'dd-mm-yyyy'),62)

1 row created.

SQL> commit; 

Commit complete.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			     420 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62
	 9 Soumyo			    5500 10-JUN-23	   62

9 rows selected.

SQL> commit;

Commit complete.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			    4200 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62
	 9 Soumyo			    5500 10-JUN-23	   62
	10 DeborshirBaap		    2500 20-APR-24	   64
	11 Sujit			    5800 21-FEB-23	   54

11 rows selected.

NOW VIEWING IT ON TERMINAL 1

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			    4200 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62
	 9 Soumyo			    5500 10-JUN-23	   62
	10 DeborshirBaap		    2500 20-APR-24	   64
	11 Sujit			    5800 21-FEB-23	   54

11 rows selected.

SQL> 

SQL> commit;

Commit complete.

SQL> delete from emp;

11 rows deleted.

SQL> rollback;

Rollback complete.

SQL> select * from emp;

     EMPID ENAME			  SALARY HIRE_DATE     DEPTNO
---------- ------------------------------ ------ --------- ----------
	 1 Sam				    5000 12-MAY-24	   50
	 2 Raj				    5500 14-JUN-24	   52
	 3 Ashoke			    6000 15-JUL-23	   54
	 4 Steven			    4500 24-NOV-25	   58
	 5 Raj				    5200 13-JUN-24	   55
	 6 Sumit			    6500 15-SEP-23	   56
	 7 Gautam			    4200 24-MAY-25	   60
	 8 Christopher			    6200 24-NOV-24	   62
	 9 Soumyo			    5500 10-JUN-23	   62
	10 DeborshirBaap		    2500 20-APR-24	   64
	11 Sujit			    5800 21-FEB-23	   54

11 rows selected.

ON TERMINAL 2;

SQL> commit;

Commit complete.

SQL> delete from emp;

11 rows deleted.

SQL> rollback;

Rollback complete.

SQL> select * from emp;

     EMPID ENAME			      SALARY HIRE_DATE	   DEPTNO
---------- ------------------------------ ---------- --------- ----------
	 1 Sam					5000 12-MAY-24	       50
	 2 Raj					5500 14-JUN-24	       52
	 3 Ashoke				6000 15-JUL-23	       54
	 4 Steven				4500 24-NOV-25	       58
	 5 Raj					5200 13-JUN-24	       55
	 6 Sumit				6500 15-SEP-23	       56
	 7 Gautam				4200 24-MAY-25	       60
	 8 Christopher				6200 24-NOV-24	       62
	 9 Soumyo				5500 10-JUN-23	       62
	10 DeborshirBaap			2500 20-APR-24	       64
	11 Sujit				5800 21-FEB-23	       54

11 rows selected.

**SQL> CREATING RELATION BETWEEN TABLE EMP AND TABLE DEPT BY ASSIGNING OF FOREIGN KEY CONSTRAINT**

SQL> desc dept
ERROR:
ORA-04043: object dept does not exist


SQL> create table dept
  2  (
  3  deptno number(4),
  4  deptname varchar2(20) not null,
  5  location_id number(6),
  6  manager_id number(4)
  7  );

Table created.

SQL> desc dept  
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 DEPTNO 												    NUMBER(4)
 DEPTNAME												   NOT NULL VARCHAR2(20)
 LOCATION_ID												    NUMBER(6)
 MANAGER_ID												    NUMBER(4)

SQL> alter table dept modify location_id varchar2(10);

Table altered.

SQL> desc dept
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 DEPTNO 												    NUMBER(4)
 DEPTNAME												   NOT NULL VARCHAR2(20)
 LOCATION_ID												    VARCHAR2(10)
 MANAGER_ID												    NUMBER(4)

SQL> insert into dept values(&eptno,'&deptname','&location_id',&manager_id);
Enter value for eptno: 45
Enter value for deptname: Sales
Enter value for location_id: Kolkata
Enter value for manager_id: 756
old   1: insert into dept values(&eptno,'&deptname','&location_id',&manager_id)
new   1: insert into dept values(45,'Sales','Kolkata',756)

1 row created.

SQL> /
Enter value for eptno: 48
Enter value for deptname: Marketing
Enter value for location_id: Mumbai
Enter value for manager_id: 766
old   1: insert into dept values(&eptno,'&deptname','&location_id',&manager_id)
new   1: insert into dept values(48,'Marketing','Mumbai',766)

1 row created.

SQL> /
Enter value for eptno: 54
Enter value for deptname: IT
Enter value for location_id: Bangalore
Enter value for manager_id: 746
old   1: insert into dept values(&eptno,'&deptname','&location_id',&manager_id)
new   1: insert into dept values(54,'IT','Bangalore',746)

1 row created.

SQL> /
Enter value for eptno: 56
Enter value for deptname: Shipping
Enter value for location_id: Chennai
Enter value for manager_id: 736
old   1: insert into dept values(&eptno,'&deptname','&location_id',&manager_id)
new   1: insert into dept values(56,'Shipping','Chennai',736)

1 row created.

SQL> /
Enter value for eptno: 42
Enter value for deptname: Administration
Enter value for location_id: Vizag
Enter value for manager_id: 776
old   1: insert into dept values(&eptno,'&deptname','&location_id',&manager_id)
new   1: insert into dept values(42,'Administration','Vizag',776)

1 row created.

SQL> select * from dept;

    DEPTNO DEPTNAME		LOCATION_I MANAGER_ID
---------- -------------------- ---------- ----------
	45 Sales		Kolkata 	  756
	48 Marketing		Mumbai		  766
	54 IT			Bangalore	  746
	56 Shipping		Chennai 	  736
	42 Administration	Vizag		  776

SQL> commit;                 

Commit complete.

SQL> alter table emp add constraint emp_fr foreign key(deptno) references dept(deptno);
alter table emp add constraint emp_fr foreign key(deptno) references dept(deptno)
                                                                          *
ERROR at line 1:
ORA-02270: no matching unique or primary key for this column-list


SQL> truncate table emp;

Table truncated.

SQL> select * from emp;

no rows selected

SQL> alter table emp add constraint emp_fr foreign key(deptno) references dept(deptno);
alter table emp add constraint emp_fr foreign key(deptno) references dept(deptno)
                                                                          *
ERROR at line 1:
ORA-02270: no matching unique or primary key for this column-list


SQL> desc emp
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPID													   NOT NULL NUMBER(4)
 ENAME													   NOT NULL VARCHAR2(30)
 SALARY 												    NUMBER(8,2)
 HIRE_DATE												    DATE
 DEPTNO 												    NUMBER(4)

SQL> alter table dept add constraint dept_prm primary key (deptno);

Table altered.

SQL> desc dept
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 DEPTNO 												   NOT NULL NUMBER(4)
 DEPTNAME												   NOT NULL VARCHAR2(20)
 LOCATION_ID												    VARCHAR2(10)
 MANAGER_ID												    NUMBER(4)

SQL> alter table emp add constraint emp_fr foreign key(deptno) references dept(deptno);

Table altered.

SQL> insert into emp(empid,ename,salary,hire_date,deptno) values (&no,'&name',&salary,to_date('&date',
  2  
SQL> insert into emp values(&id,'&name',&salary,to_date('&date','dd-mm-yyyy'),&deptno);
Enter value for id: 1
Enter value for name: Sam
Enter value for salary: 5500
Enter value for date: 12-05-2024
Enter value for deptno: 50
old   1: insert into emp values(&id,'&name',&salary,to_date('&date','dd-mm-yyyy'),&deptno)
new   1: insert into emp values(1,'Sam',5500,to_date('12-05-2024','dd-mm-yyyy'),50)
insert into emp values(1,'Sam',5500,to_date('12-05-2024','dd-mm-yyyy'),50)
*
ERROR at line 1:
ORA-02291: integrity constraint (HR.EMP_FR) violated - parent key not found


SQL> SQL> /
Enter value for id: 1
Enter value for name: Sam 
Enter value for salary: 5500
Enter value for date: 12-05-2024
Enter value for deptno: 54
old   1: insert into emp values(&id,'&name',&salary,to_date('&date','dd-mm-yyyy'),&deptno)
new   1: insert into emp values(1,'Sam',5500,to_date('12-05-2024','dd-mm-yyyy'),54)

1 row created.

SQL> IN PREVIOUS CASE IT DIDNT ALLOW TO CREATE THE DEPT_NO SINCE THAT PARTICULAR DEPT IS NOT PRESENT IN THE DEPT TABLE.HENCE BY THE USE OF FOREIFN KEY CONSTRAINT IT HASNT ALLOWED TO ALLOT THAT INVALID NUMBER TO EMP TABLE..BUT IN THE SECOND CASE IT HAS ALLOWED SINCE THE ALLOTED DEPTNO IS PRESENT IN THE
DEPT TABLE.

SQL> /
Enter value for id: 2
Enter value for name: Raj
Enter value for salary: 6000
Enter value for date: 14-06-2025
Enter value for deptno: null
old   1: insert into emp values(&id,'&name',&salary,to_date('&date','dd-mm-yyyy'),&deptno)
new   1: insert into emp values(2,'Raj',6000,to_date('14-06-2025','dd-mm-yyyy'),null)

1 row created

IT WILL ALSO ACCEPT NULL VALUE.BUT OTHER THAN NULL OR THE ALLOTED DEPTNO NUMBERS IN THE DEPT TABLE IT WONT ALLOW ANY OTHER ALLOTED DEPTNOS TO BE ALLOTED IN THE EMP TABLE.




 





