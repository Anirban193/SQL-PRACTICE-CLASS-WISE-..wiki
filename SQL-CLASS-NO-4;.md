FUNCTIONS IN SOL;

THERE ARE TWO TYPES OF FUNCTIONS IN SQL:

1) : SINGLE VALUE RETURN FUNCTION/SINGLE ROW RETURN FUNCTION

2) : MULTIPLE VALUE RETURN FUNCTION/MULTIPLE ROW RETURN FUNCTION.

SQL> select employee_id from employees;

EMPLOYEE_ID
-----------
	100
	101
	102
	103
	104
	105
	106
	107
	108
	109
	110

EMPLOYEE_ID
-----------
	111
	112
	113
	114
	115
	116
	117
	118
	119
	120
	121

EMPLOYEE_ID
-----------
	122
	123
	124
	125
	126
	127
	128
	129
	130
	131
	132

EMPLOYEE_ID
-----------
	133
	134
	135
	136
	137
	138
	139
	140
	141
	142
	143

EMPLOYEE_ID
-----------
	144
	145
	146
	147
	148
	149
	150
	151
	152
	153
	154

EMPLOYEE_ID
-----------
	155
	156
	157
	158
	159
	160
	161
	162
	163
	164
	165

EMPLOYEE_ID
-----------
	166
	167
	168
	169
	170
	171
	172
	173
	174
	175
	176

EMPLOYEE_ID
-----------
	177
	178
	179
	180
	181
	182
	183
	184
	185
	186
	187

EMPLOYEE_ID
-----------
	188
	189
	190
	191
	192
	193
	194
	195
	196
	197
	198

EMPLOYEE_ID
-----------
	199
	200
	201
	202
	203
	204
	205
	206

107 rows selected.

SQL> set feedback off
SQL> /

EMPLOYEE_ID
-----------
	100
	101
	102
	103
	104
	105
	106
	107
	108
	109
	110

EMPLOYEE_ID
-----------
	111
	112
	113
	114
	115
	116
	117
	118
	119
	120
	121

EMPLOYEE_ID
-----------
	122
	123
	124
	125
	126
	127
	128
	129
	130
	131
	132

EMPLOYEE_ID
-----------
	133
	134
	135
	136
	137
	138
	139
	140
	141
	142
	143

EMPLOYEE_ID
-----------
	144
	145
	146
	147
	148
	149
	150
	151
	152
	153
	154

EMPLOYEE_ID
-----------
	155
	156
	157
	158
	159
	160
	161
	162
	163
	164
	165

EMPLOYEE_ID
-----------
	166
	167
	168
	169
	170
	171
	172
	173
	174
	175
	176

EMPLOYEE_ID
-----------
	177
	178
	179
	180
	181
	182
	183
	184
	185
	186
	187

EMPLOYEE_ID
-----------
	188
	189
	190
	191
	192
	193
	194
	195
	196
	197
	198

EMPLOYEE_ID
-----------
	199
	200
	201
	202
	203
	204
	205
	206
SQL> 	206
SQL> select count(*) from employees;

  COUNT(*)
----------
       107
SQL> 
SQL> select count(employee_id) from employees;

COUNT(EMPLOYEE_ID)
------------------
	       107
SQL> 
	       107
SQL> select count(commission_pct) from employees;

COUNT(COMMISSION_PCT)
---------------------
		   35
SQL>   
SQL> select employee_id,count(*) from employees;
select employee_id,count(*) from employees
       *
ERROR at line 1:
ORA-00937: not a single-group group function

WE CANNOT WRITE ANY SINGLE ROW/VALUE RETURN FUNCTION WITH ANY MULTIPLE VALUE/ROW RETURN FUNCTION SIMALTANEOUSLY WHICH  WILL GIV EAN ERROR;

SQL> select sum(salary) from employees;

SUM(SALARY)
-----------
     691416
SQL> 
SQL> select avg(salary) from employees;

AVG(SALARY)
-----------
 6461.83178
SQL> 
SQL> select round(avg(salary),2) from employees;

ROUND(AVG(SALARY),2)
--------------------
	     6461.83
SQL> 
SQL>  select round(avg(salary),3)from employees;

ROUND(AVG(SALARY),3)
--------------------
	    6461.832
SQL> 

TO FIND THE AVERAGE WITHOUT USING AVERAGE FUNCTION;

SQL> select sum(salary)/count(*) from employees;

SUM(SALARY)/COUNT(*)
--------------------
	  6461.83178
SQL> 

SQL> select round(sum(salary)/count(*),2) from employees;

ROUND(SUM(SALARY)/COUNT(*),2)
-----------------------------
		      6461.83
SQL> select round(sum(salary)/count(*),3) from employees;

ROUND(SUM(SALARY)/COUNT(*),3)
-----------------------------
		     6461.832
SQL> 
SQL> select max(salary) from employees;

MAX(SALARY)
-----------
      24000
SQL> select min(salary) from employees;

MIN(SALARY)
-----------
       2100
SQL> 

WE CANT USE ANY FIELD NAME WITH A SINGLE ROW RETURN FUNCTION BUT WE CAN USE ALL THE SINGLE ROW RETURN FUNCTION IN A SINGLE QUERY;

       2100
SQL> select count(*),sum(salary),avg(salary),max(salary),min(salary) from employees;

  COUNT(*) SUM(SALARY) AVG(SALARY) MAX(SALARY) MIN(SALARY)
---------- ----------- ----------- ----------- -----------
       107	691416	6461.83178	 24000	      2100
SQL> 

MULTIPLE ROW RETURN FUNCTIONS;

SQL> select first_name,upper(first_name) from employees;

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Ellen		     ELLEN
Sundar		     SUNDAR
Mozhe		     MOZHE
David		     DAVID
Hermann 	     HERMANN
Shelli		     SHELLI
Amit		     AMIT
Elizabeth	     ELIZABETH
Sarah		     SARAH
David		     DAVID
Laura		     LAURA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Harrison	     HARRISON
Alexis		     ALEXIS
Anthony 	     ANTHONY
Gerald		     GERALD
Nanette 	     NANETTE
John		     JOHN
Kelly		     KELLY
Karen		     KAREN
Curtis		     CURTIS
Lex		     LEX
Julia		     JULIA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Jennifer	     JENNIFER
Louise		     LOUISE
Bruce		     BRUCE
Alberto 	     ALBERTO
Britney 	     BRITNEY
Daniel		     DANIEL
Pat		     PAT
Kevin		     KEVIN
Jean		     JEAN
Tayler		     TAYLER
Adam		     ADAM

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Timothy 	     TIMOTHY
Ki		     KI
Girard		     GIRARD
William 	     WILLIAM
Douglas 	     DOUGLAS
Kimberely	     KIMBERELY
Nancy		     NANCY
Danielle	     DANIELLE
Peter		     PETER
Michael 	     MICHAEL
Shelley 	     SHELLEY

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Guy		     GUY
Alexander	     ALEXANDER
Alyssa		     ALYSSA
Charles 	     CHARLES
Vance		     VANCE
Payam		     PAYAM
Alexander	     ALEXANDER
Janette 	     JANETTE
Steven		     STEVEN
Neena		     NEENA
Sundita 	     SUNDITA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Renske		     RENSKE
James		     JAMES
David		     DAVID
Jack		     JACK
Diana		     DIANA
Jason		     JASON
Steven		     STEVEN
James		     JAMES
Mattea		     MATTEA
Randall 	     RANDALL
Susan		     SUSAN

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Samuel		     SAMUEL
Allan		     ALLAN
Irene		     IRENE
Kevin		     KEVIN
Julia		     JULIA
Donald		     DONALD
Christopher	     CHRISTOPHER
TJ		     TJ
Lisa		     LISA
Karen		     KAREN
Valli		     VALLI

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Joshua		     JOSHUA
Randall 	     RANDALL
Hazel		     HAZEL
Luis		     LUIS
Trenna		     TRENNA
Den		     DEN
Michael 	     MICHAEL
John		     JOHN
Nandita 	     NANDITA
Ismael		     ISMAEL
John		     JOHN

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Sarath		     SARATH
Lindsey 	     LINDSEY
William 	     WILLIAM
Stephen 	     STEPHEN
Martha		     MARTHA
Patrick 	     PATRICK
Jonathon	     JONATHON
Winston 	     WINSTON
Sigal		     SIGAL
Peter		     PETER
Oliver		     OLIVER

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Jose Manuel	     JOSE MANUEL
Peter		     PETER
Clara		     CLARA
Shanta		     SHANTA
Alana		     ALANA
Matthew 	     MATTHEW
Jennifer	     JENNIFER
Eleni		     ELENI
SQL> 
SQL> set feedback on
SQL> /

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Ellen		     ELLEN
Sundar		     SUNDAR
Mozhe		     MOZHE
David		     DAVID
Hermann 	     HERMANN
Shelli		     SHELLI
Amit		     AMIT
Elizabeth	     ELIZABETH
Sarah		     SARAH
David		     DAVID
Laura		     LAURA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Harrison	     HARRISON
Alexis		     ALEXIS
Anthony 	     ANTHONY
Gerald		     GERALD
Nanette 	     NANETTE
John		     JOHN
Kelly		     KELLY
Karen		     KAREN
Curtis		     CURTIS
Lex		     LEX
Julia		     JULIA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Jennifer	     JENNIFER
Louise		     LOUISE
Bruce		     BRUCE
Alberto 	     ALBERTO
Britney 	     BRITNEY
Daniel		     DANIEL
Pat		     PAT
Kevin		     KEVIN
Jean		     JEAN
Tayler		     TAYLER
Adam		     ADAM

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Timothy 	     TIMOTHY
Ki		     KI
Girard		     GIRARD
William 	     WILLIAM
Douglas 	     DOUGLAS
Kimberely	     KIMBERELY
Nancy		     NANCY
Danielle	     DANIELLE
Peter		     PETER
Michael 	     MICHAEL
Shelley 	     SHELLEY

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Guy		     GUY
Alexander	     ALEXANDER
Alyssa		     ALYSSA
Charles 	     CHARLES
Vance		     VANCE
Payam		     PAYAM
Alexander	     ALEXANDER
Janette 	     JANETTE
Steven		     STEVEN
Neena		     NEENA
Sundita 	     SUNDITA

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Renske		     RENSKE
James		     JAMES
David		     DAVID
Jack		     JACK
Diana		     DIANA
Jason		     JASON
Steven		     STEVEN
James		     JAMES
Mattea		     MATTEA
Randall 	     RANDALL
Susan		     SUSAN

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Samuel		     SAMUEL
Allan		     ALLAN
Irene		     IRENE
Kevin		     KEVIN
Julia		     JULIA
Donald		     DONALD
Christopher	     CHRISTOPHER
TJ		     TJ
Lisa		     LISA
Karen		     KAREN
Valli		     VALLI

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Joshua		     JOSHUA
Randall 	     RANDALL
Hazel		     HAZEL
Luis		     LUIS
Trenna		     TRENNA
Den		     DEN
Michael 	     MICHAEL
John		     JOHN
Nandita 	     NANDITA
Ismael		     ISMAEL
John		     JOHN

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Sarath		     SARATH
Lindsey 	     LINDSEY
William 	     WILLIAM
Stephen 	     STEPHEN
Martha		     MARTHA
Patrick 	     PATRICK
Jonathon	     JONATHON
Winston 	     WINSTON
Sigal		     SIGAL
Peter		     PETER
Oliver		     OLIVER

