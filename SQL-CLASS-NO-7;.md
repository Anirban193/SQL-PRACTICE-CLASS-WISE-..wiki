JOINING OF TWO TABLES FOR FETCHING REQUIRED DATAS FROM TWO SEPARATE TABLES;

SQL> desc departments
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 DEPARTMENT_ID												   NOT NULL NUMBER(4)
 DEPARTMENT_NAME											   NOT NULL VARCHAR2(30)
 MANAGER_ID												    NUMBER(6)
 LOCATION_ID												    NUMBER(4)

SQL> col  DEPARTMENT_ID for 99999
SQL> col DEPARTMENT_NAME for a15
SQL> col MANAGER_ID for 99999
SQL> col  LOCATION_ID for 9999
SQL> select  DEPARTMENT_ID,DEPARTMENT_NAME,MANAGER_ID,LOCATION_ID from departments;

DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID LOCATION_ID
------------- --------------- ---------- -----------
	   10 Administration	     200	1700
	   20 Marketing 	     201	1800
	   30 Purchasing	     114	1700
	   40 Human Resources	     203	2400
	   50 Shipping		     121	1500
	   60 IT		     103	1400
	   70 Public Relation	     204	2700
	      s

	   80 Sales		     145	2500
	   90 Executive 	     100	1700
	  100 Finance		     108	1700
	  110 Accounting	     205	1700
	  120 Treasury				1700
	  130 Corporate Tax			1700
	  140 Control And Cre			1700
	      dit

	  150 Shareholder Ser			1700
	      vices

	  160 Benefits				1700
	  170 Manufacturing			1700
	  180 Construction			1700
	  190 Contracting			1700
	  200 Operations			1700
	  210 IT Support			1700
	  220 NOC				1700
	  230 IT Helpdesk			1700
	  240 Government Sale			1700
	      s

	  250 Retail Sales			1700
	  260 Recruiting			1700
	  270 Payroll				1700

27 rows selected.

SQL> set line 200 pages 200
SQL> /

DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID LOCATION_ID
------------- --------------- ---------- -----------
	   10 Administration	     200	1700
	   20 Marketing 	     201	1800
	   30 Purchasing	     114	1700
	   40 Human Resources	     203	2400
	   50 Shipping		     121	1500
	   60 IT		     103	1400
	   70 Public Relation	     204	2700
	      s

	   80 Sales		     145	2500
	   90 Executive 	     100	1700
	  100 Finance		     108	1700
	  110 Accounting	     205	1700
	  120 Treasury				1700
	  130 Corporate Tax			1700
	  140 Control And Cre			1700
	      dit

	  150 Shareholder Ser			1700
	      vices

	  160 Benefits				1700
	  170 Manufacturing			1700
	  180 Construction			1700
	  190 Contracting			1700
	  200 Operations			1700
	  210 IT Support			1700
	  220 NOC				1700
	  230 IT Helpdesk			1700
	  240 Government Sale			1700
	      s

	  250 Retail Sales			1700
	  260 Recruiting			1700
	  270 Payroll				1700

27 rows selected.

