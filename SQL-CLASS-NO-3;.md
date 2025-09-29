USE OF CONCATINATE OPERATOR IN SQL AND FETCHING DATAS BY USING DQL STATEMENTS;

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

8 rows selected.

SQL> desc COUNTRIES
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 COUNTRY_ID												   NOT NULL CHAR(2)
 COUNTRY_NAME												    VARCHAR2(40)
 REGION_ID												    NUMBER

SQL> select COUNTRY_ID,COUNTRY_NAME,REGION_ID from COUNTRIES;

CO COUNTRY_NAME 			     REGION_ID
-- ---------------------------------------- ----------
AR Argentina					     2
AU Australia					     3
BE Belgium					     1
BR Brazil					     2
CA Canada					     2
CH Switzerland					     1
CN China					     3
DE Germany					     1
DK Denmark					     1
EG Egypt					     4
FR France					     1
IL Israel					     4
IN India					     3
IT Italy					     1
JP Japan					     3
KW Kuwait					     4
ML Malaysia					     3
MX Mexico					     2
NG Nigeria					     4
NL Netherlands					     1
SG Singapore					     3
UK United Kingdom				     1
US United States of America			     2
ZM Zambia					     4
ZW Zimbabwe					     4

25 rows selected.

SQL> desc LOCATIONS
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 LOCATION_ID												   NOT NULL NUMBER(4)
 STREET_ADDRESS 											    VARCHAR2(40)
 POSTAL_CODE												    VARCHAR2(12)
 CITY													   NOT NULL VARCHAR2(30)
 STATE_PROVINCE 											    VARCHAR2(25)
 COUNTRY_ID												    CHAR(2)

SQL> select LOCATION_ID,POSTAL_CODE,COUNTRY_ID from LOCATIONS;

LOCATION_ID POSTAL_CODE  CO
----------- ------------ --
       1000 00989	 IT
       1100 10934	 IT
       1200 1689	 JP
       1300 6823	 JP
       1400 26192	 US
       1500 99236	 US
       1600 50090	 US
       1700 98199	 US
       1800 M5V 2L7	 CA
       1900 YSW 9T2	 CA
       2000 190518	 CN
       2100 490231	 IN
       2200 2901	 AU
       2300 540198	 SG
       2400		 UK
       2500 OX9 9ZB	 UK
       2600 09629850293  UK
       2700 80925	 DE
       2800 01307-002	 BR
       2900 1730	 CH
       3000 3095	 CH
       3100 3029SK	 NL
       3200 11932	 MX

23 rows selected.

SQL> desc employees
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 EMPLOYEE_ID												   NOT NULL NUMBER(6)
 FIRST_NAME												    VARCHAR2(20)
 LAST_NAME												   NOT NULL VARCHAR2(25)
 EMAIL													   NOT NULL VARCHAR2(25)
 PHONE_NUMBER												    VARCHAR2(20)
 HIRE_DATE												   NOT NULL DATE
 JOB_ID 												   NOT NULL VARCHAR2(10)
 SALARY 												    NUMBER(8,2)
 COMMISSION_PCT 											    NUMBER(2,2)
 MANAGER_ID												    NUMBER(6)
 DEPARTMENT_ID												    NUMBER(4)

SQL> select employee_id "empno",first_name || ' ' || last_name "Full Name",salary "Monthly Sal",salary*12 "Yearly Sal",salary*15 "PF",commission_pct "compct",deparrment_id "deptno" from employees;
select employee_id "empno",first_name || ' ' || last_name "Full Name",salary "Monthly Sal",salary*2 "Yearly Sal",salary*15 "PF",commission_pct "compct",deparrment_id "deptno" from employees
                                                                                                                                                        *
ERROR at line 1:
ORA-00904: "DEPARRMENT_ID": invalid identifier


SQL> select employee_id "empno",first_name || ' ' || last_name "Full Name",salary "Monthly Sal",salary*12"Yearly Sal",salary*15 "PF",commission_pct "compct",department_id "deptno" from employees;

