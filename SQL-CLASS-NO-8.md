JOINING OF TABLES AND COMMENCEMENT OF DDL STATEMENTS IN SQL ;

SQL> select employee_id as "Empno",first_name || ' ' || last_name "Full Name",salary *12 "Annual Sal",
  2  department_id "Deptno",commission_pct "Compct",manager_id "Mangrid" from employees;

 Empno Full Name	    Annual Sal Deptno	  Compct    Mangrid
------ -------------------- ---------- ------ ---------- ----------
   100 Steven King		288000	   90
   101 Neena Kochhar		204000	   90			100
   102 Lex De Haan		204000	   90			100
   103 Alexander Hunold 	108000	   60			102
   104 Bruce Ernst		 72000	   60			103
   105 David Austin		 57600	   60			103
   106 Valli Pataballa		 57600	   60			103
   107 Diana Lorentz		 50400	   60			103
   108 Nancy Greenberg		144096	  100			101
   109 Daniel Faviet		108000	  100			108
   110 John Chen		 98400	  100			108
   111 Ismael Sciarra		 92400	  100			108
   112 Jose Manuel Urman	 93600	  100			108
   113 Luis Popp		 82800	  100			108
   114 Den Raphaely		132000	   30			100
   115 Alexander Khoo		 37200	   30			114
   116 Shelli Baida		 34800	   30			114
   117 Sigal Tobias		 33600	   30			114
   118 Guy Himuro		 31200	   30			114
   119 Karen Colmenares 	 30000	   30			114
   120 Matthew Weiss		 96000	   50			100
   121 Adam Fripp		 98400	   50			100
   122 Payam Kaufling		 94800	   50			100
   123 Shanta Vollman		 78000	   50			100
   124 Kevin Mourgos		 69600	   50			100
   125 Julia Nayer		 38400	   50			120
   126 Irene Mikkilineni	 32400	   50			120
   127 James Landry		 28800	   50			120
   128 Steven Markle		 26400	   50			120
   129 Laura Bissot		 39600	   50			121
   130 Mozhe Atkinson		 33600	   50			121
   131 James Marlow		 30000	   50			121
   132 TJ Olson 		 25200	   50			121
   133 Jason Mallin		 39600	   50			122
   134 Michael Rogers		 34800	   50			122
   135 Ki Gee			 28800	   50			122
   136 Hazel Philtanker 	 26400	   50			122
   137 Renske Ladwig		 43200	   50			123
   138 Stephen Stiles		 38400	   50			123
   139 John Seo 		 32400	   50			123
   140 Joshua Patel		 30000	   50			123
   141 Trenna Rajs		 42000	   50			124
   142 Curtis Davies		 37200	   50			124
   143 Randall Matos		 31200	   50			124
   144 Peter Vargas		 30000	   50			124
   145 John Russell		168000	   80	      .4	100
   146 Karen Partners		162000	   80	      .3	100
   147 Alberto Errazuriz	144000	   80	      .3	100
   148 Gerald Cambrault 	132000	   80	      .3	100
   149 Eleni Zlotkey		126000	   80	      .2	100
   150 Peter Tucker		120000	   80	      .3	145
   151 David Bernstein		114000	   80	     .25	145
   152 Peter Hall		108000	   80	     .25	145
   153 Christopher Olsen	 96000	   80	      .2	145
   154 Nanette Cambrault	 90000	   80	      .2	145
   155 Oliver Tuvault		 84000	   80	     .15	145
   156 Janette King		120000	   80	     .35	146
   157 Patrick Sully		114000	   80	     .35	146
   158 Allan McEwen		108000	   80	     .35	146
   159 Lindsey Smith		 96000	   80	      .3	146
   160 Louise Doran		 90000	   80	      .3	146
   161 Sarath Sewall		 84000	   80	     .25	146
   162 Clara Vishney		126000	   80	     .25	147
   163 Danielle Greene		114000	   80	     .15	147
   164 Mattea Marvins		 86400	   80	      .1	147
   165 David Lee		 81600	   80	      .1	147
   166 Sundar Ande		 76800	   80	      .1	147
   167 Amit Banda		 74400	   80	      .1	147
   168 Lisa Ozer		138000	   80	     .25	148
   169 Harrison Bloom		120000	   80	      .2	148
   170 Tayler Fox		115200	   80	      .2	148
   171 William Smith		 88800	   80	     .15	148
   172 Elizabeth Bates		 87600	   80	     .15	148
   173 Sundita Kumar		 73200	   80	      .1	148
   174 Ellen Abel		132000	   80	      .3	149
   175 Alyssa Hutton		105600	   80	     .25	149
   176 Jonathon Taylor		103200	   80	      .2	149
   177 Jack Livingston		100800	   80	      .2	149
   178 Kimberely Grant		 84000		     .15	149
   179 Charles Johnson		 74400	   80	      .1	149
   180 Winston Taylor		 38400	   50			120
   181 Jean Fleaur		 37200	   50			120
   182 Martha Sullivan		 30000	   50			120
   183 Girard Geoni		 33600	   50			120
   184 Nandita Sarchand 	 50400	   50			121
   185 Alexis Bull		 49200	   50			121
   186 Julia Dellinger		 40800	   50			121
   187 Anthony Cabrio		 36000	   50			121
   188 Kelly Chung		 45600	   50			122
   189 Jennifer Dilly		 43200	   50			122
   190 Timothy Gates		 34800	   50			122
   191 Randall Perkins		 30000	   50			122
   192 Sarah Bell		 48000	   50			123
   193 Britney Everett		 46800	   50			123
   194 Samuel McCain		 38400	   50			123
   195 Vance Jones		 33600	   50			123
   196 Alana Walsh		 37200	   50			124
   197 Kevin Feeney		 36000	   50			124
   198 Donald OConnell		 31200	   50			124
   199 Douglas Grant		 31200	   50			124
   200 Jennifer Whalen		 52800	   10			101
   201 Michael Hartstein	156000	   20			100
   202 Pat Fay			 72000	   20			201
   203 Susan Mavris		 78000	   40			101
   204 Hermann Baer		120000	   70			101
   205 Shelley Higgins		144096	  110			101
   206 William Gietz		 99600	  110			205