FIRST_NAME	     UPPER(FIRST_NAME)
-------------------- --------------------
Jose Manuel	     JOSE MANUEL
Peter		     PETER
Clara		     CLARA
Shanta		     SHANTA
Alana		     ALANA
Matthew 	     MATTHEW
Jennifer	     JENNIFER
Eleni		     ELENI

107 rows selected.

SQL> WHERE UPPER IS A MULTIPLE ROW RETURN FUNCTION

SQL> select first_name,last_name,lower(first_name,last_name) from employees;
select first_name,last_name,lower(first_name,last_name) from employees
                            *
ERROR at line 1:
ORA-00909: invalid number of arguments


SQL> select first_name,last_name,lower(first_name) from employees;

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Ellen		     Abel		       ellen
Sundar		     Ande		       sundar
Mozhe		     Atkinson		       mozhe
David		     Austin		       david
Hermann 	     Baer		       hermann
Shelli		     Baida		       shelli
Amit		     Banda		       amit
Elizabeth	     Bates		       elizabeth
Sarah		     Bell		       sarah
David		     Bernstein		       david
Laura		     Bissot		       laura

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Harrison	     Bloom		       harrison
Alexis		     Bull		       alexis
Anthony 	     Cabrio		       anthony
Gerald		     Cambrault		       gerald
Nanette 	     Cambrault		       nanette
John		     Chen		       john
Kelly		     Chung		       kelly
Karen		     Colmenares 	       karen
Curtis		     Davies		       curtis
Lex		     De Haan		       lex
Julia		     Dellinger		       julia

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Jennifer	     Dilly		       jennifer
Louise		     Doran		       louise
Bruce		     Ernst		       bruce
Alberto 	     Errazuriz		       alberto
Britney 	     Everett		       britney
Daniel		     Faviet		       daniel
Pat		     Fay		       pat
Kevin		     Feeney		       kevin
Jean		     Fleaur		       jean
Tayler		     Fox		       tayler
Adam		     Fripp		       adam

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Timothy 	     Gates		       timothy
Ki		     Gee		       ki
Girard		     Geoni		       girard
William 	     Gietz		       william
Douglas 	     Grant		       douglas
Kimberely	     Grant		       kimberely
Nancy		     Greenberg		       nancy
Danielle	     Greene		       danielle
Peter		     Hall		       peter
Michael 	     Hartstein		       michael
Shelley 	     Higgins		       shelley

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Guy		     Himuro		       guy
Alexander	     Hunold		       alexander
Alyssa		     Hutton		       alyssa
Charles 	     Johnson		       charles
Vance		     Jones		       vance
Payam		     Kaufling		       payam
Alexander	     Khoo		       alexander
Janette 	     King		       janette
Steven		     King		       steven
Neena		     Kochhar		       neena
Sundita 	     Kumar		       sundita

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Renske		     Ladwig		       renske
James		     Landry		       james
David		     Lee		       david
Jack		     Livingston 	       jack
Diana		     Lorentz		       diana
Jason		     Mallin		       jason
Steven		     Markle		       steven
James		     Marlow		       james
Mattea		     Marvins		       mattea
Randall 	     Matos		       randall
Susan		     Mavris		       susan

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Samuel		     McCain		       samuel
Allan		     McEwen		       allan
Irene		     Mikkilineni	       irene
Kevin		     Mourgos		       kevin
Julia		     Nayer		       julia
Donald		     OConnell		       donald
Christopher	     Olsen		       christopher
TJ		     Olson		       tj
Lisa		     Ozer		       lisa
Karen		     Partners		       karen
Valli		     Pataballa		       valli

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Joshua		     Patel		       joshua
Randall 	     Perkins		       randall
Hazel		     Philtanker 	       hazel
Luis		     Popp		       luis
Trenna		     Rajs		       trenna
Den		     Raphaely		       den
Michael 	     Rogers		       michael
John		     Russell		       john
Nandita 	     Sarchand		       nandita
Ismael		     Sciarra		       ismael
John		     Seo		       john

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Sarath		     Sewall		       sarath
Lindsey 	     Smith		       lindsey
William 	     Smith		       william
Stephen 	     Stiles		       stephen
Martha		     Sullivan		       martha
Patrick 	     Sully		       patrick
Jonathon	     Taylor		       jonathon
Winston 	     Taylor		       winston
Sigal		     Tobias		       sigal
Peter		     Tucker		       peter
Oliver		     Tuvault		       oliver

FIRST_NAME	     LAST_NAME		       LOWER(FIRST_NAME)
-------------------- ------------------------- --------------------
Jose Manuel	     Urman		       jose manuel
Peter		     Vargas		       peter
Clara		     Vishney		       clara
Shanta		     Vollman		       shanta
Alana		     Walsh		       alana
Matthew 	     Weiss		       matthew
Jennifer	     Whalen		       jennifer
Eleni		     Zlotkey		       eleni

107 rows selected.

SQL> l
  1* select first_name,last_name,lower(first_name) from employees
SQL> select first_name,last_name,lower(last_name) from employees;

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Ellen		     Abel		       abel
Sundar		     Ande		       ande
Mozhe		     Atkinson		       atkinson
David		     Austin		       austin
Hermann 	     Baer		       baer
Shelli		     Baida		       baida
Amit		     Banda		       banda
Elizabeth	     Bates		       bates
Sarah		     Bell		       bell
David		     Bernstein		       bernstein
Laura		     Bissot		       bissot

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Harrison	     Bloom		       bloom
Alexis		     Bull		       bull
Anthony 	     Cabrio		       cabrio
Gerald		     Cambrault		       cambrault
Nanette 	     Cambrault		       cambrault
John		     Chen		       chen
Kelly		     Chung		       chung
Karen		     Colmenares 	       colmenares
Curtis		     Davies		       davies
Lex		     De Haan		       de haan
Julia		     Dellinger		       dellinger

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Jennifer	     Dilly		       dilly
Louise		     Doran		       doran
Bruce		     Ernst		       ernst
Alberto 	     Errazuriz		       errazuriz
Britney 	     Everett		       everett
Daniel		     Faviet		       faviet
Pat		     Fay		       fay
Kevin		     Feeney		       feeney
Jean		     Fleaur		       fleaur
Tayler		     Fox		       fox
Adam		     Fripp		       fripp

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Timothy 	     Gates		       gates
Ki		     Gee		       gee
Girard		     Geoni		       geoni
William 	     Gietz		       gietz
Douglas 	     Grant		       grant
Kimberely	     Grant		       grant
Nancy		     Greenberg		       greenberg
Danielle	     Greene		       greene
Peter		     Hall		       hall
Michael 	     Hartstein		       hartstein
Shelley 	     Higgins		       higgins

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Guy		     Himuro		       himuro
Alexander	     Hunold		       hunold
Alyssa		     Hutton		       hutton
Charles 	     Johnson		       johnson
Vance		     Jones		       jones
Payam		     Kaufling		       kaufling
Alexander	     Khoo		       khoo
Janette 	     King		       king
Steven		     King		       king
Neena		     Kochhar		       kochhar
Sundita 	     Kumar		       kumar

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Renske		     Ladwig		       ladwig
James		     Landry		       landry
David		     Lee		       lee
Jack		     Livingston 	       livingston
Diana		     Lorentz		       lorentz
Jason		     Mallin		       mallin
Steven		     Markle		       markle
James		     Marlow		       marlow
Mattea		     Marvins		       marvins
Randall 	     Matos		       matos
Susan		     Mavris		       mavris

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Samuel		     McCain		       mccain
Allan		     McEwen		       mcewen
Irene		     Mikkilineni	       mikkilineni
Kevin		     Mourgos		       mourgos
Julia		     Nayer		       nayer
Donald		     OConnell		       oconnell
Christopher	     Olsen		       olsen
TJ		     Olson		       olson
Lisa		     Ozer		       ozer
Karen		     Partners		       partners
Valli		     Pataballa		       pataballa

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Joshua		     Patel		       patel
Randall 	     Perkins		       perkins
Hazel		     Philtanker 	       philtanker
Luis		     Popp		       popp
Trenna		     Rajs		       rajs
Den		     Raphaely		       raphaely
Michael 	     Rogers		       rogers
John		     Russell		       russell
Nandita 	     Sarchand		       sarchand
Ismael		     Sciarra		       sciarra
John		     Seo		       seo

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Sarath		     Sewall		       sewall
Lindsey 	     Smith		       smith
William 	     Smith		       smith
Stephen 	     Stiles		       stiles
Martha		     Sullivan		       sullivan
Patrick 	     Sully		       sully
Jonathon	     Taylor		       taylor
Winston 	     Taylor		       taylor
Sigal		     Tobias		       tobias
Peter		     Tucker		       tucker
Oliver		     Tuvault		       tuvault