empno Full Name 				     Monthly Sal Yearly Sal	    PF	   compct deptno
----- ---------------------------------------------- ----------- ---------- ---------- ---------- ------
  100 Steven King					   24000     288000	360000		      90
  101 Neena Kochhar					   17000     204000	255000		      90
  102 Lex De Haan					   17000     204000	255000		      90
  103 Alexander Hunold					    9000     108000	135000		      60
  104 Bruce Ernst					    6000      72000	 90000		      60
  105 David Austin					    4800      57600	 72000		      60
  106 Valli Pataballa					    4800      57600	 72000		      60
  107 Diana Lorentz					    4200      50400	 63000		      60
  108 Nancy Greenberg					   12008     144096	180120		     100
  109 Daniel Faviet					    9000     108000	135000		     100
  110 John Chen 					    8200      98400	123000		     100
  111 Ismael Sciarra					    7700      92400	115500		     100
  112 Jose Manuel Urman 				    7800      93600	117000		     100
  113 Luis Popp 					    6900      82800	103500		     100
  114 Den Raphaely					   11000     132000	165000		      30
  115 Alexander Khoo					    3100      37200	 46500		      30
  116 Shelli Baida					    2900      34800	 43500		      30
  117 Sigal Tobias					    2800      33600	 42000		      30
  118 Guy Himuro					    2600      31200	 39000		      30
  119 Karen Colmenares					    2500      30000	 37500		      30
  120 Matthew Weiss					    8000      96000	120000		      50
  121 Adam Fripp					    8200      98400	123000		      50
  122 Payam Kaufling					    7900      94800	118500		      50
  123 Shanta Vollman					    6500      78000	 97500		      50
  124 Kevin Mourgos					    5800      69600	 87000		      50
  125 Julia Nayer					    3200      38400	 48000		      50
  126 Irene Mikkilineni 				    2700      32400	 40500		      50
  127 James Landry					    2400      28800	 36000		      50
  128 Steven Markle					    2200      26400	 33000		      50
  129 Laura Bissot					    3300      39600	 49500		      50
  130 Mozhe Atkinson					    2800      33600	 42000		      50
  131 James Marlow					    2500      30000	 37500		      50
  132 TJ Olson						    2100      25200	 31500		      50
  133 Jason Mallin					    3300      39600	 49500		      50
  134 Michael Rogers					    2900      34800	 43500		      50
  135 Ki Gee						    2400      28800	 36000		      50
  136 Hazel Philtanker					    2200      26400	 33000		      50
  137 Renske Ladwig					    3600      43200	 54000		      50
  138 Stephen Stiles					    3200      38400	 48000		      50
  139 John Seo						    2700      32400	 40500		      50
  140 Joshua Patel					    2500      30000	 37500		      50
  141 Trenna Rajs					    3500      42000	 52500		      50
  142 Curtis Davies					    3100      37200	 46500		      50
  143 Randall Matos					    2600      31200	 39000		      50
  144 Peter Vargas					    2500      30000	 37500		      50
  145 John Russell					   14000     168000	210000	       .4     80
  146 Karen Partners					   13500     162000	202500	       .3     80
  147 Alberto Errazuriz 				   12000     144000	180000	       .3     80
  148 Gerald Cambrault					   11000     132000	165000	       .3     80
  149 Eleni Zlotkey					   10500     126000	157500	       .2     80
  150 Peter Tucker					   10000     120000	150000	       .3     80
  151 David Bernstein					    9500     114000	142500	      .25     80
  152 Peter Hall					    9000     108000	135000	      .25     80
  153 Christopher Olsen 				    8000      96000	120000	       .2     80
  154 Nanette Cambrault 				    7500      90000	112500	       .2     80
  155 Oliver Tuvault					    7000      84000	105000	      .15     80
  156 Janette King					   10000     120000	150000	      .35     80
  157 Patrick Sully					    9500     114000	142500	      .35     80
  158 Allan McEwen					    9000     108000	135000	      .35     80
  159 Lindsey Smith					    8000      96000	120000	       .3     80
  160 Louise Doran					    7500      90000	112500	       .3     80
  161 Sarath Sewall					    7000      84000	105000	      .25     80
  162 Clara Vishney					   10500     126000	157500	      .25     80
  163 Danielle Greene					    9500     114000	142500	      .15     80
  164 Mattea Marvins					    7200      86400	108000	       .1     80
  165 David Lee 					    6800      81600	102000	       .1     80
  166 Sundar Ande					    6400      76800	 96000	       .1     80
  167 Amit Banda					    6200      74400	 93000	       .1     80
  168 Lisa Ozer 					   11500     138000	172500	      .25     80
  169 Harrison Bloom					   10000     120000	150000	       .2     80
  170 Tayler Fox					    9600     115200	144000	       .2     80
  171 William Smith					    7400      88800	111000	      .15     80
  172 Elizabeth Bates					    7300      87600	109500	      .15     80
  173 Sundita Kumar					    6100      73200	 91500	       .1     80
  174 Ellen Abel					   11000     132000	165000	       .3     80
  175 Alyssa Hutton					    8800     105600	132000	      .25     80
  176 Jonathon Taylor					    8600     103200	129000	       .2     80
  177 Jack Livingston					    8400     100800	126000	       .2     80
  178 Kimberely Grant					    7000      84000	105000	      .15
  179 Charles Johnson					    6200      74400	 93000	       .1     80
  180 Winston Taylor					    3200      38400	 48000		      50
  181 Jean Fleaur					    3100      37200	 46500		      50
  182 Martha Sullivan					    2500      30000	 37500		      50
  183 Girard Geoni					    2800      33600	 42000		      50
  184 Nandita Sarchand					    4200      50400	 63000		      50
  185 Alexis Bull					    4100      49200	 61500		      50
  186 Julia Dellinger					    3400      40800	 51000		      50
  187 Anthony Cabrio					    3000      36000	 45000		      50
  188 Kelly Chung					    3800      45600	 57000		      50
  189 Jennifer Dilly					    3600      43200	 54000		      50
  190 Timothy Gates					    2900      34800	 43500		      50
  191 Randall Perkins					    2500      30000	 37500		      50
  192 Sarah Bell					    4000      48000	 60000		      50
  193 Britney Everett					    3900      46800	 58500		      50
  194 Samuel McCain					    3200      38400	 48000		      50
  195 Vance Jones					    2800      33600	 42000		      50
  196 Alana Walsh					    3100      37200	 46500		      50
  197 Kevin Feeney					    3000      36000	 45000		      50
  198 Donald OConnell					    2600      31200	 39000		      50
  199 Douglas Grant					    2600      31200	 39000		      50
  200 Jennifer Whalen					    4400      52800	 66000		      10
  201 Michael Hartstein 				   13000     156000	195000		      20
  202 Pat Fay						    6000      72000	 90000		      20
  203 Susan Mavris					    6500      78000	 97500		      40
  204 Hermann Baer					   10000     120000	150000		      70
  205 Shelley Higgins					   12008     144096	180120		     110
  206 William Gietz					    8300      99600	124500		     110