SQL> SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_id,d.department_name from employees e inner join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ------------- ---------------
	200 Jennifer	    Whalen		  4400		  10		10 Administration
	201 Michael	    Hartstein		 13000		  20		20 Marketing
	202 Pat 	    Fay 		  6000		  20		20 Marketing
	114 Den 	    Raphaely		 11000		  30		30 Purchasing
	115 Alexander	    Khoo		  3100		  30		30 Purchasing
	116 Shelli	    Baida		  2900		  30		30 Purchasing
	117 Sigal	    Tobias		  2800		  30		30 Purchasing
	118 Guy 	    Himuro		  2600		  30		30 Purchasing
	119 Karen	    Colmenares		  2500		  30		30 Purchasing
	203 Susan	    Mavris		  6500		  40		40 Human Resources
	120 Matthew	    Weiss		  8000		  50		50 Shipping
	121 Adam	    Fripp		  8200		  50		50 Shipping
	122 Payam	    Kaufling		  7900		  50		50 Shipping
	123 Shanta	    Vollman		  6500		  50		50 Shipping
	124 Kevin	    Mourgos		  5800		  50		50 Shipping
	125 Julia	    Nayer		  3200		  50		50 Shipping
	126 Irene	    Mikkilineni 	  2700		  50		50 Shipping
	127 James	    Landry		  2400		  50		50 Shipping
	128 Steven	    Markle		  2200		  50		50 Shipping
	129 Laura	    Bissot		  3300		  50		50 Shipping
	130 Mozhe	    Atkinson		  2800		  50		50 Shipping
	131 James	    Marlow		  2500		  50		50 Shipping
	132 TJ		    Olson		  2100		  50		50 Shipping
	133 Jason	    Mallin		  3300		  50		50 Shipping
	134 Michael	    Rogers		  2900		  50		50 Shipping
	135 Ki		    Gee 		  2400		  50		50 Shipping
	136 Hazel	    Philtanker		  2200		  50		50 Shipping
	137 Renske	    Ladwig		  3600		  50		50 Shipping
	138 Stephen	    Stiles		  3200		  50		50 Shipping
	139 John	    Seo 		  2700		  50		50 Shipping
	140 Joshua	    Patel		  2500		  50		50 Shipping
	141 Trenna	    Rajs		  3500		  50		50 Shipping
	142 Curtis	    Davies		  3100		  50		50 Shipping
	143 Randall	    Matos		  2600		  50		50 Shipping
	144 Peter	    Vargas		  2500		  50		50 Shipping
	180 Winston	    Taylor		  3200		  50		50 Shipping
	181 Jean	    Fleaur		  3100		  50		50 Shipping
	182 Martha	    Sullivan		  2500		  50		50 Shipping
	183 Girard	    Geoni		  2800		  50		50 Shipping
	184 Nandita	    Sarchand		  4200		  50		50 Shipping
	185 Alexis	    Bull		  4100		  50		50 Shipping
	186 Julia	    Dellinger		  3400		  50		50 Shipping
	187 Anthony	    Cabrio		  3000		  50		50 Shipping
	188 Kelly	    Chung		  3800		  50		50 Shipping
	189 Jennifer	    Dilly		  3600		  50		50 Shipping
	190 Timothy	    Gates		  2900		  50		50 Shipping
	191 Randall	    Perkins		  2500		  50		50 Shipping
	192 Sarah	    Bell		  4000		  50		50 Shipping
	193 Britney	    Everett		  3900		  50		50 Shipping
	194 Samuel	    McCain		  3200		  50		50 Shipping
	195 Vance	    Jones		  2800		  50		50 Shipping
	196 Alana	    Walsh		  3100		  50		50 Shipping
	197 Kevin	    Feeney		  3000		  50		50 Shipping
	198 Donald	    OConnell		  2600		  50		50 Shipping
	199 Douglas	    Grant		  2600		  50		50 Shipping
	103 Alexander	    Hunold		  9000		  60		60 IT
	104 Bruce	    Ernst		  6000		  60		60 IT
	105 David	    Austin		  4800		  60		60 IT
	106 Valli	    Pataballa		  4800		  60		60 IT
	107 Diana	    Lorentz		  4200		  60		60 IT
	204 Hermann	    Baer		 10000		  70		70 Public Relation
										   s

	145 John	    Russell		 14000		  80		80 Sales
	146 Karen	    Partners		 13500		  80		80 Sales
	147 Alberto	    Errazuriz		 12000		  80		80 Sales
	148 Gerald	    Cambrault		 11000		  80		80 Sales
	149 Eleni	    Zlotkey		 10500		  80		80 Sales
	150 Peter	    Tucker		 10000		  80		80 Sales
	151 David	    Bernstein		  9500		  80		80 Sales
	152 Peter	    Hall		  9000		  80		80 Sales
	153 Christopher     Olsen		  8000		  80		80 Sales
	154 Nanette	    Cambrault		  7500		  80		80 Sales
	155 Oliver	    Tuvault		  7000		  80		80 Sales
	156 Janette	    King		 10000		  80		80 Sales
	157 Patrick	    Sully		  9500		  80		80 Sales
	158 Allan	    McEwen		  9000		  80		80 Sales
	159 Lindsey	    Smith		  8000		  80		80 Sales
	160 Louise	    Doran		  7500		  80		80 Sales
	161 Sarath	    Sewall		  7000		  80		80 Sales
	162 Clara	    Vishney		 10500		  80		80 Sales
	163 Danielle	    Greene		  9500		  80		80 Sales
	164 Mattea	    Marvins		  7200		  80		80 Sales
	165 David	    Lee 		  6800		  80		80 Sales
	166 Sundar	    Ande		  6400		  80		80 Sales
	167 Amit	    Banda		  6200		  80		80 Sales
	168 Lisa	    Ozer		 11500		  80		80 Sales
	169 Harrison	    Bloom		 10000		  80		80 Sales
	170 Tayler	    Fox 		  9600		  80		80 Sales
	171 William	    Smith		  7400		  80		80 Sales
	172 Elizabeth	    Bates		  7300		  80		80 Sales
	173 Sundita	    Kumar		  6100		  80		80 Sales
	174 Ellen	    Abel		 11000		  80		80 Sales
	175 Alyssa	    Hutton		  8800		  80		80 Sales
	176 Jonathon	    Taylor		  8600		  80		80 Sales
	177 Jack	    Livingston		  8400		  80		80 Sales
	179 Charles	    Johnson		  6200		  80		80 Sales
	100 Steven	    King		 24000		  90		90 Executive
	101 Neena	    Kochhar		 17000		  90		90 Executive
	102 Lex 	    De Haan		 17000		  90		90 Executive
	108 Nancy	    Greenberg		 12008		 100	       100 Finance
	109 Daniel	    Faviet		  9000		 100	       100 Finance
	110 John	    Chen		  8200		 100	       100 Finance
	111 Ismael	    Sciarra		  7700		 100	       100 Finance
	112 Jose Manuel     Urman		  7800		 100	       100 Finance
	113 Luis	    Popp		  6900		 100	       100 Finance
	205 Shelley	    Higgins		 12008		 110	       110 Accounting
	206 William	    Gietz		  8300		 110	       110 Accounting

106 rows selected.

SQL> TO FIND OUT THE EMPLOYEES WHO ARE WORKING IN THE FINANCE DEPARTMENT;

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_id,
  2  d.department_name from employees e inner join departments d on e.department_id=d.department_id where lower(d.department_name)='finance';

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ------------- ---------------
	108 Nancy	    Greenberg		 12008		 100	       100 Finance
	109 Daniel	    Faviet		  9000		 100	       100 Finance
	110 John	    Chen		  8200		 100	       100 Finance
	111 Ismael	    Sciarra		  7700		 100	       100 Finance
	112 Jose Manuel     Urman		  7800		 100	       100 Finance
	113 Luis	    Popp		  6900		 100	       100 Finance

6 rows selected.