FIRST_NAME	     LAST_NAME		       LOWER(LAST_NAME)
-------------------- ------------------------- -------------------------
Jose Manuel	     Urman		       urman
Peter		     Vargas		       vargas
Clara		     Vishney		       vishney
Shanta		     Vollman		       vollman
Alana		     Walsh		       walsh
Matthew 	     Weiss		       weiss
Jennifer	     Whalen		       whalen
Eleni		     Zlotkey		       zlotkey

107 rows selected.

SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where lower
  3  (first_name) like 'peter';

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   144 Peter Vargas		 30000	 375	 50
   150 Peter Tucker		120000	1500	 80	    .3
   152 Peter Hall		108000	1350	 80	   .25

3 rows selected.


SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where upper
  3  (first_name) like 'peter';

no rows selected

SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",commission_pct as compct from employees where department_id=80;

 EMPNO Full Name	    Annual Sal	  PF	 COMPCT
------ -------------------- ---------- ----- ----------
   145 John Russell		168000	2100	     .4
   146 Karen Partners		162000	2025	     .3
   147 Alberto Errazuriz	144000	1800	     .3
   148 Gerald Cambrault 	132000	1650	     .3
   149 Eleni Zlotkey		126000	1575	     .2
   150 Peter Tucker		120000	1500	     .3
   151 David Bernstein		114000	1425	    .25
   152 Peter Hall		108000	1350	    .25
   153 Christopher Olsen	 96000	1200	     .2
   154 Nanette Cambrault	 90000	1125	     .2
   155 Oliver Tuvault		 84000	1050	    .15

 EMPNO Full Name	    Annual Sal	  PF	 COMPCT
------ -------------------- ---------- ----- ----------
   156 Janette King		120000	1500	    .35
   157 Patrick Sully		114000	1425	    .35
   158 Allan McEwen		108000	1350	    .35
   159 Lindsey Smith		 96000	1200	     .3
   160 Louise Doran		 90000	1125	     .3
   161 Sarath Sewall		 84000	1050	    .25
   162 Clara Vishney		126000	1575	    .25
   163 Danielle Greene		114000	1425	    .15
   164 Mattea Marvins		 86400	1080	     .1
   165 David Lee		 81600	1020	     .1
   166 Sundar Ande		 76800	 960	     .1

 EMPNO Full Name	    Annual Sal	  PF	 COMPCT
------ -------------------- ---------- ----- ----------
   167 Amit Banda		 74400	 930	     .1
   168 Lisa Ozer		138000	1725	    .25
   169 Harrison Bloom		120000	1500	     .2
   170 Tayler Fox		115200	1440	     .2
   171 William Smith		 88800	1110	    .15
   172 Elizabeth Bates		 87600	1095	    .15
   173 Sundita Kumar		 73200	 915	     .1
   174 Ellen Abel		132000	1650	     .3
   175 Alyssa Hutton		105600	1320	    .25
   176 Jonathon Taylor		103200	1290	     .2
   177 Jack Livingston		100800	1260	     .2

 EMPNO Full Name	    Annual Sal	  PF	 COMPCT
------ -------------------- ---------- ----- ----------
   179 Charles Johnson		 74400	 930	     .1

34 rows selected.

SQL> DEPARTMENT ID IS NOT DISPALYED SINCE IT IS NOT BEEN ASKED TO DISPLAY IN THE QUERY.SQL> select job_id from employees;

JOB_ID
----------
AC_ACCOUNT
AC_MGR
AD_ASST
AD_PRES
AD_VP
AD_VP
FI_ACCOUNT
FI_ACCOUNT
FI_ACCOUNT
FI_ACCOUNT
FI_ACCOUNT

JOB_ID
----------
FI_MGR
HR_REP
IT_PROG
IT_PROG
IT_PROG
IT_PROG
IT_PROG
MK_MAN
MK_REP
PR_REP
PU_CLERK

JOB_ID
----------
PU_CLERK
PU_CLERK
PU_CLERK
PU_CLERK
PU_MAN
SA_MAN
SA_MAN
SA_MAN
SA_MAN
SA_MAN
SA_REP

JOB_ID
----------
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP

JOB_ID
----------
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP

JOB_ID
----------
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SA_REP
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK

JOB_ID
----------
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK

JOB_ID
----------
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
SH_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK

JOB_ID
----------
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK
ST_CLERK

JOB_ID
----------
ST_CLERK
ST_CLERK
ST_CLERK
ST_MAN
ST_MAN
ST_MAN
ST_MAN
ST_MAN

107 rows selected.

SQL> select job_id,initcap(job_id) from employees;

