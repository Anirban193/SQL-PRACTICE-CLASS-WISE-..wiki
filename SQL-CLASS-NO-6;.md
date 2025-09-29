CONTINUATION OF SQL FUNCTIONS FROM CLASS 5;


SQL> select employee_id,first_name,last_name from employees where extract(year from sysdate)-extract
  2  (year from hire_date)>=15;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME
----------- --------------- ---------------
	100 Steven	    King
	101 Neena	    Kochhar
	102 Lex 	    De Haan
	103 Alexander	    Hunold
	104 Bruce	    Ernst
	105 David	    Austin
	106 Valli	    Pataballa
	107 Diana	    Lorentz
	108 Nancy	    Greenberg
	109 Daniel	    Faviet
	110 John	    Chen
	111 Ismael	    Sciarra
	112 Jose Manuel     Urman
	113 Luis	    Popp
	114 Den 	    Raphaely
	115 Alexander	    Khoo
	116 Shelli	    Baida
	117 Sigal	    Tobias
	118 Guy 	    Himuro
	119 Karen	    Colmenares
	120 Matthew	    Weiss
	121 Adam	    Fripp
	122 Payam	    Kaufling
	123 Shanta	    Vollman
	124 Kevin	    Mourgos
	125 Julia	    Nayer
	126 Irene	    Mikkilineni
	127 James	    Landry
	128 Steven	    Markle
	129 Laura	    Bissot
	130 Mozhe	    Atkinson
	131 James	    Marlow
	132 TJ		    Olson
	133 Jason	    Mallin
	134 Michael	    Rogers
	135 Ki		    Gee
	136 Hazel	    Philtanker
	137 Renske	    Ladwig
	138 Stephen	    Stiles
	139 John	    Seo
	140 Joshua	    Patel
	141 Trenna	    Rajs
	142 Curtis	    Davies
	143 Randall	    Matos
	144 Peter	    Vargas
	145 John	    Russell
	146 Karen	    Partners
	147 Alberto	    Errazuriz
	148 Gerald	    Cambrault
	149 Eleni	    Zlotkey
	150 Peter	    Tucker
	151 David	    Bernstein
	152 Peter	    Hall
	153 Christopher     Olsen
	154 Nanette	    Cambrault
	155 Oliver	    Tuvault
	156 Janette	    King
	157 Patrick	    Sully
	158 Allan	    McEwen
	159 Lindsey	    Smith
	160 Louise	    Doran
	161 Sarath	    Sewall
	162 Clara	    Vishney
	163 Danielle	    Greene
	164 Mattea	    Marvins
	165 David	    Lee
	166 Sundar	    Ande
	167 Amit	    Banda
	168 Lisa	    Ozer
	169 Harrison	    Bloom
	170 Tayler	    Fox
	171 William	    Smith
	172 Elizabeth	    Bates
	173 Sundita	    Kumar
	174 Ellen	    Abel
	175 Alyssa	    Hutton
	176 Jonathon	    Taylor
	177 Jack	    Livingston
	178 Kimberely	    Grant
	179 Charles	    Johnson
	180 Winston	    Taylor
	181 Jean	    Fleaur
	182 Martha	    Sullivan
	183 Girard	    Geoni
	184 Nandita	    Sarchand
	185 Alexis	    Bull
	186 Julia	    Dellinger
	187 Anthony	    Cabrio
	188 Kelly	    Chung
	189 Jennifer	    Dilly
	190 Timothy	    Gates
	191 Randall	    Perkins
	192 Sarah	    Bell
	193 Britney	    Everett
	194 Samuel	    McCain
	195 Vance	    Jones
	196 Alana	    Walsh
	197 Kevin	    Feeney
	198 Donald	    OConnell
	199 Douglas	    Grant
	200 Jennifer	    Whalen
	201 Michael	    Hartstein
	202 Pat 	    Fay
	203 Susan	    Mavris
	204 Hermann	    Baer
	205 Shelley	    Higgins
	206 William	    Gietz

107 rows selected.

SQL> select employee_id,first_name,last_name from employees where extract(year from sysdate)-extract
  2  (year from hire_date)>=25;

no rows selected