107 rows selected.

SQL> SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>10000;


SQL> col "empno" for 99999
SQL> col "Full Name" for a20
SQL> col "Yearly Salary" for 999999
SQL> col "PF" for 9999
SQL> col "Deptno" for 99999
SQL> /

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   108 Nancy Greenberg		   144096  1441    100
   114 Den Raphaely		   132000  1320     30
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   162 Clara Vishney		   126000  1260     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   168 Lisa Ozer		   138000  1380     80
   174 Ellen Abel		   132000  1320     80
   201 Michael Hartstein	   156000  1560     20
   205 Shelley Higgins		   144096  1441    110

15 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary<10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   103 Alexander Hunold 	   108000  1080     60
   104 Bruce Ernst		    72000   720     60
   105 David Austin		    57600   576     60
   106 Valli Pataballa		    57600   576     60
   107 Diana Lorentz		    50400   504     60
   109 Daniel Faviet		   108000  1080    100
   110 John Chen		    98400   984    100
   111 Ismael Sciarra		    92400   924    100
   112 Jose Manuel Urman	    93600   936    100
   113 Luis Popp		    82800   828    100
   115 Alexander Khoo		    37200   372     30

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   116 Shelli Baida		    34800   348     30
   117 Sigal Tobias		    33600   336     30
   118 Guy Himuro		    31200   312     30
   119 Karen Colmenares 	    30000   300     30
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80
   153 Christopher Olsen	    96000   960     80
   154 Nanette Cambrault	    90000   900     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   155 Oliver Tuvault		    84000   840     80
   157 Patrick Sully		   114000  1140     80
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   160 Louise Doran		    90000   900     80
   161 Sarath Sewall		    84000   840     80
   163 Danielle Greene		   114000  1140     80
   164 Mattea Marvins		    86400   864     80
   165 David Lee		    81600   816     80
   166 Sundar Ande		    76800   768     80
   167 Amit Banda		    74400   744     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   170 Tayler Fox		   115200  1152     80
   171 William Smith		    88800   888     80
   172 Elizabeth Bates		    87600   876     80
   173 Sundita Kumar		    73200   732     80
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80
   178 Kimberely Grant		    84000   840
   179 Charles Johnson		    74400   744     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50
   200 Jennifer Whalen		    52800   528     10
   202 Pat Fay			    72000   720     20
   203 Susan Mavris		    78000   780     40
   206 William Gietz		    99600   996    110

88 rows selected.

SQL>   
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>=10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   108 Nancy Greenberg		   144096  1441    100
   114 Den Raphaely		   132000  1320     30
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   156 Janette King		   120000  1200     80
   162 Clara Vishney		   126000  1260     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   174 Ellen Abel		   132000  1320     80
   201 Michael Hartstein	   156000  1560     20
   204 Hermann Baer		   120000  1200     70
   205 Shelley Higgins		   144096  1441    110