107 rows selected.

SQL> SQL> select employee_id as "Empno",first_name,last_name,concat(Rpad(first_name,length(first_name)+2),
  2  last_name) "Full Name",salary*12 "Yearly Sal",department_id "Deptno",commission_pct "Compct",
  3  manager_id "Mangrid" from employees;

 Empno FIRST_NAME      LAST_NAME       Full Name	    Yearly Sal Deptno	  Compct    Mangrid
------ --------------- --------------- -------------------- ---------- ------ ---------- ----------
   100 Steven	       King	       Steven  King		288000	   90
   101 Neena	       Kochhar	       Neena  Kochhar		204000	   90			100
   102 Lex	       De Haan	       Lex  De Haan		204000	   90			100
   103 Alexander       Hunold	       Alexander  Hunold	108000	   60			102
   104 Bruce	       Ernst	       Bruce  Ernst		 72000	   60			103
   105 David	       Austin	       David  Austin		 57600	   60			103
   106 Valli	       Pataballa       Valli  Pataballa 	 57600	   60			103
   107 Diana	       Lorentz	       Diana  Lorentz		 50400	   60			103
   108 Nancy	       Greenberg       Nancy  Greenberg 	144096	  100			101
   109 Daniel	       Faviet	       Daniel  Faviet		108000	  100			108
   110 John	       Chen	       John  Chen		 98400	  100			108
   111 Ismael	       Sciarra	       Ismael  Sciarra		 92400	  100			108
   112 Jose Manuel     Urman	       Jose Manuel  Urman	 93600	  100			108
   113 Luis	       Popp	       Luis  Popp		 82800	  100			108
   114 Den	       Raphaely        Den  Raphaely		132000	   30			100
   115 Alexander       Khoo	       Alexander  Khoo		 37200	   30			114
   116 Shelli	       Baida	       Shelli  Baida		 34800	   30			114
   117 Sigal	       Tobias	       Sigal  Tobias		 33600	   30			114
   118 Guy	       Himuro	       Guy  Himuro		 31200	   30			114
   119 Karen	       Colmenares      Karen  Colmenares	 30000	   30			114
   120 Matthew	       Weiss	       Matthew	Weiss		 96000	   50			100
   121 Adam	       Fripp	       Adam  Fripp		 98400	   50			100
   122 Payam	       Kaufling        Payam  Kaufling		 94800	   50			100
   123 Shanta	       Vollman	       Shanta  Vollman		 78000	   50			100
   124 Kevin	       Mourgos	       Kevin  Mourgos		 69600	   50			100
   125 Julia	       Nayer	       Julia  Nayer		 38400	   50			120
   126 Irene	       Mikkilineni     Irene  Mikkilineni	 32400	   50			120
   127 James	       Landry	       James  Landry		 28800	   50			120
   128 Steven	       Markle	       Steven  Markle		 26400	   50			120
   129 Laura	       Bissot	       Laura  Bissot		 39600	   50			121
   130 Mozhe	       Atkinson        Mozhe  Atkinson		 33600	   50			121
   131 James	       Marlow	       James  Marlow		 30000	   50			121
   132 TJ	       Olson	       TJ  Olson		 25200	   50			121
   133 Jason	       Mallin	       Jason  Mallin		 39600	   50			122
   134 Michael	       Rogers	       Michael	Rogers		 34800	   50			122
   135 Ki	       Gee	       Ki  Gee			 28800	   50			122
   136 Hazel	       Philtanker      Hazel  Philtanker	 26400	   50			122
   137 Renske	       Ladwig	       Renske  Ladwig		 43200	   50			123
   138 Stephen	       Stiles	       Stephen	Stiles		 38400	   50			123
   139 John	       Seo	       John  Seo		 32400	   50			123
   140 Joshua	       Patel	       Joshua  Patel		 30000	   50			123
   141 Trenna	       Rajs	       Trenna  Rajs		 42000	   50			124
   142 Curtis	       Davies	       Curtis  Davies		 37200	   50			124
   143 Randall	       Matos	       Randall	Matos		 31200	   50			124
   144 Peter	       Vargas	       Peter  Vargas		 30000	   50			124
   145 John	       Russell	       John  Russell		168000	   80	      .4	100
   146 Karen	       Partners        Karen  Partners		162000	   80	      .3	100
   147 Alberto	       Errazuriz       Alberto	Errazuriz	144000	   80	      .3	100
   148 Gerald	       Cambrault       Gerald  Cambrault	132000	   80	      .3	100
   149 Eleni	       Zlotkey	       Eleni  Zlotkey		126000	   80	      .2	100
   150 Peter	       Tucker	       Peter  Tucker		120000	   80	      .3	145
   151 David	       Bernstein       David  Bernstein 	114000	   80	     .25	145
   152 Peter	       Hall	       Peter  Hall		108000	   80	     .25	145
   153 Christopher     Olsen	       Christopher  Olsen	 96000	   80	      .2	145
   154 Nanette	       Cambrault       Nanette	Cambrault	 90000	   80	      .2	145
   155 Oliver	       Tuvault	       Oliver  Tuvault		 84000	   80	     .15	145
   156 Janette	       King	       Janette	King		120000	   80	     .35	146
   157 Patrick	       Sully	       Patrick	Sully		114000	   80	     .35	146
   158 Allan	       McEwen	       Allan  McEwen		108000	   80	     .35	146
   159 Lindsey	       Smith	       Lindsey	Smith		 96000	   80	      .3	146
   160 Louise	       Doran	       Louise  Doran		 90000	   80	      .3	146
   161 Sarath	       Sewall	       Sarath  Sewall		 84000	   80	     .25	146
   162 Clara	       Vishney	       Clara  Vishney		126000	   80	     .25	147
   163 Danielle        Greene	       Danielle  Greene 	114000	   80	     .15	147
   164 Mattea	       Marvins	       Mattea  Marvins		 86400	   80	      .1	147
   165 David	       Lee	       David  Lee		 81600	   80	      .1	147
   166 Sundar	       Ande	       Sundar  Ande		 76800	   80	      .1	147
   167 Amit	       Banda	       Amit  Banda		 74400	   80	      .1	147
   168 Lisa	       Ozer	       Lisa  Ozer		138000	   80	     .25	148
   169 Harrison        Bloom	       Harrison  Bloom		120000	   80	      .2	148
   170 Tayler	       Fox	       Tayler  Fox		115200	   80	      .2	148
   171 William	       Smith	       William	Smith		 88800	   80	     .15	148
   172 Elizabeth       Bates	       Elizabeth  Bates 	 87600	   80	     .15	148
   173 Sundita	       Kumar	       Sundita	Kumar		 73200	   80	      .1	148
   174 Ellen	       Abel	       Ellen  Abel		132000	   80	      .3	149
   175 Alyssa	       Hutton	       Alyssa  Hutton		105600	   80	     .25	149
   176 Jonathon        Taylor	       Jonathon  Taylor 	103200	   80	      .2	149
   177 Jack	       Livingston      Jack  Livingston 	100800	   80	      .2	149
   178 Kimberely       Grant	       Kimberely  Grant 	 84000		     .15	149
   179 Charles	       Johnson	       Charles	Johnson 	 74400	   80	      .1	149
   180 Winston	       Taylor	       Winston	Taylor		 38400	   50			120
   181 Jean	       Fleaur	       Jean  Fleaur		 37200	   50			120
   182 Martha	       Sullivan        Martha  Sullivan 	 30000	   50			120
   183 Girard	       Geoni	       Girard  Geoni		 33600	   50			120
   184 Nandita	       Sarchand        Nandita	Sarchand	 50400	   50			121
   185 Alexis	       Bull	       Alexis  Bull		 49200	   50			121
   186 Julia	       Dellinger       Julia  Dellinger 	 40800	   50			121
   187 Anthony	       Cabrio	       Anthony	Cabrio		 36000	   50			121
   188 Kelly	       Chung	       Kelly  Chung		 45600	   50			122
   189 Jennifer        Dilly	       Jennifer  Dilly		 43200	   50			122
   190 Timothy	       Gates	       Timothy	Gates		 34800	   50			122
   191 Randall	       Perkins	       Randall	Perkins 	 30000	   50			122
   192 Sarah	       Bell	       Sarah  Bell		 48000	   50			123
   193 Britney	       Everett	       Britney	Everett 	 46800	   50			123
   194 Samuel	       McCain	       Samuel  McCain		 38400	   50			123
   195 Vance	       Jones	       Vance  Jones		 33600	   50			123
   196 Alana	       Walsh	       Alana  Walsh		 37200	   50			124
   197 Kevin	       Feeney	       Kevin  Feeney		 36000	   50			124
   198 Donald	       OConnell        Donald  OConnell 	 31200	   50			124
   199 Douglas	       Grant	       Douglas	Grant		 31200	   50			124
   200 Jennifer        Whalen	       Jennifer  Whalen 	 52800	   10			101
   201 Michael	       Hartstein       Michael	Hartstein	156000	   20			100
   202 Pat	       Fay	       Pat  Fay 		 72000	   20			201
   203 Susan	       Mavris	       Susan  Mavris		 78000	   40			101
   204 Hermann	       Baer	       Hermann	Baer		120000	   70			101
   205 Shelley	       Higgins	       Shelley	Higgins 	144096	  110			101
   206 William	       Gietz	       William	Gietz		 99600	  110			205

