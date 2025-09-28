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

SQL> 