19 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary<=10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   103 Alexander Hunold 	   108000  1080     60
   104 Bruce Ernst		    72000   720     60
   105 David Austin		    57600   576     60
   106 Valli Pataballa		    57600   576     60
   107 Diana Lorentz		    50400   504     60
   109 Daniel Faviet		   108000  1080    100
   110 John Chen		    98400   984    100
   111 Ismael Sciarra		    92400   924    100
   112 Jose Manuel Urman	    93600   936    100
   113 Luis Popp		    82800   828    100
   115 Alexander Khoo		    37200   372     30

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   116 Shelli Baida		    34800   348     30
   117 Sigal Tobias		    33600   336     30
   118 Guy Himuro		    31200   312     30
   119 Karen Colmenares 	    30000   300     30
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80
   153 Christopher Olsen	    96000   960     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   154 Nanette Cambrault	    90000   900     80
   155 Oliver Tuvault		    84000   840     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   160 Louise Doran		    90000   900     80
   161 Sarath Sewall		    84000   840     80
   163 Danielle Greene		   114000  1140     80
   164 Mattea Marvins		    86400   864     80
   165 David Lee		    81600   816     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   166 Sundar Ande		    76800   768     80
   167 Amit Banda		    74400   744     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80
   171 William Smith		    88800   888     80
   172 Elizabeth Bates		    87600   876     80
   173 Sundita Kumar		    73200   732     80
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80
   178 Kimberely Grant		    84000   840

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   179 Charles Johnson		    74400   744     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50
   200 Jennifer Whalen		    52800   528     10

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   202 Pat Fay			    72000   720     20
   203 Susan Mavris		    78000   780     40
   204 Hermann Baer		   120000  1200     70
   206 William Gietz		    99600   996    110

92 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary=10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   169 Harrison Bloom		   120000  1200     80
   204 Hermann Baer		   120000  1200     70

SQL> SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>=10000 and department_id=80;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   162 Clara Vishney		   126000  1260     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   174 Ellen Abel		   132000  1320     80

11 rows selected.
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>=10000 and department_id=80 or
  3  department_id=50;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   162 Clara Vishney		   126000  1260     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   174 Ellen Abel		   132000  1320     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   199 Douglas Grant		    31200   312     50

56 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where department_id=80 or department_id=50;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   153 Christopher Olsen	    96000   960     80
   154 Nanette Cambrault	    90000   900     80
   155 Oliver Tuvault		    84000   840     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   160 Louise Doran		    90000   900     80
   161 Sarath Sewall		    84000   840     80
   162 Clara Vishney		   126000  1260     80
   163 Danielle Greene		   114000  1140     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   164 Mattea Marvins		    86400   864     80
   165 David Lee		    81600   816     80
   166 Sundar Ande		    76800   768     80
   167 Amit Banda		    74400   744     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80
   171 William Smith		    88800   888     80
   172 Elizabeth Bates		    87600   876     80
   173 Sundita Kumar		    73200   732     80
   174 Ellen Abel		   132000  1320     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80
   179 Charles Johnson		    74400   744     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50

79 rows selected.
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary<=10000 and department_id=80 or
  3  department_id=50;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80
   153 Christopher Olsen	    96000   960     80
   154 Nanette Cambrault	    90000   900     80
   155 Oliver Tuvault		    84000   840     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   160 Louise Doran		    90000   900     80
   161 Sarath Sewall		    84000   840     80
   163 Danielle Greene		   114000  1140     80
   164 Mattea Marvins		    86400   864     80
   165 David Lee		    81600   816     80
   166 Sundar Ande		    76800   768     80
   167 Amit Banda		    74400   744     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   171 William Smith		    88800   888     80
   172 Elizabeth Bates		    87600   876     80
   173 Sundita Kumar		    73200   732     80
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80
   179 Charles Johnson		    74400   744     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50

71 rows selected.SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary=10000 and department_id=80 or
  3  department_id=50;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   169 Harrison Bloom		   120000  1200     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50

48 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where department_id in(50,80) and       
  3  salary=10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   169 Harrison Bloom		   120000  1200     80

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where department_id in(50,80) and salary>=
  3  10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   156 Janette King		   120000  1200     80
   162 Clara Vishney		   126000  1260     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   174 Ellen Abel		   132000  1320     80

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where department_id in(50,80) and salary<=
  3  10000;

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80
   153 Christopher Olsen	    96000   960     80
   154 Nanette Cambrault	    90000   900     80
   155 Oliver Tuvault		    84000   840     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   160 Louise Doran		    90000   900     80
   161 Sarath Sewall		    84000   840     80
   163 Danielle Greene		   114000  1140     80
   164 Mattea Marvins		    86400   864     80
   165 David Lee		    81600   816     80
   166 Sundar Ande		    76800   768     80
   167 Amit Banda		    74400   744     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   171 William Smith		    88800   888     80
   172 Elizabeth Bates		    87600   876     80
   173 Sundita Kumar		    73200   732     80
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80
   179 Charles Johnson		    74400   744     80
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50

71 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>=8000 and department_id in     
  3  (80,90);

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   153 Christopher Olsen	    96000   960     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   162 Clara Vishney		   126000  1260     80
   163 Danielle Greene		   114000  1140     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80
   174 Ellen Abel		   132000  1320     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80