107 rows selected.

**SQL> SELF JOIN**

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.manager_id,d.first_name "Manager Name" 
  2  from employees e inner join employees d on e.manager_id=d.employee_id order by e.employee_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY MANAGER_ID Manager Name
----------- --------------- --------------- ---------- ---------- --------------------
	101 Neena	    Kochhar		 17000	      100 Steven
	102 Lex 	    De Haan		 17000	      100 Steven
	103 Alexander	    Hunold		  9000	      102 Lex
	104 Bruce	    Ernst		  6000	      103 Alexander
	105 David	    Austin		  4800	      103 Alexander
	106 Valli	    Pataballa		  4800	      103 Alexander
	107 Diana	    Lorentz		  4200	      103 Alexander
	108 Nancy	    Greenberg		 12008	      101 Neena
	109 Daniel	    Faviet		  9000	      108 Nancy
	110 John	    Chen		  8200	      108 Nancy
	111 Ismael	    Sciarra		  7700	      108 Nancy
	112 Jose Manuel     Urman		  7800	      108 Nancy
	113 Luis	    Popp		  6900	      108 Nancy
	114 Den 	    Raphaely		 11000	      100 Steven
	115 Alexander	    Khoo		  3100	      114 Den
	116 Shelli	    Baida		  2900	      114 Den
	117 Sigal	    Tobias		  2800	      114 Den
	118 Guy 	    Himuro		  2600	      114 Den
	119 Karen	    Colmenares		  2500	      114 Den
	120 Matthew	    Weiss		  8000	      100 Steven
	121 Adam	    Fripp		  8200	      100 Steven
	122 Payam	    Kaufling		  7900	      100 Steven
	123 Shanta	    Vollman		  6500	      100 Steven
	124 Kevin	    Mourgos		  5800	      100 Steven
	125 Julia	    Nayer		  3200	      120 Matthew
	126 Irene	    Mikkilineni 	  2700	      120 Matthew
	127 James	    Landry		  2400	      120 Matthew
	128 Steven	    Markle		  2200	      120 Matthew
	129 Laura	    Bissot		  3300	      121 Adam
	130 Mozhe	    Atkinson		  2800	      121 Adam
	131 James	    Marlow		  2500	      121 Adam
	132 TJ		    Olson		  2100	      121 Adam
	133 Jason	    Mallin		  3300	      122 Payam
	134 Michael	    Rogers		  2900	      122 Payam
	135 Ki		    Gee 		  2400	      122 Payam
	136 Hazel	    Philtanker		  2200	      122 Payam
	137 Renske	    Ladwig		  3600	      123 Shanta
	138 Stephen	    Stiles		  3200	      123 Shanta
	139 John	    Seo 		  2700	      123 Shanta
	140 Joshua	    Patel		  2500	      123 Shanta
	141 Trenna	    Rajs		  3500	      124 Kevin
	142 Curtis	    Davies		  3100	      124 Kevin
	143 Randall	    Matos		  2600	      124 Kevin
	144 Peter	    Vargas		  2500	      124 Kevin
	145 John	    Russell		 14000	      100 Steven
	146 Karen	    Partners		 13500	      100 Steven
	147 Alberto	    Errazuriz		 12000	      100 Steven
	148 Gerald	    Cambrault		 11000	      100 Steven
	149 Eleni	    Zlotkey		 10500	      100 Steven
	150 Peter	    Tucker		 10000	      145 John
	151 David	    Bernstein		  9500	      145 John
	152 Peter	    Hall		  9000	      145 John
	153 Christopher     Olsen		  8000	      145 John
	154 Nanette	    Cambrault		  7500	      145 John
	155 Oliver	    Tuvault		  7000	      145 John
	156 Janette	    King		 10000	      146 Karen
	157 Patrick	    Sully		  9500	      146 Karen
	158 Allan	    McEwen		  9000	      146 Karen
	159 Lindsey	    Smith		  8000	      146 Karen
	160 Louise	    Doran		  7500	      146 Karen
	161 Sarath	    Sewall		  7000	      146 Karen
	162 Clara	    Vishney		 10500	      147 Alberto
	163 Danielle	    Greene		  9500	      147 Alberto
	164 Mattea	    Marvins		  7200	      147 Alberto
	165 David	    Lee 		  6800	      147 Alberto
	166 Sundar	    Ande		  6400	      147 Alberto
	167 Amit	    Banda		  6200	      147 Alberto
	168 Lisa	    Ozer		 11500	      148 Gerald
	169 Harrison	    Bloom		 10000	      148 Gerald
	170 Tayler	    Fox 		  9600	      148 Gerald
	171 William	    Smith		  7400	      148 Gerald
	172 Elizabeth	    Bates		  7300	      148 Gerald
	173 Sundita	    Kumar		  6100	      148 Gerald
	174 Ellen	    Abel		 11000	      149 Eleni
	175 Alyssa	    Hutton		  8800	      149 Eleni
	176 Jonathon	    Taylor		  8600	      149 Eleni
	177 Jack	    Livingston		  8400	      149 Eleni
	178 Kimberely	    Grant		  7000	      149 Eleni
	179 Charles	    Johnson		  6200	      149 Eleni
	180 Winston	    Taylor		  3200	      120 Matthew
	181 Jean	    Fleaur		  3100	      120 Matthew
	182 Martha	    Sullivan		  2500	      120 Matthew
	183 Girard	    Geoni		  2800	      120 Matthew
	184 Nandita	    Sarchand		  4200	      121 Adam
	185 Alexis	    Bull		  4100	      121 Adam
	186 Julia	    Dellinger		  3400	      121 Adam
	187 Anthony	    Cabrio		  3000	      121 Adam
	188 Kelly	    Chung		  3800	      122 Payam
	189 Jennifer	    Dilly		  3600	      122 Payam
	190 Timothy	    Gates		  2900	      122 Payam
	191 Randall	    Perkins		  2500	      122 Payam
	192 Sarah	    Bell		  4000	      123 Shanta
	193 Britney	    Everett		  3900	      123 Shanta
	194 Samuel	    McCain		  3200	      123 Shanta
	195 Vance	    Jones		  2800	      123 Shanta
	196 Alana	    Walsh		  3100	      124 Kevin
	197 Kevin	    Feeney		  3000	      124 Kevin
	198 Donald	    OConnell		  2600	      124 Kevin
	199 Douglas	    Grant		  2600	      124 Kevin
	200 Jennifer	    Whalen		  4400	      101 Neena
	201 Michael	    Hartstein		 13000	      100 Steven
	202 Pat 	    Fay 		  6000	      201 Michael
	203 Susan	    Mavris		  6500	      101 Neena
	204 Hermann	    Baer		 10000	      101 Neena
	205 Shelley	    Higgins		 12008	      101 Neena
	206 William	    Gietz		  8300	      205 Shelley

