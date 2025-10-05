[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? orcl
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus hr/oracle

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Oct 5 20:52:44 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Last Successful login time: Tue Sep 30 2025 21:23:45 +05:30

Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "HR"
SQL> select * from tab;

TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
REGIONS
TABLE

COUNTRIES
TABLE

LOCATIONS
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
DEPARTMENTS
TABLE

JOBS
TABLE

EMPLOYEES
TABLE


TNAME
--------------------------------------------------------------------------------
TABTYPE        CLUSTERID
------------- ----------
JOB_HISTORY
TABLE

EMP_DETAILS_VIEW
VIEW


8 rows selected.

SQL> col tname for a15
SQL> col tabtype for a15
SQL> /

TNAME		TABTYPE 	 CLUSTERID
--------------- --------------- ----------
REGIONS 	TABLE
COUNTRIES	TABLE
LOCATIONS	TABLE
DEPARTMENTS	TABLE
JOBS		TABLE
EMPLOYEES	TABLE
JOB_HISTORY	TABLE
EMP_DETAILS_VIE VIEW
W


8 rows selected.

SQL> desc employees
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPLOYEE_ID				   NOT NULL NUMBER(6)
 FIRST_NAME					    VARCHAR2(20)
 LAST_NAME				   NOT NULL VARCHAR2(25)
 EMAIL					   NOT NULL VARCHAR2(25)
 PHONE_NUMBER					    VARCHAR2(20)
 HIRE_DATE				   NOT NULL DATE
 JOB_ID 				   NOT NULL VARCHAR2(10)
 SALARY 					    NUMBER(8,2)
 COMMISSION_PCT 				    NUMBER(2,2)
 MANAGER_ID					    NUMBER(6)
 DEPARTMENT_ID					    NUMBER(4)

TO COPY THE ENTIRE EMPLOYEES TABLE INTO A NEW TABLE:

SQL> create table emp1 as select * from employees;

Table created.

SQL> desc emp1
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPLOYEE_ID					    NUMBER(6)
 FIRST_NAME					    VARCHAR2(20)
 LAST_NAME				   NOT NULL VARCHAR2(25)
 EMAIL					   NOT NULL VARCHAR2(25)
 PHONE_NUMBER					    VARCHAR2(20)
 HIRE_DATE				   NOT NULL DATE
 JOB_ID 				   NOT NULL VARCHAR2(10)
 SALARY 					    NUMBER(8,2)
 COMMISSION_PCT 				    NUMBER(2,2)
 MANAGER_ID					    NUMBER(6)
 DEPARTMENT_ID					    NUMBER(4)

TO VERIFY AND CHECK WHETHER THE EMPLOYEES TABLE IS REALLY COPIED OR NOT ALONG WITH ALL ITS RECORDS:

SQL> col EMPLOYEE_ID for 999999
SQL> col FIRST_NAME for a15
SQL> col LAST_NAME for a15
SQL> col salary for 99999
SQL> select EMPLOYEE_ID,FIRST_NAME,LAST_NAME,salary from emp1;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	198 Donald	    OConnell	      2600
	199 Douglas	    Grant	      2600
	200 Jennifer	    Whalen	      4400
	201 Michael	    Hartstein	     13000
	202 Pat 	    Fay 	      6000
	203 Susan	    Mavris	      6500
	204 Hermann	    Baer	     10000
	205 Shelley	    Higgins	     12008
	206 William	    Gietz	      8300
	100 Steven	    King	     24000
	101 Neena	    Kochhar	     17000

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	102 Lex 	    De Haan	     17000
	103 Alexander	    Hunold	      9000
	104 Bruce	    Ernst	      6000
	105 David	    Austin	      4800
	106 Valli	    Pataballa	      4800
	107 Diana	    Lorentz	      4200
	108 Nancy	    Greenberg	     12008
	109 Daniel	    Faviet	      9000
	110 John	    Chen	      8200
	111 Ismael	    Sciarra	      7700
	112 Jose Manuel     Urman	      7800

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	113 Luis	    Popp	      6900
	114 Den 	    Raphaely	     11000
	115 Alexander	    Khoo	      3100
	116 Shelli	    Baida	      2900
	117 Sigal	    Tobias	      2800
	118 Guy 	    Himuro	      2600
	119 Karen	    Colmenares	      2500
	120 Matthew	    Weiss	      8000
	121 Adam	    Fripp	      8200
	122 Payam	    Kaufling	      7900
	123 Shanta	    Vollman	      6500

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	124 Kevin	    Mourgos	      5800
	125 Julia	    Nayer	      3200
	126 Irene	    Mikkilineni       2700
	127 James	    Landry	      2400
	128 Steven	    Markle	      2200
	129 Laura	    Bissot	      3300
	130 Mozhe	    Atkinson	      2800
	131 James	    Marlow	      2500
	132 TJ		    Olson	      2100
	133 Jason	    Mallin	      3300
	134 Michael	    Rogers	      2900

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	135 Ki		    Gee 	      2400
	136 Hazel	    Philtanker	      2200
	137 Renske	    Ladwig	      3600
	138 Stephen	    Stiles	      3200
	139 John	    Seo 	      2700
	140 Joshua	    Patel	      2500
	141 Trenna	    Rajs	      3500
	142 Curtis	    Davies	      3100
	143 Randall	    Matos	      2600
	144 Peter	    Vargas	      2500
	145 John	    Russell	     14000

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	146 Karen	    Partners	     13500
	147 Alberto	    Errazuriz	     12000
	148 Gerald	    Cambrault	     11000
	149 Eleni	    Zlotkey	     10500
	150 Peter	    Tucker	     10000
	151 David	    Bernstein	      9500
	152 Peter	    Hall	      9000
	153 Christopher     Olsen	      8000
	154 Nanette	    Cambrault	      7500
	155 Oliver	    Tuvault	      7000
	156 Janette	    King	     10000

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	157 Patrick	    Sully	      9500
	158 Allan	    McEwen	      9000
	159 Lindsey	    Smith	      8000
	160 Louise	    Doran	      7500
	161 Sarath	    Sewall	      7000
	162 Clara	    Vishney	     10500
	163 Danielle	    Greene	      9500
	164 Mattea	    Marvins	      7200
	165 David	    Lee 	      6800
	166 Sundar	    Ande	      6400
	167 Amit	    Banda	      6200

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	168 Lisa	    Ozer	     11500
	169 Harrison	    Bloom	     10000
	170 Tayler	    Fox 	      9600
	171 William	    Smith	      7400
	172 Elizabeth	    Bates	      7300
	173 Sundita	    Kumar	      6100
	174 Ellen	    Abel	     11000
	175 Alyssa	    Hutton	      8800
	176 Jonathon	    Taylor	      8600
	177 Jack	    Livingston	      8400
	178 Kimberely	    Grant	      7000

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	179 Charles	    Johnson	      6200
	180 Winston	    Taylor	      3200
	181 Jean	    Fleaur	      3100
	182 Martha	    Sullivan	      2500
	183 Girard	    Geoni	      2800
	184 Nandita	    Sarchand	      4200
	185 Alexis	    Bull	      4100
	186 Julia	    Dellinger	      3400
	187 Anthony	    Cabrio	      3000
	188 Kelly	    Chung	      3800
	189 Jennifer	    Dilly	      3600

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY
----------- --------------- --------------- ------
	190 Timothy	    Gates	      2900
	191 Randall	    Perkins	      2500
	192 Sarah	    Bell	      4000
	193 Britney	    Everett	      3900
	194 Samuel	    McCain	      3200
	195 Vance	    Jones	      2800
	196 Alana	    Walsh	      3100
	197 Kevin	    Feeney	      3000

107 rows selected.

NOW TO CREATE ANOTHER TABLE WHICH SHOULD ONLY COPY THE STRUCTURE OF THE TABLE EMPLOYEES BUT NO RECORDS:

SQL> create table emp2 as select * from employees where employee_id=0;  

Table created.

SQL> desc emp2
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPLOYEE_ID					    NUMBER(6)
 FIRST_NAME					    VARCHAR2(20)
 LAST_NAME				   NOT NULL VARCHAR2(25)
 EMAIL					   NOT NULL VARCHAR2(25)
 PHONE_NUMBER					    VARCHAR2(20)
 HIRE_DATE				   NOT NULL DATE
 JOB_ID 				   NOT NULL VARCHAR2(10)
 SALARY 					    NUMBER(8,2)
 COMMISSION_PCT 				    NUMBER(2,2)
 MANAGER_ID					    NUMBER(6)
 DEPARTMENT_ID					    NUMBER(4)

SQL> select employee_id,first_name,salary from emp2;

no rows selected

SQL> create table emp3 as select * from employees where employee_id < 1;

Table created.

SQL> desc emp3
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPLOYEE_ID					    NUMBER(6)
 FIRST_NAME					    VARCHAR2(20)
 LAST_NAME				   NOT NULL VARCHAR2(25)
 EMAIL					   NOT NULL VARCHAR2(25)
 PHONE_NUMBER					    VARCHAR2(20)
 HIRE_DATE				   NOT NULL DATE
 JOB_ID 				   NOT NULL VARCHAR2(10)
 SALARY 					    NUMBER(8,2)
 COMMISSION_PCT 				    NUMBER(2,2)
 MANAGER_ID					    NUMBER(6)
 DEPARTMENT_ID					    NUMBER(4)

SQL> select * from emp3;

no rows selected

SQL> create table emp4 as select * from employees where employee_id is null;

Table created.

SQL> desc emp4
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPLOYEE_ID					    NUMBER(6)
 FIRST_NAME					    VARCHAR2(20)
 LAST_NAME				   NOT NULL VARCHAR2(25)
 EMAIL					   NOT NULL VARCHAR2(25)
 PHONE_NUMBER					    VARCHAR2(20)
 HIRE_DATE				   NOT NULL DATE
 JOB_ID 				   NOT NULL VARCHAR2(10)
 SALARY 					    NUMBER(8,2)
 COMMISSION_PCT 				    NUMBER(2,2)
 MANAGER_ID					    NUMBER(6)
 DEPARTMENT_ID					    NUMBER(4)

SQL> create table emp5 as select * from employees where employee_id=null;

Table created.

__**TABLE IS A PHYSICAL ENTITY AND VIEW IS A LOGICAL ENTITY****_

_**CREATING A VIEW IN A DATABASE**_:

SQL> create table emp  
  2  (
  3  empno number(4),
  4  ename varchar2(25) not null,
  5  salary number(8,2),
  6  hire_date date,
  7  deptno number(4),
  8  constraint prm_k primary key(empno)
  9  );

Table created.

SQL> desc emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME					   NOT NULL VARCHAR2(25)
 SALARY 					    NUMBER(8,2)
 HIRE_DATE					    DATE
 DEPTNO 					    NUMBER(4)

SQL> create table 
  2  
SQL> create table dept
  2  (
  3  deptno,
  4  deptname
  5  
SQL> create table dept
  2  (
  3  deptno number(3) not null,
  4  deptname varchar2(10),
  5  constraint prm_k primary key(deptname)
  6  );
constraint prm_k primary key(deptname)
           *
ERROR at line 5:
ORA-02264: name already used by an existing constraint


SQL> create table dept
  2  (
  3  deptno number(3) not null,
  4  deptname varchar2(10),primary key
  5  );
)
*
ERROR at line 5:
ORA-00906: missing left parenthesis


SQL> create table dept
  2  (
  3  deptno number(3) not null,
  4  deptname varchar2(10),
  5  constraint dpt_prm primary key(deptname)
  6  );

Table created.

SQL> desc dept
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 DEPTNO 				   NOT NULL NUMBER(3)
 DEPTNAME				   NOT NULL VARCHAR2(10)

SQL> insert into dept values (10,'Admin');

1 row created.

SQL> insert into dept values (20,'Sales');

1 row created.

SQL> insert into dept values (30,'Marketing');

1 row created.

SQL> insert into dept values (40,'IT');  

1 row created.

SQL> select * from dept;

    DEPTNO DEPTNAME
---------- ----------
	10 Admin
	20 Sales
	30 Marketing
	40 IT

SQL> insert into dept values(50'Accounts');
insert into dept values(50'Accounts')
                          *
ERROR at line 1:
ORA-00917: missing comma


SQL> insert into dept values(50,'Accounts');

1 row created.

SQL> desc emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME					   NOT NULL VARCHAR2(25)
 SALARY 					    NUMBER(8,2)
 HIRE_DATE					    DATE
 DEPTNO 					    NUMBER(4)

SQL> insert into emp values (100,'Soumen',5000,to_date('30-11-2024','dd-mm-yyyy'),10);

1 row created.

SQL> insert into emp values(120,'Rajesh',4500,to_date('30-10-2023','dd-mm-yyyy'),40);

1 row created.

SQL> insert into emp values (200,'Vivek',5500,to_date('25-09-2024','dd-mm-yyyy'),50);

1 row created.

SQL> insert into emp values (300,'Uday',5000,to_date('25-10-2023,'dd-mm-yyyy'),30);
ERROR:
ORA-01756: quoted string not properly terminated


SQL> insert into emp values (300,'Uday',5000,to_date('25-10-2023','dd-mm-yyyy'),30);

1 row created.

SQL> select * from emp;     

     EMPNO ENAME		     SALARY HIRE_DATE	  DEPTNO
---------- ------------------------- ------ --------- ----------
       100 Soumen		       5000 30-NOV-24	      10
       120 Rajesh		       4500 30-OCT-23	      40
       200 Vivek		       5500 25-SEP-24	      50
       300 Uday 		       5000 25-OCT-23	      30

SQL> select e.empno,e.ename,e.salary,d.deptname from emp e inner join dept d on e.deptno=d.deptno;

     EMPNO ENAME		     SALARY DEPTNAME
---------- ------------------------- ------ ----------
       100 Soumen		       5000 Admin
       300 Uday 		       5000 Marketing
       120 Rajesh		       4500 IT
       200 Vivek		       5500 Accounts

_**NOW TO AVOID JOINING OF TABLES REPEATEDLY WE CREATE VIEW**_ 

SQL> create view emp_details as select e.empno,e.ename,e.salary,d.deptname from emp e inner join dept d on e.deptno=d.deptno;

SQL> desc emp_details
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME					   NOT NULL VARCHAR2(25)
 SALARY 					    NUMBER(8,2)
 DEPTNAME				   NOT NULL VARCHAR2(10)

SQL> select * from emp_details;

     EMPNO ENAME		     SALARY DEPTNAME
---------- ------------------------- ------ ----------
       100 Soumen		       5000 Admin
       300 Uday 		       5000 Marketing
       120 Rajesh		       4500 IT
       200 Vivek		       5500 Accounts

SQL> select * from emp_details where empno=100;

     EMPNO ENAME		     SALARY DEPTNAME
---------- ------------------------- ------ ----------
       100 Soumen		       5000 Admin

SQL> delete from emp where empno=100;

1 row deleted.

SQL> select * from emp_details where empno=100;

no rows selected

SQL> insert into emp values (100,'Soumen',5000,to_date('30-11-2024','dd-mm-yyyy'),10);

1 row created.

SQL> select * from emp_details where empno=100;

     EMPNO ENAME		     SALARY DEPTNAME
---------- ------------------------- ------ ----------
       100 Soumen		       5000 Admin

SQL> !
[oracle@localhost ~]$ pwd
/home/oracle
[oracle@localhost ~]$ vi create.sql

create table empol
(
empno number(4) primary key,
empname varchar2(10) not null,
salary number(6) default 20000,
deptno number(4)
);

insert into empol values (1,'Raj',35000,10);
insert into empol (empno,empname) values (2,'Sam');


SQL> @/home/oracle/create.sql 

Table created.


1 row created.


1 row created.

SQL> select * from empol;

     EMPNO EMPNAME    SALARY	 DEPTNO
---------- ---------- ------ ----------
	 1 Raj	       35000	     10
	 2 Sam	       20000