SQL> 
SQL> select e.employee_id,e.first_name,e.last_name,e.salary,d.department_id,d.department_name from
  2  employees e inner join departments d on e.department_id=d.department_id  where lower 
  3  (d.department_name)='sales';

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ---------------
	145 John	    Russell		 14000		  80 Sales
	146 Karen	    Partners		 13500		  80 Sales
	147 Alberto	    Errazuriz		 12000		  80 Sales
	148 Gerald	    Cambrault		 11000		  80 Sales
	149 Eleni	    Zlotkey		 10500		  80 Sales
	150 Peter	    Tucker		 10000		  80 Sales
	151 David	    Bernstein		  9500		  80 Sales
	152 Peter	    Hall		  9000		  80 Sales
	153 Christopher     Olsen		  8000		  80 Sales
	154 Nanette	    Cambrault		  7500		  80 Sales
	155 Oliver	    Tuvault		  7000		  80 Sales
	156 Janette	    King		 10000		  80 Sales
	157 Patrick	    Sully		  9500		  80 Sales
	158 Allan	    McEwen		  9000		  80 Sales
	159 Lindsey	    Smith		  8000		  80 Sales
	160 Louise	    Doran		  7500		  80 Sales
	161 Sarath	    Sewall		  7000		  80 Sales
	162 Clara	    Vishney		 10500		  80 Sales
	163 Danielle	    Greene		  9500		  80 Sales
	164 Mattea	    Marvins		  7200		  80 Sales
	165 David	    Lee 		  6800		  80 Sales
	166 Sundar	    Ande		  6400		  80 Sales
	167 Amit	    Banda		  6200		  80 Sales
	168 Lisa	    Ozer		 11500		  80 Sales
	169 Harrison	    Bloom		 10000		  80 Sales
	170 Tayler	    Fox 		  9600		  80 Sales
	171 William	    Smith		  7400		  80 Sales
	172 Elizabeth	    Bates		  7300		  80 Sales
	173 Sundita	    Kumar		  6100		  80 Sales
	174 Ellen	    Abel		 11000		  80 Sales
	175 Alyssa	    Hutton		  8800		  80 Sales
	176 Jonathon	    Taylor		  8600		  80 Sales
	177 Jack	    Livingston		  8400		  80 Sales
	179 Charles	    Johnson		  6200		  80 Sales

34 rows selected.

**SQL> LEFT JOIN**

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,d.department_id,d.department_name from
  2  employees e left join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ---------------
	200 Jennifer	    Whalen		  4400		  10 Administration
	201 Michael	    Hartstein		 13000		  20 Marketing
	202 Pat 	    Fay 		  6000		  20 Marketing
	114 Den 	    Raphaely		 11000		  30 Purchasing
	115 Alexander	    Khoo		  3100		  30 Purchasing
	116 Shelli	    Baida		  2900		  30 Purchasing
	117 Sigal	    Tobias		  2800		  30 Purchasing
	118 Guy 	    Himuro		  2600		  30 Purchasing
	119 Karen	    Colmenares		  2500		  30 Purchasing
	203 Susan	    Mavris		  6500		  40 Human Resources
	120 Matthew	    Weiss		  8000		  50 Shipping
	121 Adam	    Fripp		  8200		  50 Shipping
	122 Payam	    Kaufling		  7900		  50 Shipping
	123 Shanta	    Vollman		  6500		  50 Shipping
	124 Kevin	    Mourgos		  5800		  50 Shipping
	125 Julia	    Nayer		  3200		  50 Shipping
	126 Irene	    Mikkilineni 	  2700		  50 Shipping
	127 James	    Landry		  2400		  50 Shipping
	128 Steven	    Markle		  2200		  50 Shipping
	129 Laura	    Bissot		  3300		  50 Shipping
	130 Mozhe	    Atkinson		  2800		  50 Shipping
	131 James	    Marlow		  2500		  50 Shipping
	132 TJ		    Olson		  2100		  50 Shipping
	133 Jason	    Mallin		  3300		  50 Shipping
	134 Michael	    Rogers		  2900		  50 Shipping
	135 Ki		    Gee 		  2400		  50 Shipping
	136 Hazel	    Philtanker		  2200		  50 Shipping
	137 Renske	    Ladwig		  3600		  50 Shipping
	138 Stephen	    Stiles		  3200		  50 Shipping
	139 John	    Seo 		  2700		  50 Shipping
	140 Joshua	    Patel		  2500		  50 Shipping
	141 Trenna	    Rajs		  3500		  50 Shipping
	142 Curtis	    Davies		  3100		  50 Shipping
	143 Randall	    Matos		  2600		  50 Shipping
	144 Peter	    Vargas		  2500		  50 Shipping
	180 Winston	    Taylor		  3200		  50 Shipping
	181 Jean	    Fleaur		  3100		  50 Shipping
	182 Martha	    Sullivan		  2500		  50 Shipping
	183 Girard	    Geoni		  2800		  50 Shipping
	184 Nandita	    Sarchand		  4200		  50 Shipping
	185 Alexis	    Bull		  4100		  50 Shipping
	186 Julia	    Dellinger		  3400		  50 Shipping
	187 Anthony	    Cabrio		  3000		  50 Shipping
	188 Kelly	    Chung		  3800		  50 Shipping
	189 Jennifer	    Dilly		  3600		  50 Shipping
	190 Timothy	    Gates		  2900		  50 Shipping
	191 Randall	    Perkins		  2500		  50 Shipping
	192 Sarah	    Bell		  4000		  50 Shipping
	193 Britney	    Everett		  3900		  50 Shipping
	194 Samuel	    McCain		  3200		  50 Shipping
	195 Vance	    Jones		  2800		  50 Shipping
	196 Alana	    Walsh		  3100		  50 Shipping
	197 Kevin	    Feeney		  3000		  50 Shipping
	198 Donald	    OConnell		  2600		  50 Shipping
	199 Douglas	    Grant		  2600		  50 Shipping
	103 Alexander	    Hunold		  9000		  60 IT
	104 Bruce	    Ernst		  6000		  60 IT
	105 David	    Austin		  4800		  60 IT
	106 Valli	    Pataballa		  4800		  60 IT
	107 Diana	    Lorentz		  4200		  60 IT
	204 Hermann	    Baer		 10000		  70 Public Relation
								     s

	145 John	    Russell		 14000		  80 Sales
	146 Karen	    Partners		 13500		  80 Sales
	147 Alberto	    Errazuriz		 12000		  80 Sales
	148 Gerald	    Cambrault		 11000		  80 Sales
	149 Eleni	    Zlotkey		 10500		  80 Sales
	150 Peter	    Tucker		 10000		  80 Sales
	151 David	    Bernstein		  9500		  80 Sales
	152 Peter	    Hall		  9000		  80 Sales
	153 Christopher     Olsen		  8000		  80 Sales
	154 Nanette	    Cambrault		  7500		  80 Sales
	155 Oliver	    Tuvault		  7000		  80 Sales
	156 Janette	    King		 10000		  80 Sales
	157 Patrick	    Sully		  9500		  80 Sales
	158 Allan	    McEwen		  9000		  80 Sales
	159 Lindsey	    Smith		  8000		  80 Sales
	160 Louise	    Doran		  7500		  80 Sales
	161 Sarath	    Sewall		  7000		  80 Sales
	162 Clara	    Vishney		 10500		  80 Sales
	163 Danielle	    Greene		  9500		  80 Sales
	164 Mattea	    Marvins		  7200		  80 Sales
	165 David	    Lee 		  6800		  80 Sales
	166 Sundar	    Ande		  6400		  80 Sales
	167 Amit	    Banda		  6200		  80 Sales
	168 Lisa	    Ozer		 11500		  80 Sales
	169 Harrison	    Bloom		 10000		  80 Sales
	170 Tayler	    Fox 		  9600		  80 Sales
	171 William	    Smith		  7400		  80 Sales
	172 Elizabeth	    Bates		  7300		  80 Sales
	173 Sundita	    Kumar		  6100		  80 Sales
	174 Ellen	    Abel		 11000		  80 Sales
	175 Alyssa	    Hutton		  8800		  80 Sales
	176 Jonathon	    Taylor		  8600		  80 Sales
	177 Jack	    Livingston		  8400		  80 Sales
	179 Charles	    Johnson		  6200		  80 Sales
	100 Steven	    King		 24000		  90 Executive
	101 Neena	    Kochhar		 17000		  90 Executive
	102 Lex 	    De Haan		 17000		  90 Executive
	108 Nancy	    Greenberg		 12008		 100 Finance
	109 Daniel	    Faviet		  9000		 100 Finance
	110 John	    Chen		  8200		 100 Finance
	111 Ismael	    Sciarra		  7700		 100 Finance
	112 Jose Manuel     Urman		  7800		 100 Finance
	113 Luis	    Popp		  6900		 100 Finance
	205 Shelley	    Higgins		 12008		 110 Accounting
	206 William	    Gietz		  8300		 110 Accounting
	178 Kimberely	    Grant		  7000