SQL> select employee_id,first_name,last_name from employees where extract(year from sysdate)-extract
  2  (year from hire_date)>=20 order by first_name;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME
----------- --------------- ---------------
	121 Adam	    Fripp
	147 Alberto	    Errazuriz
	115 Alexander	    Khoo
	185 Alexis	    Bull
	158 Allan	    McEwen
	175 Alyssa	    Hutton
	193 Britney	    Everett
	162 Clara	    Vishney
	142 Curtis	    Davies
	109 Daniel	    Faviet
	105 David	    Austin
	151 David	    Bernstein
	114 Den 	    Raphaely
	174 Ellen	    Abel
	204 Hermann	    Baer
	111 Ismael	    Sciarra
	131 James	    Marlow
	156 Janette	    King
	133 Jason	    Mallin
	200 Jennifer	    Whalen
	189 Jennifer	    Dilly
	145 John	    Russell
	110 John	    Chen
	125 Julia	    Nayer
	146 Karen	    Partners
	188 Kelly	    Chung
	129 Laura	    Bissot
	102 Lex 	    De Haan
	159 Lindsey	    Smith
	168 Lisa	    Ozer
	160 Louise	    Doran
	120 Matthew	    Weiss
	201 Michael	    Hartstein
	130 Mozhe	    Atkinson
	108 Nancy	    Greenberg
	184 Nandita	    Sarchand
	101 Neena	    Kochhar
	202 Pat 	    Fay
	157 Patrick	    Sully
	122 Payam	    Kaufling
	152 Peter	    Hall
	150 Peter	    Tucker
	137 Renske	    Ladwig
	192 Sarah	    Bell
	123 Shanta	    Vollman
	205 Shelley	    Higgins
	116 Shelli	    Baida
	117 Sigal	    Tobias
	138 Stephen	    Stiles
	100 Steven	    King
	203 Susan	    Mavris
	141 Trenna	    Rajs
	206 William	    Gietz

53 rows selected.

SQL> SQL> select count(*),department_id from employees group by department_id;

  COUNT(*) DEPARTMENT_ID
---------- -------------
	45	      50
	 1	      40
	 2	     110
	 3	      90
	 6	      30
	 1	      70
	 1
	 1	      10
	 2	      20
	 5	      60
	 6	     100
	34	      80

12 rows selected.

SQL> 
SQL> select department_id,sum(salary) from employees group by department_id;

DEPARTMENT_ID SUM(SALARY)
------------- -----------
	   50	   156400
	   40	     6500
	  110	    20308
	   90	    58000
	   30	    24900
	   70	    10000
		     7000
	   10	     4400
	   20	    19000
	   60	    28800
	  100	    51608
	   80	   304500

12 rows selected.

SQL> 
SQL> select department_id,max(salary) from employees group by department_id;

DEPARTMENT_ID MAX(SALARY)
------------- -----------
	   50	     8200
	   40	     6500
	  110	    12008
	   90	    24000
	   30	    11000
	   70	    10000
		     7000
	   10	     4400
	   20	    13000
	   60	     9000
	  100	    12008
	   80	    14000

12 rows selected.

SQL> 
SQL> select department_id,min(salary) from employees group by department_id;

DEPARTMENT_ID MIN(SALARY)
------------- -----------
	   50	     2100
	   40	     6500
	  110	     8300
	   90	    17000
	   30	     2500
	   70	    10000
		     7000
	   10	     4400
	   20	     6000
	   60	     4200
	  100	     6900
	   80	     6100

12 rows selected.

SQL> select department_id,avg(salary) from employees group by department_id;

DEPARTMENT_ID AVG(SALARY)
------------- -----------
	   50  3475.55556
	   40	     6500
	  110	    10154
	   90  19333.3333
	   30	     4150
	   70	    10000
		     7000
	   10	     4400
	   20	     9500
	   60	     5760
	  100  8601.33333
	   80  8955.88235

12 rows selected.

SQL> 
SQL> select max(salary) from employees;

MAX(SALARY)
-----------
      24000

1 row selected.


SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct" from employees where salary=24000;

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct
------ --------------- --------------- -------------------- ------ ----------
   100 Steven	       King	       Steven  King		90