25 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno" from employees where salary>=8000 and (department_id=80 or
  3  department_id=90);

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   145 John Russell		   168000  1680     80
   146 Karen Partners		   162000  1620     80
   147 Alberto Errazuriz	   144000  1440     80
   148 Gerald Cambrault 	   132000  1320     80
   149 Eleni Zlotkey		   126000  1260     80
   150 Peter Tucker		   120000  1200     80
   151 David Bernstein		   114000  1140     80
   152 Peter Hall		   108000  1080     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   153 Christopher Olsen	    96000   960     80
   156 Janette King		   120000  1200     80
   157 Patrick Sully		   114000  1140     80
   158 Allan McEwen		   108000  1080     80
   159 Lindsey Smith		    96000   960     80
   162 Clara Vishney		   126000  1260     80
   163 Danielle Greene		   114000  1140     80
   168 Lisa Ozer		   138000  1380     80
   169 Harrison Bloom		   120000  1200     80
   170 Tayler Fox		   115200  1152     80
   174 Ellen Abel		   132000  1320     80

 empno Full Name	    Yearly Salary    PF Deptno
------ -------------------- ------------- ----- ------
   175 Alyssa Hutton		   105600  1056     80
   176 Jonathon Taylor		   103200  1032     80
   177 Jack Livingston		   100800  1008     80

25 rows selected.

SQL> 

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   103 Alexander Hunold 	   108000  1080     60
   104 Bruce Ernst		    72000   720     60
   105 David Austin		    57600   576     60
   106 Valli Pataballa		    57600   576     60
   107 Diana Lorentz		    50400   504     60
   108 Nancy Greenberg		   144096  1441    100
   109 Daniel Faviet		   108000  1080    100
   110 John Chen		    98400   984    100

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   111 Ismael Sciarra		    92400   924    100
   112 Jose Manuel Urman	    93600   936    100
   113 Luis Popp		    82800   828    100
   114 Den Raphaely		   132000  1320     30
   115 Alexander Khoo		    37200   372     30
   116 Shelli Baida		    34800   348     30
   117 Sigal Tobias		    33600   336     30
   118 Guy Himuro		    31200   312     30
   119 Karen Colmenares 	    30000   300     30
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   144 Peter Vargas		    30000   300     50
   145 John Russell		   168000  1680     80	       .4
   146 Karen Partners		   162000  1620     80	       .3
   147 Alberto Errazuriz	   144000  1440     80	       .3
   148 Gerald Cambrault 	   132000  1320     80	       .3
   149 Eleni Zlotkey		   126000  1260     80	       .2
   150 Peter Tucker		   120000  1200     80	       .3
   151 David Bernstein		   114000  1140     80	      .25
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   154 Nanette Cambrault	    90000   900     80	       .2

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   155 Oliver Tuvault		    84000   840     80	      .15
   156 Janette King		   120000  1200     80	      .35
   157 Patrick Sully		   114000  1140     80	      .35
   158 Allan McEwen		   108000  1080     80	      .35
   159 Lindsey Smith		    96000   960     80	       .3
   160 Louise Doran		    90000   900     80	       .3
   161 Sarath Sewall		    84000   840     80	      .25
   162 Clara Vishney		   126000  1260     80	      .25
   163 Danielle Greene		   114000  1140     80	      .15
   164 Mattea Marvins		    86400   864     80	       .1
   165 David Lee		    81600   816     80	       .1

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   166 Sundar Ande		    76800   768     80	       .1
   167 Amit Banda		    74400   744     80	       .1
   168 Lisa Ozer		   138000  1380     80	      .25
   169 Harrison Bloom		   120000  1200     80	       .2
   170 Tayler Fox		   115200  1152     80	       .2
   171 William Smith		    88800   888     80	      .15
   172 Elizabeth Bates		    87600   876     80	      .15
   173 Sundita Kumar		    73200   732     80	       .1
   174 Ellen Abel		   132000  1320     80	       .3
   175 Alyssa Hutton		   105600  1056     80	      .25
   176 Jonathon Taylor		   103200  1032     80	       .2

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   177 Jack Livingston		   100800  1008     80	       .2
   178 Kimberely Grant		    84000   840 	      .15
   179 Charles Johnson		    74400   744     80	       .1
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   199 Douglas Grant		    31200   312     50
   200 Jennifer Whalen		    52800   528     10
   201 Michael Hartstein	   156000  1560     20
   202 Pat Fay			    72000   720     20
   203 Susan Mavris		    78000   780     40
   204 Hermann Baer		   120000  1200     70
   205 Shelley Higgins		   144096  1441    110
   206 William Gietz		    99600   996    110

107 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where commission_pct
  3  is null;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   103 Alexander Hunold 	   108000  1080     60
   104 Bruce Ernst		    72000   720     60
   105 David Austin		    57600   576     60
   106 Valli Pataballa		    57600   576     60
   107 Diana Lorentz		    50400   504     60
   108 Nancy Greenberg		   144096  1441    100
   109 Daniel Faviet		   108000  1080    100
   110 John Chen		    98400   984    100

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   111 Ismael Sciarra		    92400   924    100
   112 Jose Manuel Urman	    93600   936    100
   113 Luis Popp		    82800   828    100
   114 Den Raphaely		   132000  1320     30
   115 Alexander Khoo		    37200   372     30
   116 Shelli Baida		    34800   348     30
   117 Sigal Tobias		    33600   336     30
   118 Guy Himuro		    31200   312     30
   119 Karen Colmenares 	    30000   300     30
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   144 Peter Vargas		    30000   300     50
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50
   189 Jennifer Dilly		    43200   432     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50
   200 Jennifer Whalen		    52800   528     10

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   201 Michael Hartstein	   156000  1560     20
   202 Pat Fay			    72000   720     20
   203 Susan Mavris		    78000   780     40
   204 Hermann Baer		   120000  1200     70
   205 Shelley Higgins		   144096  1441    110
   206 William Gietz		    99600   996    110