107 rows selected.

SQL> SQL> select e.employee_id,e.first_name,e.last_name,e.salary,d.department_id,d.department_name from
  2  departments d left join employees e on d.department_id=e.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ---------------
	200 Jennifer	    Whalen		  4400		  10 Administration
	201 Michael	    Hartstein		 13000		  20 Marketing
	202 Pat 	    Fay 		  6000		  20 Marketing
	114 Den 	    Raphaely		 11000		  30 Purchasing
	115 Alexander	    Khoo		  3100		  30 Purchasing
	116 Shelli	    Baida		  2900		  30 Purchasing
	117 Sigal	    Tobias		  2800		  30 Purchasing
	118 Guy 	    Himuro		  2600		  30 Purchasing
	119 Karen	    Colmenares		  2500		  30 Purchasing
	203 Susan	    Mavris		  6500		  40 Human Resources
	120 Matthew	    Weiss		  8000		  50 Shipping
	121 Adam	    Fripp		  8200		  50 Shipping
	122 Payam	    Kaufling		  7900		  50 Shipping
	123 Shanta	    Vollman		  6500		  50 Shipping
	124 Kevin	    Mourgos		  5800		  50 Shipping
	125 Julia	    Nayer		  3200		  50 Shipping
	126 Irene	    Mikkilineni 	  2700		  50 Shipping
	127 James	    Landry		  2400		  50 Shipping
	128 Steven	    Markle		  2200		  50 Shipping
	129 Laura	    Bissot		  3300		  50 Shipping
	130 Mozhe	    Atkinson		  2800		  50 Shipping
	131 James	    Marlow		  2500		  50 Shipping
	132 TJ		    Olson		  2100		  50 Shipping
	133 Jason	    Mallin		  3300		  50 Shipping
	134 Michael	    Rogers		  2900		  50 Shipping
	135 Ki		    Gee 		  2400		  50 Shipping
	136 Hazel	    Philtanker		  2200		  50 Shipping
	137 Renske	    Ladwig		  3600		  50 Shipping
	138 Stephen	    Stiles		  3200		  50 Shipping
	139 John	    Seo 		  2700		  50 Shipping
	140 Joshua	    Patel		  2500		  50 Shipping
	141 Trenna	    Rajs		  3500		  50 Shipping
	142 Curtis	    Davies		  3100		  50 Shipping
	143 Randall	    Matos		  2600		  50 Shipping
	144 Peter	    Vargas		  2500		  50 Shipping
	180 Winston	    Taylor		  3200		  50 Shipping
	181 Jean	    Fleaur		  3100		  50 Shipping
	182 Martha	    Sullivan		  2500		  50 Shipping
	183 Girard	    Geoni		  2800		  50 Shipping
	184 Nandita	    Sarchand		  4200		  50 Shipping
	185 Alexis	    Bull		  4100		  50 Shipping
	186 Julia	    Dellinger		  3400		  50 Shipping
	187 Anthony	    Cabrio		  3000		  50 Shipping
	188 Kelly	    Chung		  3800		  50 Shipping
	189 Jennifer	    Dilly		  3600		  50 Shipping
	190 Timothy	    Gates		  2900		  50 Shipping
	191 Randall	    Perkins		  2500		  50 Shipping
	192 Sarah	    Bell		  4000		  50 Shipping
	193 Britney	    Everett		  3900		  50 Shipping
	194 Samuel	    McCain		  3200		  50 Shipping
	195 Vance	    Jones		  2800		  50 Shipping
	196 Alana	    Walsh		  3100		  50 Shipping
	197 Kevin	    Feeney		  3000		  50 Shipping
	198 Donald	    OConnell		  2600		  50 Shipping
	199 Douglas	    Grant		  2600		  50 Shipping
	103 Alexander	    Hunold		  9000		  60 IT
	104 Bruce	    Ernst		  6000		  60 IT
	105 David	    Austin		  4800		  60 IT
	106 Valli	    Pataballa		  4800		  60 IT
	107 Diana	    Lorentz		  4200		  60 IT
	204 Hermann	    Baer		 10000		  70 Public Relation
								     s

	145 John	    Russell		 14000		  80 Sales
	146 Karen	    Partners		 13500		  80 Sales
	147 Alberto	    Errazuriz		 12000		  80 Sales
	148 Gerald	    Cambrault		 11000		  80 Sales
	149 Eleni	    Zlotkey		 10500		  80 Sales
	150 Peter	    Tucker		 10000		  80 Sales
	151 David	    Bernstein		  9500		  80 Sales
	152 Peter	    Hall		  9000		  80 Sales
	153 Christopher     Olsen		  8000		  80 Sales
	154 Nanette	    Cambrault		  7500		  80 Sales
	155 Oliver	    Tuvault		  7000		  80 Sales
	156 Janette	    King		 10000		  80 Sales
	157 Patrick	    Sully		  9500		  80 Sales
	158 Allan	    McEwen		  9000		  80 Sales
	159 Lindsey	    Smith		  8000		  80 Sales
	160 Louise	    Doran		  7500		  80 Sales
	161 Sarath	    Sewall		  7000		  80 Sales
	162 Clara	    Vishney		 10500		  80 Sales
	163 Danielle	    Greene		  9500		  80 Sales
	164 Mattea	    Marvins		  7200		  80 Sales
	165 David	    Lee 		  6800		  80 Sales
	166 Sundar	    Ande		  6400		  80 Sales
	167 Amit	    Banda		  6200		  80 Sales
	168 Lisa	    Ozer		 11500		  80 Sales
	169 Harrison	    Bloom		 10000		  80 Sales
	170 Tayler	    Fox 		  9600		  80 Sales
	171 William	    Smith		  7400		  80 Sales
	172 Elizabeth	    Bates		  7300		  80 Sales
	173 Sundita	    Kumar		  6100		  80 Sales
	174 Ellen	    Abel		 11000		  80 Sales
	175 Alyssa	    Hutton		  8800		  80 Sales
	176 Jonathon	    Taylor		  8600		  80 Sales
	177 Jack	    Livingston		  8400		  80 Sales
	179 Charles	    Johnson		  6200		  80 Sales
	100 Steven	    King		 24000		  90 Executive
	101 Neena	    Kochhar		 17000		  90 Executive
	102 Lex 	    De Haan		 17000		  90 Executive
	108 Nancy	    Greenberg		 12008		 100 Finance
	109 Daniel	    Faviet		  9000		 100 Finance
	110 John	    Chen		  8200		 100 Finance
	111 Ismael	    Sciarra		  7700		 100 Finance
	112 Jose Manuel     Urman		  7800		 100 Finance
	113 Luis	    Popp		  6900		 100 Finance
	205 Shelley	    Higgins		 12008		 110 Accounting
	206 William	    Gietz		  8300		 110 Accounting
								 120 Treasury
								 130 Corporate Tax
								 140 Control And Cre
								     dit

								 150 Shareholder Ser
								     vices

								 160 Benefits
								 170 Manufacturing
								 180 Construction
								 190 Contracting
								 200 Operations
								 210 IT Support
								 220 NOC
								 230 IT Helpdesk
								 240 Government Sale
								     s

								 250 Retail Sales
								 260 Recruiting
								 270 Payroll