1 row selected.

SQL> 
SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct" from employees where salary = 
  3  (select max(salary) from employees);

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct
------ --------------- --------------- -------------------- ------ ----------
   100 Steven	       King	       Steven  King		90

1 row selected.

SQL> 

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct" from employees where salary =
  3  (select min(salary) from employees);

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct
------ --------------- --------------- -------------------- ------ ----------
   132 TJ	       Olson	       TJ  Olson		50

1 row selected.


SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct" from employees where salary =
  3  (select avg(salary) from employees);

no rows selected

HOW TO FIND OUT THE SECOND HIGHEST SALARY EARNED AFTER THE HIGHEST SALARY;


SQL> select max(salary) from employees where salary <(select max(salary) from employees);

MAX(SALARY)
-----------
      17000

1 row selected.

SQL>

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct" from employees where salary =
  3  (select max(salary) from employees where salary <(select max(salary) from employees));

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct
------ --------------- --------------- -------------------- ------ ----------
   101 Neena	       Kochhar	       Neena  Kochhar		90
   102 Lex	       De Haan	       Lex  De Haan		90

2 rows selected.

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct",salary from employees where salary =(select max(salary) from employees where salary <(select max(salary) from employees));

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct	  SALARY
------ --------------- --------------- -------------------- ------ ---------- ----------
   101 Neena	       Kochhar	       Neena  Kochhar		90		   17000
   102 Lex	       De Haan	       Lex  De Haan		90		   17000

2 rows selected.

SQL> 
TO FIND OUT THE THIRD HIGHEST SALARY FROM THE EMPLOYEES;

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct",salary from employees where salary
  3  =(select max(salary) from employees where salary <(select max(salary) from employees where salary
  4  <(select max(salary) from employees)));

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct	  SALARY
------ --------------- --------------- -------------------- ------ ---------- ----------
   145 John	       Russell	       John  Russell		80	   .4	   14000

1 row selected.

TO FIND OUT THE PERSON WHO IS EARNING THE MAXIMUM SALARY IN THEIR RESPECTIVE DEPARTMENT;

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",department_id "Deptno",commission_pct "Compct",salary from employees where
  3  (department_id,salary) in (select department_id,max(salary) from employees group by department_id);

 Empno FIRST_NAME      LAST_NAME       Full Name	    Deptno     Compct	  SALARY
------ --------------- --------------- -------------------- ------ ---------- ----------
   121 Adam	       Fripp	       Adam  Fripp		50		    8200
   203 Susan	       Mavris	       Susan  Mavris		40		    6500
   205 Shelley	       Higgins	       Shelley	Higgins        110		   12008
   100 Steven	       King	       Steven  King		90		   24000
   114 Den	       Raphaely        Den  Raphaely		30		   11000
   204 Hermann	       Baer	       Hermann	Baer		70		   10000
   200 Jennifer        Whalen	       Jennifer  Whalen 	10		    4400
   201 Michael	       Hartstein       Michael	Hartstein	20		   13000
   103 Alexander       Hunold	       Alexander  Hunold	60		    9000
   108 Nancy	       Greenberg       Nancy  Greenberg        100		   12008
   145 John	       Russell	       John  Russell		80	   .4	   14000

11 rows selected.