72 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where commission_pct
  3  is not null;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   145 John Russell		   168000  1680     80	       .4
   146 Karen Partners		   162000  1620     80	       .3
   147 Alberto Errazuriz	   144000  1440     80	       .3
   148 Gerald Cambrault 	   132000  1320     80	       .3
   149 Eleni Zlotkey		   126000  1260     80	       .2
   150 Peter Tucker		   120000  1200     80	       .3
   151 David Bernstein		   114000  1140     80	      .25
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   154 Nanette Cambrault	    90000   900     80	       .2
   155 Oliver Tuvault		    84000   840     80	      .15

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   156 Janette King		   120000  1200     80	      .35
   157 Patrick Sully		   114000  1140     80	      .35
   158 Allan McEwen		   108000  1080     80	      .35
   159 Lindsey Smith		    96000   960     80	       .3
   160 Louise Doran		    90000   900     80	       .3
   161 Sarath Sewall		    84000   840     80	      .25
   162 Clara Vishney		   126000  1260     80	      .25
   163 Danielle Greene		   114000  1140     80	      .15
   164 Mattea Marvins		    86400   864     80	       .1
   165 David Lee		    81600   816     80	       .1
   166 Sundar Ande		    76800   768     80	       .1

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   167 Amit Banda		    74400   744     80	       .1
   168 Lisa Ozer		   138000  1380     80	      .25
   169 Harrison Bloom		   120000  1200     80	       .2
   170 Tayler Fox		   115200  1152     80	       .2
   171 William Smith		    88800   888     80	      .15
   172 Elizabeth Bates		    87600   876     80	      .15
   173 Sundita Kumar		    73200   732     80	       .1
   174 Ellen Abel		   132000  1320     80	       .3
   175 Alyssa Hutton		   105600  1056     80	      .25
   176 Jonathon Taylor		   103200  1032     80	       .2
   177 Jack Livingston		   100800  1008     80	       .2

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   178 Kimberely Grant		    84000   840 	      .15
   179 Charles Johnson		    74400   744     80	       .1

35 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where department_id
  3  is null;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   178 Kimberely Grant		    84000   840 	      .15