122 rows selected

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name from
  2  departments d left join employees e on d.department_id=e.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME
----------- --------------- --------------- ---------- ------------- ---------------
	200 Jennifer	    Whalen		  4400		  10 Administration
	201 Michael	    Hartstein		 13000		  20 Marketing
	202 Pat 	    Fay 		  6000		  20 Marketing
	114 Den 	    Raphaely		 11000		  30 Purchasing
	115 Alexander	    Khoo		  3100		  30 Purchasing
	116 Shelli	    Baida		  2900		  30 Purchasing
	117 Sigal	    Tobias		  2800		  30 Purchasing
	118 Guy 	    Himuro		  2600		  30 Purchasing
	119 Karen	    Colmenares		  2500		  30 Purchasing
	203 Susan	    Mavris		  6500		  40 Human Resources
	120 Matthew	    Weiss		  8000		  50 Shipping
	121 Adam	    Fripp		  8200		  50 Shipping
	122 Payam	    Kaufling		  7900		  50 Shipping
	123 Shanta	    Vollman		  6500		  50 Shipping
	124 Kevin	    Mourgos		  5800		  50 Shipping
	125 Julia	    Nayer		  3200		  50 Shipping
	126 Irene	    Mikkilineni 	  2700		  50 Shipping
	127 James	    Landry		  2400		  50 Shipping
	128 Steven	    Markle		  2200		  50 Shipping
	129 Laura	    Bissot		  3300		  50 Shipping
	130 Mozhe	    Atkinson		  2800		  50 Shipping
	131 James	    Marlow		  2500		  50 Shipping
	132 TJ		    Olson		  2100		  50 Shipping
	133 Jason	    Mallin		  3300		  50 Shipping
	134 Michael	    Rogers		  2900		  50 Shipping
	135 Ki		    Gee 		  2400		  50 Shipping
	136 Hazel	    Philtanker		  2200		  50 Shipping
	137 Renske	    Ladwig		  3600		  50 Shipping
	138 Stephen	    Stiles		  3200		  50 Shipping
	139 John	    Seo 		  2700		  50 Shipping
	140 Joshua	    Patel		  2500		  50 Shipping
	141 Trenna	    Rajs		  3500		  50 Shipping
	142 Curtis	    Davies		  3100		  50 Shipping
	143 Randall	    Matos		  2600		  50 Shipping
	144 Peter	    Vargas		  2500		  50 Shipping
	180 Winston	    Taylor		  3200		  50 Shipping
	181 Jean	    Fleaur		  3100		  50 Shipping
	182 Martha	    Sullivan		  2500		  50 Shipping
	183 Girard	    Geoni		  2800		  50 Shipping
	184 Nandita	    Sarchand		  4200		  50 Shipping
	185 Alexis	    Bull		  4100		  50 Shipping
	186 Julia	    Dellinger		  3400		  50 Shipping
	187 Anthony	    Cabrio		  3000		  50 Shipping
	188 Kelly	    Chung		  3800		  50 Shipping
	189 Jennifer	    Dilly		  3600		  50 Shipping
	190 Timothy	    Gates		  2900		  50 Shipping
	191 Randall	    Perkins		  2500		  50 Shipping
	192 Sarah	    Bell		  4000		  50 Shipping
	193 Britney	    Everett		  3900		  50 Shipping
	194 Samuel	    McCain		  3200		  50 Shipping
	195 Vance	    Jones		  2800		  50 Shipping
	196 Alana	    Walsh		  3100		  50 Shipping
	197 Kevin	    Feeney		  3000		  50 Shipping
	198 Donald	    OConnell		  2600		  50 Shipping
	199 Douglas	    Grant		  2600		  50 Shipping
	103 Alexander	    Hunold		  9000		  60 IT
	104 Bruce	    Ernst		  6000		  60 IT
	105 David	    Austin		  4800		  60 IT
	106 Valli	    Pataballa		  4800		  60 IT
	107 Diana	    Lorentz		  4200		  60 IT
	204 Hermann	    Baer		 10000		  70 Public Relation
								     s

	145 John	    Russell		 14000		  80 Sales
	146 Karen	    Partners		 13500		  80 Sales
	147 Alberto	    Errazuriz		 12000		  80 Sales
	148 Gerald	    Cambrault		 11000		  80 Sales
	149 Eleni	    Zlotkey		 10500		  80 Sales
	150 Peter	    Tucker		 10000		  80 Sales
	151 David	    Bernstein		  9500		  80 Sales
	152 Peter	    Hall		  9000		  80 Sales
	153 Christopher     Olsen		  8000		  80 Sales
	154 Nanette	    Cambrault		  7500		  80 Sales
	155 Oliver	    Tuvault		  7000		  80 Sales
	156 Janette	    King		 10000		  80 Sales
	157 Patrick	    Sully		  9500		  80 Sales
	158 Allan	    McEwen		  9000		  80 Sales
	159 Lindsey	    Smith		  8000		  80 Sales
	160 Louise	    Doran		  7500		  80 Sales
	161 Sarath	    Sewall		  7000		  80 Sales
	162 Clara	    Vishney		 10500		  80 Sales
	163 Danielle	    Greene		  9500		  80 Sales
	164 Mattea	    Marvins		  7200		  80 Sales
	165 David	    Lee 		  6800		  80 Sales
	166 Sundar	    Ande		  6400		  80 Sales
	167 Amit	    Banda		  6200		  80 Sales
	168 Lisa	    Ozer		 11500		  80 Sales
	169 Harrison	    Bloom		 10000		  80 Sales
	170 Tayler	    Fox 		  9600		  80 Sales
	171 William	    Smith		  7400		  80 Sales
	172 Elizabeth	    Bates		  7300		  80 Sales
	173 Sundita	    Kumar		  6100		  80 Sales
	174 Ellen	    Abel		 11000		  80 Sales
	175 Alyssa	    Hutton		  8800		  80 Sales
	176 Jonathon	    Taylor		  8600		  80 Sales
	177 Jack	    Livingston		  8400		  80 Sales
	179 Charles	    Johnson		  6200		  80 Sales
	100 Steven	    King		 24000		  90 Executive
	101 Neena	    Kochhar		 17000		  90 Executive
	102 Lex 	    De Haan		 17000		  90 Executive
	108 Nancy	    Greenberg		 12008		 100 Finance
	109 Daniel	    Faviet		  9000		 100 Finance
	110 John	    Chen		  8200		 100 Finance
	111 Ismael	    Sciarra		  7700		 100 Finance
	112 Jose Manuel     Urman		  7800		 100 Finance
	113 Luis	    Popp		  6900		 100 Finance
	205 Shelley	    Higgins		 12008		 110 Accounting
	206 William	    Gietz		  8300		 110 Accounting
								     Treasury
								     Corporate Tax
								     Control And Cre
								     dit

								     Shareholder Ser
								     vices

								     Benefits
								     Manufacturing
								     Construction
								     Contracting
								     Operations
								     IT Support
								     NOC
								     IT Helpdesk
								     Government Sale
								     s

								     Retail Sales
								     Recruiting
								     Payroll