106 rows selected.

SQL> TO FIND OUT THOSE EMPLOYEES WHO ARE HAVING THEIR SALARY MORE FORM THEIR RESPECTIVE MANAGER;

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.manager_id,d.first_name "Manager Name",
  2  d.salary "Manager Salary" from employees e inner join employees d on e.manager_id=d.employee_id
  3  where e.salary > d.salary order by e.employee_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY MANAGER_ID Manager Name	       Manager Salary
----------- --------------- --------------- ---------- ---------- -------------------- --------------
	168 Lisa	    Ozer		 11500	      148 Gerald			11000
	174 Ellen	    Abel		 11000	      149 Eleni 			10500

2 rows selected.

**DDL STATEMENTS:--**

TO CREATE ANY TABLE OR VIEW WE NEED TO USE DDL STATEMENTS:--

SQL> create table babai
  2  (
  3  empno number(5),
  4  empname varchar2(20),
  5  salary number(6)
  6  );

Table created.

SQL> select * from tab;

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
BABAI		     TABLE

9 rows selected.

SQL> MODIFICATION OF TABLE AFTER CREATION ;

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(20)
 SALARY 												    NUMBER(6)

SQL> alter table babai add department_no number(6);

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(20)
 SALARY 												    NUMBER(6)
 DEPARTMENT_NO												    NUMBER(6)