SQL> 2ND WAY OF WRITING THE SAME QUERY OF ABOVE;

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,max(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  =sal;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   100 Steven	       King	       Steven  King			    24000	     90
   103 Alexander       Hunold	       Alexander  Hunold		     9000	     60
   108 Nancy	       Greenberg       Nancy  Greenberg 		    12008	    100
   114 Den	       Raphaely        Den  Raphaely			    11000	     30
   121 Adam	       Fripp	       Adam  Fripp			     8200	     50
   145 John	       Russell	       John  Russell		    .4	    14000	     80
   200 Jennifer        Whalen	       Jennifer  Whalen 		     4400	     10
   201 Michael	       Hartstein       Michael	Hartstein		    13000	     20
   203 Susan	       Mavris	       Susan  Mavris			     6500	     40
   204 Hermann	       Baer	       Hermann	Baer			    10000	     70
   205 Shelley	       Higgins	       Shelley	Higgins 		    12008	    110

11 rows selected.

SQL> TO FIND OUT THE PERSON WHO IS EARNING THE MINIMUM SALARY IN THEIR RESPECTIVE DEPARTMENT

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,min(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  =sal;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   101 Neena	       Kochhar	       Neena  Kochhar			    17000	     90
   102 Lex	       De Haan	       Lex  De Haan			    17000	     90
   107 Diana	       Lorentz	       Diana  Lorentz			     4200	     60
   113 Luis	       Popp	       Luis  Popp			     6900	    100
   119 Karen	       Colmenares      Karen  Colmenares		     2500	     30
   132 TJ	       Olson	       TJ  Olson			     2100	     50
   173 Sundita	       Kumar	       Sundita	Kumar		    .1	     6100	     80
   200 Jennifer        Whalen	       Jennifer  Whalen 		     4400	     10
   202 Pat	       Fay	       Pat  Fay 			     6000	     20
   203 Susan	       Mavris	       Susan  Mavris			     6500	     40
   204 Hermann	       Baer	       Hermann	Baer			    10000	     70
   206 William	       Gietz	       William	Gietz			     8300	    110

12 rows selected.

SQL> TO FIND OUT THE PERSONS WHO ARE EARNING MORE THAN THE AVERAGE SALARY IN THEIR RESPECTIVE DEPARTEMNT.

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,avg(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  >sal;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   100 Steven	       King	       Steven  King			    24000	     90
   103 Alexander       Hunold	       Alexander  Hunold		     9000	     60
   104 Bruce	       Ernst	       Bruce  Ernst			     6000	     60
   108 Nancy	       Greenberg       Nancy  Greenberg 		    12008	    100
   109 Daniel	       Faviet	       Daniel  Faviet			     9000	    100
   114 Den	       Raphaely        Den  Raphaely			    11000	     30
   120 Matthew	       Weiss	       Matthew	Weiss			     8000	     50
   121 Adam	       Fripp	       Adam  Fripp			     8200	     50
   122 Payam	       Kaufling        Payam  Kaufling			     7900	     50
   123 Shanta	       Vollman	       Shanta  Vollman			     6500	     50
   124 Kevin	       Mourgos	       Kevin  Mourgos			     5800	     50
   137 Renske	       Ladwig	       Renske  Ladwig			     3600	     50
   141 Trenna	       Rajs	       Trenna  Rajs			     3500	     50
   145 John	       Russell	       John  Russell		    .4	    14000	     80
   146 Karen	       Partners        Karen  Partners		    .3	    13500	     80
   147 Alberto	       Errazuriz       Alberto	Errazuriz	    .3	    12000	     80
   148 Gerald	       Cambrault       Gerald  Cambrault	    .3	    11000	     80
   149 Eleni	       Zlotkey	       Eleni  Zlotkey		    .2	    10500	     80
   150 Peter	       Tucker	       Peter  Tucker		    .3	    10000	     80
   151 David	       Bernstein       David  Bernstein 	   .25	     9500	     80
   152 Peter	       Hall	       Peter  Hall		   .25	     9000	     80
   156 Janette	       King	       Janette	King		   .35	    10000	     80
   157 Patrick	       Sully	       Patrick	Sully		   .35	     9500	     80
   158 Allan	       McEwen	       Allan  McEwen		   .35	     9000	     80
   162 Clara	       Vishney	       Clara  Vishney		   .25	    10500	     80
   163 Danielle        Greene	       Danielle  Greene 	   .15	     9500	     80
   168 Lisa	       Ozer	       Lisa  Ozer		   .25	    11500	     80
   169 Harrison        Bloom	       Harrison  Bloom		    .2	    10000	     80
   170 Tayler	       Fox	       Tayler  Fox		    .2	     9600	     80
   174 Ellen	       Abel	       Ellen  Abel		    .3	    11000	     80
   184 Nandita	       Sarchand        Nandita	Sarchand		     4200	     50
   185 Alexis	       Bull	       Alexis  Bull			     4100	     50
   188 Kelly	       Chung	       Kelly  Chung			     3800	     50
   189 Jennifer        Dilly	       Jennifer  Dilly			     3600	     50
   192 Sarah	       Bell	       Sarah  Bell			     4000	     50
   193 Britney	       Everett	       Britney	Everett 		     3900	     50
   201 Michael	       Hartstein       Michael	Hartstein		    13000	     20
   205 Shelley	       Higgins	       Shelley	Higgins 		    12008	    110

38 rows selected.

SQL> SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,avg(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  >sal;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   100 Steven	       King	       Steven  King			    24000	     90
   103 Alexander       Hunold	       Alexander  Hunold		     9000	     60
   104 Bruce	       Ernst	       Bruce  Ernst			     6000	     60
   108 Nancy	       Greenberg       Nancy  Greenberg 		    12008	    100
   109 Daniel	       Faviet	       Daniel  Faviet			     9000	    100
   114 Den	       Raphaely        Den  Raphaely			    11000	     30
   120 Matthew	       Weiss	       Matthew	Weiss			     8000	     50
   121 Adam	       Fripp	       Adam  Fripp			     8200	     50
   122 Payam	       Kaufling        Payam  Kaufling			     7900	     50
   123 Shanta	       Vollman	       Shanta  Vollman			     6500	     50
   124 Kevin	       Mourgos	       Kevin  Mourgos			     5800	     50
   137 Renske	       Ladwig	       Renske  Ladwig			     3600	     50
   141 Trenna	       Rajs	       Trenna  Rajs			     3500	     50
   145 John	       Russell	       John  Russell		    .4	    14000	     80
   146 Karen	       Partners        Karen  Partners		    .3	    13500	     80
   147 Alberto	       Errazuriz       Alberto	Errazuriz	    .3	    12000	     80
   148 Gerald	       Cambrault       Gerald  Cambrault	    .3	    11000	     80
   149 Eleni	       Zlotkey	       Eleni  Zlotkey		    .2	    10500	     80
   150 Peter	       Tucker	       Peter  Tucker		    .3	    10000	     80
   151 David	       Bernstein       David  Bernstein 	   .25	     9500	     80
   152 Peter	       Hall	       Peter  Hall		   .25	     9000	     80
   156 Janette	       King	       Janette	King		   .35	    10000	     80
   157 Patrick	       Sully	       Patrick	Sully		   .35	     9500	     80
   158 Allan	       McEwen	       Allan  McEwen		   .35	     9000	     80
   162 Clara	       Vishney	       Clara  Vishney		   .25	    10500	     80
   163 Danielle        Greene	       Danielle  Greene 	   .15	     9500	     80
   168 Lisa	       Ozer	       Lisa  Ozer		   .25	    11500	     80
   169 Harrison        Bloom	       Harrison  Bloom		    .2	    10000	     80
   170 Tayler	       Fox	       Tayler  Fox		    .2	     9600	     80
   174 Ellen	       Abel	       Ellen  Abel		    .3	    11000	     80
   184 Nandita	       Sarchand        Nandita	Sarchand		     4200	     50
   185 Alexis	       Bull	       Alexis  Bull			     4100	     50
   188 Kelly	       Chung	       Kelly  Chung			     3800	     50
   189 Jennifer        Dilly	       Jennifer  Dilly			     3600	     50
   192 Sarah	       Bell	       Sarah  Bell			     4000	     50
   193 Britney	       Everett	       Britney	Everett 		     3900	     50
   201 Michael	       Hartstein       Michael	Hartstein		    13000	     20
   205 Shelley	       Higgins	       Shelley	Higgins 		    12008	    110

38 rows selected.

SQL> TO FIND OUT THE PERSONS WHO ARE EARNING LESS THAN THE AVERAGE SALARY IN THEIR RESPECTIVE DEPARTEMNT.

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,avg(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  <sal;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   101 Neena	       Kochhar	       Neena  Kochhar			    17000	     90
   102 Lex	       De Haan	       Lex  De Haan			    17000	     90
   105 David	       Austin	       David  Austin			     4800	     60
   106 Valli	       Pataballa       Valli  Pataballa 		     4800	     60
   107 Diana	       Lorentz	       Diana  Lorentz			     4200	     60
   110 John	       Chen	       John  Chen			     8200	    100
   111 Ismael	       Sciarra	       Ismael  Sciarra			     7700	    100
   112 Jose Manuel     Urman	       Jose Manuel  Urman		     7800	    100
   113 Luis	       Popp	       Luis  Popp			     6900	    100
   115 Alexander       Khoo	       Alexander  Khoo			     3100	     30
   116 Shelli	       Baida	       Shelli  Baida			     2900	     30
   117 Sigal	       Tobias	       Sigal  Tobias			     2800	     30
   118 Guy	       Himuro	       Guy  Himuro			     2600	     30
   119 Karen	       Colmenares      Karen  Colmenares		     2500	     30
   125 Julia	       Nayer	       Julia  Nayer			     3200	     50
   126 Irene	       Mikkilineni     Irene  Mikkilineni		     2700	     50
   127 James	       Landry	       James  Landry			     2400	     50
   128 Steven	       Markle	       Steven  Markle			     2200	     50
   129 Laura	       Bissot	       Laura  Bissot			     3300	     50
   130 Mozhe	       Atkinson        Mozhe  Atkinson			     2800	     50
   131 James	       Marlow	       James  Marlow			     2500	     50
   132 TJ	       Olson	       TJ  Olson			     2100	     50
   133 Jason	       Mallin	       Jason  Mallin			     3300	     50
   134 Michael	       Rogers	       Michael	Rogers			     2900	     50
   135 Ki	       Gee	       Ki  Gee				     2400	     50
   136 Hazel	       Philtanker      Hazel  Philtanker		     2200	     50
   138 Stephen	       Stiles	       Stephen	Stiles			     3200	     50
   139 John	       Seo	       John  Seo			     2700	     50
   140 Joshua	       Patel	       Joshua  Patel			     2500	     50
   142 Curtis	       Davies	       Curtis  Davies			     3100	     50
   143 Randall	       Matos	       Randall	Matos			     2600	     50
   144 Peter	       Vargas	       Peter  Vargas			     2500	     50
   153 Christopher     Olsen	       Christopher  Olsen	    .2	     8000	     80
   154 Nanette	       Cambrault       Nanette	Cambrault	    .2	     7500	     80
   155 Oliver	       Tuvault	       Oliver  Tuvault		   .15	     7000	     80
   159 Lindsey	       Smith	       Lindsey	Smith		    .3	     8000	     80
   160 Louise	       Doran	       Louise  Doran		    .3	     7500	     80
   161 Sarath	       Sewall	       Sarath  Sewall		   .25	     7000	     80
   164 Mattea	       Marvins	       Mattea  Marvins		    .1	     7200	     80
   165 David	       Lee	       David  Lee		    .1	     6800	     80
   166 Sundar	       Ande	       Sundar  Ande		    .1	     6400	     80
   167 Amit	       Banda	       Amit  Banda		    .1	     6200	     80
   171 William	       Smith	       William	Smith		   .15	     7400	     80
   172 Elizabeth       Bates	       Elizabeth  Bates 	   .15	     7300	     80
   173 Sundita	       Kumar	       Sundita	Kumar		    .1	     6100	     80
   175 Alyssa	       Hutton	       Alyssa  Hutton		   .25	     8800	     80
   176 Jonathon        Taylor	       Jonathon  Taylor 	    .2	     8600	     80
   177 Jack	       Livingston      Jack  Livingston 	    .2	     8400	     80
   179 Charles	       Johnson	       Charles	Johnson 	    .1	     6200	     80
   180 Winston	       Taylor	       Winston	Taylor			     3200	     50
   181 Jean	       Fleaur	       Jean  Fleaur			     3100	     50
   182 Martha	       Sullivan        Martha  Sullivan 		     2500	     50
   183 Girard	       Geoni	       Girard  Geoni			     2800	     50
   186 Julia	       Dellinger       Julia  Dellinger 		     3400	     50
   187 Anthony	       Cabrio	       Anthony	Cabrio			     3000	     50
   190 Timothy	       Gates	       Timothy	Gates			     2900	     50
   191 Randall	       Perkins	       Randall	Perkins 		     2500	     50
   194 Samuel	       McCain	       Samuel  McCain			     3200	     50
   195 Vance	       Jones	       Vance  Jones			     2800	     50
   196 Alana	       Walsh	       Alana  Walsh			     3100	     50
   197 Kevin	       Feeney	       Kevin  Feeney			     3000	     50
   198 Donald	       OConnell        Donald  OConnell 		     2600	     50
   199 Douglas	       Grant	       Douglas	Grant			     2600	     50
   202 Pat	       Fay	       Pat  Fay 			     6000	     20
   206 William	       Gietz	       William	Gietz			     8300	    110

65 rows selected.

SQL> SORTING THE ABOVE QUERIES BY DEPARTMENT_ID;

SQL> select employee_id "Empno",first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",commission_pct "Compct",salary,department_id from employees,(select department_id
  3  Deptno,avg(salary) sal from employees group by department_id) where department_id=Deptno and salary
  4  >sal order by department_id;

 Empno FIRST_NAME      LAST_NAME       Full Name		Compct	   SALARY DEPARTMENT_ID
------ --------------- --------------- -------------------- ---------- ---------- -------------
   201 Michael	       Hartstein       Michael	Hartstein		    13000	     20
   114 Den	       Raphaely        Den  Raphaely			    11000	     30
   120 Matthew	       Weiss	       Matthew	Weiss			     8000	     50
   121 Adam	       Fripp	       Adam  Fripp			     8200	     50
   122 Payam	       Kaufling        Payam  Kaufling			     7900	     50
   123 Shanta	       Vollman	       Shanta  Vollman			     6500	     50
   124 Kevin	       Mourgos	       Kevin  Mourgos			     5800	     50
   137 Renske	       Ladwig	       Renske  Ladwig			     3600	     50
   141 Trenna	       Rajs	       Trenna  Rajs			     3500	     50
   184 Nandita	       Sarchand        Nandita	Sarchand		     4200	     50
   185 Alexis	       Bull	       Alexis  Bull			     4100	     50
   188 Kelly	       Chung	       Kelly  Chung			     3800	     50
   189 Jennifer        Dilly	       Jennifer  Dilly			     3600	     50
   192 Sarah	       Bell	       Sarah  Bell			     4000	     50
   193 Britney	       Everett	       Britney	Everett 		     3900	     50
   103 Alexander       Hunold	       Alexander  Hunold		     9000	     60
   104 Bruce	       Ernst	       Bruce  Ernst			     6000	     60
   145 John	       Russell	       John  Russell		    .4	    14000	     80
   146 Karen	       Partners        Karen  Partners		    .3	    13500	     80
   147 Alberto	       Errazuriz       Alberto	Errazuriz	    .3	    12000	     80
   148 Gerald	       Cambrault       Gerald  Cambrault	    .3	    11000	     80
   149 Eleni	       Zlotkey	       Eleni  Zlotkey		    .2	    10500	     80
   150 Peter	       Tucker	       Peter  Tucker		    .3	    10000	     80
   151 David	       Bernstein       David  Bernstein 	   .25	     9500	     80
   152 Peter	       Hall	       Peter  Hall		   .25	     9000	     80
   156 Janette	       King	       Janette	King		   .35	    10000	     80
   157 Patrick	       Sully	       Patrick	Sully		   .35	     9500	     80
   158 Allan	       McEwen	       Allan  McEwen		   .35	     9000	     80
   162 Clara	       Vishney	       Clara  Vishney		   .25	    10500	     80
   163 Danielle        Greene	       Danielle  Greene 	   .15	     9500	     80
   168 Lisa	       Ozer	       Lisa  Ozer		   .25	    11500	     80
   169 Harrison        Bloom	       Harrison  Bloom		    .2	    10000	     80
   170 Tayler	       Fox	       Tayler  Fox		    .2	     9600	     80
   174 Ellen	       Abel	       Ellen  Abel		    .3	    11000	     80
   100 Steven	       King	       Steven  King			    24000	     90
   108 Nancy	       Greenberg       Nancy  Greenberg 		    12008	    100
   109 Daniel	       Faviet	       Daniel  Faviet			     9000	    100
   205 Shelley	       Higgins	       Shelley	Higgins 		    12008	    110

38 rows selected.

SQL> 