122 rows selected.

SQL> RIGHT JOIN OF TABLES;


SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from employees e right join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	179 Charles	    Johnson		  6200		  80 Sales		    145
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     Treasury
								     Corporate Tax
								     Control And Cre
								     dit

								     Shareholder Ser
								     vices

								     Benefits
								     Manufacturing
								     Construction
								     Contracting
								     Operations
								     IT Support
								     NOC
								     IT Helpdesk
								     Government Sale
								     s

								     Retail Sales
								     Recruiting
								     Payroll

122 rows selected.

SQL>  select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from departments d right join employees e on d.department_id=e.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	179 Charles	    Johnson		  6200		  80 Sales		    145
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
	178 Kimberely	    Grant		  7000

107 rows selected.

**SQL> FULL JOIN;**

SQL>  select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from departments d full join employees e on d.department_id=e.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	178 Kimberely	    Grant		  7000
	179 Charles	    Johnson		  6200		  80 Sales		    145
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     IT Support
								     Operations
								     Payroll
								     Construction
								     Government Sale
								     s

								     Retail Sales
								     Contracting
								     Recruiting
								     Control And Cre
								     dit

								     NOC
								     Treasury
								     Manufacturing
								     Corporate Tax
								     IT Helpdesk
								     Shareholder Ser
								     vices

								     Benefits

123 rows selected.

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from employees e full join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	178 Kimberely	    Grant		  7000
	179 Charles	    Johnson		  6200		  80 Sales		    145
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     IT Support
								     Operations
								     Payroll
								     Construction
								     Government Sale
								     s

								     Retail Sales
								     Contracting
								     Recruiting
								     Control And Cre
								     dit

								     NOC
								     Treasury
								     Manufacturing
								     Corporate Tax
								     IT Helpdesk
								     Shareholder Ser
								     vices

								     Benefits

123 rows selected.