SQL> alter table babai add first_name varchar2(30),last_name varchar2(20);
alter table babai add first_name varchar2(30),last_name varchar2(20)
                                             *
ERROR at line 1:
ORA-01735: invalid ALTER TABLE option


SQL> alter table babai add first_name varchar2(30);

Table altered.

SQL> alter table babai add last_name varchar2(20);

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(20)
 SALARY 												    NUMBER(6)
 DEPARTMENT_NO												    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(20)

SQL>  SQL> alter table babai rename column salary to Sal;

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(20)
 SAL													    NUMBER(6)
 DEPARTMENT_NO												    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(20)

SQL> 
SQL> alter table babai modify empname varchar2(25);

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(25)
 SAL													    NUMBER(6)
 DEPARTMENT_NO												    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(20)

SQL> alter table babai drop column  DEPARTMENT_NO;

Table altered.

SQL> desc babai;
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 EMPNAME												    VARCHAR2(25)
 SAL													    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(20)

SQL> alter table babai add department_no number(4);

Table altered.

SQL> 

SQL> alter table babai drop column empname;

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 SAL													    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(20)
 DEPARTMENT_NO												    NUMBER(4)

SQL> insert into babai(empno,sal,first_name,last_name,department_no) values (2,10000,'Raj','Das',50);