SQL> 

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where department_id
  3  is not null;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   103 Alexander Hunold 	   108000  1080     60
   104 Bruce Ernst		    72000   720     60
   105 David Austin		    57600   576     60
   106 Valli Pataballa		    57600   576     60
   107 Diana Lorentz		    50400   504     60
   108 Nancy Greenberg		   144096  1441    100
   109 Daniel Faviet		   108000  1080    100
   110 John Chen		    98400   984    100

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   111 Ismael Sciarra		    92400   924    100
   112 Jose Manuel Urman	    93600   936    100
   113 Luis Popp		    82800   828    100
   114 Den Raphaely		   132000  1320     30
   115 Alexander Khoo		    37200   372     30
   116 Shelli Baida		    34800   348     30
   117 Sigal Tobias		    33600   336     30
   118 Guy Himuro		    31200   312     30
   119 Karen Colmenares 	    30000   300     30
   120 Matthew Weiss		    96000   960     50
   121 Adam Fripp		    98400   984     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   122 Payam Kaufling		    94800   948     50
   123 Shanta Vollman		    78000   780     50
   124 Kevin Mourgos		    69600   696     50
   125 Julia Nayer		    38400   384     50
   126 Irene Mikkilineni	    32400   324     50
   127 James Landry		    28800   288     50
   128 Steven Markle		    26400   264     50
   129 Laura Bissot		    39600   396     50
   130 Mozhe Atkinson		    33600   336     50
   131 James Marlow		    30000   300     50
   132 TJ Olson 		    25200   252     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   133 Jason Mallin		    39600   396     50
   134 Michael Rogers		    34800   348     50
   135 Ki Gee			    28800   288     50
   136 Hazel Philtanker 	    26400   264     50
   137 Renske Ladwig		    43200   432     50
   138 Stephen Stiles		    38400   384     50
   139 John Seo 		    32400   324     50
   140 Joshua Patel		    30000   300     50
   141 Trenna Rajs		    42000   420     50
   142 Curtis Davies		    37200   372     50
   143 Randall Matos		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   144 Peter Vargas		    30000   300     50
   145 John Russell		   168000  1680     80	       .4
   146 Karen Partners		   162000  1620     80	       .3
   147 Alberto Errazuriz	   144000  1440     80	       .3
   148 Gerald Cambrault 	   132000  1320     80	       .3
   149 Eleni Zlotkey		   126000  1260     80	       .2
   150 Peter Tucker		   120000  1200     80	       .3
   151 David Bernstein		   114000  1140     80	      .25
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   154 Nanette Cambrault	    90000   900     80	       .2

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   155 Oliver Tuvault		    84000   840     80	      .15
   156 Janette King		   120000  1200     80	      .35
   157 Patrick Sully		   114000  1140     80	      .35
   158 Allan McEwen		   108000  1080     80	      .35
   159 Lindsey Smith		    96000   960     80	       .3
   160 Louise Doran		    90000   900     80	       .3
   161 Sarath Sewall		    84000   840     80	      .25
   162 Clara Vishney		   126000  1260     80	      .25
   163 Danielle Greene		   114000  1140     80	      .15
   164 Mattea Marvins		    86400   864     80	       .1
   165 David Lee		    81600   816     80	       .1

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   166 Sundar Ande		    76800   768     80	       .1
   167 Amit Banda		    74400   744     80	       .1
   168 Lisa Ozer		   138000  1380     80	      .25
   169 Harrison Bloom		   120000  1200     80	       .2
   170 Tayler Fox		   115200  1152     80	       .2
   171 William Smith		    88800   888     80	      .15
   172 Elizabeth Bates		    87600   876     80	      .15
   173 Sundita Kumar		    73200   732     80	       .1
   174 Ellen Abel		   132000  1320     80	       .3
   175 Alyssa Hutton		   105600  1056     80	      .25
   176 Jonathon Taylor		   103200  1032     80	       .2

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   177 Jack Livingston		   100800  1008     80	       .2
   179 Charles Johnson		    74400   744     80	       .1
   180 Winston Taylor		    38400   384     50
   181 Jean Fleaur		    37200   372     50
   182 Martha Sullivan		    30000   300     50
   183 Girard Geoni		    33600   336     50
   184 Nandita Sarchand 	    50400   504     50
   185 Alexis Bull		    49200   492     50
   186 Julia Dellinger		    40800   408     50
   187 Anthony Cabrio		    36000   360     50
   188 Kelly Chung		    45600   456     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   189 Jennifer Dilly		    43200   432     50
   190 Timothy Gates		    34800   348     50
   191 Randall Perkins		    30000   300     50
   192 Sarah Bell		    48000   480     50
   193 Britney Everett		    46800   468     50
   194 Samuel McCain		    38400   384     50
   195 Vance Jones		    33600   336     50
   196 Alana Walsh		    37200   372     50
   197 Kevin Feeney		    36000   360     50
   198 Donald OConnell		    31200   312     50
   199 Douglas Grant		    31200   312     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   200 Jennifer Whalen		    52800   528     10
   201 Michael Hartstein	   156000  1560     20
   202 Pat Fay			    72000   720     20
   203 Susan Mavris		    78000   780     40
   204 Hermann Baer		   120000  1200     70
   205 Shelley Higgins		   144096  1441    110
   206 William Gietz		    99600   996    110

106 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like 'Peter';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   152 Peter Hall		   108000  1080     80	      .25
   150 Peter Tucker		   120000  1200     80	       .3
   144 Peter Vargas		    30000   300     50

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  ='Peter';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   152 Peter Hall		   108000  1080     80	      .25
   150 Peter Tucker		   120000  1200     80	       .3
   144 Peter Vargas		    30000   300     50

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like 'P%';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   202 Pat Fay			    72000   720     20
   152 Peter Hall		   108000  1080     80	      .25
   122 Payam Kaufling		    94800   948     50
   157 Patrick Sully		   114000  1140     80	      .35
   150 Peter Tucker		   120000  1200     80	       .3
   144 Peter Vargas		    30000   300     50

6 rows selected.

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  ='P%';

no rows selected


SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_e';

no rows selected

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_e%';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   101 Neena Kochhar		   204000  2040     90
   102 Lex De Haan		   204000  2040     90
   114 Den Raphaely		   132000  1320     30
   124 Kevin Mourgos		    69600   696     50
   137 Renske Ladwig		    43200   432     50
   144 Peter Vargas		    30000   300     50
   148 Gerald Cambrault 	   132000  1320     80	       .3
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   181 Jean Fleaur		    37200   372     50
   188 Kelly Chung		    45600   456     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   189 Jennifer Dilly		    43200   432     50
   197 Kevin Feeney		    36000   360     50
   200 Jennifer Whalen		    52800   528     10
   204 Hermann Baer		   120000  1200     70

15 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '__e%';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   100 Steven King		   288000  2880     90
   101 Neena Kochhar		   204000  2040     90
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   116 Shelli Baida		    34800   348     30
   126 Irene Mikkilineni	    32400   324     50
   128 Steven Markle		    26400   264     50
   138 Stephen Stiles		    38400   384     50
   141 Trenna Rajs		    42000   420     50
   149 Eleni Zlotkey		   126000  1260     80	       .2
   185 Alexis Bull		    49200   492     50

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   205 Shelley Higgins		   144096  1441    110