SQL> SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from employees e full join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	178 Kimberely	    Grant		  7000
	179 Charles	    Johnson		  6200		  80 Sales		    145
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     IT Support
								     Operations
								     Payroll
								     Construction
								     Government Sale
								     s

								     Retail Sales
								     Contracting
								     Recruiting
								     Control And Cre
								     dit

								     NOC
								     Treasury
								     Manufacturing
								     Corporate Tax
								     IT Helpdesk
								     Shareholder Ser
								     vices

								     Benefits

123 rows selected.

SQL> 
SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from employees e full join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	178 Kimberely	    Grant		  7000
	179 Charles	    Johnson		  6200		  80 Sales		    145
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     IT Support
								     Operations
								     Payroll
								     Construction
								     Government Sale
								     s

								     Retail Sales
								     Contracting
								     Recruiting
								     Control And Cre
								     dit

								     NOC
								     Treasury
								     Manufacturing
								     Corporate Tax
								     IT Helpdesk
								     Shareholder Ser
								     vices

								     Benefits

123 rows selected.

SQL> 

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,
  2  d.manager_id from employees e full join departments d on e.department_id=d.department_id;

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME MANAGER_ID
----------- --------------- --------------- ---------- ------------- --------------- ----------
	100 Steven	    King		 24000		  90 Executive		    100
	101 Neena	    Kochhar		 17000		  90 Executive		    100
	102 Lex 	    De Haan		 17000		  90 Executive		    100
	103 Alexander	    Hunold		  9000		  60 IT 		    103
	104 Bruce	    Ernst		  6000		  60 IT 		    103
	105 David	    Austin		  4800		  60 IT 		    103
	106 Valli	    Pataballa		  4800		  60 IT 		    103
	107 Diana	    Lorentz		  4200		  60 IT 		    103
	108 Nancy	    Greenberg		 12008		 100 Finance		    108
	109 Daniel	    Faviet		  9000		 100 Finance		    108
	110 John	    Chen		  8200		 100 Finance		    108
	111 Ismael	    Sciarra		  7700		 100 Finance		    108
	112 Jose Manuel     Urman		  7800		 100 Finance		    108
	113 Luis	    Popp		  6900		 100 Finance		    108
	114 Den 	    Raphaely		 11000		  30 Purchasing 	    114
	115 Alexander	    Khoo		  3100		  30 Purchasing 	    114
	116 Shelli	    Baida		  2900		  30 Purchasing 	    114
	117 Sigal	    Tobias		  2800		  30 Purchasing 	    114
	118 Guy 	    Himuro		  2600		  30 Purchasing 	    114
	119 Karen	    Colmenares		  2500		  30 Purchasing 	    114
	120 Matthew	    Weiss		  8000		  50 Shipping		    121
	121 Adam	    Fripp		  8200		  50 Shipping		    121
	122 Payam	    Kaufling		  7900		  50 Shipping		    121
	123 Shanta	    Vollman		  6500		  50 Shipping		    121
	124 Kevin	    Mourgos		  5800		  50 Shipping		    121
	125 Julia	    Nayer		  3200		  50 Shipping		    121
	126 Irene	    Mikkilineni 	  2700		  50 Shipping		    121
	127 James	    Landry		  2400		  50 Shipping		    121
	128 Steven	    Markle		  2200		  50 Shipping		    121
	129 Laura	    Bissot		  3300		  50 Shipping		    121
	130 Mozhe	    Atkinson		  2800		  50 Shipping		    121
	131 James	    Marlow		  2500		  50 Shipping		    121
	132 TJ		    Olson		  2100		  50 Shipping		    121
	133 Jason	    Mallin		  3300		  50 Shipping		    121
	134 Michael	    Rogers		  2900		  50 Shipping		    121
	135 Ki		    Gee 		  2400		  50 Shipping		    121
	136 Hazel	    Philtanker		  2200		  50 Shipping		    121
	137 Renske	    Ladwig		  3600		  50 Shipping		    121
	138 Stephen	    Stiles		  3200		  50 Shipping		    121
	139 John	    Seo 		  2700		  50 Shipping		    121
	140 Joshua	    Patel		  2500		  50 Shipping		    121
	141 Trenna	    Rajs		  3500		  50 Shipping		    121
	142 Curtis	    Davies		  3100		  50 Shipping		    121
	143 Randall	    Matos		  2600		  50 Shipping		    121
	144 Peter	    Vargas		  2500		  50 Shipping		    121
	145 John	    Russell		 14000		  80 Sales		    145
	146 Karen	    Partners		 13500		  80 Sales		    145
	147 Alberto	    Errazuriz		 12000		  80 Sales		    145
	148 Gerald	    Cambrault		 11000		  80 Sales		    145
	149 Eleni	    Zlotkey		 10500		  80 Sales		    145
	150 Peter	    Tucker		 10000		  80 Sales		    145
	151 David	    Bernstein		  9500		  80 Sales		    145
	152 Peter	    Hall		  9000		  80 Sales		    145
	153 Christopher     Olsen		  8000		  80 Sales		    145
	154 Nanette	    Cambrault		  7500		  80 Sales		    145
	155 Oliver	    Tuvault		  7000		  80 Sales		    145
	156 Janette	    King		 10000		  80 Sales		    145
	157 Patrick	    Sully		  9500		  80 Sales		    145
	158 Allan	    McEwen		  9000		  80 Sales		    145
	159 Lindsey	    Smith		  8000		  80 Sales		    145
	160 Louise	    Doran		  7500		  80 Sales		    145
	161 Sarath	    Sewall		  7000		  80 Sales		    145
	162 Clara	    Vishney		 10500		  80 Sales		    145
	163 Danielle	    Greene		  9500		  80 Sales		    145
	164 Mattea	    Marvins		  7200		  80 Sales		    145
	165 David	    Lee 		  6800		  80 Sales		    145
	166 Sundar	    Ande		  6400		  80 Sales		    145
	167 Amit	    Banda		  6200		  80 Sales		    145
	168 Lisa	    Ozer		 11500		  80 Sales		    145
	169 Harrison	    Bloom		 10000		  80 Sales		    145
	170 Tayler	    Fox 		  9600		  80 Sales		    145
	171 William	    Smith		  7400		  80 Sales		    145
	172 Elizabeth	    Bates		  7300		  80 Sales		    145
	173 Sundita	    Kumar		  6100		  80 Sales		    145
	174 Ellen	    Abel		 11000		  80 Sales		    145
	175 Alyssa	    Hutton		  8800		  80 Sales		    145
	176 Jonathon	    Taylor		  8600		  80 Sales		    145
	177 Jack	    Livingston		  8400		  80 Sales		    145
	178 Kimberely	    Grant		  7000
	179 Charles	    Johnson		  6200		  80 Sales		    145
	180 Winston	    Taylor		  3200		  50 Shipping		    121
	181 Jean	    Fleaur		  3100		  50 Shipping		    121
	182 Martha	    Sullivan		  2500		  50 Shipping		    121
	183 Girard	    Geoni		  2800		  50 Shipping		    121
	184 Nandita	    Sarchand		  4200		  50 Shipping		    121
	185 Alexis	    Bull		  4100		  50 Shipping		    121
	186 Julia	    Dellinger		  3400		  50 Shipping		    121
	187 Anthony	    Cabrio		  3000		  50 Shipping		    121
	188 Kelly	    Chung		  3800		  50 Shipping		    121
	189 Jennifer	    Dilly		  3600		  50 Shipping		    121
	190 Timothy	    Gates		  2900		  50 Shipping		    121
	191 Randall	    Perkins		  2500		  50 Shipping		    121
	192 Sarah	    Bell		  4000		  50 Shipping		    121
	193 Britney	    Everett		  3900		  50 Shipping		    121
	194 Samuel	    McCain		  3200		  50 Shipping		    121
	195 Vance	    Jones		  2800		  50 Shipping		    121
	196 Alana	    Walsh		  3100		  50 Shipping		    121
	197 Kevin	    Feeney		  3000		  50 Shipping		    121
	198 Donald	    OConnell		  2600		  50 Shipping		    121
	199 Douglas	    Grant		  2600		  50 Shipping		    121
	200 Jennifer	    Whalen		  4400		  10 Administration	    200
	201 Michael	    Hartstein		 13000		  20 Marketing		    201
	202 Pat 	    Fay 		  6000		  20 Marketing		    201
	203 Susan	    Mavris		  6500		  40 Human Resources	    203
	204 Hermann	    Baer		 10000		  70 Public Relation	    204
								     s

	205 Shelley	    Higgins		 12008		 110 Accounting 	    205
	206 William	    Gietz		  8300		 110 Accounting 	    205
								     IT Support
								     Operations
								     Payroll
								     Construction
								     Government Sale
								     s

								     Retail Sales
								     Contracting
								     Recruiting
								     Control And Cre
								     dit

								     NOC
								     Treasury
								     Manufacturing
								     Corporate Tax
								     IT Helpdesk
								     Shareholder Ser
								     vices

								     Benefits