1 row created.

SQL> select * from babai;

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50

1 row selected.

SQL> 
SQL> insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
  2  '&last_name',&deptno);
Enter value for no: 3
Enter value for sal: 15000
Enter value for first_name: Amit
old   1: insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
new   1: insert into babai(empno,sal,first_name,last_name,department_no) values (3,15000,'Amit',
Enter value for last_name: Roy
Enter value for deptno: 60
old   2: '&last_name',&deptno)
new   2: 'Roy',60)

1 row created.

SQL> select * from babai;

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60

2 rows selected.

SQL> /

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60

2 rows selected.

SQL> r
  1* select * from babai

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60

2 rows selected.

SQL> insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
  2  '&last_name',&deptno);
Enter value for no: 4
Enter value for sal: 12000
Enter value for first_name: Rakesh
old   1: insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
new   1: insert into babai(empno,sal,first_name,last_name,department_no) values (4,12000,'Rakesh',
Enter value for last_name: Sangvi
Enter value for deptno: 52
old   2: '&last_name',&deptno)
new   2: 'Sangvi',52)

1 row created.

SQL> /
Enter value for no: 5
Enter value for sal: 16000
Enter value for first_name: Tapan
old   1: insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
new   1: insert into babai(empno,sal,first_name,last_name,department_no) values (5,16000,'Tapan',
Enter value for last_name: Dey
Enter value for deptno: 54
old   2: '&last_name',&deptno)
new   2: 'Dey',54)