12 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_e%e_';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_r%';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   104 Bruce Ernst		    72000   720     60
   126 Irene Mikkilineni	    32400   324     50
   141 Trenna Rajs		    42000   420     50
   193 Britney Everett		    46800   468     50

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like 'r%';

no rows selected

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary"
  2  
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '%r';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   155 Oliver Tuvault		    84000   840     80	      .15
   166 Sundar Ande		    76800   768     80	       .1
   170 Tayler Fox		   115200  1152     80	       .2
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_%r';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   155 Oliver Tuvault		    84000   840     80	      .15
   166 Sundar Ande		    76800   768     80	       .1
   170 Tayler Fox		   115200  1152     80	       .2
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_%r';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   155 Oliver Tuvault		    84000   840     80	      .15
   166 Sundar Ande		    76800   768     80	       .1
   170 Tayler Fox		   115200  1152     80	       .2
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10

11 rows selected.

SQL>   SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name
  3  like '_%r';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   153 Christopher Olsen	    96000   960     80	       .2
   155 Oliver Tuvault		    84000   840     80	      .15
   166 Sundar Ande		    76800   768     80	       .1
   170 Tayler Fox		   115200  1152     80	       .2
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10

11 rows selected.SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where salary>=10000
  3  and department_id=80 and first_name like 'P%';

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   150 Peter Tucker		   120000  1200     80	       .3

SQL>

SQL>   QL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where salary>=10000
  3  and department_id=80 and first_name like '%r' order by first_name;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   150 Peter Tucker		   120000  1200     80	       .3

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name like '%r' order by first_name;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30
   153 Christopher Olsen	    96000   960     80	       .2
   200 Jennifer Whalen		    52800   528     10
   189 Jennifer Dilly		    43200   432     50
   155 Oliver Tuvault		    84000   840     80	      .15
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   144 Peter Vargas		    30000   300     50
   166 Sundar Ande		    76800   768     80	       .1
   170 Tayler Fox		   115200  1152     80	       .2

11 rows selected.

SQL>     
in descending order

SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name like
  3  '%r' order by first_name desc;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   170 Tayler Fox		   115200  1152     80	       .2
   166 Sundar Ande		    76800   768     80	       .1
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   155 Oliver Tuvault		    84000   840     80	      .15
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10
   153 Christopher Olsen	    96000   960     80	       .2
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name like
  3  '%r' order by first_name desc,department_id;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   170 Tayler Fox		   115200  1152     80	       .2
   166 Sundar Ande		    76800   768     80	       .1
   144 Peter Vargas		    30000   300     50
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   155 Oliver Tuvault		    84000   840     80	      .15
   200 Jennifer Whalen		    52800   528     10
   189 Jennifer Dilly		    43200   432     50
   153 Christopher Olsen	    96000   960     80	       .2
   115 Alexander Khoo		    37200   372     30
   103 Alexander Hunold 	   108000  1080     60

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name like
  3  '%r' order by first_name desc,department_id desc,salary desc;     

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   170 Tayler Fox		   115200  1152     80	       .2
   166 Sundar Ande		    76800   768     80	       .1
   150 Peter Tucker		   120000  1200     80	       .3
   152 Peter Hall		   108000  1080     80	      .25
   144 Peter Vargas		    30000   300     50
   155 Oliver Tuvault		    84000   840     80	      .15
   189 Jennifer Dilly		    43200   432     50
   200 Jennifer Whalen		    52800   528     10
   153 Christopher Olsen	    96000   960     80	       .2
   103 Alexander Hunold 	   108000  1080     60
   115 Alexander Khoo		    37200   372     30

11 rows selected.

SQL> 
SQL> select EMPLOYEE_ID "empno",FIRST_NAME || ' ' || LAST_NAME "Full Name",SALARY*12 "Yearly Salary",
  2  salary*.12 "PF",department_id "Deptno",Commission_pct "Compct" from employees where first_name like
  3  '%r' order by first_name desc,department_id,salary,commission_pct;

 empno Full Name	    Yearly Salary    PF Deptno	   Compct
------ -------------------- ------------- ----- ------ ----------
   170 Tayler Fox		   115200  1152     80	       .2
   166 Sundar Ande		    76800   768     80	       .1
   144 Peter Vargas		    30000   300     50
   152 Peter Hall		   108000  1080     80	      .25
   150 Peter Tucker		   120000  1200     80	       .3
   155 Oliver Tuvault		    84000   840     80	      .15
   200 Jennifer Whalen		    52800   528     10
   189 Jennifer Dilly		    43200   432     50
   153 Christopher Olsen	    96000   960     80	       .2
   115 Alexander Khoo		    37200   372     30
   103 Alexander Hunold 	   108000  1080     60

11 rows selected.

SQL> 