123 rows selected.

**SQL> JOINING OF THREE TABLES ON COMMON POINTS;**

SQL> select e.employee_id,e.first_name,e.last_name,e.salary,e.department_id,d.department_name,l.city
  2  from employees e inner join departments d on e.department_id=d.department_id inner join
  3  locations l on d.location_id=l.location_id where lower(l.city)='oxford';

EMPLOYEE_ID FIRST_NAME	    LAST_NAME		SALARY DEPARTMENT_ID DEPARTMENT_NAME CITY
----------- --------------- --------------- ---------- ------------- --------------- ------------------------------
	145 John	    Russell		 14000		  80 Sales	     Oxford
	146 Karen	    Partners		 13500		  80 Sales	     Oxford
	147 Alberto	    Errazuriz		 12000		  80 Sales	     Oxford
	148 Gerald	    Cambrault		 11000		  80 Sales	     Oxford
	149 Eleni	    Zlotkey		 10500		  80 Sales	     Oxford
	150 Peter	    Tucker		 10000		  80 Sales	     Oxford
	151 David	    Bernstein		  9500		  80 Sales	     Oxford
	152 Peter	    Hall		  9000		  80 Sales	     Oxford
	153 Christopher     Olsen		  8000		  80 Sales	     Oxford
	154 Nanette	    Cambrault		  7500		  80 Sales	     Oxford
	155 Oliver	    Tuvault		  7000		  80 Sales	     Oxford
	156 Janette	    King		 10000		  80 Sales	     Oxford
	157 Patrick	    Sully		  9500		  80 Sales	     Oxford
	158 Allan	    McEwen		  9000		  80 Sales	     Oxford
	159 Lindsey	    Smith		  8000		  80 Sales	     Oxford
	160 Louise	    Doran		  7500		  80 Sales	     Oxford
	161 Sarath	    Sewall		  7000		  80 Sales	     Oxford
	162 Clara	    Vishney		 10500		  80 Sales	     Oxford
	163 Danielle	    Greene		  9500		  80 Sales	     Oxford
	164 Mattea	    Marvins		  7200		  80 Sales	     Oxford
	165 David	    Lee 		  6800		  80 Sales	     Oxford
	166 Sundar	    Ande		  6400		  80 Sales	     Oxford
	167 Amit	    Banda		  6200		  80 Sales	     Oxford
	168 Lisa	    Ozer		 11500		  80 Sales	     Oxford
	169 Harrison	    Bloom		 10000		  80 Sales	     Oxford
	170 Tayler	    Fox 		  9600		  80 Sales	     Oxford
	171 William	    Smith		  7400		  80 Sales	     Oxford
	172 Elizabeth	    Bates		  7300		  80 Sales	     Oxford
	173 Sundita	    Kumar		  6100		  80 Sales	     Oxford
	174 Ellen	    Abel		 11000		  80 Sales	     Oxford
	175 Alyssa	    Hutton		  8800		  80 Sales	     Oxford
	176 Jonathon	    Taylor		  8600		  80 Sales	     Oxford
	177 Jack	    Livingston		  8400		  80 Sales	     Oxford
	179 Charles	    Johnson		  6200		  80 Sales	     Oxford

34 rows selected.

SQL> 