1 row created.

SQL> /      
Enter value for no: 6
Enter value for sal: 12500
Enter value for first_name: Sanjay
old   1: insert into babai(empno,sal,first_name,last_name,department_no) values (&no,&sal,'&first_name',
new   1: insert into babai(empno,sal,first_name,last_name,department_no) values (6,12500,'Sanjay',
Enter value for last_name: Mukherjee
Enter value for deptno: 58
old   2: '&last_name',&deptno)
new   2: 'Mukherjee',58)

1 row created.

SQL> select * from babai;

 EMPNO	      SAL FIRST_NAME	  LAST_NAME	  DEPARTMENT_NO
------ ---------- --------------- --------------- -------------
     2	    10000 Raj		  Das			     50
     3	    15000 Amit		  Roy			     60
     4	    12000 Rakesh	  Sangvi		     52
     5	    16000 Tapan 	  Dey			     54
     6	    12500 Sanjay	  Mukherjee		     58

5 rows selected.

SQL> 
SQL> alter table babai modify first_name varchar2(30);

Table altered.

SQL> alter table babai modify last_name varchar2(25);

Table altered.

SQL> desc babai
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPNO													    NUMBER(5)
 SAL													    NUMBER(6)
 FIRST_NAME												    VARCHAR2(30)
 LAST_NAME												    VARCHAR2(25)
 DEPARTMENT_NO												    NUMBER(4)

SQL> 







