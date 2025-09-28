HOW TO LOG IN TO MY SERVER USING ORAENV COMMNAD AND FETCH DATAS FROM EMPLOYEE TABLE BY USING DQL "SELECT STATEMENT";


[oracle@localhost ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 28 19:45:45 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user
USER is "SYS"
SQL> conn hr/oracle
Connected.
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

SQL> col tname for a20
SQL> col tabtype for a20
SQL> /

TNAME		     TABTYPE		   CLUSTERID
-------------------- -------------------- ----------
REGIONS 	     TABLE
COUNTRIES	     TABLE
LOCATIONS	     TABLE
DEPARTMENTS	     TABLE
JOBS		     TABLE
EMPLOYEES	     TABLE
JOB_HISTORY	     TABLE
EMP_DETAILS_VIEW     VIEW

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

SQL> select employee_id,FIRST_NAME,LAST_NAME,SALARY,COMMISSION_PCT,DEPARTMENT_ID from employees;

EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	100 Steven		 King				24000
			  90

	101 Neena		 Kochhar			17000
			  90

	102 Lex 		 De Haan			17000
			  90


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	103 Alexander		 Hunold 			 9000
			  60

	104 Bruce		 Ernst				 6000
			  60

	105 David		 Austin 			 4800
			  60


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	106 Valli		 Pataballa			 4800
			  60

	107 Diana		 Lorentz			 4200
			  60

	108 Nancy		 Greenberg			12008
			 100


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	109 Daniel		 Faviet 			 9000
			 100

	110 John		 Chen				 8200
			 100

	111 Ismael		 Sciarra			 7700
			 100


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	112 Jose Manuel 	 Urman				 7800
			 100

	113 Luis		 Popp				 6900
			 100

	114 Den 		 Raphaely			11000
			  30


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	115 Alexander		 Khoo				 3100
			  30

	116 Shelli		 Baida				 2900
			  30

	117 Sigal		 Tobias 			 2800
			  30


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	118 Guy 		 Himuro 			 2600
			  30

	119 Karen		 Colmenares			 2500
			  30

	120 Matthew		 Weiss				 8000
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	121 Adam		 Fripp				 8200
			  50

	122 Payam		 Kaufling			 7900
			  50

	123 Shanta		 Vollman			 6500
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	124 Kevin		 Mourgos			 5800
			  50

	125 Julia		 Nayer				 3200
			  50

	126 Irene		 Mikkilineni			 2700
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	127 James		 Landry 			 2400
			  50

	128 Steven		 Markle 			 2200
			  50

	129 Laura		 Bissot 			 3300
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	130 Mozhe		 Atkinson			 2800
			  50

	131 James		 Marlow 			 2500
			  50

	132 TJ			 Olson				 2100
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	133 Jason		 Mallin 			 3300
			  50

	134 Michael		 Rogers 			 2900
			  50

	135 Ki			 Gee				 2400
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	136 Hazel		 Philtanker			 2200
			  50

	137 Renske		 Ladwig 			 3600
			  50

	138 Stephen		 Stiles 			 3200
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	139 John		 Seo				 2700
			  50

	140 Joshua		 Patel				 2500
			  50

	141 Trenna		 Rajs				 3500
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	142 Curtis		 Davies 			 3100
			  50

	143 Randall		 Matos				 2600
			  50

	144 Peter		 Vargas 			 2500
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	145 John		 Russell			14000
	    .4		  80

	146 Karen		 Partners			13500
	    .3		  80

	147 Alberto		 Errazuriz			12000
	    .3		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	148 Gerald		 Cambrault			11000
	    .3		  80

	149 Eleni		 Zlotkey			10500
	    .2		  80

	150 Peter		 Tucker 			10000
	    .3		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	151 David		 Bernstein			 9500
	   .25		  80

	152 Peter		 Hall				 9000
	   .25		  80

	153 Christopher 	 Olsen				 8000
	    .2		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	154 Nanette		 Cambrault			 7500
	    .2		  80

	155 Oliver		 Tuvault			 7000
	   .15		  80

	156 Janette		 King				10000
	   .35		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	157 Patrick		 Sully				 9500
	   .35		  80

	158 Allan		 McEwen 			 9000
	   .35		  80

	159 Lindsey		 Smith				 8000
	    .3		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	160 Louise		 Doran				 7500
	    .3		  80

	161 Sarath		 Sewall 			 7000
	   .25		  80

	162 Clara		 Vishney			10500
	   .25		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	163 Danielle		 Greene 			 9500
	   .15		  80

	164 Mattea		 Marvins			 7200
	    .1		  80

	165 David		 Lee				 6800
	    .1		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	166 Sundar		 Ande				 6400
	    .1		  80

	167 Amit		 Banda				 6200
	    .1		  80

	168 Lisa		 Ozer				11500
	   .25		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	169 Harrison		 Bloom				10000
	    .2		  80

	170 Tayler		 Fox				 9600
	    .2		  80

	171 William		 Smith				 7400
	   .15		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	172 Elizabeth		 Bates				 7300
	   .15		  80

	173 Sundita		 Kumar				 6100
	    .1		  80

	174 Ellen		 Abel				11000
	    .3		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	175 Alyssa		 Hutton 			 8800
	   .25		  80

	176 Jonathon		 Taylor 			 8600
	    .2		  80

	177 Jack		 Livingston			 8400
	    .2		  80


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	178 Kimberely		 Grant				 7000
	   .15

	179 Charles		 Johnson			 6200
	    .1		  80

	180 Winston		 Taylor 			 3200
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	181 Jean		 Fleaur 			 3100
			  50

	182 Martha		 Sullivan			 2500
			  50

	183 Girard		 Geoni				 2800
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	184 Nandita		 Sarchand			 4200
			  50

	185 Alexis		 Bull				 4100
			  50

	186 Julia		 Dellinger			 3400
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	187 Anthony		 Cabrio 			 3000
			  50

	188 Kelly		 Chung				 3800
			  50

	189 Jennifer		 Dilly				 3600
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	190 Timothy		 Gates				 2900
			  50

	191 Randall		 Perkins			 2500
			  50

	192 Sarah		 Bell				 4000
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	193 Britney		 Everett			 3900
			  50

	194 Samuel		 McCain 			 3200
			  50

	195 Vance		 Jones				 2800
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	196 Alana		 Walsh				 3100
			  50

	197 Kevin		 Feeney 			 3000
			  50

	198 Donald		 OConnell			 2600
			  50


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	199 Douglas		 Grant				 2600
			  50

	200 Jennifer		 Whalen 			 4400
			  10

	201 Michael		 Hartstein			13000
			  20


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	202 Pat 		 Fay				 6000
			  20

	203 Susan		 Mavris 			 6500
			  40

	204 Hermann		 Baer				10000
			  70


EMPLOYEE_ID FIRST_NAME		 LAST_NAME		       SALARY
----------- -------------------- ------------------------- ----------
COMMISSION_PCT DEPARTMENT_ID
-------------- -------------
	205 Shelley		 Higgins			12008
			 110

	206 William		 Gietz				 8300
			 110


107 rows selected.

SQL> col employee_id for 99999
SQL> col first_name for a15
SQL> col last_name for a15
SQL> col salary for 99999
SQL> col commission_pct for 999999
SQL> col department_id for 999999
SQL> r
  1* select employee_id,FIRST_NAME,LAST_NAME,SALARY,COMMISSION_PCT,DEPARTMENT_ID from employees

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	100 Steven	    King	     24000			     90
	101 Neena	    Kochhar	     17000			     90
	102 Lex 	    De Haan	     17000			     90
	103 Alexander	    Hunold	      9000			     60
	104 Bruce	    Ernst	      6000			     60
	105 David	    Austin	      4800			     60
	106 Valli	    Pataballa	      4800			     60
	107 Diana	    Lorentz	      4200			     60
	108 Nancy	    Greenberg	     12008			    100
	109 Daniel	    Faviet	      9000			    100
	110 John	    Chen	      8200			    100

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	111 Ismael	    Sciarra	      7700			    100
	112 Jose Manuel     Urman	      7800			    100
	113 Luis	    Popp	      6900			    100
	114 Den 	    Raphaely	     11000			     30
	115 Alexander	    Khoo	      3100			     30
	116 Shelli	    Baida	      2900			     30
	117 Sigal	    Tobias	      2800			     30
	118 Guy 	    Himuro	      2600			     30
	119 Karen	    Colmenares	      2500			     30
	120 Matthew	    Weiss	      8000			     50
	121 Adam	    Fripp	      8200			     50

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	122 Payam	    Kaufling	      7900			     50
	123 Shanta	    Vollman	      6500			     50
	124 Kevin	    Mourgos	      5800			     50
	125 Julia	    Nayer	      3200			     50
	126 Irene	    Mikkilineni       2700			     50
	127 James	    Landry	      2400			     50
	128 Steven	    Markle	      2200			     50
	129 Laura	    Bissot	      3300			     50
	130 Mozhe	    Atkinson	      2800			     50
	131 James	    Marlow	      2500			     50
	132 TJ		    Olson	      2100			     50

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	133 Jason	    Mallin	      3300			     50
	134 Michael	    Rogers	      2900			     50
	135 Ki		    Gee 	      2400			     50
	136 Hazel	    Philtanker	      2200			     50
	137 Renske	    Ladwig	      3600			     50
	138 Stephen	    Stiles	      3200			     50
	139 John	    Seo 	      2700			     50
	140 Joshua	    Patel	      2500			     50
	141 Trenna	    Rajs	      3500			     50
	142 Curtis	    Davies	      3100			     50
	143 Randall	    Matos	      2600			     50

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	144 Peter	    Vargas	      2500			     50
	145 John	    Russell	     14000		0	     80
	146 Karen	    Partners	     13500		0	     80
	147 Alberto	    Errazuriz	     12000		0	     80
	148 Gerald	    Cambrault	     11000		0	     80
	149 Eleni	    Zlotkey	     10500		0	     80
	150 Peter	    Tucker	     10000		0	     80
	151 David	    Bernstein	      9500		0	     80
	152 Peter	    Hall	      9000		0	     80
	153 Christopher     Olsen	      8000		0	     80
	154 Nanette	    Cambrault	      7500		0	     80

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	155 Oliver	    Tuvault	      7000		0	     80
	156 Janette	    King	     10000		0	     80
	157 Patrick	    Sully	      9500		0	     80
	158 Allan	    McEwen	      9000		0	     80
	159 Lindsey	    Smith	      8000		0	     80
	160 Louise	    Doran	      7500		0	     80
	161 Sarath	    Sewall	      7000		0	     80
	162 Clara	    Vishney	     10500		0	     80
	163 Danielle	    Greene	      9500		0	     80
	164 Mattea	    Marvins	      7200		0	     80
	165 David	    Lee 	      6800		0	     80

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	166 Sundar	    Ande	      6400		0	     80
	167 Amit	    Banda	      6200		0	     80
	168 Lisa	    Ozer	     11500		0	     80
	169 Harrison	    Bloom	     10000		0	     80
	170 Tayler	    Fox 	      9600		0	     80
	171 William	    Smith	      7400		0	     80
	172 Elizabeth	    Bates	      7300		0	     80
	173 Sundita	    Kumar	      6100		0	     80
	174 Ellen	    Abel	     11000		0	     80
	175 Alyssa	    Hutton	      8800		0	     80
	176 Jonathon	    Taylor	      8600		0	     80

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	177 Jack	    Livingston	      8400		0	     80
	178 Kimberely	    Grant	      7000		0
	179 Charles	    Johnson	      6200		0	     80
	180 Winston	    Taylor	      3200			     50
	181 Jean	    Fleaur	      3100			     50
	182 Martha	    Sullivan	      2500			     50
	183 Girard	    Geoni	      2800			     50
	184 Nandita	    Sarchand	      4200			     50
	185 Alexis	    Bull	      4100			     50
	186 Julia	    Dellinger	      3400			     50
	187 Anthony	    Cabrio	      3000			     50

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	188 Kelly	    Chung	      3800			     50
	189 Jennifer	    Dilly	      3600			     50
	190 Timothy	    Gates	      2900			     50
	191 Randall	    Perkins	      2500			     50
	192 Sarah	    Bell	      4000			     50
	193 Britney	    Everett	      3900			     50
	194 Samuel	    McCain	      3200			     50
	195 Vance	    Jones	      2800			     50
	196 Alana	    Walsh	      3100			     50
	197 Kevin	    Feeney	      3000			     50
	198 Donald	    OConnell	      2600			     50

EMPLOYEE_ID FIRST_NAME	    LAST_NAME	    SALARY COMMISSION_PCT DEPARTMENT_ID
----------- --------------- --------------- ------ -------------- -------------
	199 Douglas	    Grant	      2600			     50
	200 Jennifer	    Whalen	      4400			     10
	201 Michael	    Hartstein	     13000			     20
	202 Pat 	    Fay 	      6000			     20
	203 Susan	    Mavris	      6500			     40
	204 Hermann	    Baer	     10000			     70
	205 Shelley	    Higgins	     12008			    110
	206 William	    Gietz	      8300			    110

107 rows selected.

SQL> select employee_id as empno,first_name as "First Name",last_name as "Last Name" salary as "Monthly
  2  salary" department_id as "deptno" from employees;
select employee_id as empno,first_name as "First Name",last_name as "Last Name" salary as "Monthly
                                                                                *
ERROR at line 1:
ORA-00923: FROM keyword not found where expected


SQL> select employee_id as empno,first_name as "First Name",last_name as "Last Name",salary as "Monthly
  2   salary" department_id as "deptno" from employees;
 salary" department_id as "deptno" from employees
         *
ERROR at line 2:
ORA-00923: FROM keyword not found where expected


SQL> select employee_id as empno,first_name as "First Name",last_name as "Last Name",salary as "Monthly
  2   salary",department_id as "deptno" from employees;

     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       100 Steven		King				    24000
	90

       101 Neena		Kochhar 			    17000
	90

       102 Lex			De Haan 			    17000
	90


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       103 Alexander		Hunold				     9000
	60

       104 Bruce		Ernst				     6000
	60

       105 David		Austin				     4800
	60


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       106 Valli		Pataballa			     4800
	60

       107 Diana		Lorentz 			     4200
	60

       108 Nancy		Greenberg			    12008
       100


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       109 Daniel		Faviet				     9000
       100

       110 John 		Chen				     8200
       100

       111 Ismael		Sciarra 			     7700
       100


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       112 Jose Manuel		Urman				     7800
       100

       113 Luis 		Popp				     6900
       100

       114 Den			Raphaely			    11000
	30


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       115 Alexander		Khoo				     3100
	30

       116 Shelli		Baida				     2900
	30

       117 Sigal		Tobias				     2800
	30


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       118 Guy			Himuro				     2600
	30

       119 Karen		Colmenares			     2500
	30

       120 Matthew		Weiss				     8000
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       121 Adam 		Fripp				     8200
	50

       122 Payam		Kaufling			     7900
	50

       123 Shanta		Vollman 			     6500
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       124 Kevin		Mourgos 			     5800
	50

       125 Julia		Nayer				     3200
	50

       126 Irene		Mikkilineni			     2700
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       127 James		Landry				     2400
	50

       128 Steven		Markle				     2200
	50

       129 Laura		Bissot				     3300
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       130 Mozhe		Atkinson			     2800
	50

       131 James		Marlow				     2500
	50

       132 TJ			Olson				     2100
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       133 Jason		Mallin				     3300
	50

       134 Michael		Rogers				     2900
	50

       135 Ki			Gee				     2400
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       136 Hazel		Philtanker			     2200
	50

       137 Renske		Ladwig				     3600
	50

       138 Stephen		Stiles				     3200
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       139 John 		Seo				     2700
	50

       140 Joshua		Patel				     2500
	50

       141 Trenna		Rajs				     3500
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       142 Curtis		Davies				     3100
	50

       143 Randall		Matos				     2600
	50

       144 Peter		Vargas				     2500
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       145 John 		Russell 			    14000
	80

       146 Karen		Partners			    13500
	80

       147 Alberto		Errazuriz			    12000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       148 Gerald		Cambrault			    11000
	80

       149 Eleni		Zlotkey 			    10500
	80

       150 Peter		Tucker				    10000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       151 David		Bernstein			     9500
	80

       152 Peter		Hall				     9000
	80

       153 Christopher		Olsen				     8000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       154 Nanette		Cambrault			     7500
	80

       155 Oliver		Tuvault 			     7000
	80

       156 Janette		King				    10000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       157 Patrick		Sully				     9500
	80

       158 Allan		McEwen				     9000
	80

       159 Lindsey		Smith				     8000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       160 Louise		Doran				     7500
	80

       161 Sarath		Sewall				     7000
	80

       162 Clara		Vishney 			    10500
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       163 Danielle		Greene				     9500
	80

       164 Mattea		Marvins 			     7200
	80

       165 David		Lee				     6800
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       166 Sundar		Ande				     6400
	80

       167 Amit 		Banda				     6200
	80

       168 Lisa 		Ozer				    11500
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       169 Harrison		Bloom				    10000
	80

       170 Tayler		Fox				     9600
	80

       171 William		Smith				     7400
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       172 Elizabeth		Bates				     7300
	80

       173 Sundita		Kumar				     6100
	80

       174 Ellen		Abel				    11000
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       175 Alyssa		Hutton				     8800
	80

       176 Jonathon		Taylor				     8600
	80

       177 Jack 		Livingston			     8400
	80


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       178 Kimberely		Grant				     7000


       179 Charles		Johnson 			     6200
	80

       180 Winston		Taylor				     3200
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       181 Jean 		Fleaur				     3100
	50

       182 Martha		Sullivan			     2500
	50

       183 Girard		Geoni				     2800
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       184 Nandita		Sarchand			     4200
	50

       185 Alexis		Bull				     4100
	50

       186 Julia		Dellinger			     3400
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       187 Anthony		Cabrio				     3000
	50

       188 Kelly		Chung				     3800
	50

       189 Jennifer		Dilly				     3600
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       190 Timothy		Gates				     2900
	50

       191 Randall		Perkins 			     2500
	50

       192 Sarah		Bell				     4000
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       193 Britney		Everett 			     3900
	50

       194 Samuel		McCain				     3200
	50

       195 Vance		Jones				     2800
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       196 Alana		Walsh				     3100
	50

       197 Kevin		Feeney				     3000
	50

       198 Donald		OConnell			     2600
	50


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       199 Douglas		Grant				     2600
	50

       200 Jennifer		Whalen				     4400
	10

       201 Michael		Hartstein			    13000
	20


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       202 Pat			Fay				     6000
	20

       203 Susan		Mavris				     6500
	40

       204 Hermann		Baer				    10000
	70


     EMPNO First Name		Last Name		  Monthly
 salary
---------- -------------------- ------------------------- ---------------
    deptno
----------
       205 Shelley		Higgins 			    12008
       110

       206 William		Gietz				     8300
       110


107 rows selected.

SQL> col empno for 9999
SQL> col "First Name" for a20
SQL> col "Last Name" for a20
SQL> col "Monthly Salary" for 99999
SQL> col "deptno" for 99999
SQL> /

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  100 Steven		   King 			  24000     90
  101 Neena		   Kochhar			  17000     90
  102 Lex		   De Haan			  17000     90
  103 Alexander 	   Hunold			   9000     60
  104 Bruce		   Ernst			   6000     60
  105 David		   Austin			   4800     60
  106 Valli		   Pataballa			   4800     60
  107 Diana		   Lorentz			   4200     60
  108 Nancy		   Greenberg			  12008    100
  109 Daniel		   Faviet			   9000    100
  110 John		   Chen 			   8200    100

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  111 Ismael		   Sciarra			   7700    100
  112 Jose Manuel	   Urman			   7800    100
  113 Luis		   Popp 			   6900    100
  114 Den		   Raphaely			  11000     30
  115 Alexander 	   Khoo 			   3100     30
  116 Shelli		   Baida			   2900     30
  117 Sigal		   Tobias			   2800     30
  118 Guy		   Himuro			   2600     30
  119 Karen		   Colmenares			   2500     30
  120 Matthew		   Weiss			   8000     50
  121 Adam		   Fripp			   8200     50

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  122 Payam		   Kaufling			   7900     50
  123 Shanta		   Vollman			   6500     50
  124 Kevin		   Mourgos			   5800     50
  125 Julia		   Nayer			   3200     50
  126 Irene		   Mikkilineni			   2700     50
  127 James		   Landry			   2400     50
  128 Steven		   Markle			   2200     50
  129 Laura		   Bissot			   3300     50
  130 Mozhe		   Atkinson			   2800     50
  131 James		   Marlow			   2500     50
  132 TJ		   Olson			   2100     50

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  133 Jason		   Mallin			   3300     50
  134 Michael		   Rogers			   2900     50
  135 Ki		   Gee				   2400     50
  136 Hazel		   Philtanker			   2200     50
  137 Renske		   Ladwig			   3600     50
  138 Stephen		   Stiles			   3200     50
  139 John		   Seo				   2700     50
  140 Joshua		   Patel			   2500     50
  141 Trenna		   Rajs 			   3500     50
  142 Curtis		   Davies			   3100     50
  143 Randall		   Matos			   2600     50

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  144 Peter		   Vargas			   2500     50
  145 John		   Russell			  14000     80
  146 Karen		   Partners			  13500     80
  147 Alberto		   Errazuriz			  12000     80
  148 Gerald		   Cambrault			  11000     80
  149 Eleni		   Zlotkey			  10500     80
  150 Peter		   Tucker			  10000     80
  151 David		   Bernstein			   9500     80
  152 Peter		   Hall 			   9000     80
  153 Christopher	   Olsen			   8000     80
  154 Nanette		   Cambrault			   7500     80

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  155 Oliver		   Tuvault			   7000     80
  156 Janette		   King 			  10000     80
  157 Patrick		   Sully			   9500     80
  158 Allan		   McEwen			   9000     80
  159 Lindsey		   Smith			   8000     80
  160 Louise		   Doran			   7500     80
  161 Sarath		   Sewall			   7000     80
  162 Clara		   Vishney			  10500     80
  163 Danielle		   Greene			   9500     80
  164 Mattea		   Marvins			   7200     80
  165 David		   Lee				   6800     80

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  166 Sundar		   Ande 			   6400     80
  167 Amit		   Banda			   6200     80
  168 Lisa		   Ozer 			  11500     80
  169 Harrison		   Bloom			  10000     80
  170 Tayler		   Fox				   9600     80
  171 William		   Smith			   7400     80
  172 Elizabeth 	   Bates			   7300     80
  173 Sundita		   Kumar			   6100     80
  174 Ellen		   Abel 			  11000     80
  175 Alyssa		   Hutton			   8800     80
  176 Jonathon		   Taylor			   8600     80

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  177 Jack		   Livingston			   8400     80
  178 Kimberely 	   Grant			   7000
  179 Charles		   Johnson			   6200     80
  180 Winston		   Taylor			   3200     50
  181 Jean		   Fleaur			   3100     50
  182 Martha		   Sullivan			   2500     50
  183 Girard		   Geoni			   2800     50
  184 Nandita		   Sarchand			   4200     50
  185 Alexis		   Bull 			   4100     50
  186 Julia		   Dellinger			   3400     50
  187 Anthony		   Cabrio			   3000     50

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  188 Kelly		   Chung			   3800     50
  189 Jennifer		   Dilly			   3600     50
  190 Timothy		   Gates			   2900     50
  191 Randall		   Perkins			   2500     50
  192 Sarah		   Bell 			   4000     50
  193 Britney		   Everett			   3900     50
  194 Samuel		   McCain			   3200     50
  195 Vance		   Jones			   2800     50
  196 Alana		   Walsh			   3100     50
  197 Kevin		   Feeney			   3000     50
  198 Donald		   OConnell			   2600     50

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  199 Douglas		   Grant			   2600     50
  200 Jennifer		   Whalen			   4400     10
  201 Michael		   Hartstein			  13000     20
  202 Pat		   Fay				   6000     20
  203 Susan		   Mavris			   6500     40
  204 Hermann		   Baer 			  10000     70
  205 Shelley		   Higgins			  12008    110
  206 William		   Gietz			   8300    110

107 rows selected.

SQL> set line 200 pages 200
SQL> /

EMPNO First Name	   Last Name		Monthly
 salary deptno
----- -------------------- -------------------- --------------- ------
  100 Steven		   King 			  24000     90
  101 Neena		   Kochhar			  17000     90
  102 Lex		   De Haan			  17000     90
  103 Alexander 	   Hunold			   9000     60
  104 Bruce		   Ernst			   6000     60
  105 David		   Austin			   4800     60
  106 Valli		   Pataballa			   4800     60
  107 Diana		   Lorentz			   4200     60
  108 Nancy		   Greenberg			  12008    100
  109 Daniel		   Faviet			   9000    100
  110 John		   Chen 			   8200    100
  111 Ismael		   Sciarra			   7700    100
  112 Jose Manuel	   Urman			   7800    100
  113 Luis		   Popp 			   6900    100
  114 Den		   Raphaely			  11000     30
  115 Alexander 	   Khoo 			   3100     30
  116 Shelli		   Baida			   2900     30
  117 Sigal		   Tobias			   2800     30
  118 Guy		   Himuro			   2600     30
  119 Karen		   Colmenares			   2500     30
  120 Matthew		   Weiss			   8000     50
  121 Adam		   Fripp			   8200     50
  122 Payam		   Kaufling			   7900     50
  123 Shanta		   Vollman			   6500     50
  124 Kevin		   Mourgos			   5800     50
  125 Julia		   Nayer			   3200     50
  126 Irene		   Mikkilineni			   2700     50
  127 James		   Landry			   2400     50
  128 Steven		   Markle			   2200     50
  129 Laura		   Bissot			   3300     50
  130 Mozhe		   Atkinson			   2800     50
  131 James		   Marlow			   2500     50
  132 TJ		   Olson			   2100     50
  133 Jason		   Mallin			   3300     50
  134 Michael		   Rogers			   2900     50
  135 Ki		   Gee				   2400     50
  136 Hazel		   Philtanker			   2200     50
  137 Renske		   Ladwig			   3600     50
  138 Stephen		   Stiles			   3200     50
  139 John		   Seo				   2700     50
  140 Joshua		   Patel			   2500     50
  141 Trenna		   Rajs 			   3500     50
  142 Curtis		   Davies			   3100     50
  143 Randall		   Matos			   2600     50
  144 Peter		   Vargas			   2500     50
  145 John		   Russell			  14000     80
  146 Karen		   Partners			  13500     80
  147 Alberto		   Errazuriz			  12000     80
  148 Gerald		   Cambrault			  11000     80
  149 Eleni		   Zlotkey			  10500     80
  150 Peter		   Tucker			  10000     80
  151 David		   Bernstein			   9500     80
  152 Peter		   Hall 			   9000     80
  153 Christopher	   Olsen			   8000     80
  154 Nanette		   Cambrault			   7500     80
  155 Oliver		   Tuvault			   7000     80
  156 Janette		   King 			  10000     80
  157 Patrick		   Sully			   9500     80
  158 Allan		   McEwen			   9000     80
  159 Lindsey		   Smith			   8000     80
  160 Louise		   Doran			   7500     80
  161 Sarath		   Sewall			   7000     80
  162 Clara		   Vishney			  10500     80
  163 Danielle		   Greene			   9500     80
  164 Mattea		   Marvins			   7200     80
  165 David		   Lee				   6800     80
  166 Sundar		   Ande 			   6400     80
  167 Amit		   Banda			   6200     80
  168 Lisa		   Ozer 			  11500     80
  169 Harrison		   Bloom			  10000     80
  170 Tayler		   Fox				   9600     80
  171 William		   Smith			   7400     80
  172 Elizabeth 	   Bates			   7300     80
  173 Sundita		   Kumar			   6100     80
  174 Ellen		   Abel 			  11000     80
  175 Alyssa		   Hutton			   8800     80
  176 Jonathon		   Taylor			   8600     80
  177 Jack		   Livingston			   8400     80
  178 Kimberely 	   Grant			   7000
  179 Charles		   Johnson			   6200     80
  180 Winston		   Taylor			   3200     50
  181 Jean		   Fleaur			   3100     50
  182 Martha		   Sullivan			   2500     50
  183 Girard		   Geoni			   2800     50
  184 Nandita		   Sarchand			   4200     50
  185 Alexis		   Bull 			   4100     50
  186 Julia		   Dellinger			   3400     50
  187 Anthony		   Cabrio			   3000     50
  188 Kelly		   Chung			   3800     50
  189 Jennifer		   Dilly			   3600     50
  190 Timothy		   Gates			   2900     50
  191 Randall		   Perkins			   2500     50
  192 Sarah		   Bell 			   4000     50
  193 Britney		   Everett			   3900     50
  194 Samuel		   McCain			   3200     50
  195 Vance		   Jones			   2800     50
  196 Alana		   Walsh			   3100     50
  197 Kevin		   Feeney			   3000     50
  198 Donald		   OConnell			   2600     50
  199 Douglas		   Grant			   2600     50
  200 Jennifer		   Whalen			   4400     10
  201 Michael		   Hartstein			  13000     20
  202 Pat		   Fay				   6000     20
  203 Susan		   Mavris			   6500     40
  204 Hermann		   Baer 			  10000     70
  205 Shelley		   Higgins			  12008    110
  206 William		   Gietz			   8300    110

107 rows selected.

SQL> select employee_id as empno,first_name "First Name",last_name "Last Name",salary as sal,salary*12
  2  "Yearly Sal",department_id "deptno" from employees;

EMPNO First Name	   Last Name		       SAL Yearly Sal deptno
----- -------------------- -------------------- ---------- ---------- ------
  100 Steven		   King 		     24000     288000	  90
  101 Neena		   Kochhar		     17000     204000	  90
  102 Lex		   De Haan		     17000     204000	  90
  103 Alexander 	   Hunold		      9000     108000	  60
  104 Bruce		   Ernst		      6000	72000	  60
  105 David		   Austin		      4800	57600	  60
  106 Valli		   Pataballa		      4800	57600	  60
  107 Diana		   Lorentz		      4200	50400	  60
  108 Nancy		   Greenberg		     12008     144096	 100
  109 Daniel		   Faviet		      9000     108000	 100
  110 John		   Chen 		      8200	98400	 100
  111 Ismael		   Sciarra		      7700	92400	 100
  112 Jose Manuel	   Urman		      7800	93600	 100
  113 Luis		   Popp 		      6900	82800	 100
  114 Den		   Raphaely		     11000     132000	  30
  115 Alexander 	   Khoo 		      3100	37200	  30
  116 Shelli		   Baida		      2900	34800	  30
  117 Sigal		   Tobias		      2800	33600	  30
  118 Guy		   Himuro		      2600	31200	  30
  119 Karen		   Colmenares		      2500	30000	  30
  120 Matthew		   Weiss		      8000	96000	  50
  121 Adam		   Fripp		      8200	98400	  50
  122 Payam		   Kaufling		      7900	94800	  50
  123 Shanta		   Vollman		      6500	78000	  50
  124 Kevin		   Mourgos		      5800	69600	  50
  125 Julia		   Nayer		      3200	38400	  50
  126 Irene		   Mikkilineni		      2700	32400	  50
  127 James		   Landry		      2400	28800	  50
  128 Steven		   Markle		      2200	26400	  50
  129 Laura		   Bissot		      3300	39600	  50
  130 Mozhe		   Atkinson		      2800	33600	  50
  131 James		   Marlow		      2500	30000	  50
  132 TJ		   Olson		      2100	25200	  50
  133 Jason		   Mallin		      3300	39600	  50
  134 Michael		   Rogers		      2900	34800	  50
  135 Ki		   Gee			      2400	28800	  50
  136 Hazel		   Philtanker		      2200	26400	  50
  137 Renske		   Ladwig		      3600	43200	  50
  138 Stephen		   Stiles		      3200	38400	  50
  139 John		   Seo			      2700	32400	  50
  140 Joshua		   Patel		      2500	30000	  50
  141 Trenna		   Rajs 		      3500	42000	  50
  142 Curtis		   Davies		      3100	37200	  50
  143 Randall		   Matos		      2600	31200	  50
  144 Peter		   Vargas		      2500	30000	  50
  145 John		   Russell		     14000     168000	  80
  146 Karen		   Partners		     13500     162000	  80
  147 Alberto		   Errazuriz		     12000     144000	  80
  148 Gerald		   Cambrault		     11000     132000	  80
  149 Eleni		   Zlotkey		     10500     126000	  80
  150 Peter		   Tucker		     10000     120000	  80
  151 David		   Bernstein		      9500     114000	  80
  152 Peter		   Hall 		      9000     108000	  80
  153 Christopher	   Olsen		      8000	96000	  80
  154 Nanette		   Cambrault		      7500	90000	  80
  155 Oliver		   Tuvault		      7000	84000	  80
  156 Janette		   King 		     10000     120000	  80
  157 Patrick		   Sully		      9500     114000	  80
  158 Allan		   McEwen		      9000     108000	  80
  159 Lindsey		   Smith		      8000	96000	  80
  160 Louise		   Doran		      7500	90000	  80
  161 Sarath		   Sewall		      7000	84000	  80
  162 Clara		   Vishney		     10500     126000	  80
  163 Danielle		   Greene		      9500     114000	  80
  164 Mattea		   Marvins		      7200	86400	  80
  165 David		   Lee			      6800	81600	  80
  166 Sundar		   Ande 		      6400	76800	  80
  167 Amit		   Banda		      6200	74400	  80
  168 Lisa		   Ozer 		     11500     138000	  80
  169 Harrison		   Bloom		     10000     120000	  80
  170 Tayler		   Fox			      9600     115200	  80
  171 William		   Smith		      7400	88800	  80
  172 Elizabeth 	   Bates		      7300	87600	  80
  173 Sundita		   Kumar		      6100	73200	  80
  174 Ellen		   Abel 		     11000     132000	  80
  175 Alyssa		   Hutton		      8800     105600	  80
  176 Jonathon		   Taylor		      8600     103200	  80
  177 Jack		   Livingston		      8400     100800	  80
  178 Kimberely 	   Grant		      7000	84000
  179 Charles		   Johnson		      6200	74400	  80
  180 Winston		   Taylor		      3200	38400	  50
  181 Jean		   Fleaur		      3100	37200	  50
  182 Martha		   Sullivan		      2500	30000	  50
  183 Girard		   Geoni		      2800	33600	  50
  184 Nandita		   Sarchand		      4200	50400	  50
  185 Alexis		   Bull 		      4100	49200	  50
  186 Julia		   Dellinger		      3400	40800	  50
  187 Anthony		   Cabrio		      3000	36000	  50
  188 Kelly		   Chung		      3800	45600	  50
  189 Jennifer		   Dilly		      3600	43200	  50
  190 Timothy		   Gates		      2900	34800	  50
  191 Randall		   Perkins		      2500	30000	  50
  192 Sarah		   Bell 		      4000	48000	  50
  193 Britney		   Everett		      3900	46800	  50
  194 Samuel		   McCain		      3200	38400	  50
  195 Vance		   Jones		      2800	33600	  50
  196 Alana		   Walsh		      3100	37200	  50
  197 Kevin		   Feeney		      3000	36000	  50
  198 Donald		   OConnell		      2600	31200	  50
  199 Douglas		   Grant		      2600	31200	  50
  200 Jennifer		   Whalen		      4400	52800	  10
  201 Michael		   Hartstein		     13000     156000	  20
  202 Pat		   Fay			      6000	72000	  20
  203 Susan		   Mavris		      6500	78000	  40
  204 Hermann		   Baer 		     10000     120000	  70
  205 Shelley		   Higgins		     12008     144096	 110
  206 William		   Gietz		      8300	99600	 110

107 rows selected.

SQL> select employee_id "Empno",first_name || ' ' || last_name "Full Name",salary "Monthly Sal", 
  2  salary*12 "Yearly Sal",department_id "deptno" from employees;

Empno Full Name 				     Monthly Sal Yearly Sal deptno
----- ---------------------------------------------- ----------- ---------- ------
  100 Steven King					   24000     288000	90
  101 Neena Kochhar					   17000     204000	90
  102 Lex De Haan					   17000     204000	90
  103 Alexander Hunold					    9000     108000	60
  104 Bruce Ernst					    6000      72000	60
  105 David Austin					    4800      57600	60
  106 Valli Pataballa					    4800      57600	60
  107 Diana Lorentz					    4200      50400	60
  108 Nancy Greenberg					   12008     144096    100
  109 Daniel Faviet					    9000     108000    100
  110 John Chen 					    8200      98400    100
  111 Ismael Sciarra					    7700      92400    100
  112 Jose Manuel Urman 				    7800      93600    100
  113 Luis Popp 					    6900      82800    100
  114 Den Raphaely					   11000     132000	30
  115 Alexander Khoo					    3100      37200	30
  116 Shelli Baida					    2900      34800	30
  117 Sigal Tobias					    2800      33600	30
  118 Guy Himuro					    2600      31200	30
  119 Karen Colmenares					    2500      30000	30
  120 Matthew Weiss					    8000      96000	50
  121 Adam Fripp					    8200      98400	50
  122 Payam Kaufling					    7900      94800	50
  123 Shanta Vollman					    6500      78000	50
  124 Kevin Mourgos					    5800      69600	50
  125 Julia Nayer					    3200      38400	50
  126 Irene Mikkilineni 				    2700      32400	50
  127 James Landry					    2400      28800	50
  128 Steven Markle					    2200      26400	50
  129 Laura Bissot					    3300      39600	50
  130 Mozhe Atkinson					    2800      33600	50
  131 James Marlow					    2500      30000	50
  132 TJ Olson						    2100      25200	50
  133 Jason Mallin					    3300      39600	50
  134 Michael Rogers					    2900      34800	50
  135 Ki Gee						    2400      28800	50
  136 Hazel Philtanker					    2200      26400	50
  137 Renske Ladwig					    3600      43200	50
  138 Stephen Stiles					    3200      38400	50
  139 John Seo						    2700      32400	50
  140 Joshua Patel					    2500      30000	50
  141 Trenna Rajs					    3500      42000	50
  142 Curtis Davies					    3100      37200	50
  143 Randall Matos					    2600      31200	50
  144 Peter Vargas					    2500      30000	50
  145 John Russell					   14000     168000	80
  146 Karen Partners					   13500     162000	80
  147 Alberto Errazuriz 				   12000     144000	80
  148 Gerald Cambrault					   11000     132000	80
  149 Eleni Zlotkey					   10500     126000	80
  150 Peter Tucker					   10000     120000	80
  151 David Bernstein					    9500     114000	80
  152 Peter Hall					    9000     108000	80
  153 Christopher Olsen 				    8000      96000	80
  154 Nanette Cambrault 				    7500      90000	80
  155 Oliver Tuvault					    7000      84000	80
  156 Janette King					   10000     120000	80
  157 Patrick Sully					    9500     114000	80
  158 Allan McEwen					    9000     108000	80
  159 Lindsey Smith					    8000      96000	80
  160 Louise Doran					    7500      90000	80
  161 Sarath Sewall					    7000      84000	80
  162 Clara Vishney					   10500     126000	80
  163 Danielle Greene					    9500     114000	80
  164 Mattea Marvins					    7200      86400	80
  165 David Lee 					    6800      81600	80
  166 Sundar Ande					    6400      76800	80
  167 Amit Banda					    6200      74400	80
  168 Lisa Ozer 					   11500     138000	80
  169 Harrison Bloom					   10000     120000	80
  170 Tayler Fox					    9600     115200	80
  171 William Smith					    7400      88800	80
  172 Elizabeth Bates					    7300      87600	80
  173 Sundita Kumar					    6100      73200	80
  174 Ellen Abel					   11000     132000	80
  175 Alyssa Hutton					    8800     105600	80
  176 Jonathon Taylor					    8600     103200	80
  177 Jack Livingston					    8400     100800	80
  178 Kimberely Grant					    7000      84000
  179 Charles Johnson					    6200      74400	80
  180 Winston Taylor					    3200      38400	50
  181 Jean Fleaur					    3100      37200	50
  182 Martha Sullivan					    2500      30000	50
  183 Girard Geoni					    2800      33600	50
  184 Nandita Sarchand					    4200      50400	50
  185 Alexis Bull					    4100      49200	50
  186 Julia Dellinger					    3400      40800	50
  187 Anthony Cabrio					    3000      36000	50
  188 Kelly Chung					    3800      45600	50
  189 Jennifer Dilly					    3600      43200	50
  190 Timothy Gates					    2900      34800	50
  191 Randall Perkins					    2500      30000	50
  192 Sarah Bell					    4000      48000	50
  193 Britney Everett					    3900      46800	50
  194 Samuel McCain					    3200      38400	50
  195 Vance Jones					    2800      33600	50
  196 Alana Walsh					    3100      37200	50
  197 Kevin Feeney					    3000      36000	50
  198 Donald OConnell					    2600      31200	50
  199 Douglas Grant					    2600      31200	50
  200 Jennifer Whalen					    4400      52800	10
  201 Michael Hartstein 				   13000     156000	20
  202 Pat Fay						    6000      72000	20
  203 Susan Mavris					    6500      78000	40
  204 Hermann Baer					   10000     120000	70
  205 Shelley Higgins					   12008     144096    110
  206 William Gietz					    8300      99600    110

107 rows selected.

SQL> select employee_id "Empno",first_name || ' ' || last_name "Full Name",salary "Monthly Sal",
  2  salary*12 "Yearly Sal",salary*.10 "PF",department_id "deptno" from employees;

Empno Full Name 				     Monthly Sal Yearly Sal	    PF deptno
----- ---------------------------------------------- ----------- ---------- ---------- ------
  100 Steven King					   24000     288000	  2400	   90
  101 Neena Kochhar					   17000     204000	  1700	   90
  102 Lex De Haan					   17000     204000	  1700	   90
  103 Alexander Hunold					    9000     108000	   900	   60
  104 Bruce Ernst					    6000      72000	   600	   60
  105 David Austin					    4800      57600	   480	   60
  106 Valli Pataballa					    4800      57600	   480	   60
  107 Diana Lorentz					    4200      50400	   420	   60
  108 Nancy Greenberg					   12008     144096	1200.8	  100
  109 Daniel Faviet					    9000     108000	   900	  100
  110 John Chen 					    8200      98400	   820	  100
  111 Ismael Sciarra					    7700      92400	   770	  100
  112 Jose Manuel Urman 				    7800      93600	   780	  100
  113 Luis Popp 					    6900      82800	   690	  100
  114 Den Raphaely					   11000     132000	  1100	   30
  115 Alexander Khoo					    3100      37200	   310	   30
  116 Shelli Baida					    2900      34800	   290	   30
  117 Sigal Tobias					    2800      33600	   280	   30
  118 Guy Himuro					    2600      31200	   260	   30
  119 Karen Colmenares					    2500      30000	   250	   30
  120 Matthew Weiss					    8000      96000	   800	   50
  121 Adam Fripp					    8200      98400	   820	   50
  122 Payam Kaufling					    7900      94800	   790	   50
  123 Shanta Vollman					    6500      78000	   650	   50
  124 Kevin Mourgos					    5800      69600	   580	   50
  125 Julia Nayer					    3200      38400	   320	   50
  126 Irene Mikkilineni 				    2700      32400	   270	   50
  127 James Landry					    2400      28800	   240	   50
  128 Steven Markle					    2200      26400	   220	   50
  129 Laura Bissot					    3300      39600	   330	   50
  130 Mozhe Atkinson					    2800      33600	   280	   50
  131 James Marlow					    2500      30000	   250	   50
  132 TJ Olson						    2100      25200	   210	   50
  133 Jason Mallin					    3300      39600	   330	   50
  134 Michael Rogers					    2900      34800	   290	   50
  135 Ki Gee						    2400      28800	   240	   50
  136 Hazel Philtanker					    2200      26400	   220	   50
  137 Renske Ladwig					    3600      43200	   360	   50
  138 Stephen Stiles					    3200      38400	   320	   50
  139 John Seo						    2700      32400	   270	   50
  140 Joshua Patel					    2500      30000	   250	   50
  141 Trenna Rajs					    3500      42000	   350	   50
  142 Curtis Davies					    3100      37200	   310	   50
  143 Randall Matos					    2600      31200	   260	   50
  144 Peter Vargas					    2500      30000	   250	   50
  145 John Russell					   14000     168000	  1400	   80
  146 Karen Partners					   13500     162000	  1350	   80
  147 Alberto Errazuriz 				   12000     144000	  1200	   80
  148 Gerald Cambrault					   11000     132000	  1100	   80
  149 Eleni Zlotkey					   10500     126000	  1050	   80
  150 Peter Tucker					   10000     120000	  1000	   80
  151 David Bernstein					    9500     114000	   950	   80
  152 Peter Hall					    9000     108000	   900	   80
  153 Christopher Olsen 				    8000      96000	   800	   80
  154 Nanette Cambrault 				    7500      90000	   750	   80
  155 Oliver Tuvault					    7000      84000	   700	   80
  156 Janette King					   10000     120000	  1000	   80
  157 Patrick Sully					    9500     114000	   950	   80
  158 Allan McEwen					    9000     108000	   900	   80
  159 Lindsey Smith					    8000      96000	   800	   80
  160 Louise Doran					    7500      90000	   750	   80
  161 Sarath Sewall					    7000      84000	   700	   80
  162 Clara Vishney					   10500     126000	  1050	   80
  163 Danielle Greene					    9500     114000	   950	   80
  164 Mattea Marvins					    7200      86400	   720	   80
  165 David Lee 					    6800      81600	   680	   80
  166 Sundar Ande					    6400      76800	   640	   80
  167 Amit Banda					    6200      74400	   620	   80
  168 Lisa Ozer 					   11500     138000	  1150	   80
  169 Harrison Bloom					   10000     120000	  1000	   80
  170 Tayler Fox					    9600     115200	   960	   80
  171 William Smith					    7400      88800	   740	   80
  172 Elizabeth Bates					    7300      87600	   730	   80
  173 Sundita Kumar					    6100      73200	   610	   80
  174 Ellen Abel					   11000     132000	  1100	   80
  175 Alyssa Hutton					    8800     105600	   880	   80
  176 Jonathon Taylor					    8600     103200	   860	   80
  177 Jack Livingston					    8400     100800	   840	   80
  178 Kimberely Grant					    7000      84000	   700
  179 Charles Johnson					    6200      74400	   620	   80
  180 Winston Taylor					    3200      38400	   320	   50
  181 Jean Fleaur					    3100      37200	   310	   50
  182 Martha Sullivan					    2500      30000	   250	   50
  183 Girard Geoni					    2800      33600	   280	   50
  184 Nandita Sarchand					    4200      50400	   420	   50
  185 Alexis Bull					    4100      49200	   410	   50
  186 Julia Dellinger					    3400      40800	   340	   50
  187 Anthony Cabrio					    3000      36000	   300	   50
  188 Kelly Chung					    3800      45600	   380	   50
  189 Jennifer Dilly					    3600      43200	   360	   50
  190 Timothy Gates					    2900      34800	   290	   50
  191 Randall Perkins					    2500      30000	   250	   50
  192 Sarah Bell					    4000      48000	   400	   50
  193 Britney Everett					    3900      46800	   390	   50
  194 Samuel McCain					    3200      38400	   320	   50
  195 Vance Jones					    2800      33600	   280	   50
  196 Alana Walsh					    3100      37200	   310	   50
  197 Kevin Feeney					    3000      36000	   300	   50
  198 Donald OConnell					    2600      31200	   260	   50
  199 Douglas Grant					    2600      31200	   260	   50
  200 Jennifer Whalen					    4400      52800	   440	   10
  201 Michael Hartstein 				   13000     156000	  1300	   20
  202 Pat Fay						    6000      72000	   600	   20
  203 Susan Mavris					    6500      78000	   650	   40
  204 Hermann Baer					   10000     120000	  1000	   70
  205 Shelley Higgins					   12008     144096	1200.8	  110
  206 William Gietz					    8300      99600	   830	  110

107 rows selected.

SQL> 