JOB_ID	   INITCAP(JO
---------- ----------
AC_ACCOUNT Ac_Account
AC_MGR	   Ac_Mgr
AD_ASST    Ad_Asst
AD_PRES    Ad_Pres
AD_VP	   Ad_Vp
AD_VP	   Ad_Vp
FI_ACCOUNT Fi_Account
FI_ACCOUNT Fi_Account
FI_ACCOUNT Fi_Account
FI_ACCOUNT Fi_Account
FI_ACCOUNT Fi_Account

JOB_ID	   INITCAP(JO
---------- ----------
FI_MGR	   Fi_Mgr
HR_REP	   Hr_Rep
IT_PROG    It_Prog
IT_PROG    It_Prog
IT_PROG    It_Prog
IT_PROG    It_Prog
IT_PROG    It_Prog
MK_MAN	   Mk_Man
MK_REP	   Mk_Rep
PR_REP	   Pr_Rep
PU_CLERK   Pu_Clerk

JOB_ID	   INITCAP(JO
---------- ----------
PU_CLERK   Pu_Clerk
PU_CLERK   Pu_Clerk
PU_CLERK   Pu_Clerk
PU_CLERK   Pu_Clerk
PU_MAN	   Pu_Man
SA_MAN	   Sa_Man
SA_MAN	   Sa_Man
SA_MAN	   Sa_Man
SA_MAN	   Sa_Man
SA_MAN	   Sa_Man
SA_REP	   Sa_Rep

JOB_ID	   INITCAP(JO
---------- ----------
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep

JOB_ID	   INITCAP(JO
---------- ----------
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep

JOB_ID	   INITCAP(JO
---------- ----------
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SA_REP	   Sa_Rep
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk

JOB_ID	   INITCAP(JO
---------- ----------
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk

JOB_ID	   INITCAP(JO
---------- ----------
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
SH_CLERK   Sh_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk

JOB_ID	   INITCAP(JO
---------- ----------
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk

JOB_ID	   INITCAP(JO
---------- ----------
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_CLERK   St_Clerk
ST_MAN	   St_Man
ST_MAN	   St_Man
ST_MAN	   St_Man
ST_MAN	   St_Man
ST_MAN	   St_Man

107 rows selected.

SQL> 

SQL> select first_name,length(first_name) from employees;

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Ellen				      5
Sundar				      6
Mozhe				      5
David				      5
Hermann 			      7
Shelli				      6
Amit				      4
Elizabeth			      9
Sarah				      5
David				      5
Laura				      5

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Harrison			      8
Alexis				      6
Anthony 			      7
Gerald				      6
Nanette 			      7
John				      4
Kelly				      5
Karen				      5
Curtis				      6
Lex				      3
Julia				      5

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Jennifer			      8
Louise				      6
Bruce				      5
Alberto 			      7
Britney 			      7
Daniel				      6
Pat				      3
Kevin				      5
Jean				      4
Tayler				      6
Adam				      4

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Timothy 			      7
Ki				      2
Girard				      6
William 			      7
Douglas 			      7
Kimberely			      9
Nancy				      5
Danielle			      8
Peter				      5
Michael 			      7
Shelley 			      7

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Guy				      3
Alexander			      9
Alyssa				      6
Charles 			      7
Vance				      5
Payam				      5
Alexander			      9
Janette 			      7
Steven				      6
Neena				      5
Sundita 			      7

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Renske				      6
James				      5
David				      5
Jack				      4
Diana				      5
Jason				      5
Steven				      6
James				      5
Mattea				      6
Randall 			      7
Susan				      5

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Samuel				      6
Allan				      5
Irene				      5
Kevin				      5
Julia				      5
Donald				      6
Christopher			     11
TJ				      2
Lisa				      4
Karen				      5
Valli				      5

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Joshua				      6
Randall 			      7
Hazel				      5
Luis				      4
Trenna				      6
Den				      3
Michael 			      7
John				      4
Nandita 			      7
Ismael				      6
John				      4

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Sarath				      6
Lindsey 			      7
William 			      7
Stephen 			      7
Martha				      6
Patrick 			      7
Jonathon			      8
Winston 			      7
Sigal				      5
Peter				      5
Oliver				      6

FIRST_NAME	     LENGTH(FIRST_NAME)
-------------------- ------------------
Jose Manuel			     11
Peter				      5
Clara				      5
Shanta				      6
Alana				      5
Matthew 			      7
Jennifer			      8
Eleni				      5

107 rows selected.

SQL> 
SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where length
  3  (first_name)=5;

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   101 Neena Kochhar		204000	2550	 90
   104 Bruce Ernst		 72000	 900	 60
   105 David Austin		 57600	 720	 60
   106 Valli Pataballa		 57600	 720	 60
   107 Diana Lorentz		 50400	 630	 60
   108 Nancy Greenberg		144096	1801	100
   117 Sigal Tobias		 33600	 420	 30
   119 Karen Colmenares 	 30000	 375	 30
   122 Payam Kaufling		 94800	1185	 50
   124 Kevin Mourgos		 69600	 870	 50
   125 Julia Nayer		 38400	 480	 50

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   126 Irene Mikkilineni	 32400	 405	 50
   127 James Landry		 28800	 360	 50
   129 Laura Bissot		 39600	 495	 50
   130 Mozhe Atkinson		 33600	 420	 50
   131 James Marlow		 30000	 375	 50
   133 Jason Mallin		 39600	 495	 50
   136 Hazel Philtanker 	 26400	 330	 50
   144 Peter Vargas		 30000	 375	 50
   146 Karen Partners		162000	2025	 80	    .3
   149 Eleni Zlotkey		126000	1575	 80	    .2
   150 Peter Tucker		120000	1500	 80	    .3

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   151 David Bernstein		114000	1425	 80	   .25
   152 Peter Hall		108000	1350	 80	   .25
   158 Allan McEwen		108000	1350	 80	   .35
   162 Clara Vishney		126000	1575	 80	   .25
   165 David Lee		 81600	1020	 80	    .1
   174 Ellen Abel		132000	1650	 80	    .3
   186 Julia Dellinger		 40800	 510	 50
   188 Kelly Chung		 45600	 570	 50
   192 Sarah Bell		 48000	 600	 50
   195 Vance Jones		 33600	 420	 50
   196 Alana Walsh		 37200	 465	 50

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   197 Kevin Feeney		 36000	 450	 50
   203 Susan Mavris		 78000	 975	 40

35 rows selected.

SQL> 
SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where length
  3  (first_name)=5 and salary>=10000 and department_id=80;

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   146 Karen Partners		162000	2025	 80	    .3
   149 Eleni Zlotkey		126000	1575	 80	    .2
   150 Peter Tucker		120000	1500	 80	    .3
   162 Clara Vishney		126000	1575	 80	   .25
   174 Ellen Abel		132000	1650	 80	    .3

5 rows selected.

SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where length
  3  (last_name)=5 and salary<=10000 and department_id=50;

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   120 Matthew Weiss		 96000	1200	 50
   121 Adam Fripp		 98400	1230	 50
   125 Julia Nayer		 38400	 480	 50
   132 TJ Olson 		 25200	 315	 50
   140 Joshua Patel		 30000	 375	 50
   143 Randall Matos		 31200	 390	 50
   183 Girard Geoni		 33600	 420	 50
   188 Kelly Chung		 45600	 570	 50
   189 Jennifer Dilly		 43200	 540	 50
   190 Timothy Gates		 34800	 435	 50
   195 Vance Jones		 33600	 420	 50

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   196 Alana Walsh		 37200	 465	 50
   199 Douglas Grant		 31200	 390	 50

13 rows selected.

SQL> 

SQL> select employee_id as empno,first_name || ' ' || last_name "Full Name",salary*12 "Annual Sal",
  2  salary*.15 "PF",department_id as deptno,commission_pct as compct from employees where length
  3  (last_name)=5 and salary>=10000 and department_id in(50,80);

 EMPNO Full Name	    Annual Sal	  PF DEPTNO	COMPCT
------ -------------------- ---------- ----- ------ ----------
   169 Harrison Bloom		120000	1500	 80	    .2

1 row selected.

SQL> select first_name,substr(first_name,1,3) from employees;

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Ellen		     Ell
Sundar		     Sun
Mozhe		     Moz
David		     Dav
Hermann 	     Her
Shelli		     She
Amit		     Ami
Elizabeth	     Eli
Sarah		     Sar
David		     Dav
Laura		     Lau

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Harrison	     Har
Alexis		     Ale
Anthony 	     Ant
Gerald		     Ger
Nanette 	     Nan
John		     Joh
Kelly		     Kel
Karen		     Kar
Curtis		     Cur
Lex		     Lex
Julia		     Jul

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Jennifer	     Jen
Louise		     Lou
Bruce		     Bru
Alberto 	     Alb
Britney 	     Bri
Daniel		     Dan
Pat		     Pat
Kevin		     Kev
Jean		     Jea
Tayler		     Tay
Adam		     Ada

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Timothy 	     Tim
Ki		     Ki
Girard		     Gir
William 	     Wil
Douglas 	     Dou
Kimberely	     Kim
Nancy		     Nan
Danielle	     Dan
Peter		     Pet
Michael 	     Mic
Shelley 	     She

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Guy		     Guy
Alexander	     Ale
Alyssa		     Aly
Charles 	     Cha
Vance		     Van
Payam		     Pay
Alexander	     Ale
Janette 	     Jan
Steven		     Ste
Neena		     Nee
Sundita 	     Sun

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Renske		     Ren
James		     Jam
David		     Dav
Jack		     Jac
Diana		     Dia
Jason		     Jas
Steven		     Ste
James		     Jam
Mattea		     Mat
Randall 	     Ran
Susan		     Sus

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Samuel		     Sam
Allan		     All
Irene		     Ire
Kevin		     Kev
Julia		     Jul
Donald		     Don
Christopher	     Chr
TJ		     TJ
Lisa		     Lis
Karen		     Kar
Valli		     Val

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Joshua		     Jos
Randall 	     Ran
Hazel		     Haz
Luis		     Lui
Trenna		     Tre
Den		     Den
Michael 	     Mic
John		     Joh
Nandita 	     Nan
Ismael		     Ism
John		     Joh

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Sarath		     Sar
Lindsey 	     Lin
William 	     Wil
Stephen 	     Ste
Martha		     Mar
Patrick 	     Pat
Jonathon	     Jon
Winston 	     Win
Sigal		     Sig
Peter		     Pet
Oliver		     Oli

FIRST_NAME	     SUBSTR(FIRST
-------------------- ------------
Jose Manuel	     Jos
Peter		     Pet
Clara		     Cla
Shanta		     Sha
Alana		     Ala
Matthew 	     Mat
Jennifer	     Jen
Eleni		     Ele

107 rows selected.

SQL> 
SQL> select last_name,substr(last_name,1,4) from employees;

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Abel			  Abel
Ande			  Ande
Atkinson		  Atki
Austin			  Aust
Baer			  Baer
Baida			  Baid
Banda			  Band
Bates			  Bate
Bell			  Bell
Bernstein		  Bern
Bissot			  Biss

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Bloom			  Bloo
Bull			  Bull
Cabrio			  Cabr
Cambrault		  Camb
Cambrault		  Camb
Chen			  Chen
Chung			  Chun
Colmenares		  Colm
Davies			  Davi
De Haan 		  De H
Dellinger		  Dell

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Dilly			  Dill
Doran			  Dora
Ernst			  Erns
Errazuriz		  Erra
Everett 		  Ever
Faviet			  Favi
Fay			  Fay
Feeney			  Feen
Fleaur			  Flea
Fox			  Fox
Fripp			  Frip

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Gates			  Gate
Gee			  Gee
Geoni			  Geon
Gietz			  Giet
Grant			  Gran
Grant			  Gran
Greenberg		  Gree
Greene			  Gree
Hall			  Hall
Hartstein		  Hart
Higgins 		  Higg

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Himuro			  Himu
Hunold			  Huno
Hutton			  Hutt
Johnson 		  John
Jones			  Jone
Kaufling		  Kauf
Khoo			  Khoo
King			  King
King			  King
Kochhar 		  Koch
Kumar			  Kuma

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Ladwig			  Ladw
Landry			  Land
Lee			  Lee
Livingston		  Livi
Lorentz 		  Lore
Mallin			  Mall
Markle			  Mark
Marlow			  Marl
Marvins 		  Marv
Matos			  Mato
Mavris			  Mavr

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
McCain			  McCa
McEwen			  McEw
Mikkilineni		  Mikk
Mourgos 		  Mour
Nayer			  Naye
OConnell		  OCon
Olsen			  Olse
Olson			  Olso
Ozer			  Ozer
Partners		  Part
Pataballa		  Pata

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Patel			  Pate
Perkins 		  Perk
Philtanker		  Phil
Popp			  Popp
Rajs			  Rajs
Raphaely		  Raph
Rogers			  Roge
Russell 		  Russ
Sarchand		  Sarc
Sciarra 		  Scia
Seo			  Seo

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Sewall			  Sewa
Smith			  Smit
Smith			  Smit
Stiles			  Stil
Sullivan		  Sull
Sully			  Sull
Taylor			  Tayl
Taylor			  Tayl
Tobias			  Tobi
Tucker			  Tuck
Tuvault 		  Tuva

LAST_NAME		  SUBSTR(LAST_NAME
------------------------- ----------------
Urman			  Urma
Vargas			  Varg
Vishney 		  Vish
Vollman 		  Voll
Walsh			  Wals
Weiss			  Weis
Whalen			  Whal
Zlotkey 		  Zlot

107 rows selected.

SQL> 

SQL> select first_name,last_name,upper(first_name),upper(last_name) from employees;

SQL> col first_name for a15
SQL> col last_name for a15
SQL> col upper(first_name) for a15
SQL> col upper(last_name) for a15
SQL> set line 200 pages 200
SQL> /

FIRST_NAME	LAST_NAME	UPPER(FIRST_NAM UPPER(LAST_NAME
--------------- --------------- --------------- ---------------
Ellen		Abel		ELLEN		ABEL
Sundar		Ande		SUNDAR		ANDE
Mozhe		Atkinson	MOZHE		ATKINSON
David		Austin		DAVID		AUSTIN
Hermann 	Baer		HERMANN 	BAER
Shelli		Baida		SHELLI		BAIDA
Amit		Banda		AMIT		BANDA
Elizabeth	Bates		ELIZABETH	BATES
Sarah		Bell		SARAH		BELL
David		Bernstein	DAVID		BERNSTEIN
Laura		Bissot		LAURA		BISSOT
Harrison	Bloom		HARRISON	BLOOM
Alexis		Bull		ALEXIS		BULL
Anthony 	Cabrio		ANTHONY 	CABRIO
Gerald		Cambrault	GERALD		CAMBRAULT
Nanette 	Cambrault	NANETTE 	CAMBRAULT
John		Chen		JOHN		CHEN
Kelly		Chung		KELLY		CHUNG
Karen		Colmenares	KAREN		COLMENARES
Curtis		Davies		CURTIS		DAVIES
Lex		De Haan 	LEX		DE HAAN
Julia		Dellinger	JULIA		DELLINGER
Jennifer	Dilly		JENNIFER	DILLY
Louise		Doran		LOUISE		DORAN
Bruce		Ernst		BRUCE		ERNST
Alberto 	Errazuriz	ALBERTO 	ERRAZURIZ
Britney 	Everett 	BRITNEY 	EVERETT
Daniel		Faviet		DANIEL		FAVIET
Pat		Fay		PAT		FAY
Kevin		Feeney		KEVIN		FEENEY
Jean		Fleaur		JEAN		FLEAUR
Tayler		Fox		TAYLER		FOX
Adam		Fripp		ADAM		FRIPP
Timothy 	Gates		TIMOTHY 	GATES
Ki		Gee		KI		GEE
Girard		Geoni		GIRARD		GEONI
William 	Gietz		WILLIAM 	GIETZ
Douglas 	Grant		DOUGLAS 	GRANT
Kimberely	Grant		KIMBERELY	GRANT
Nancy		Greenberg	NANCY		GREENBERG
Danielle	Greene		DANIELLE	GREENE
Peter		Hall		PETER		HALL
Michael 	Hartstein	MICHAEL 	HARTSTEIN
Shelley 	Higgins 	SHELLEY 	HIGGINS
Guy		Himuro		GUY		HIMURO
Alexander	Hunold		ALEXANDER	HUNOLD
Alyssa		Hutton		ALYSSA		HUTTON
Charles 	Johnson 	CHARLES 	JOHNSON
Vance		Jones		VANCE		JONES
Payam		Kaufling	PAYAM		KAUFLING
Alexander	Khoo		ALEXANDER	KHOO
Janette 	King		JANETTE 	KING
Steven		King		STEVEN		KING
Neena		Kochhar 	NEENA		KOCHHAR
Sundita 	Kumar		SUNDITA 	KUMAR
Renske		Ladwig		RENSKE		LADWIG
James		Landry		JAMES		LANDRY
David		Lee		DAVID		LEE
Jack		Livingston	JACK		LIVINGSTON
Diana		Lorentz 	DIANA		LORENTZ
Jason		Mallin		JASON		MALLIN
Steven		Markle		STEVEN		MARKLE
James		Marlow		JAMES		MARLOW
Mattea		Marvins 	MATTEA		MARVINS
Randall 	Matos		RANDALL 	MATOS
Susan		Mavris		SUSAN		MAVRIS
Samuel		McCain		SAMUEL		MCCAIN
Allan		McEwen		ALLAN		MCEWEN
Irene		Mikkilineni	IRENE		MIKKILINENI
Kevin		Mourgos 	KEVIN		MOURGOS
Julia		Nayer		JULIA		NAYER
Donald		OConnell	DONALD		OCONNELL
Christopher	Olsen		CHRISTOPHER	OLSEN
TJ		Olson		TJ		OLSON
Lisa		Ozer		LISA		OZER
Karen		Partners	KAREN		PARTNERS
Valli		Pataballa	VALLI		PATABALLA
Joshua		Patel		JOSHUA		PATEL
Randall 	Perkins 	RANDALL 	PERKINS
Hazel		Philtanker	HAZEL		PHILTANKER
Luis		Popp		LUIS		POPP
Trenna		Rajs		TRENNA		RAJS
Den		Raphaely	DEN		RAPHAELY
Michael 	Rogers		MICHAEL 	ROGERS
John		Russell 	JOHN		RUSSELL
Nandita 	Sarchand	NANDITA 	SARCHAND
Ismael		Sciarra 	ISMAEL		SCIARRA
John		Seo		JOHN		SEO
Sarath		Sewall		SARATH		SEWALL
Lindsey 	Smith		LINDSEY 	SMITH
William 	Smith		WILLIAM 	SMITH
Stephen 	Stiles		STEPHEN 	STILES
Martha		Sullivan	MARTHA		SULLIVAN
Patrick 	Sully		PATRICK 	SULLY
Jonathon	Taylor		JONATHON	TAYLOR
Winston 	Taylor		WINSTON 	TAYLOR
Sigal		Tobias		SIGAL		TOBIAS
Peter		Tucker		PETER		TUCKER
Oliver		Tuvault 	OLIVER		TUVAULT
Jose Manuel	Urman		JOSE MANUEL	URMAN
Peter		Vargas		PETER		VARGAS
Clara		Vishney 	CLARA		VISHNEY
Shanta		Vollman 	SHANTA		VOLLMAN
Alana		Walsh		ALANA		WALSH
Matthew 	Weiss		MATTHEW 	WEISS
Jennifer	Whalen		JENNIFER	WHALEN
Eleni		Zlotkey 	ELENI		ZLOTKEY

107 rows selected.

SQL> 
SQL> select first_name,last_name,lower(first_name),lower(last_name) from employees;

FIRST_NAME	LAST_NAME	LOWER(FIRST_NAME)    LOWER(LAST_NAME)
--------------- --------------- -------------------- -------------------------
Ellen		Abel		ellen		     abel
Sundar		Ande		sundar		     ande
Mozhe		Atkinson	mozhe		     atkinson
David		Austin		david		     austin
Hermann 	Baer		hermann 	     baer
Shelli		Baida		shelli		     baida
Amit		Banda		amit		     banda
Elizabeth	Bates		elizabeth	     bates
Sarah		Bell		sarah		     bell
David		Bernstein	david		     bernstein
Laura		Bissot		laura		     bissot
Harrison	Bloom		harrison	     bloom
Alexis		Bull		alexis		     bull
Anthony 	Cabrio		anthony 	     cabrio
Gerald		Cambrault	gerald		     cambrault
Nanette 	Cambrault	nanette 	     cambrault
John		Chen		john		     chen
Kelly		Chung		kelly		     chung
Karen		Colmenares	karen		     colmenares
Curtis		Davies		curtis		     davies
Lex		De Haan 	lex		     de haan
Julia		Dellinger	julia		     dellinger
Jennifer	Dilly		jennifer	     dilly
Louise		Doran		louise		     doran
Bruce		Ernst		bruce		     ernst
Alberto 	Errazuriz	alberto 	     errazuriz
Britney 	Everett 	britney 	     everett
Daniel		Faviet		daniel		     faviet
Pat		Fay		pat		     fay
Kevin		Feeney		kevin		     feeney
Jean		Fleaur		jean		     fleaur
Tayler		Fox		tayler		     fox
Adam		Fripp		adam		     fripp
Timothy 	Gates		timothy 	     gates
Ki		Gee		ki		     gee
Girard		Geoni		girard		     geoni
William 	Gietz		william 	     gietz
Douglas 	Grant		douglas 	     grant
Kimberely	Grant		kimberely	     grant
Nancy		Greenberg	nancy		     greenberg
Danielle	Greene		danielle	     greene
Peter		Hall		peter		     hall
Michael 	Hartstein	michael 	     hartstein
Shelley 	Higgins 	shelley 	     higgins
Guy		Himuro		guy		     himuro
Alexander	Hunold		alexander	     hunold
Alyssa		Hutton		alyssa		     hutton
Charles 	Johnson 	charles 	     johnson
Vance		Jones		vance		     jones
Payam		Kaufling	payam		     kaufling
Alexander	Khoo		alexander	     khoo
Janette 	King		janette 	     king
Steven		King		steven		     king
Neena		Kochhar 	neena		     kochhar
Sundita 	Kumar		sundita 	     kumar
Renske		Ladwig		renske		     ladwig
James		Landry		james		     landry
David		Lee		david		     lee
Jack		Livingston	jack		     livingston
Diana		Lorentz 	diana		     lorentz
Jason		Mallin		jason		     mallin
Steven		Markle		steven		     markle
James		Marlow		james		     marlow
Mattea		Marvins 	mattea		     marvins
Randall 	Matos		randall 	     matos
Susan		Mavris		susan		     mavris
Samuel		McCain		samuel		     mccain
Allan		McEwen		allan		     mcewen
Irene		Mikkilineni	irene		     mikkilineni
Kevin		Mourgos 	kevin		     mourgos
Julia		Nayer		julia		     nayer
Donald		OConnell	donald		     oconnell
Christopher	Olsen		christopher	     olsen
TJ		Olson		tj		     olson
Lisa		Ozer		lisa		     ozer
Karen		Partners	karen		     partners
Valli		Pataballa	valli		     pataballa
Joshua		Patel		joshua		     patel
Randall 	Perkins 	randall 	     perkins
Hazel		Philtanker	hazel		     philtanker
Luis		Popp		luis		     popp
Trenna		Rajs		trenna		     rajs
Den		Raphaely	den		     raphaely
Michael 	Rogers		michael 	     rogers
John		Russell 	john		     russell
Nandita 	Sarchand	nandita 	     sarchand
Ismael		Sciarra 	ismael		     sciarra
John		Seo		john		     seo
Sarath		Sewall		sarath		     sewall
Lindsey 	Smith		lindsey 	     smith
William 	Smith		william 	     smith
Stephen 	Stiles		stephen 	     stiles
Martha		Sullivan	martha		     sullivan
Patrick 	Sully		patrick 	     sully
Jonathon	Taylor		jonathon	     taylor
Winston 	Taylor		winston 	     taylor
Sigal		Tobias		sigal		     tobias
Peter		Tucker		peter		     tucker
Oliver		Tuvault 	oliver		     tuvault
Jose Manuel	Urman		jose manuel	     urman
Peter		Vargas		peter		     vargas
Clara		Vishney 	clara		     vishney
Shanta		Vollman 	shanta		     vollman
Alana		Walsh		alana		     walsh
Matthew 	Weiss		matthew 	     weiss
Jennifer	Whalen		jennifer	     whalen
Eleni		Zlotkey 	eleni		     zlotkey

107 rows selected.

SQL> SQL> select first_name,last_name,length(first_name,last_name) from employees;
select first_name,last_name,length(first_name,last_name) from employees
                            *
ERROR at line 1:
ORA-00909: invalid number of arguments


SQL> select first_name,last_name,length(first_name),length(last_name) from employees;

FIRST_NAME	LAST_NAME	LENGTH(FIRST_NAME) LENGTH(LAST_NAME)
--------------- --------------- ------------------ -----------------
Ellen		Abel				 5		   4
Sundar		Ande				 6		   4
Mozhe		Atkinson			 5		   8
David		Austin				 5		   6
Hermann 	Baer				 7		   4
Shelli		Baida				 6		   5
Amit		Banda				 4		   5
Elizabeth	Bates				 9		   5
Sarah		Bell				 5		   4
David		Bernstein			 5		   9
Laura		Bissot				 5		   6
Harrison	Bloom				 8		   5
Alexis		Bull				 6		   4
Anthony 	Cabrio				 7		   6
Gerald		Cambrault			 6		   9
Nanette 	Cambrault			 7		   9
John		Chen				 4		   4
Kelly		Chung				 5		   5
Karen		Colmenares			 5		  10
Curtis		Davies				 6		   6
Lex		De Haan 			 3		   7
Julia		Dellinger			 5		   9
Jennifer	Dilly				 8		   5
Louise		Doran				 6		   5
Bruce		Ernst				 5		   5
Alberto 	Errazuriz			 7		   9
Britney 	Everett 			 7		   7
Daniel		Faviet				 6		   6
Pat		Fay				 3		   3
Kevin		Feeney				 5		   6
Jean		Fleaur				 4		   6
Tayler		Fox				 6		   3
Adam		Fripp				 4		   5
Timothy 	Gates				 7		   5
Ki		Gee				 2		   3
Girard		Geoni				 6		   5
William 	Gietz				 7		   5
Douglas 	Grant				 7		   5
Kimberely	Grant				 9		   5
Nancy		Greenberg			 5		   9
Danielle	Greene				 8		   6
Peter		Hall				 5		   4
Michael 	Hartstein			 7		   9
Shelley 	Higgins 			 7		   7
Guy		Himuro				 3		   6
Alexander	Hunold				 9		   6
Alyssa		Hutton				 6		   6
Charles 	Johnson 			 7		   7
Vance		Jones				 5		   5
Payam		Kaufling			 5		   8
Alexander	Khoo				 9		   4
Janette 	King				 7		   4
Steven		King				 6		   4
Neena		Kochhar 			 5		   7
Sundita 	Kumar				 7		   5
Renske		Ladwig				 6		   6
James		Landry				 5		   6
David		Lee				 5		   3
Jack		Livingston			 4		  10
Diana		Lorentz 			 5		   7
Jason		Mallin				 5		   6
Steven		Markle				 6		   6
James		Marlow				 5		   6
Mattea		Marvins 			 6		   7
Randall 	Matos				 7		   5
Susan		Mavris				 5		   6
Samuel		McCain				 6		   6
Allan		McEwen				 5		   6
Irene		Mikkilineni			 5		  11
Kevin		Mourgos 			 5		   7
Julia		Nayer				 5		   5
Donald		OConnell			 6		   8
Christopher	Olsen				11		   5
TJ		Olson				 2		   5
Lisa		Ozer				 4		   4
Karen		Partners			 5		   8
Valli		Pataballa			 5		   9
Joshua		Patel				 6		   5
Randall 	Perkins 			 7		   7
Hazel		Philtanker			 5		  10
Luis		Popp				 4		   4
Trenna		Rajs				 6		   4
Den		Raphaely			 3		   8
Michael 	Rogers				 7		   6
John		Russell 			 4		   7
Nandita 	Sarchand			 7		   8
Ismael		Sciarra 			 6		   7
John		Seo				 4		   3
Sarath		Sewall				 6		   6
Lindsey 	Smith				 7		   5
William 	Smith				 7		   5
Stephen 	Stiles				 7		   6
Martha		Sullivan			 6		   8
Patrick 	Sully				 7		   5
Jonathon	Taylor				 8		   6
Winston 	Taylor				 7		   6
Sigal		Tobias				 5		   6
Peter		Tucker				 5		   6
Oliver		Tuvault 			 6		   7
Jose Manuel	Urman				11		   5
Peter		Vargas				 5		   6
Clara		Vishney 			 5		   7
Shanta		Vollman 			 6		   7
Alana		Walsh				 5		   5
Matthew 	Weiss				 7		   5
Jennifer	Whalen				 8		   6
Eleni		Zlotkey 			 5		   7

107 rows selected.

SQL> SQL> select first_name,substr(first_name,2,5) from employees;

FIRST_NAME	SUBSTR(FIRST_NAME,2,
--------------- --------------------
Ellen		llen
Sundar		undar
Mozhe		ozhe
David		avid
Hermann 	erman
Shelli		helli
Amit		mit
Elizabeth	lizab
Sarah		arah
David		avid
Laura		aura
Harrison	arris
Alexis		lexis
Anthony 	nthon
Gerald		erald
Nanette 	anett
John		ohn
Kelly		elly
Karen		aren
Curtis		urtis
Lex		ex
Julia		ulia
Jennifer	ennif
Louise		ouise
Bruce		ruce
Alberto 	lbert
Britney 	ritne
Daniel		aniel
Pat		at
Kevin		evin
Jean		ean
Tayler		ayler
Adam		dam
Timothy 	imoth
Ki		i
Girard		irard
William 	illia
Douglas 	ougla
Kimberely	imber
Nancy		ancy
Danielle	aniel
Peter		eter
Michael 	ichae
Shelley 	helle
Guy		uy
Alexander	lexan
Alyssa		lyssa
Charles 	harle
Vance		ance
Payam		ayam
Alexander	lexan
Janette 	anett
Steven		teven
Neena		eena
Sundita 	undit
Renske		enske
James		ames
David		avid
Jack		ack
Diana		iana
Jason		ason
Steven		teven
James		ames
Mattea		attea
Randall 	andal
Susan		usan
Samuel		amuel
Allan		llan
Irene		rene
Kevin		evin
Julia		ulia
Donald		onald
Christopher	hrist
TJ		J
Lisa		isa
Karen		aren
Valli		alli
Joshua		oshua
Randall 	andal
Hazel		azel
Luis		uis
Trenna		renna
Den		en
Michael 	ichae
John		ohn
Nandita 	andit
Ismael		smael
John		ohn
Sarath		arath
Lindsey 	indse
William 	illia
Stephen 	tephe
Martha		artha
Patrick 	atric
Jonathon	onath
Winston 	insto
Sigal		igal
Peter		eter
Oliver		liver
Jose Manuel	ose M
Peter		eter
Clara		lara
Shanta		hanta
Alana		lana
Matthew 	atthe
Jennifer	ennif
Eleni		leni

107 rows selected.

SQL> 
SQL> select last_name,substr(last_name,1,3) from employees;

LAST_NAME	SUBSTR(LAST_
--------------- ------------
Abel		Abe
Ande		And
Atkinson	Atk
Austin		Aus
Baer		Bae
Baida		Bai
Banda		Ban
Bates		Bat
Bell		Bel
Bernstein	Ber
Bissot		Bis
Bloom		Blo
Bull		Bul
Cabrio		Cab
Cambrault	Cam
Cambrault	Cam
Chen		Che
Chung		Chu
Colmenares	Col
Davies		Dav
De Haan 	De
Dellinger	Del
Dilly		Dil
Doran		Dor
Ernst		Ern
Errazuriz	Err
Everett 	Eve
Faviet		Fav
Fay		Fay
Feeney		Fee
Fleaur		Fle
Fox		Fox
Fripp		Fri
Gates		Gat
Gee		Gee
Geoni		Geo
Gietz		Gie
Grant		Gra
Grant		Gra
Greenberg	Gre
Greene		Gre
Hall		Hal
Hartstein	Har
Higgins 	Hig
Himuro		Him
Hunold		Hun
Hutton		Hut
Johnson 	Joh
Jones		Jon
Kaufling	Kau
Khoo		Kho
King		Kin
King		Kin
Kochhar 	Koc
Kumar		Kum
Ladwig		Lad
Landry		Lan
Lee		Lee
Livingston	Liv
Lorentz 	Lor
Mallin		Mal
Markle		Mar
Marlow		Mar
Marvins 	Mar
Matos		Mat
Mavris		Mav
McCain		McC
McEwen		McE
Mikkilineni	Mik
Mourgos 	Mou
Nayer		Nay
OConnell	OCo
Olsen		Ols
Olson		Ols
Ozer		Oze
Partners	Par
Pataballa	Pat
Patel		Pat
Perkins 	Per
Philtanker	Phi
Popp		Pop
Rajs		Raj
Raphaely	Rap
Rogers		Rog
Russell 	Rus
Sarchand	Sar
Sciarra 	Sci
Seo		Seo
Sewall		Sew
Smith		Smi
Smith		Smi
Stiles		Sti
Sullivan	Sul
Sully		Sul
Taylor		Tay
Taylor		Tay
Tobias		Tob
Tucker		Tuc
Tuvault 	Tuv
Urman		Urm
Vargas		Var
Vishney 	Vis
Vollman 	Vol
Walsh		Wal
Weiss		Wei
Whalen		Wha
Zlotkey 	Zlo

107 rows selected.

SQL> 
SQL> select first_name,last_name,substr(first_name,1,3),substr(last_name,2,4) from employees;

FIRST_NAME	LAST_NAME	SUBSTR(FIRST SUBSTR(LAST_NAME
--------------- --------------- ------------ ----------------
Ellen		Abel		Ell	     bel
Sundar		Ande		Sun	     nde
Mozhe		Atkinson	Moz	     tkin
David		Austin		Dav	     usti
Hermann 	Baer		Her	     aer
Shelli		Baida		She	     aida
Amit		Banda		Ami	     anda
Elizabeth	Bates		Eli	     ates
Sarah		Bell		Sar	     ell
David		Bernstein	Dav	     erns
Laura		Bissot		Lau	     isso
Harrison	Bloom		Har	     loom
Alexis		Bull		Ale	     ull
Anthony 	Cabrio		Ant	     abri
Gerald		Cambrault	Ger	     ambr
Nanette 	Cambrault	Nan	     ambr
John		Chen		Joh	     hen
Kelly		Chung		Kel	     hung
Karen		Colmenares	Kar	     olme
Curtis		Davies		Cur	     avie
Lex		De Haan 	Lex	     e Ha
Julia		Dellinger	Jul	     elli
Jennifer	Dilly		Jen	     illy
Louise		Doran		Lou	     oran
Bruce		Ernst		Bru	     rnst
Alberto 	Errazuriz	Alb	     rraz
Britney 	Everett 	Bri	     vere
Daniel		Faviet		Dan	     avie
Pat		Fay		Pat	     ay
Kevin		Feeney		Kev	     eene
Jean		Fleaur		Jea	     leau
Tayler		Fox		Tay	     ox
Adam		Fripp		Ada	     ripp
Timothy 	Gates		Tim	     ates
Ki		Gee		Ki	     ee
Girard		Geoni		Gir	     eoni
William 	Gietz		Wil	     ietz
Douglas 	Grant		Dou	     rant
Kimberely	Grant		Kim	     rant
Nancy		Greenberg	Nan	     reen
Danielle	Greene		Dan	     reen
Peter		Hall		Pet	     all
Michael 	Hartstein	Mic	     arts
Shelley 	Higgins 	She	     iggi
Guy		Himuro		Guy	     imur
Alexander	Hunold		Ale	     unol
Alyssa		Hutton		Aly	     utto
Charles 	Johnson 	Cha	     ohns
Vance		Jones		Van	     ones
Payam		Kaufling	Pay	     aufl
Alexander	Khoo		Ale	     hoo
Janette 	King		Jan	     ing
Steven		King		Ste	     ing
Neena		Kochhar 	Nee	     ochh
Sundita 	Kumar		Sun	     umar
Renske		Ladwig		Ren	     adwi
James		Landry		Jam	     andr
David		Lee		Dav	     ee
Jack		Livingston	Jac	     ivin
Diana		Lorentz 	Dia	     oren
Jason		Mallin		Jas	     alli
Steven		Markle		Ste	     arkl
James		Marlow		Jam	     arlo
Mattea		Marvins 	Mat	     arvi
Randall 	Matos		Ran	     atos
Susan		Mavris		Sus	     avri
Samuel		McCain		Sam	     cCai
Allan		McEwen		All	     cEwe
Irene		Mikkilineni	Ire	     ikki
Kevin		Mourgos 	Kev	     ourg
Julia		Nayer		Jul	     ayer
Donald		OConnell	Don	     Conn
Christopher	Olsen		Chr	     lsen
TJ		Olson		TJ	     lson
Lisa		Ozer		Lis	     zer
Karen		Partners	Kar	     artn
Valli		Pataballa	Val	     atab
Joshua		Patel		Jos	     atel
Randall 	Perkins 	Ran	     erki
Hazel		Philtanker	Haz	     hilt
Luis		Popp		Lui	     opp
Trenna		Rajs		Tre	     ajs
Den		Raphaely	Den	     apha
Michael 	Rogers		Mic	     oger
John		Russell 	Joh	     usse
Nandita 	Sarchand	Nan	     arch
Ismael		Sciarra 	Ism	     ciar
John		Seo		Joh	     eo
Sarath		Sewall		Sar	     ewal
Lindsey 	Smith		Lin	     mith
William 	Smith		Wil	     mith
Stephen 	Stiles		Ste	     tile
Martha		Sullivan	Mar	     ulli
Patrick 	Sully		Pat	     ully
Jonathon	Taylor		Jon	     aylo
Winston 	Taylor		Win	     aylo
Sigal		Tobias		Sig	     obia
Peter		Tucker		Pet	     ucke
Oliver		Tuvault 	Oli	     uvau
Jose Manuel	Urman		Jos	     rman
Peter		Vargas		Pet	     arga
Clara		Vishney 	Cla	     ishn
Shanta		Vollman 	Sha	     ollm
Alana		Walsh		Ala	     alsh
Matthew 	Weiss		Mat	     eiss
Jennifer	Whalen		Jen	     hale
Eleni		Zlotkey 	Ele	     lotk

107 rows selected.

SQL> 

TO SEE THE LAST (ANY NUMBER OF CHARACTERS) FROM FIRST OR LAST NAME;

SELECT FIRST_NAME,SUBSTR(FIRST_NAME,LENGTH(FIRST_NAME)-(N-1),N) FROM FIELD NAME(EMPLOYEES,DEPARTMENT) WHERE N=THE LAST NUMBER OF CHARACTERS TO BE SEEN.

SQL> select first_name,substr(first_name,length(first_name)-3,4) from employees;

FIRST_NAME	SUBSTR(FIRST_NAM
--------------- ----------------
Ellen		llen
Sundar		ndar
Mozhe		ozhe
David		avid
Hermann 	mann
Shelli		elli
Amit		Amit
Elizabeth	beth
Sarah		arah
David		avid
Laura		aura
Harrison	ison
Alexis		exis
Anthony 	hony
Gerald		rald
Nanette 	ette
John		John
Kelly		elly
Karen		aren
Curtis		rtis
Lex		Lex
Julia		ulia
Jennifer	ifer
Louise		uise
Bruce		ruce
Alberto 	erto
Britney 	tney
Daniel		niel
Pat		Pat
Kevin		evin
Jean		Jean
Tayler		yler
Adam		Adam
Timothy 	othy
Ki		i
Girard		rard
William 	liam
Douglas 	glas
Kimberely	rely
Nancy		ancy
Danielle	elle
Peter		eter
Michael 	hael
Shelley 	lley
Guy		Guy
Alexander	nder
Alyssa		yssa
Charles 	rles
Vance		ance
Payam		ayam
Alexander	nder
Janette 	ette
Steven		even
Neena		eena
Sundita 	dita
Renske		nske
James		ames
David		avid
Jack		Jack
Diana		iana
Jason		ason
Steven		even
James		ames
Mattea		ttea
Randall 	dall
Susan		usan
Samuel		muel
Allan		llan
Irene		rene
Kevin		evin
Julia		ulia
Donald		nald
Christopher	pher
TJ		J
Lisa		Lisa
Karen		aren
Valli		alli
Joshua		shua
Randall 	dall
Hazel		azel
Luis		Luis
Trenna		enna
Den		Den
Michael 	hael
John		John
Nandita 	dita
Ismael		mael
John		John
Sarath		rath
Lindsey 	dsey
William 	liam
Stephen 	phen
Martha		rtha
Patrick 	rick
Jonathon	thon
Winston 	ston
Sigal		igal
Peter		eter
Oliver		iver
Jose Manuel	nuel
Peter		eter
Clara		lara
Shanta		anta
Alana		lana
Matthew 	thew
Jennifer	ifer
Eleni		leni

107 rows selected.

SQL> 

SQL> select last_name,substr(last_name,length(last_name)-2,3) from employees;

LAST_NAME	SUBSTR(LAST_
--------------- ------------
Abel		bel
Ande		nde
Atkinson	son
Austin		tin
Baer		aer
Baida		ida
Banda		nda
Bates		tes
Bell		ell
Bernstein	ein
Bissot		sot
Bloom		oom
Bull		ull
Cabrio		rio
Cambrault	ult
Cambrault	ult
Chen		hen
Chung		ung
Colmenares	res
Davies		ies
De Haan 	aan
Dellinger	ger
Dilly		lly
Doran		ran
Ernst		nst
Errazuriz	riz
Everett 	ett
Faviet		iet
Fay		Fay
Feeney		ney
Fleaur		aur
Fox		Fox
Fripp		ipp
Gates		tes
Gee		Gee
Geoni		oni
Gietz		etz
Grant		ant
Grant		ant
Greenberg	erg
Greene		ene
Hall		all
Hartstein	ein
Higgins 	ins
Himuro		uro
Hunold		old
Hutton		ton
Johnson 	son
Jones		nes
Kaufling	ing
Khoo		hoo
King		ing
King		ing
Kochhar 	har
Kumar		mar
Ladwig		wig
Landry		dry
Lee		Lee
Livingston	ton
Lorentz 	ntz
Mallin		lin
Markle		kle
Marlow		low
Marvins 	ins
Matos		tos
Mavris		ris
McCain		ain
McEwen		wen
Mikkilineni	eni
Mourgos 	gos
Nayer		yer
OConnell	ell
Olsen		sen
Olson		son
Ozer		zer
Partners	ers
Pataballa	lla
Patel		tel
Perkins 	ins
Philtanker	ker
Popp		opp
Rajs		ajs
Raphaely	ely
Rogers		ers
Russell 	ell
Sarchand	and
Sciarra 	rra
Seo		Seo
Sewall		all
Smith		ith
Smith		ith
Stiles		les
Sullivan	van
Sully		lly
Taylor		lor
Taylor		lor
Tobias		ias
Tucker		ker
Tuvault 	ult
Urman		man
Vargas		gas
Vishney 	ney
Vollman 	man
Walsh		lsh
Weiss		iss
Whalen		len
Zlotkey 	key

107 rows selected.

SQL> 

SQL> select first_name,last_name,substr(first_name,length(first_name)-3,4),substr(last_name,length
  2  (last_name)-3,4) from employees;

FIRST_NAME	LAST_NAME	SUBSTR(FIRST_NAM SUBSTR(LAST_NAME
--------------- --------------- ---------------- ----------------
Ellen		Abel		llen		 Abel
Sundar		Ande		ndar		 Ande
Mozhe		Atkinson	ozhe		 nson
David		Austin		avid		 stin
Hermann 	Baer		mann		 Baer
Shelli		Baida		elli		 aida
Amit		Banda		Amit		 anda
Elizabeth	Bates		beth		 ates
Sarah		Bell		arah		 Bell
David		Bernstein	avid		 tein
Laura		Bissot		aura		 ssot
Harrison	Bloom		ison		 loom
Alexis		Bull		exis		 Bull
Anthony 	Cabrio		hony		 brio
Gerald		Cambrault	rald		 ault
Nanette 	Cambrault	ette		 ault
John		Chen		John		 Chen
Kelly		Chung		elly		 hung
Karen		Colmenares	aren		 ares
Curtis		Davies		rtis		 vies
Lex		De Haan 	Lex		 Haan
Julia		Dellinger	ulia		 nger
Jennifer	Dilly		ifer		 illy
Louise		Doran		uise		 oran
Bruce		Ernst		ruce		 rnst
Alberto 	Errazuriz	erto		 uriz
Britney 	Everett 	tney		 rett
Daniel		Faviet		niel		 viet
Pat		Fay		Pat		 Fay
Kevin		Feeney		evin		 eney
Jean		Fleaur		Jean		 eaur
Tayler		Fox		yler		 Fox
Adam		Fripp		Adam		 ripp
Timothy 	Gates		othy		 ates
Ki		Gee		i		 Gee
Girard		Geoni		rard		 eoni
William 	Gietz		liam		 ietz
Douglas 	Grant		glas		 rant
Kimberely	Grant		rely		 rant
Nancy		Greenberg	ancy		 berg
Danielle	Greene		elle		 eene
Peter		Hall		eter		 Hall
Michael 	Hartstein	hael		 tein
Shelley 	Higgins 	lley		 gins
Guy		Himuro		Guy		 muro
Alexander	Hunold		nder		 nold
Alyssa		Hutton		yssa		 tton
Charles 	Johnson 	rles		 nson
Vance		Jones		ance		 ones
Payam		Kaufling	ayam		 ling
Alexander	Khoo		nder		 Khoo
Janette 	King		ette		 King
Steven		King		even		 King
Neena		Kochhar 	eena		 hhar
Sundita 	Kumar		dita		 umar
Renske		Ladwig		nske		 dwig
James		Landry		ames		 ndry
David		Lee		avid		 Lee
Jack		Livingston	Jack		 ston
Diana		Lorentz 	iana		 entz
Jason		Mallin		ason		 llin
Steven		Markle		even		 rkle
James		Marlow		ames		 rlow
Mattea		Marvins 	ttea		 vins
Randall 	Matos		dall		 atos
Susan		Mavris		usan		 vris
Samuel		McCain		muel		 Cain
Allan		McEwen		llan		 Ewen
Irene		Mikkilineni	rene		 neni
Kevin		Mourgos 	evin		 rgos
Julia		Nayer		ulia		 ayer
Donald		OConnell	nald		 nell
Christopher	Olsen		pher		 lsen
TJ		Olson		J		 lson
Lisa		Ozer		Lisa		 Ozer
Karen		Partners	aren		 ners
Valli		Pataballa	alli		 alla
Joshua		Patel		shua		 atel
Randall 	Perkins 	dall		 kins
Hazel		Philtanker	azel		 nker
Luis		Popp		Luis		 Popp
Trenna		Rajs		enna		 Rajs
Den		Raphaely	Den		 aely
Michael 	Rogers		hael		 gers
John		Russell 	John		 sell
Nandita 	Sarchand	dita		 hand
Ismael		Sciarra 	mael		 arra
John		Seo		John		 Seo
Sarath		Sewall		rath		 wall
Lindsey 	Smith		dsey		 mith
William 	Smith		liam		 mith
Stephen 	Stiles		phen		 iles
Martha		Sullivan	rtha		 ivan
Patrick 	Sully		rick		 ully
Jonathon	Taylor		thon		 ylor
Winston 	Taylor		ston		 ylor
Sigal		Tobias		igal		 bias
Peter		Tucker		eter		 cker
Oliver		Tuvault 	iver		 ault
Jose Manuel	Urman		nuel		 rman
Peter		Vargas		eter		 rgas
Clara		Vishney 	lara		 hney
Shanta		Vollman 	anta		 lman
Alana		Walsh		lana		 alsh
Matthew 	Weiss		thew		 eiss
Jennifer	Whalen		ifer		 alen
Eleni		Zlotkey 	leni		 tkey

107 rows selected.

SQL> 

SQL> select first_name,last_name,substr(first_name,length(first_name)-2,3),substr(last_name,length
  2  (last_name)-2,3) from employees
  3  ;

FIRST_NAME	LAST_NAME	SUBSTR(FIRST SUBSTR(LAST_
--------------- --------------- ------------ ------------
Ellen		Abel		len	     bel
Sundar		Ande		dar	     nde
Mozhe		Atkinson	zhe	     son
David		Austin		vid	     tin
Hermann 	Baer		ann	     aer
Shelli		Baida		lli	     ida
Amit		Banda		mit	     nda
Elizabeth	Bates		eth	     tes
Sarah		Bell		rah	     ell
David		Bernstein	vid	     ein
Laura		Bissot		ura	     sot
Harrison	Bloom		son	     oom
Alexis		Bull		xis	     ull
Anthony 	Cabrio		ony	     rio
Gerald		Cambrault	ald	     ult
Nanette 	Cambrault	tte	     ult
John		Chen		ohn	     hen
Kelly		Chung		lly	     ung
Karen		Colmenares	ren	     res
Curtis		Davies		tis	     ies
Lex		De Haan 	Lex	     aan
Julia		Dellinger	lia	     ger
Jennifer	Dilly		fer	     lly
Louise		Doran		ise	     ran
Bruce		Ernst		uce	     nst
Alberto 	Errazuriz	rto	     riz
Britney 	Everett 	ney	     ett
Daniel		Faviet		iel	     iet
Pat		Fay		Pat	     Fay
Kevin		Feeney		vin	     ney
Jean		Fleaur		ean	     aur
Tayler		Fox		ler	     Fox
Adam		Fripp		dam	     ipp
Timothy 	Gates		thy	     tes
Ki		Gee		Ki	     Gee
Girard		Geoni		ard	     oni
William 	Gietz		iam	     etz
Douglas 	Grant		las	     ant
Kimberely	Grant		ely	     ant
Nancy		Greenberg	ncy	     erg
Danielle	Greene		lle	     ene
Peter		Hall		ter	     all
Michael 	Hartstein	ael	     ein
Shelley 	Higgins 	ley	     ins
Guy		Himuro		Guy	     uro
Alexander	Hunold		der	     old
Alyssa		Hutton		ssa	     ton
Charles 	Johnson 	les	     son
Vance		Jones		nce	     nes
Payam		Kaufling	yam	     ing
Alexander	Khoo		der	     hoo
Janette 	King		tte	     ing
Steven		King		ven	     ing
Neena		Kochhar 	ena	     har
Sundita 	Kumar		ita	     mar
Renske		Ladwig		ske	     wig
James		Landry		mes	     dry
David		Lee		vid	     Lee
Jack		Livingston	ack	     ton
Diana		Lorentz 	ana	     ntz
Jason		Mallin		son	     lin
Steven		Markle		ven	     kle
James		Marlow		mes	     low
Mattea		Marvins 	tea	     ins
Randall 	Matos		all	     tos
Susan		Mavris		san	     ris
Samuel		McCain		uel	     ain
Allan		McEwen		lan	     wen
Irene		Mikkilineni	ene	     eni
Kevin		Mourgos 	vin	     gos
Julia		Nayer		lia	     yer
Donald		OConnell	ald	     ell
Christopher	Olsen		her	     sen
TJ		Olson		TJ	     son
Lisa		Ozer		isa	     zer
Karen		Partners	ren	     ers
Valli		Pataballa	lli	     lla
Joshua		Patel		hua	     tel
Randall 	Perkins 	all	     ins
Hazel		Philtanker	zel	     ker
Luis		Popp		uis	     opp
Trenna		Rajs		nna	     ajs
Den		Raphaely	Den	     ely
Michael 	Rogers		ael	     ers
John		Russell 	ohn	     ell
Nandita 	Sarchand	ita	     and
Ismael		Sciarra 	ael	     rra
John		Seo		ohn	     Seo
Sarath		Sewall		ath	     all
Lindsey 	Smith		sey	     ith
William 	Smith		iam	     ith
Stephen 	Stiles		hen	     les
Martha		Sullivan	tha	     van
Patrick 	Sully		ick	     lly
Jonathon	Taylor		hon	     lor
Winston 	Taylor		ton	     lor
Sigal		Tobias		gal	     ias
Peter		Tucker		ter	     ker
Oliver		Tuvault 	ver	     ult
Jose Manuel	Urman		uel	     man
Peter		Vargas		ter	     gas
Clara		Vishney 	ara	     ney
Shanta		Vollman 	nta	     man
Alana		Walsh		ana	     lsh
Matthew 	Weiss		hew	     iss
Jennifer	Whalen		fer	     len
Eleni		Zlotkey 	eni	     key

107 rows selected.

SQL> 





