CONTINUATION OF SQL FUNCTIONS FROM CLASS 4;

TO FIND OUT THE FIRST OCCURENCE OF ANY CHARACTER IN ANY NAME WE USE A FUNCTION IN SQL KNOWN AS "INSTR" ;

SQL> select first_name from employees;

FIRST_NAME
---------------
Ellen
Sundar
Mozhe
David
Hermann
Shelli
Amit
Elizabeth
Sarah
David
Laura
Harrison
Alexis
Anthony
Gerald
Nanette
John
Kelly
Karen
Curtis
Lex
Julia
Jennifer
Louise
Bruce
Alberto
Britney
Daniel
Pat
Kevin
Jean
Tayler
Adam
Timothy
Ki
Girard
William
Douglas
Kimberely
Nancy
Danielle
Peter
Michael
Shelley
Guy
Alexander
Alyssa
Charles
Vance
Payam
Alexander
Janette
Steven
Neena
Sundita
Renske
James
David
Jack
Diana
Jason
Steven
James
Mattea
Randall
Susan
Samuel
Allan
Irene
Kevin
Julia
Donald
Christopher
TJ
Lisa
Karen
Valli
Joshua
Randall
Hazel
Luis
Trenna
Den
Michael
John
Nandita
Ismael
John
Sarath
Lindsey
William
Stephen
Martha
Patrick
Jonathon
Winston
Sigal
Peter
Oliver
Jose Manuel
Peter
Clara
Shanta
Alana
Matthew
Jennifer
Eleni

107 rows selected.

SQL> select first_name,instr(first_name,'e') from employees;

FIRST_NAME	INSTR(FIRST_NAME,'E')
--------------- ---------------------
Ellen				    4
Sundar				    0
Mozhe				    5
David				    0
Hermann 			    2
Shelli				    3
Amit				    0
Elizabeth			    7
Sarah				    0
David				    0
Laura				    0
Harrison			    0
Alexis				    3
Anthony 			    0
Gerald				    2
Nanette 			    4
John				    0
Kelly				    2
Karen				    4
Curtis				    0
Lex				    2
Julia				    0
Jennifer			    2
Louise				    6
Bruce				    5
Alberto 			    4
Britney 			    6
Daniel				    5
Pat				    0
Kevin				    2
Jean				    2
Tayler				    5
Adam				    0
Timothy 			    0
Ki				    0
Girard				    0
William 			    0
Douglas 			    0
Kimberely			    5
Nancy				    0
Danielle			    5
Peter				    2
Michael 			    6
Shelley 			    3
Guy				    0
Alexander			    3
Alyssa				    0
Charles 			    6
Vance				    5
Payam				    0
Alexander			    3
Janette 			    4
Steven				    3
Neena				    2
Sundita 			    0
Renske				    2
James				    4
David				    0
Jack				    0
Diana				    0
Jason				    0
Steven				    3
James				    4
Mattea				    5
Randall 			    0
Susan				    0
Samuel				    5
Allan				    0
Irene				    3
Kevin				    2
Julia				    0
Donald				    0
Christopher			   10
TJ				    0
Lisa				    0
Karen				    4
Valli				    0
Joshua				    0
Randall 			    0
Hazel				    4
Luis				    0
Trenna				    3
Den				    2
Michael 			    6
John				    0
Nandita 			    0
Ismael				    5
John				    0
Sarath				    0
Lindsey 			    6
William 			    0
Stephen 			    3
Martha				    0
Patrick 			    0
Jonathon			    0
Winston 			    0
Sigal				    0
Peter				    2
Oliver				    5
Jose Manuel			    4
Peter				    2
Clara				    0
Shanta				    0
Alana				    0
Matthew 			    6
Jennifer			    2
Eleni				    3

107 rows selected.

SQL> SQL> select first_name,instr(lower(first_name),'a') from employees;

FIRST_NAME	INSTR(LOWER(FIRST_NAME),'A')
--------------- ----------------------------
Ellen					   0
Sundar					   5
Mozhe					   0
David					   2
Hermann 				   5
Shelli					   0
Amit					   1
Elizabeth				   5
Sarah					   2
David					   2
Laura					   2
Harrison				   2
Alexis					   1
Anthony 				   1
Gerald					   4
Nanette 				   2
John					   0
Kelly					   0
Karen					   2
Curtis					   0
Lex					   0
Julia					   5
Jennifer				   0
Louise					   0
Bruce					   0
Alberto 				   1
Britney 				   0
Daniel					   2
Pat					   2
Kevin					   0
Jean					   3
Tayler					   2
Adam					   1
Timothy 				   0
Ki					   0
Girard					   4
William 				   6
Douglas 				   6
Kimberely				   0
Nancy					   2
Danielle				   2
Peter					   0
Michael 				   5
Shelley 				   0
Guy					   0
Alexander				   1
Alyssa					   1
Charles 				   3
Vance					   2
Payam					   2
Alexander				   1
Janette 				   2
Steven					   0
Neena					   5
Sundita 				   7
Renske					   0
James					   2
David					   2
Jack					   2
Diana					   3
Jason					   2
Steven					   0
James					   2
Mattea					   2
Randall 				   2
Susan					   4
Samuel					   2
Allan					   1
Irene					   0
Kevin					   0
Julia					   5
Donald					   4
Christopher				   0
TJ					   0
Lisa					   4
Karen					   2
Valli					   2
Joshua					   6
Randall 				   2
Hazel					   2
Luis					   0
Trenna					   6
Den					   0
Michael 				   5
John					   0
Nandita 				   2
Ismael					   4
John					   0
Sarath					   2
Lindsey 				   0
William 				   6
Stephen 				   0
Martha					   2
Patrick 				   2
Jonathon				   4
Winston 				   0
Sigal					   4
Peter					   0
Oliver					   0
Jose Manuel				   7
Peter					   0
Clara					   3
Shanta					   3
Alana					   1
Matthew 				   2
Jennifer				   0
Eleni					   0

107 rows selected.

SQL> 
SQL> select first_name,instr(upper(first_name),'e') from employees;

FIRST_NAME	INSTR(UPPER(FIRST_NAME),'E')
--------------- ----------------------------
Ellen					   0
Sundar					   0
Mozhe					   0
David					   0
Hermann 				   0
Shelli					   0
Amit					   0
Elizabeth				   0
Sarah					   0
David					   0
Laura					   0
Harrison				   0
Alexis					   0
Anthony 				   0
Gerald					   0
Nanette 				   0
John					   0
Kelly					   0
Karen					   0
Curtis					   0
Lex					   0
Julia					   0
Jennifer				   0
Louise					   0
Bruce					   0
Alberto 				   0
Britney 				   0
Daniel					   0
Pat					   0
Kevin					   0
Jean					   0
Tayler					   0
Adam					   0
Timothy 				   0
Ki					   0
Girard					   0
William 				   0
Douglas 				   0
Kimberely				   0
Nancy					   0
Danielle				   0
Peter					   0
Michael 				   0
Shelley 				   0
Guy					   0
Alexander				   0
Alyssa					   0
Charles 				   0
Vance					   0
Payam					   0
Alexander				   0
Janette 				   0
Steven					   0
Neena					   0
Sundita 				   0
Renske					   0
James					   0
David					   0
Jack					   0
Diana					   0
Jason					   0
Steven					   0
James					   0
Mattea					   0
Randall 				   0
Susan					   0
Samuel					   0
Allan					   0
Irene					   0
Kevin					   0
Julia					   0
Donald					   0
Christopher				   0
TJ					   0
Lisa					   0
Karen					   0
Valli					   0
Joshua					   0
Randall 				   0
Hazel					   0
Luis					   0
Trenna					   0
Den					   0
Michael 				   0
John					   0
Nandita 				   0
Ismael					   0
John					   0
Sarath					   0
Lindsey 				   0
William 				   0
Stephen 				   0
Martha					   0
Patrick 				   0
Jonathon				   0
Winston 				   0
Sigal					   0
Peter					   0
Oliver					   0
Jose Manuel				   0
Peter					   0
Clara					   0
Shanta					   0
Alana					   0
Matthew 				   0
Jennifer				   0
Eleni					   0

107 rows selected.

SQL> select first_name,last_name,concat(first_name,last_name) from employees;

FIRST_NAME	LAST_NAME	CONCAT(FIRST_NAME,LAST_NAME)
--------------- --------------- ---------------------------------------------
Ellen		Abel		EllenAbel
Sundar		Ande		SundarAnde
Mozhe		Atkinson	MozheAtkinson
David		Austin		DavidAustin
Hermann 	Baer		HermannBaer
Shelli		Baida		ShelliBaida
Amit		Banda		AmitBanda
Elizabeth	Bates		ElizabethBates
Sarah		Bell		SarahBell
David		Bernstein	DavidBernstein
Laura		Bissot		LauraBissot
Harrison	Bloom		HarrisonBloom
Alexis		Bull		AlexisBull
Anthony 	Cabrio		AnthonyCabrio
Gerald		Cambrault	GeraldCambrault
Nanette 	Cambrault	NanetteCambrault
John		Chen		JohnChen
Kelly		Chung		KellyChung
Karen		Colmenares	KarenColmenares
Curtis		Davies		CurtisDavies
Lex		De Haan 	LexDe Haan
Julia		Dellinger	JuliaDellinger
Jennifer	Dilly		JenniferDilly
Louise		Doran		LouiseDoran
Bruce		Ernst		BruceErnst
Alberto 	Errazuriz	AlbertoErrazuriz
Britney 	Everett 	BritneyEverett
Daniel		Faviet		DanielFaviet
Pat		Fay		PatFay
Kevin		Feeney		KevinFeeney
Jean		Fleaur		JeanFleaur
Tayler		Fox		TaylerFox
Adam		Fripp		AdamFripp
Timothy 	Gates		TimothyGates
Ki		Gee		KiGee
Girard		Geoni		GirardGeoni
William 	Gietz		WilliamGietz
Douglas 	Grant		DouglasGrant
Kimberely	Grant		KimberelyGrant
Nancy		Greenberg	NancyGreenberg
Danielle	Greene		DanielleGreene
Peter		Hall		PeterHall
Michael 	Hartstein	MichaelHartstein
Shelley 	Higgins 	ShelleyHiggins
Guy		Himuro		GuyHimuro
Alexander	Hunold		AlexanderHunold
Alyssa		Hutton		AlyssaHutton
Charles 	Johnson 	CharlesJohnson
Vance		Jones		VanceJones
Payam		Kaufling	PayamKaufling
Alexander	Khoo		AlexanderKhoo
Janette 	King		JanetteKing
Steven		King		StevenKing
Neena		Kochhar 	NeenaKochhar
Sundita 	Kumar		SunditaKumar
Renske		Ladwig		RenskeLadwig
James		Landry		JamesLandry
David		Lee		DavidLee
Jack		Livingston	JackLivingston
Diana		Lorentz 	DianaLorentz
Jason		Mallin		JasonMallin
Steven		Markle		StevenMarkle
James		Marlow		JamesMarlow
Mattea		Marvins 	MatteaMarvins
Randall 	Matos		RandallMatos
Susan		Mavris		SusanMavris
Samuel		McCain		SamuelMcCain
Allan		McEwen		AllanMcEwen
Irene		Mikkilineni	IreneMikkilineni
Kevin		Mourgos 	KevinMourgos
Julia		Nayer		JuliaNayer
Donald		OConnell	DonaldOConnell
Christopher	Olsen		ChristopherOlsen
TJ		Olson		TJOlson
Lisa		Ozer		LisaOzer
Karen		Partners	KarenPartners
Valli		Pataballa	ValliPataballa
Joshua		Patel		JoshuaPatel
Randall 	Perkins 	RandallPerkins
Hazel		Philtanker	HazelPhiltanker
Luis		Popp		LuisPopp
Trenna		Rajs		TrennaRajs
Den		Raphaely	DenRaphaely
Michael 	Rogers		MichaelRogers
John		Russell 	JohnRussell
Nandita 	Sarchand	NanditaSarchand
Ismael		Sciarra 	IsmaelSciarra
John		Seo		JohnSeo
Sarath		Sewall		SarathSewall
Lindsey 	Smith		LindseySmith
William 	Smith		WilliamSmith
Stephen 	Stiles		StephenStiles
Martha		Sullivan	MarthaSullivan
Patrick 	Sully		PatrickSully
Jonathon	Taylor		JonathonTaylor
Winston 	Taylor		WinstonTaylor
Sigal		Tobias		SigalTobias
Peter		Tucker		PeterTucker
Oliver		Tuvault 	OliverTuvault
Jose Manuel	Urman		Jose ManuelUrman
Peter		Vargas		PeterVargas
Clara		Vishney 	ClaraVishney
Shanta		Vollman 	ShantaVollman
Alana		Walsh		AlanaWalsh
Matthew 	Weiss		MatthewWeiss
Jennifer	Whalen		JenniferWhalen
Eleni		Zlotkey 	EleniZlotkey

107 rows selected.

SQL> 


SQL> select first_name,last_name,concat(Rpad(first_name,10),last_name) from employees;

FIRST_NAME	LAST_NAME	CONCAT(RPAD(FIRST_NAME,10),LAST_NAME)
--------------- --------------- -----------------------------------------------------------------
Ellen		Abel		Ellen	  Abel
Sundar		Ande		Sundar	  Ande
Mozhe		Atkinson	Mozhe	  Atkinson
David		Austin		David	  Austin
Hermann 	Baer		Hermann   Baer
Shelli		Baida		Shelli	  Baida
Amit		Banda		Amit	  Banda
Elizabeth	Bates		Elizabeth Bates
Sarah		Bell		Sarah	  Bell
David		Bernstein	David	  Bernstein
Laura		Bissot		Laura	  Bissot
Harrison	Bloom		Harrison  Bloom
Alexis		Bull		Alexis	  Bull
Anthony 	Cabrio		Anthony   Cabrio
Gerald		Cambrault	Gerald	  Cambrault
Nanette 	Cambrault	Nanette   Cambrault
John		Chen		John	  Chen
Kelly		Chung		Kelly	  Chung
Karen		Colmenares	Karen	  Colmenares
Curtis		Davies		Curtis	  Davies
Lex		De Haan 	Lex	  De Haan
Julia		Dellinger	Julia	  Dellinger
Jennifer	Dilly		Jennifer  Dilly
Louise		Doran		Louise	  Doran
Bruce		Ernst		Bruce	  Ernst
Alberto 	Errazuriz	Alberto   Errazuriz
Britney 	Everett 	Britney   Everett
Daniel		Faviet		Daniel	  Faviet
Pat		Fay		Pat	  Fay
Kevin		Feeney		Kevin	  Feeney
Jean		Fleaur		Jean	  Fleaur
Tayler		Fox		Tayler	  Fox
Adam		Fripp		Adam	  Fripp
Timothy 	Gates		Timothy   Gates
Ki		Gee		Ki	  Gee
Girard		Geoni		Girard	  Geoni
William 	Gietz		William   Gietz
Douglas 	Grant		Douglas   Grant
Kimberely	Grant		Kimberely Grant
Nancy		Greenberg	Nancy	  Greenberg
Danielle	Greene		Danielle  Greene
Peter		Hall		Peter	  Hall
Michael 	Hartstein	Michael   Hartstein
Shelley 	Higgins 	Shelley   Higgins
Guy		Himuro		Guy	  Himuro
Alexander	Hunold		Alexander Hunold
Alyssa		Hutton		Alyssa	  Hutton
Charles 	Johnson 	Charles   Johnson
Vance		Jones		Vance	  Jones
Payam		Kaufling	Payam	  Kaufling
Alexander	Khoo		Alexander Khoo
Janette 	King		Janette   King
Steven		King		Steven	  King
Neena		Kochhar 	Neena	  Kochhar
Sundita 	Kumar		Sundita   Kumar
Renske		Ladwig		Renske	  Ladwig
James		Landry		James	  Landry
David		Lee		David	  Lee
Jack		Livingston	Jack	  Livingston
Diana		Lorentz 	Diana	  Lorentz
Jason		Mallin		Jason	  Mallin
Steven		Markle		Steven	  Markle
James		Marlow		James	  Marlow
Mattea		Marvins 	Mattea	  Marvins
Randall 	Matos		Randall   Matos
Susan		Mavris		Susan	  Mavris
Samuel		McCain		Samuel	  McCain
Allan		McEwen		Allan	  McEwen
Irene		Mikkilineni	Irene	  Mikkilineni
Kevin		Mourgos 	Kevin	  Mourgos
Julia		Nayer		Julia	  Nayer
Donald		OConnell	Donald	  OConnell
Christopher	Olsen		ChristopheOlsen
TJ		Olson		TJ	  Olson
Lisa		Ozer		Lisa	  Ozer
Karen		Partners	Karen	  Partners
Valli		Pataballa	Valli	  Pataballa
Joshua		Patel		Joshua	  Patel
Randall 	Perkins 	Randall   Perkins
Hazel		Philtanker	Hazel	  Philtanker
Luis		Popp		Luis	  Popp
Trenna		Rajs		Trenna	  Rajs
Den		Raphaely	Den	  Raphaely
Michael 	Rogers		Michael   Rogers
John		Russell 	John	  Russell
Nandita 	Sarchand	Nandita   Sarchand
Ismael		Sciarra 	Ismael	  Sciarra
John		Seo		John	  Seo
Sarath		Sewall		Sarath	  Sewall
Lindsey 	Smith		Lindsey   Smith
William 	Smith		William   Smith
Stephen 	Stiles		Stephen   Stiles
Martha		Sullivan	Martha	  Sullivan
Patrick 	Sully		Patrick   Sully
Jonathon	Taylor		Jonathon  Taylor
Winston 	Taylor		Winston   Taylor
Sigal		Tobias		Sigal	  Tobias
Peter		Tucker		Peter	  Tucker
Oliver		Tuvault 	Oliver	  Tuvault
Jose Manuel	Urman		Jose ManueUrman
Peter		Vargas		Peter	  Vargas
Clara		Vishney 	Clara	  Vishney
Shanta		Vollman 	Shanta	  Vollman
Alana		Walsh		Alana	  Walsh
Matthew 	Weiss		Matthew   Weiss
Jennifer	Whalen		Jennifer  Whalen
Eleni		Zlotkey 	Eleni	  Zlotkey

107 rows selected.

SQL> l
  1* select first_name,last_name,concat(Rpad(first_name,10),last_name) from employees
SQL> select first_name,last_name,concat(Rpad(first_name,12),last_name) from employees;

FIRST_NAME	LAST_NAME	CONCAT(RPAD(FIRST_NAME,12),LAST_NAME)
--------------- --------------- -------------------------------------------------------------------------
Ellen		Abel		Ellen	    Abel
Sundar		Ande		Sundar	    Ande
Mozhe		Atkinson	Mozhe	    Atkinson
David		Austin		David	    Austin
Hermann 	Baer		Hermann     Baer
Shelli		Baida		Shelli	    Baida
Amit		Banda		Amit	    Banda
Elizabeth	Bates		Elizabeth   Bates
Sarah		Bell		Sarah	    Bell
David		Bernstein	David	    Bernstein
Laura		Bissot		Laura	    Bissot
Harrison	Bloom		Harrison    Bloom
Alexis		Bull		Alexis	    Bull
Anthony 	Cabrio		Anthony     Cabrio
Gerald		Cambrault	Gerald	    Cambrault
Nanette 	Cambrault	Nanette     Cambrault
John		Chen		John	    Chen
Kelly		Chung		Kelly	    Chung
Karen		Colmenares	Karen	    Colmenares
Curtis		Davies		Curtis	    Davies
Lex		De Haan 	Lex	    De Haan
Julia		Dellinger	Julia	    Dellinger
Jennifer	Dilly		Jennifer    Dilly
Louise		Doran		Louise	    Doran
Bruce		Ernst		Bruce	    Ernst
Alberto 	Errazuriz	Alberto     Errazuriz
Britney 	Everett 	Britney     Everett
Daniel		Faviet		Daniel	    Faviet
Pat		Fay		Pat	    Fay
Kevin		Feeney		Kevin	    Feeney
Jean		Fleaur		Jean	    Fleaur
Tayler		Fox		Tayler	    Fox
Adam		Fripp		Adam	    Fripp
Timothy 	Gates		Timothy     Gates
Ki		Gee		Ki	    Gee
Girard		Geoni		Girard	    Geoni
William 	Gietz		William     Gietz
Douglas 	Grant		Douglas     Grant
Kimberely	Grant		Kimberely   Grant
Nancy		Greenberg	Nancy	    Greenberg
Danielle	Greene		Danielle    Greene
Peter		Hall		Peter	    Hall
Michael 	Hartstein	Michael     Hartstein
Shelley 	Higgins 	Shelley     Higgins
Guy		Himuro		Guy	    Himuro
Alexander	Hunold		Alexander   Hunold
Alyssa		Hutton		Alyssa	    Hutton
Charles 	Johnson 	Charles     Johnson
Vance		Jones		Vance	    Jones
Payam		Kaufling	Payam	    Kaufling
Alexander	Khoo		Alexander   Khoo
Janette 	King		Janette     King
Steven		King		Steven	    King
Neena		Kochhar 	Neena	    Kochhar
Sundita 	Kumar		Sundita     Kumar
Renske		Ladwig		Renske	    Ladwig
James		Landry		James	    Landry
David		Lee		David	    Lee
Jack		Livingston	Jack	    Livingston
Diana		Lorentz 	Diana	    Lorentz
Jason		Mallin		Jason	    Mallin
Steven		Markle		Steven	    Markle
James		Marlow		James	    Marlow
Mattea		Marvins 	Mattea	    Marvins
Randall 	Matos		Randall     Matos
Susan		Mavris		Susan	    Mavris
Samuel		McCain		Samuel	    McCain
Allan		McEwen		Allan	    McEwen
Irene		Mikkilineni	Irene	    Mikkilineni
Kevin		Mourgos 	Kevin	    Mourgos
Julia		Nayer		Julia	    Nayer
Donald		OConnell	Donald	    OConnell
Christopher	Olsen		Christopher Olsen
TJ		Olson		TJ	    Olson
Lisa		Ozer		Lisa	    Ozer
Karen		Partners	Karen	    Partners
Valli		Pataballa	Valli	    Pataballa
Joshua		Patel		Joshua	    Patel
Randall 	Perkins 	Randall     Perkins
Hazel		Philtanker	Hazel	    Philtanker
Luis		Popp		Luis	    Popp
Trenna		Rajs		Trenna	    Rajs
Den		Raphaely	Den	    Raphaely
Michael 	Rogers		Michael     Rogers
John		Russell 	John	    Russell
Nandita 	Sarchand	Nandita     Sarchand
Ismael		Sciarra 	Ismael	    Sciarra
John		Seo		John	    Seo
Sarath		Sewall		Sarath	    Sewall
Lindsey 	Smith		Lindsey     Smith
William 	Smith		William     Smith
Stephen 	Stiles		Stephen     Stiles
Martha		Sullivan	Martha	    Sullivan
Patrick 	Sully		Patrick     Sully
Jonathon	Taylor		Jonathon    Taylor
Winston 	Taylor		Winston     Taylor
Sigal		Tobias		Sigal	    Tobias
Peter		Tucker		Peter	    Tucker
Oliver		Tuvault 	Oliver	    Tuvault
Jose Manuel	Urman		Jose Manuel Urman
Peter		Vargas		Peter	    Vargas
Clara		Vishney 	Clara	    Vishney
Shanta		Vollman 	Shanta	    Vollman
Alana		Walsh		Alana	    Walsh
Matthew 	Weiss		Matthew     Weiss
Jennifer	Whalen		Jennifer    Whalen
Eleni		Zlotkey 	Eleni	    Zlotkey

107 rows selected.

SQL> 
SQL> select first_name,last_name,concat(first_name,lpad(last_name,length(last_name)+1)) "Full Name" from
  2  employees;

FIRST_NAME	LAST_NAME	Full Name
--------------- --------------- --------------------
Ellen		Abel		Ellen Abel
Sundar		Ande		Sundar Ande
Mozhe		Atkinson	Mozhe Atkinson
David		Austin		David Austin
Hermann 	Baer		Hermann Baer
Shelli		Baida		Shelli Baida
Amit		Banda		Amit Banda
Elizabeth	Bates		Elizabeth Bates
Sarah		Bell		Sarah Bell
David		Bernstein	David Bernstein
Laura		Bissot		Laura Bissot
Harrison	Bloom		Harrison Bloom
Alexis		Bull		Alexis Bull
Anthony 	Cabrio		Anthony Cabrio
Gerald		Cambrault	Gerald Cambrault
Nanette 	Cambrault	Nanette Cambrault
John		Chen		John Chen
Kelly		Chung		Kelly Chung
Karen		Colmenares	Karen Colmenares
Curtis		Davies		Curtis Davies
Lex		De Haan 	Lex De Haan
Julia		Dellinger	Julia Dellinger
Jennifer	Dilly		Jennifer Dilly
Louise		Doran		Louise Doran
Bruce		Ernst		Bruce Ernst
Alberto 	Errazuriz	Alberto Errazuriz
Britney 	Everett 	Britney Everett
Daniel		Faviet		Daniel Faviet
Pat		Fay		Pat Fay
Kevin		Feeney		Kevin Feeney
Jean		Fleaur		Jean Fleaur
Tayler		Fox		Tayler Fox
Adam		Fripp		Adam Fripp
Timothy 	Gates		Timothy Gates
Ki		Gee		Ki Gee
Girard		Geoni		Girard Geoni
William 	Gietz		William Gietz
Douglas 	Grant		Douglas Grant
Kimberely	Grant		Kimberely Grant
Nancy		Greenberg	Nancy Greenberg
Danielle	Greene		Danielle Greene
Peter		Hall		Peter Hall
Michael 	Hartstein	Michael Hartstein
Shelley 	Higgins 	Shelley Higgins
Guy		Himuro		Guy Himuro
Alexander	Hunold		Alexander Hunold
Alyssa		Hutton		Alyssa Hutton
Charles 	Johnson 	Charles Johnson
Vance		Jones		Vance Jones
Payam		Kaufling	Payam Kaufling
Alexander	Khoo		Alexander Khoo
Janette 	King		Janette King
Steven		King		Steven King
Neena		Kochhar 	Neena Kochhar
Sundita 	Kumar		Sundita Kumar
Renske		Ladwig		Renske Ladwig
James		Landry		James Landry
David		Lee		David Lee
Jack		Livingston	Jack Livingston
Diana		Lorentz 	Diana Lorentz
Jason		Mallin		Jason Mallin
Steven		Markle		Steven Markle
James		Marlow		James Marlow
Mattea		Marvins 	Mattea Marvins
Randall 	Matos		Randall Matos
Susan		Mavris		Susan Mavris
Samuel		McCain		Samuel McCain
Allan		McEwen		Allan McEwen
Irene		Mikkilineni	Irene Mikkilineni
Kevin		Mourgos 	Kevin Mourgos
Julia		Nayer		Julia Nayer
Donald		OConnell	Donald OConnell
Christopher	Olsen		Christopher Olsen
TJ		Olson		TJ Olson
Lisa		Ozer		Lisa Ozer
Karen		Partners	Karen Partners
Valli		Pataballa	Valli Pataballa
Joshua		Patel		Joshua Patel
Randall 	Perkins 	Randall Perkins
Hazel		Philtanker	Hazel Philtanker
Luis		Popp		Luis Popp
Trenna		Rajs		Trenna Rajs
Den		Raphaely	Den Raphaely
Michael 	Rogers		Michael Rogers
John		Russell 	John Russell
Nandita 	Sarchand	Nandita Sarchand
Ismael		Sciarra 	Ismael Sciarra
John		Seo		John Seo
Sarath		Sewall		Sarath Sewall
Lindsey 	Smith		Lindsey Smith
William 	Smith		William Smith
Stephen 	Stiles		Stephen Stiles
Martha		Sullivan	Martha Sullivan
Patrick 	Sully		Patrick Sully
Jonathon	Taylor		Jonathon Taylor
Winston 	Taylor		Winston Taylor
Sigal		Tobias		Sigal Tobias
Peter		Tucker		Peter Tucker
Oliver		Tuvault 	Oliver Tuvault
Jose Manuel	Urman		Jose Manuel Urman
Peter		Vargas		Peter Vargas
Clara		Vishney 	Clara Vishney
Shanta		Vollman 	Shanta Vollman
Alana		Walsh		Alana Walsh
Matthew 	Weiss		Matthew Weiss
Jennifer	Whalen		Jennifer Whalen
Eleni		Zlotkey 	Eleni Zlotkey

107 rows selected.

SQL> 
SQL> select first_name,last_name,concat(Rpad(first_name,length(first_name)+1),last_name) "Full Name"
  2  from employees;

FIRST_NAME	LAST_NAME	Full Name
--------------- --------------- --------------------
Ellen		Abel		Ellen Abel
Sundar		Ande		Sundar Ande
Mozhe		Atkinson	Mozhe Atkinson
David		Austin		David Austin
Hermann 	Baer		Hermann Baer
Shelli		Baida		Shelli Baida
Amit		Banda		Amit Banda
Elizabeth	Bates		Elizabeth Bates
Sarah		Bell		Sarah Bell
David		Bernstein	David Bernstein
Laura		Bissot		Laura Bissot
Harrison	Bloom		Harrison Bloom
Alexis		Bull		Alexis Bull
Anthony 	Cabrio		Anthony Cabrio
Gerald		Cambrault	Gerald Cambrault
Nanette 	Cambrault	Nanette Cambrault
John		Chen		John Chen
Kelly		Chung		Kelly Chung
Karen		Colmenares	Karen Colmenares
Curtis		Davies		Curtis Davies
Lex		De Haan 	Lex De Haan
Julia		Dellinger	Julia Dellinger
Jennifer	Dilly		Jennifer Dilly
Louise		Doran		Louise Doran
Bruce		Ernst		Bruce Ernst
Alberto 	Errazuriz	Alberto Errazuriz
Britney 	Everett 	Britney Everett
Daniel		Faviet		Daniel Faviet
Pat		Fay		Pat Fay
Kevin		Feeney		Kevin Feeney
Jean		Fleaur		Jean Fleaur
Tayler		Fox		Tayler Fox
Adam		Fripp		Adam Fripp
Timothy 	Gates		Timothy Gates
Ki		Gee		Ki Gee
Girard		Geoni		Girard Geoni
William 	Gietz		William Gietz
Douglas 	Grant		Douglas Grant
Kimberely	Grant		Kimberely Grant
Nancy		Greenberg	Nancy Greenberg
Danielle	Greene		Danielle Greene
Peter		Hall		Peter Hall
Michael 	Hartstein	Michael Hartstein
Shelley 	Higgins 	Shelley Higgins
Guy		Himuro		Guy Himuro
Alexander	Hunold		Alexander Hunold
Alyssa		Hutton		Alyssa Hutton
Charles 	Johnson 	Charles Johnson
Vance		Jones		Vance Jones
Payam		Kaufling	Payam Kaufling
Alexander	Khoo		Alexander Khoo
Janette 	King		Janette King
Steven		King		Steven King
Neena		Kochhar 	Neena Kochhar
Sundita 	Kumar		Sundita Kumar
Renske		Ladwig		Renske Ladwig
James		Landry		James Landry
David		Lee		David Lee
Jack		Livingston	Jack Livingston
Diana		Lorentz 	Diana Lorentz
Jason		Mallin		Jason Mallin
Steven		Markle		Steven Markle
James		Marlow		James Marlow
Mattea		Marvins 	Mattea Marvins
Randall 	Matos		Randall Matos
Susan		Mavris		Susan Mavris
Samuel		McCain		Samuel McCain
Allan		McEwen		Allan McEwen
Irene		Mikkilineni	Irene Mikkilineni
Kevin		Mourgos 	Kevin Mourgos
Julia		Nayer		Julia Nayer
Donald		OConnell	Donald OConnell
Christopher	Olsen		Christopher Olsen
TJ		Olson		TJ Olson
Lisa		Ozer		Lisa Ozer
Karen		Partners	Karen Partners
Valli		Pataballa	Valli Pataballa
Joshua		Patel		Joshua Patel
Randall 	Perkins 	Randall Perkins
Hazel		Philtanker	Hazel Philtanker
Luis		Popp		Luis Popp
Trenna		Rajs		Trenna Rajs
Den		Raphaely	Den Raphaely
Michael 	Rogers		Michael Rogers
John		Russell 	John Russell
Nandita 	Sarchand	Nandita Sarchand
Ismael		Sciarra 	Ismael Sciarra
John		Seo		John Seo
Sarath		Sewall		Sarath Sewall
Lindsey 	Smith		Lindsey Smith
William 	Smith		William Smith
Stephen 	Stiles		Stephen Stiles
Martha		Sullivan	Martha Sullivan
Patrick 	Sully		Patrick Sully
Jonathon	Taylor		Jonathon Taylor
Winston 	Taylor		Winston Taylor
Sigal		Tobias		Sigal Tobias
Peter		Tucker		Peter Tucker
Oliver		Tuvault 	Oliver Tuvault
Jose Manuel	Urman		Jose Manuel Urman
Peter		Vargas		Peter Vargas
Clara		Vishney 	Clara Vishney
Shanta		Vollman 	Shanta Vollman
Alana		Walsh		Alana Walsh
Matthew 	Weiss		Matthew Weiss
Jennifer	Whalen		Jennifer Whalen
Eleni		Zlotkey 	Eleni Zlotkey

107 rows selected.

SQL> 

SQL> select first_name,last_name,concat(Rpad(first_name,length(first_name)+2),last_name) "Full Name" from employees;

FIRST_NAME	LAST_NAME	Full Name
--------------- --------------- --------------------
Ellen		Abel		Ellen  Abel
Sundar		Ande		Sundar	Ande
Mozhe		Atkinson	Mozhe  Atkinson
David		Austin		David  Austin
Hermann 	Baer		Hermann  Baer
Shelli		Baida		Shelli	Baida
Amit		Banda		Amit  Banda
Elizabeth	Bates		Elizabeth  Bates
Sarah		Bell		Sarah  Bell
David		Bernstein	David  Bernstein
Laura		Bissot		Laura  Bissot
Harrison	Bloom		Harrison  Bloom
Alexis		Bull		Alexis	Bull
Anthony 	Cabrio		Anthony  Cabrio
Gerald		Cambrault	Gerald	Cambrault
Nanette 	Cambrault	Nanette  Cambrault
John		Chen		John  Chen
Kelly		Chung		Kelly  Chung
Karen		Colmenares	Karen  Colmenares
Curtis		Davies		Curtis	Davies
Lex		De Haan 	Lex  De Haan
Julia		Dellinger	Julia  Dellinger
Jennifer	Dilly		Jennifer  Dilly
Louise		Doran		Louise	Doran
Bruce		Ernst		Bruce  Ernst
Alberto 	Errazuriz	Alberto  Errazuriz
Britney 	Everett 	Britney  Everett
Daniel		Faviet		Daniel	Faviet
Pat		Fay		Pat  Fay
Kevin		Feeney		Kevin  Feeney
Jean		Fleaur		Jean  Fleaur
Tayler		Fox		Tayler	Fox
Adam		Fripp		Adam  Fripp
Timothy 	Gates		Timothy  Gates
Ki		Gee		Ki  Gee
Girard		Geoni		Girard	Geoni
William 	Gietz		William  Gietz
Douglas 	Grant		Douglas  Grant
Kimberely	Grant		Kimberely  Grant
Nancy		Greenberg	Nancy  Greenberg
Danielle	Greene		Danielle  Greene
Peter		Hall		Peter  Hall
Michael 	Hartstein	Michael  Hartstein
Shelley 	Higgins 	Shelley  Higgins
Guy		Himuro		Guy  Himuro
Alexander	Hunold		Alexander  Hunold
Alyssa		Hutton		Alyssa	Hutton
Charles 	Johnson 	Charles  Johnson
Vance		Jones		Vance  Jones
Payam		Kaufling	Payam  Kaufling
Alexander	Khoo		Alexander  Khoo
Janette 	King		Janette  King
Steven		King		Steven	King
Neena		Kochhar 	Neena  Kochhar
Sundita 	Kumar		Sundita  Kumar
Renske		Ladwig		Renske	Ladwig
James		Landry		James  Landry
David		Lee		David  Lee
Jack		Livingston	Jack  Livingston
Diana		Lorentz 	Diana  Lorentz
Jason		Mallin		Jason  Mallin
Steven		Markle		Steven	Markle
James		Marlow		James  Marlow
Mattea		Marvins 	Mattea	Marvins
Randall 	Matos		Randall  Matos
Susan		Mavris		Susan  Mavris
Samuel		McCain		Samuel	McCain
Allan		McEwen		Allan  McEwen
Irene		Mikkilineni	Irene  Mikkilineni
Kevin		Mourgos 	Kevin  Mourgos
Julia		Nayer		Julia  Nayer
Donald		OConnell	Donald	OConnell
Christopher	Olsen		Christopher  Olsen
TJ		Olson		TJ  Olson
Lisa		Ozer		Lisa  Ozer
Karen		Partners	Karen  Partners
Valli		Pataballa	Valli  Pataballa
Joshua		Patel		Joshua	Patel
Randall 	Perkins 	Randall  Perkins
Hazel		Philtanker	Hazel  Philtanker
Luis		Popp		Luis  Popp
Trenna		Rajs		Trenna	Rajs
Den		Raphaely	Den  Raphaely
Michael 	Rogers		Michael  Rogers
John		Russell 	John  Russell
Nandita 	Sarchand	Nandita  Sarchand
Ismael		Sciarra 	Ismael	Sciarra
John		Seo		John  Seo
Sarath		Sewall		Sarath	Sewall
Lindsey 	Smith		Lindsey  Smith
William 	Smith		William  Smith
Stephen 	Stiles		Stephen  Stiles
Martha		Sullivan	Martha	Sullivan
Patrick 	Sully		Patrick  Sully
Jonathon	Taylor		Jonathon  Taylor
Winston 	Taylor		Winston  Taylor
Sigal		Tobias		Sigal  Tobias
Peter		Tucker		Peter  Tucker
Oliver		Tuvault 	Oliver	Tuvault
Jose Manuel	Urman		Jose Manuel  Urman
Peter		Vargas		Peter  Vargas
Clara		Vishney 	Clara  Vishney
Shanta		Vollman 	Shanta	Vollman
Alana		Walsh		Alana  Walsh
Matthew 	Weiss		Matthew  Weiss
Jennifer	Whalen		Jennifer  Whalen
Eleni		Zlotkey 	Eleni  Zlotkey

107 rows selected.

SQL> 
SQL> select first_name,last_name,concat(first_name,lpad(last_name,length(last_name)+2)) "Full Name" from
  2  employees;

FIRST_NAME	LAST_NAME	Full Name
--------------- --------------- --------------------
Ellen		Abel		Ellen  Abel
Sundar		Ande		Sundar	Ande
Mozhe		Atkinson	Mozhe  Atkinson
David		Austin		David  Austin
Hermann 	Baer		Hermann  Baer
Shelli		Baida		Shelli	Baida
Amit		Banda		Amit  Banda
Elizabeth	Bates		Elizabeth  Bates
Sarah		Bell		Sarah  Bell
David		Bernstein	David  Bernstein
Laura		Bissot		Laura  Bissot
Harrison	Bloom		Harrison  Bloom
Alexis		Bull		Alexis	Bull
Anthony 	Cabrio		Anthony  Cabrio
Gerald		Cambrault	Gerald	Cambrault
Nanette 	Cambrault	Nanette  Cambrault
John		Chen		John  Chen
Kelly		Chung		Kelly  Chung
Karen		Colmenares	Karen  Colmenares
Curtis		Davies		Curtis	Davies
Lex		De Haan 	Lex  De Haan
Julia		Dellinger	Julia  Dellinger
Jennifer	Dilly		Jennifer  Dilly
Louise		Doran		Louise	Doran
Bruce		Ernst		Bruce  Ernst
Alberto 	Errazuriz	Alberto  Errazuriz
Britney 	Everett 	Britney  Everett
Daniel		Faviet		Daniel	Faviet
Pat		Fay		Pat  Fay
Kevin		Feeney		Kevin  Feeney
Jean		Fleaur		Jean  Fleaur
Tayler		Fox		Tayler	Fox
Adam		Fripp		Adam  Fripp
Timothy 	Gates		Timothy  Gates
Ki		Gee		Ki  Gee
Girard		Geoni		Girard	Geoni
William 	Gietz		William  Gietz
Douglas 	Grant		Douglas  Grant
Kimberely	Grant		Kimberely  Grant
Nancy		Greenberg	Nancy  Greenberg
Danielle	Greene		Danielle  Greene
Peter		Hall		Peter  Hall
Michael 	Hartstein	Michael  Hartstein
Shelley 	Higgins 	Shelley  Higgins
Guy		Himuro		Guy  Himuro
Alexander	Hunold		Alexander  Hunold
Alyssa		Hutton		Alyssa	Hutton
Charles 	Johnson 	Charles  Johnson
Vance		Jones		Vance  Jones
Payam		Kaufling	Payam  Kaufling
Alexander	Khoo		Alexander  Khoo
Janette 	King		Janette  King
Steven		King		Steven	King
Neena		Kochhar 	Neena  Kochhar
Sundita 	Kumar		Sundita  Kumar
Renske		Ladwig		Renske	Ladwig
James		Landry		James  Landry
David		Lee		David  Lee
Jack		Livingston	Jack  Livingston
Diana		Lorentz 	Diana  Lorentz
Jason		Mallin		Jason  Mallin
Steven		Markle		Steven	Markle
James		Marlow		James  Marlow
Mattea		Marvins 	Mattea	Marvins
Randall 	Matos		Randall  Matos
Susan		Mavris		Susan  Mavris
Samuel		McCain		Samuel	McCain
Allan		McEwen		Allan  McEwen
Irene		Mikkilineni	Irene  Mikkilineni
Kevin		Mourgos 	Kevin  Mourgos
Julia		Nayer		Julia  Nayer
Donald		OConnell	Donald	OConnell
Christopher	Olsen		Christopher  Olsen
TJ		Olson		TJ  Olson
Lisa		Ozer		Lisa  Ozer
Karen		Partners	Karen  Partners
Valli		Pataballa	Valli  Pataballa
Joshua		Patel		Joshua	Patel
Randall 	Perkins 	Randall  Perkins
Hazel		Philtanker	Hazel  Philtanker
Luis		Popp		Luis  Popp
Trenna		Rajs		Trenna	Rajs
Den		Raphaely	Den  Raphaely
Michael 	Rogers		Michael  Rogers
John		Russell 	John  Russell
Nandita 	Sarchand	Nandita  Sarchand
Ismael		Sciarra 	Ismael	Sciarra
John		Seo		John  Seo
Sarath		Sewall		Sarath	Sewall
Lindsey 	Smith		Lindsey  Smith
William 	Smith		William  Smith
Stephen 	Stiles		Stephen  Stiles
Martha		Sullivan	Martha	Sullivan
Patrick 	Sully		Patrick  Sully
Jonathon	Taylor		Jonathon  Taylor
Winston 	Taylor		Winston  Taylor
Sigal		Tobias		Sigal  Tobias
Peter		Tucker		Peter  Tucker
Oliver		Tuvault 	Oliver	Tuvault
Jose Manuel	Urman		Jose Manuel  Urman
Peter		Vargas		Peter  Vargas
Clara		Vishney 	Clara  Vishney
Shanta		Vollman 	Shanta	Vollman
Alana		Walsh		Alana  Walsh
Matthew 	Weiss		Matthew  Weiss
Jennifer	Whalen		Jennifer  Whalen
Eleni		Zlotkey 	Eleni  Zlotkey

107 rows selected.

SQL> 
SQL>  select sysdate from dual;

SYSDATE
---------
29-SEP-25

1 row selected.

SQL> desc dual
 Name													   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 DUMMY													    VARCHAR2(1)


SQL> select 2+2 from dual;

       2+2
----------
	 4

1 row selected.

SQL> select 'hello world' from dual;

'HELLOWORLD
-----------
hello world

1 row selected.

SQL> 
QL> select hire_date from employees;

HIRE_DATE
---------
17-JUN-03
21-SEP-05
13-JAN-01
03-JAN-06
21-MAY-07
25-JUN-05
05-FEB-06
07-FEB-07
17-AUG-02
16-AUG-02
28-SEP-05
30-SEP-05
07-MAR-06
07-DEC-07
07-DEC-02
18-MAY-03
24-DEC-05
24-JUL-05
15-NOV-06
10-AUG-07
18-JUL-04
10-APR-05
01-MAY-03
10-OCT-05
16-NOV-07
16-JUL-05
28-SEP-06
14-JAN-07
08-MAR-08
20-AUG-05
30-OCT-05
16-FEB-05
10-APR-07
14-JUN-04
26-AUG-06
12-DEC-07
06-FEB-08
14-JUL-03
26-OCT-05
12-FEB-06
06-APR-06
17-OCT-03
29-JAN-05
15-MAR-06
09-JUL-06
01-OCT-04
05-JAN-05
10-MAR-05
15-OCT-07
29-JAN-08
30-JAN-05
24-MAR-05
20-AUG-05
30-MAR-06
09-DEC-06
23-NOV-07
30-JAN-04
04-MAR-04
01-AUG-04
10-MAR-05
15-DEC-05
03-NOV-06
11-NOV-05
19-MAR-07
24-JAN-08
23-FEB-08
24-MAR-08
21-APR-08
11-MAR-05
23-MAR-06
24-JAN-06
23-FEB-07
24-MAR-07
21-APR-08
11-MAY-04
19-MAR-05
24-MAR-06
23-APR-06
24-MAY-07
04-JAN-08
24-JAN-06
23-FEB-06
21-JUN-07
03-FEB-08
27-JAN-04
20-FEB-05
24-JUN-06
07-FEB-07
14-JUN-05
13-AUG-05
11-JUL-06
19-DEC-07
04-FEB-04
03-MAR-05
01-JUL-06
17-MAR-07
24-APR-06
23-MAY-06
21-JUN-07
13-JAN-08
17-SEP-03
17-FEB-04
17-AUG-05
07-JUN-02
07-JUN-02
07-JUN-02
07-JUN-02

107 rows selected.

SQL> 
SQL> select employee_id as empno,hire_date,to_char(hire_date,'DD-MM-YYYY') from employees;

 EMPNO HIRE_DATE TO_CHAR(HI
------ --------- ----------
   100 17-JUN-03 17-06-2003
   101 21-SEP-05 21-09-2005
   102 13-JAN-01 13-01-2001
   103 03-JAN-06 03-01-2006
   104 21-MAY-07 21-05-2007
   105 25-JUN-05 25-06-2005
   106 05-FEB-06 05-02-2006
   107 07-FEB-07 07-02-2007
   108 17-AUG-02 17-08-2002
   109 16-AUG-02 16-08-2002
   110 28-SEP-05 28-09-2005
   111 30-SEP-05 30-09-2005
   112 07-MAR-06 07-03-2006
   113 07-DEC-07 07-12-2007
   114 07-DEC-02 07-12-2002
   115 18-MAY-03 18-05-2003
   116 24-DEC-05 24-12-2005
   117 24-JUL-05 24-07-2005
   118 15-NOV-06 15-11-2006
   119 10-AUG-07 10-08-2007
   120 18-JUL-04 18-07-2004
   121 10-APR-05 10-04-2005
   122 01-MAY-03 01-05-2003
   123 10-OCT-05 10-10-2005
   124 16-NOV-07 16-11-2007
   125 16-JUL-05 16-07-2005
   126 28-SEP-06 28-09-2006
   127 14-JAN-07 14-01-2007
   128 08-MAR-08 08-03-2008
   129 20-AUG-05 20-08-2005
   130 30-OCT-05 30-10-2005
   131 16-FEB-05 16-02-2005
   132 10-APR-07 10-04-2007
   133 14-JUN-04 14-06-2004
   134 26-AUG-06 26-08-2006
   135 12-DEC-07 12-12-2007
   136 06-FEB-08 06-02-2008
   137 14-JUL-03 14-07-2003
   138 26-OCT-05 26-10-2005
   139 12-FEB-06 12-02-2006
   140 06-APR-06 06-04-2006
   141 17-OCT-03 17-10-2003
   142 29-JAN-05 29-01-2005
   143 15-MAR-06 15-03-2006
   144 09-JUL-06 09-07-2006
   145 01-OCT-04 01-10-2004
   146 05-JAN-05 05-01-2005
   147 10-MAR-05 10-03-2005
   148 15-OCT-07 15-10-2007
   149 29-JAN-08 29-01-2008
   150 30-JAN-05 30-01-2005
   151 24-MAR-05 24-03-2005
   152 20-AUG-05 20-08-2005
   153 30-MAR-06 30-03-2006
   154 09-DEC-06 09-12-2006
   155 23-NOV-07 23-11-2007
   156 30-JAN-04 30-01-2004
   157 04-MAR-04 04-03-2004
   158 01-AUG-04 01-08-2004
   159 10-MAR-05 10-03-2005
   160 15-DEC-05 15-12-2005
   161 03-NOV-06 03-11-2006
   162 11-NOV-05 11-11-2005
   163 19-MAR-07 19-03-2007
   164 24-JAN-08 24-01-2008
   165 23-FEB-08 23-02-2008
   166 24-MAR-08 24-03-2008
   167 21-APR-08 21-04-2008
   168 11-MAR-05 11-03-2005
   169 23-MAR-06 23-03-2006
   170 24-JAN-06 24-01-2006
   171 23-FEB-07 23-02-2007
   172 24-MAR-07 24-03-2007
   173 21-APR-08 21-04-2008
   174 11-MAY-04 11-05-2004
   175 19-MAR-05 19-03-2005
   176 24-MAR-06 24-03-2006
   177 23-APR-06 23-04-2006
   178 24-MAY-07 24-05-2007
   179 04-JAN-08 04-01-2008
   180 24-JAN-06 24-01-2006
   181 23-FEB-06 23-02-2006
   182 21-JUN-07 21-06-2007
   183 03-FEB-08 03-02-2008
   184 27-JAN-04 27-01-2004
   185 20-FEB-05 20-02-2005
   186 24-JUN-06 24-06-2006
   187 07-FEB-07 07-02-2007
   188 14-JUN-05 14-06-2005
   189 13-AUG-05 13-08-2005
   190 11-JUL-06 11-07-2006
   191 19-DEC-07 19-12-2007
   192 04-FEB-04 04-02-2004
   193 03-MAR-05 03-03-2005
   194 01-JUL-06 01-07-2006
   195 17-MAR-07 17-03-2007
   196 24-APR-06 24-04-2006
   197 23-MAY-06 23-05-2006
   198 21-JUN-07 21-06-2007
   199 13-JAN-08 13-01-2008
   200 17-SEP-03 17-09-2003
   201 17-FEB-04 17-02-2004
   202 17-AUG-05 17-08-2005
   203 07-JUN-02 07-06-2002
   204 07-JUN-02 07-06-2002
   205 07-JUN-02 07-06-2002
   206 07-JUN-02 07-06-2002

107 rows selected.

SQL> 
SQL> select employee_id "Empno",hire_date,to_date(hire_date,'DD-mon-YYYY') from employees;

 Empno HIRE_DATE TO_DATE(H
------ --------- ---------
   100 17-JUN-03 17-JUN-03
   101 21-SEP-05 21-SEP-05
   102 13-JAN-01 13-JAN-01
   103 03-JAN-06 03-JAN-06
   104 21-MAY-07 21-MAY-07
   105 25-JUN-05 25-JUN-05
   106 05-FEB-06 05-FEB-06
   107 07-FEB-07 07-FEB-07
   108 17-AUG-02 17-AUG-02
   109 16-AUG-02 16-AUG-02
   110 28-SEP-05 28-SEP-05
   111 30-SEP-05 30-SEP-05
   112 07-MAR-06 07-MAR-06
   113 07-DEC-07 07-DEC-07
   114 07-DEC-02 07-DEC-02
   115 18-MAY-03 18-MAY-03
   116 24-DEC-05 24-DEC-05
   117 24-JUL-05 24-JUL-05
   118 15-NOV-06 15-NOV-06
   119 10-AUG-07 10-AUG-07
   120 18-JUL-04 18-JUL-04
   121 10-APR-05 10-APR-05
   122 01-MAY-03 01-MAY-03
   123 10-OCT-05 10-OCT-05
   124 16-NOV-07 16-NOV-07
   125 16-JUL-05 16-JUL-05
   126 28-SEP-06 28-SEP-06
   127 14-JAN-07 14-JAN-07
   128 08-MAR-08 08-MAR-08
   129 20-AUG-05 20-AUG-05
   130 30-OCT-05 30-OCT-05
   131 16-FEB-05 16-FEB-05
   132 10-APR-07 10-APR-07
   133 14-JUN-04 14-JUN-04
   134 26-AUG-06 26-AUG-06
   135 12-DEC-07 12-DEC-07
   136 06-FEB-08 06-FEB-08
   137 14-JUL-03 14-JUL-03
   138 26-OCT-05 26-OCT-05
   139 12-FEB-06 12-FEB-06
   140 06-APR-06 06-APR-06
   141 17-OCT-03 17-OCT-03
   142 29-JAN-05 29-JAN-05
   143 15-MAR-06 15-MAR-06
   144 09-JUL-06 09-JUL-06
   145 01-OCT-04 01-OCT-04
   146 05-JAN-05 05-JAN-05
   147 10-MAR-05 10-MAR-05
   148 15-OCT-07 15-OCT-07
   149 29-JAN-08 29-JAN-08
   150 30-JAN-05 30-JAN-05
   151 24-MAR-05 24-MAR-05
   152 20-AUG-05 20-AUG-05
   153 30-MAR-06 30-MAR-06
   154 09-DEC-06 09-DEC-06
   155 23-NOV-07 23-NOV-07
   156 30-JAN-04 30-JAN-04
   157 04-MAR-04 04-MAR-04
   158 01-AUG-04 01-AUG-04
   159 10-MAR-05 10-MAR-05
   160 15-DEC-05 15-DEC-05
   161 03-NOV-06 03-NOV-06
   162 11-NOV-05 11-NOV-05
   163 19-MAR-07 19-MAR-07
   164 24-JAN-08 24-JAN-08
   165 23-FEB-08 23-FEB-08
   166 24-MAR-08 24-MAR-08
   167 21-APR-08 21-APR-08
   168 11-MAR-05 11-MAR-05
   169 23-MAR-06 23-MAR-06
   170 24-JAN-06 24-JAN-06
   171 23-FEB-07 23-FEB-07
   172 24-MAR-07 24-MAR-07
   173 21-APR-08 21-APR-08
   174 11-MAY-04 11-MAY-04
   175 19-MAR-05 19-MAR-05
   176 24-MAR-06 24-MAR-06
   177 23-APR-06 23-APR-06
   178 24-MAY-07 24-MAY-07
   179 04-JAN-08 04-JAN-08
   180 24-JAN-06 24-JAN-06
   181 23-FEB-06 23-FEB-06
   182 21-JUN-07 21-JUN-07
   183 03-FEB-08 03-FEB-08
   184 27-JAN-04 27-JAN-04
   185 20-FEB-05 20-FEB-05
   186 24-JUN-06 24-JUN-06
   187 07-FEB-07 07-FEB-07
   188 14-JUN-05 14-JUN-05
   189 13-AUG-05 13-AUG-05
   190 11-JUL-06 11-JUL-06
   191 19-DEC-07 19-DEC-07
   192 04-FEB-04 04-FEB-04
   193 03-MAR-05 03-MAR-05
   194 01-JUL-06 01-JUL-06
   195 17-MAR-07 17-MAR-07
   196 24-APR-06 24-APR-06
   197 23-MAY-06 23-MAY-06
   198 21-JUN-07 21-JUN-07
   199 13-JAN-08 13-JAN-08
   200 17-SEP-03 17-SEP-03
   201 17-FEB-04 17-FEB-04
   202 17-AUG-05 17-AUG-05
   203 07-JUN-02 07-JUN-02
   204 07-JUN-02 07-JUN-02
   205 07-JUN-02 07-JUN-02
   206 07-JUN-02 07-JUN-02

107 rows selected.

SQL> 
SQL> select employee_id as empno,first_name,last_name,concat(Rpad(first_name,length(first_name)+2),   
  2  last_name) "Full Name",hire_date from employees where hire_date > to_date('31-12-2006','dd-mm-yyyy');

 EMPNO FIRST_NAME      LAST_NAME       Full Name	    HIRE_DATE
------ --------------- --------------- -------------------- ---------
   104 Bruce	       Ernst	       Bruce  Ernst	    21-MAY-07
   107 Diana	       Lorentz	       Diana  Lorentz	    07-FEB-07
   113 Luis	       Popp	       Luis  Popp	    07-DEC-07
   119 Karen	       Colmenares      Karen  Colmenares    10-AUG-07
   124 Kevin	       Mourgos	       Kevin  Mourgos	    16-NOV-07
   127 James	       Landry	       James  Landry	    14-JAN-07
   128 Steven	       Markle	       Steven  Markle	    08-MAR-08
   132 TJ	       Olson	       TJ  Olson	    10-APR-07
   135 Ki	       Gee	       Ki  Gee		    12-DEC-07
   136 Hazel	       Philtanker      Hazel  Philtanker    06-FEB-08
   148 Gerald	       Cambrault       Gerald  Cambrault    15-OCT-07
   149 Eleni	       Zlotkey	       Eleni  Zlotkey	    29-JAN-08
   155 Oliver	       Tuvault	       Oliver  Tuvault	    23-NOV-07
   163 Danielle        Greene	       Danielle  Greene     19-MAR-07
   164 Mattea	       Marvins	       Mattea  Marvins	    24-JAN-08
   165 David	       Lee	       David  Lee	    23-FEB-08
   166 Sundar	       Ande	       Sundar  Ande	    24-MAR-08
   167 Amit	       Banda	       Amit  Banda	    21-APR-08
   171 William	       Smith	       William	Smith	    23-FEB-07
   172 Elizabeth       Bates	       Elizabeth  Bates     24-MAR-07
   173 Sundita	       Kumar	       Sundita	Kumar	    21-APR-08
   178 Kimberely       Grant	       Kimberely  Grant     24-MAY-07
   179 Charles	       Johnson	       Charles	Johnson     04-JAN-08
   182 Martha	       Sullivan        Martha  Sullivan     21-JUN-07
   183 Girard	       Geoni	       Girard  Geoni	    03-FEB-08
   187 Anthony	       Cabrio	       Anthony	Cabrio	    07-FEB-07
   191 Randall	       Perkins	       Randall	Perkins     19-DEC-07
   195 Vance	       Jones	       Vance  Jones	    17-MAR-07
   198 Donald	       OConnell        Donald  OConnell     21-JUN-07
   199 Douglas	       Grant	       Douglas	Grant	    13-JAN-08

30 rows selected.

SQL> 
SQL> select employee_id as empno,first_name,last_name,concat(Rpad(first_name,length(first_name)+1),
  2  last_name) "Full Name",hire_date from employees where hire_date > to_date('31-12-2007','dd-mm-yyyy'
  3  );

 EMPNO FIRST_NAME      LAST_NAME       Full Name	    HIRE_DATE
------ --------------- --------------- -------------------- ---------
   128 Steven	       Markle	       Steven Markle	    08-MAR-08
   136 Hazel	       Philtanker      Hazel Philtanker     06-FEB-08
   149 Eleni	       Zlotkey	       Eleni Zlotkey	    29-JAN-08
   164 Mattea	       Marvins	       Mattea Marvins	    24-JAN-08
   165 David	       Lee	       David Lee	    23-FEB-08
   166 Sundar	       Ande	       Sundar Ande	    24-MAR-08
   167 Amit	       Banda	       Amit Banda	    21-APR-08
   173 Sundita	       Kumar	       Sundita Kumar	    21-APR-08
   179 Charles	       Johnson	       Charles Johnson	    04-JAN-08
   183 Girard	       Geoni	       Girard Geoni	    03-FEB-08
   199 Douglas	       Grant	       Douglas Grant	    13-JAN-08

11 rows selected.

SQL> 
SQL> select employee_id as empno,first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +2)) "Full Name",hire_date from employees where hire_date > to_date('31-12-2006','dd-mm-yyyy') and
  3  hire_date < to_date ('1-1-2008','dd-mm-yyyy');

 EMPNO FIRST_NAME      LAST_NAME       Full Name	    HIRE_DATE
------ --------------- --------------- -------------------- ---------
   104 Bruce	       Ernst	       Bruce  Ernst	    21-MAY-07
   107 Diana	       Lorentz	       Diana  Lorentz	    07-FEB-07
   113 Luis	       Popp	       Luis  Popp	    07-DEC-07
   119 Karen	       Colmenares      Karen  Colmenares    10-AUG-07
   124 Kevin	       Mourgos	       Kevin  Mourgos	    16-NOV-07
   127 James	       Landry	       James  Landry	    14-JAN-07
   132 TJ	       Olson	       TJ  Olson	    10-APR-07
   135 Ki	       Gee	       Ki  Gee		    12-DEC-07
   148 Gerald	       Cambrault       Gerald  Cambrault    15-OCT-07
   155 Oliver	       Tuvault	       Oliver  Tuvault	    23-NOV-07
   163 Danielle        Greene	       Danielle  Greene     19-MAR-07
   171 William	       Smith	       William	Smith	    23-FEB-07
   172 Elizabeth       Bates	       Elizabeth  Bates     24-MAR-07
   178 Kimberely       Grant	       Kimberely  Grant     24-MAY-07
   182 Martha	       Sullivan        Martha  Sullivan     21-JUN-07
   187 Anthony	       Cabrio	       Anthony	Cabrio	    07-FEB-07
   191 Randall	       Perkins	       Randall	Perkins     19-DEC-07
   195 Vance	       Jones	       Vance  Jones	    17-MAR-07
   198 Donald	       OConnell        Donald  OConnell     21-JUN-07

19 rows selected.

SQL> 
SQL> select employee_id as empno,first_name,last_name,concat(first_name,lpad(last_name,length(last_name)
  2  +1)) "Full Name",hire_date from employees where hire_date between to_date('31-12-2006','dd-mm-yyyy') and to_date('1-1-2008','dd-mm-yyyy');

 EMPNO FIRST_NAME      LAST_NAME       Full Name	    HIRE_DATE
------ --------------- --------------- -------------------- ---------
   104 Bruce	       Ernst	       Bruce Ernst	    21-MAY-07
   107 Diana	       Lorentz	       Diana Lorentz	    07-FEB-07
   113 Luis	       Popp	       Luis Popp	    07-DEC-07
   119 Karen	       Colmenares      Karen Colmenares     10-AUG-07
   124 Kevin	       Mourgos	       Kevin Mourgos	    16-NOV-07
   127 James	       Landry	       James Landry	    14-JAN-07
   132 TJ	       Olson	       TJ Olson 	    10-APR-07
   135 Ki	       Gee	       Ki Gee		    12-DEC-07
   148 Gerald	       Cambrault       Gerald Cambrault     15-OCT-07
   155 Oliver	       Tuvault	       Oliver Tuvault	    23-NOV-07
   163 Danielle        Greene	       Danielle Greene	    19-MAR-07
   171 William	       Smith	       William Smith	    23-FEB-07
   172 Elizabeth       Bates	       Elizabeth Bates	    24-MAR-07
   178 Kimberely       Grant	       Kimberely Grant	    24-MAY-07
   182 Martha	       Sullivan        Martha Sullivan	    21-JUN-07
   187 Anthony	       Cabrio	       Anthony Cabrio	    07-FEB-07
   191 Randall	       Perkins	       Randall Perkins	    19-DEC-07
   195 Vance	       Jones	       Vance Jones	    17-MAR-07
   198 Donald	       OConnell        Donald OConnell	    21-JUN-07

19 rows selected.

SQL> 
SQL> select hire_date,extract(year from hire_date) from employees;

HIRE_DATE EXTRACT(YEARFROMHIRE_DATE)
--------- --------------------------
17-JUN-03			2003
21-SEP-05			2005
13-JAN-01			2001
03-JAN-06			2006
21-MAY-07			2007
25-JUN-05			2005
05-FEB-06			2006
07-FEB-07			2007
17-AUG-02			2002
16-AUG-02			2002
28-SEP-05			2005
30-SEP-05			2005
07-MAR-06			2006
07-DEC-07			2007
07-DEC-02			2002
18-MAY-03			2003
24-DEC-05			2005
24-JUL-05			2005
15-NOV-06			2006
10-AUG-07			2007
18-JUL-04			2004
10-APR-05			2005
01-MAY-03			2003
10-OCT-05			2005
16-NOV-07			2007
16-JUL-05			2005
28-SEP-06			2006
14-JAN-07			2007
08-MAR-08			2008
20-AUG-05			2005
30-OCT-05			2005
16-FEB-05			2005
10-APR-07			2007
14-JUN-04			2004
26-AUG-06			2006
12-DEC-07			2007
06-FEB-08			2008
14-JUL-03			2003
26-OCT-05			2005
12-FEB-06			2006
06-APR-06			2006
17-OCT-03			2003
29-JAN-05			2005
15-MAR-06			2006
09-JUL-06			2006
01-OCT-04			2004
05-JAN-05			2005
10-MAR-05			2005
15-OCT-07			2007
29-JAN-08			2008
30-JAN-05			2005
24-MAR-05			2005
20-AUG-05			2005
30-MAR-06			2006
09-DEC-06			2006
23-NOV-07			2007
30-JAN-04			2004
04-MAR-04			2004
01-AUG-04			2004
10-MAR-05			2005
15-DEC-05			2005
03-NOV-06			2006
11-NOV-05			2005
19-MAR-07			2007
24-JAN-08			2008
23-FEB-08			2008
24-MAR-08			2008
21-APR-08			2008
11-MAR-05			2005
23-MAR-06			2006
24-JAN-06			2006
23-FEB-07			2007
24-MAR-07			2007
21-APR-08			2008
11-MAY-04			2004
19-MAR-05			2005
24-MAR-06			2006
23-APR-06			2006
24-MAY-07			2007
04-JAN-08			2008
24-JAN-06			2006
23-FEB-06			2006
21-JUN-07			2007
03-FEB-08			2008
27-JAN-04			2004
20-FEB-05			2005
24-JUN-06			2006
07-FEB-07			2007
14-JUN-05			2005
13-AUG-05			2005
11-JUL-06			2006
19-DEC-07			2007
04-FEB-04			2004
03-MAR-05			2005
01-JUL-06			2006
17-MAR-07			2007
24-APR-06			2006
23-MAY-06			2006
21-JUN-07			2007
13-JAN-08			2008
17-SEP-03			2003
17-FEB-04			2004
17-AUG-05			2005
07-JUN-02			2002
07-JUN-02			2002
07-JUN-02			2002
07-JUN-02			2002

107 rows selected.

SQL> select employee_id "Empno",hire_date,extract(year from sysdate)-extract(year from hire_date) from
  2  employees;

 Empno HIRE_DATE EXTRACT(YEARFROMSYSDATE)-EXTRACT(YEARFROMHIRE_DATE)
------ --------- ---------------------------------------------------
   100 17-JUN-03						  22
   101 21-SEP-05						  20
   102 13-JAN-01						  24
   103 03-JAN-06						  19
   104 21-MAY-07						  18
   105 25-JUN-05						  20
   106 05-FEB-06						  19
   107 07-FEB-07						  18
   108 17-AUG-02						  23
   109 16-AUG-02						  23
   110 28-SEP-05						  20
   111 30-SEP-05						  20
   112 07-MAR-06						  19
   113 07-DEC-07						  18
   114 07-DEC-02						  23
   115 18-MAY-03						  22
   116 24-DEC-05						  20
   117 24-JUL-05						  20
   118 15-NOV-06						  19
   119 10-AUG-07						  18
   120 18-JUL-04						  21
   121 10-APR-05						  20
   122 01-MAY-03						  22
   123 10-OCT-05						  20
   124 16-NOV-07						  18
   125 16-JUL-05						  20
   126 28-SEP-06						  19
   127 14-JAN-07						  18
   128 08-MAR-08						  17
   129 20-AUG-05						  20
   130 30-OCT-05						  20
   131 16-FEB-05						  20
   132 10-APR-07						  18
   133 14-JUN-04						  21
   134 26-AUG-06						  19
   135 12-DEC-07						  18
   136 06-FEB-08						  17
   137 14-JUL-03						  22
   138 26-OCT-05						  20
   139 12-FEB-06						  19
   140 06-APR-06						  19
   141 17-OCT-03						  22
   142 29-JAN-05						  20
   143 15-MAR-06						  19
   144 09-JUL-06						  19
   145 01-OCT-04						  21
   146 05-JAN-05						  20
   147 10-MAR-05						  20
   148 15-OCT-07						  18
   149 29-JAN-08						  17
   150 30-JAN-05						  20
   151 24-MAR-05						  20
   152 20-AUG-05						  20
   153 30-MAR-06						  19
   154 09-DEC-06						  19
   155 23-NOV-07						  18
   156 30-JAN-04						  21
   157 04-MAR-04						  21
   158 01-AUG-04						  21
   159 10-MAR-05						  20
   160 15-DEC-05						  20
   161 03-NOV-06						  19
   162 11-NOV-05						  20
   163 19-MAR-07						  18
   164 24-JAN-08						  17
   165 23-FEB-08						  17
   166 24-MAR-08						  17
   167 21-APR-08						  17
   168 11-MAR-05						  20
   169 23-MAR-06						  19
   170 24-JAN-06						  19
   171 23-FEB-07						  18
   172 24-MAR-07						  18
   173 21-APR-08						  17
   174 11-MAY-04						  21
   175 19-MAR-05						  20
   176 24-MAR-06						  19
   177 23-APR-06						  19
   178 24-MAY-07						  18
   179 04-JAN-08						  17
   180 24-JAN-06						  19
   181 23-FEB-06						  19
   182 21-JUN-07						  18
   183 03-FEB-08						  17
   184 27-JAN-04						  21
   185 20-FEB-05						  20
   186 24-JUN-06						  19
   187 07-FEB-07						  18
   188 14-JUN-05						  20
   189 13-AUG-05						  20
   190 11-JUL-06						  19
   191 19-DEC-07						  18
   192 04-FEB-04						  21
   193 03-MAR-05						  20
   194 01-JUL-06						  19
   195 17-MAR-07						  18
   196 24-APR-06						  19
   197 23-MAY-06						  19
   198 21-JUN-07						  18
   199 13-JAN-08						  17
   200 17-SEP-03						  22
   201 17-FEB-04						  21
   202 17-AUG-05						  20
   203 07-JUN-02						  23
   204 07-JUN-02						  23
   205 07-JUN-02						  23
   206 07-JUN-02						  23

107 rows selected.

SQL> 

SQL> select employee_id "Empno",first_name,last_name,concat(Rpad(first_name,length(first_name)+2),
  2  last_name)"Full Name" from employees where extract(year from sysdate)-extract(year from hire_date)>=20;

 Empno FIRST_NAME      LAST_NAME       Full Name
------ --------------- --------------- --------------------
   100 Steven	       King	       Steven  King
   101 Neena	       Kochhar	       Neena  Kochhar
   102 Lex	       De Haan	       Lex  De Haan
   105 David	       Austin	       David  Austin
   108 Nancy	       Greenberg       Nancy  Greenberg
   109 Daniel	       Faviet	       Daniel  Faviet
   110 John	       Chen	       John  Chen
   111 Ismael	       Sciarra	       Ismael  Sciarra
   114 Den	       Raphaely        Den  Raphaely
   115 Alexander       Khoo	       Alexander  Khoo
   116 Shelli	       Baida	       Shelli  Baida
   117 Sigal	       Tobias	       Sigal  Tobias
   120 Matthew	       Weiss	       Matthew	Weiss
   121 Adam	       Fripp	       Adam  Fripp
   122 Payam	       Kaufling        Payam  Kaufling
   123 Shanta	       Vollman	       Shanta  Vollman
   125 Julia	       Nayer	       Julia  Nayer
   129 Laura	       Bissot	       Laura  Bissot
   130 Mozhe	       Atkinson        Mozhe  Atkinson
   131 James	       Marlow	       James  Marlow
   133 Jason	       Mallin	       Jason  Mallin
   137 Renske	       Ladwig	       Renske  Ladwig
   138 Stephen	       Stiles	       Stephen	Stiles
   141 Trenna	       Rajs	       Trenna  Rajs
   142 Curtis	       Davies	       Curtis  Davies
   145 John	       Russell	       John  Russell
   146 Karen	       Partners        Karen  Partners
   147 Alberto	       Errazuriz       Alberto	Errazuriz
   150 Peter	       Tucker	       Peter  Tucker
   151 David	       Bernstein       David  Bernstein
   152 Peter	       Hall	       Peter  Hall
   156 Janette	       King	       Janette	King
   157 Patrick	       Sully	       Patrick	Sully
   158 Allan	       McEwen	       Allan  McEwen
   159 Lindsey	       Smith	       Lindsey	Smith
   160 Louise	       Doran	       Louise  Doran
   162 Clara	       Vishney	       Clara  Vishney
   168 Lisa	       Ozer	       Lisa  Ozer
   174 Ellen	       Abel	       Ellen  Abel
   175 Alyssa	       Hutton	       Alyssa  Hutton
   184 Nandita	       Sarchand        Nandita	Sarchand
   185 Alexis	       Bull	       Alexis  Bull
   188 Kelly	       Chung	       Kelly  Chung
   189 Jennifer        Dilly	       Jennifer  Dilly
   192 Sarah	       Bell	       Sarah  Bell
   193 Britney	       Everett	       Britney	Everett
   200 Jennifer        Whalen	       Jennifer  Whalen
   201 Michael	       Hartstein       Michael	Hartstein
   202 Pat	       Fay	       Pat  Fay
   203 Susan	       Mavris	       Susan  Mavris
   204 Hermann	       Baer	       Hermann	Baer
   205 Shelley	       Higgins	       Shelley	Higgins
   206 William	       Gietz	       William	Gietz

53 rows selected.

SQL> 
SQL> select last_day(sysdate) from dual;

LAST_DAY(
---------
30-SEP-25

1 row selected.

SQL> select last_day(to_date('3-10-2025','dd-mm-yyyy')) from dual;

LAST_DAY(
---------
31-OCT-25

1 row selected.

SQL> select add_months(sysdate,2) from dual;

ADD_MONTH
---------
29-NOV-25

1 row selected.

SQL> select add_months(sysdate,3) from dual;

ADD_MONTH
---------
29-DEC-25

1 row selected.


SQL> select department_id,count(*) from employees group by department_id;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   50	      45
	   40	       1
	  110	       2
	   90	       3
	   30	       6
	   70	       1
		       1
	   10	       1
	   20	       2
	   60	       5
	  100	       6
	   80	      34

12 rows selected.

SQL> 

SQL> select department_id,count(*) from employees where department_id != 50 group by department_id;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   10	       1
	   20	       2
	   30	       6
	   40	       1
	   60	       5
	   70	       1
	   80	      34
	   90	       3
	  100	       6
	  110	       2

10 rows selected.

SQL> 


SQL> select department_id,count(*) from employees where department_id != 50 or department_id is null
  2  group by department_id;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   40	       1
	  110	       2
	   90	       3
	   30	       6
	   70	       1
		       1
	   10	       1
	   20	       2
	   60	       5
	  100	       6
	   80	      34

11 rows selected.

SQL> 

SQL> select department_id,count(*) from employees group by department_id having count(*)>=6;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   50	      45
	   30	       6
	  100	       6
	   80	      34

4 rows selected.

SQL> select department_id,count(*) from employees group by department_id having count(*)>=5;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   50	      45
	   30	       6
	   60	       5
	  100	       6
	   80	      34

5 rows selected.

SQL> 

SQL> select department_id,count(*) from employees group by department_id having count(*)>=10;

DEPARTMENT_ID	COUNT(*)
------------- ----------
	   50	      45
	   80	      34

2 rows selected.

**SQL> structure of SQL queries for DQL statement:---**

**select <field name> from <table/view name> where <condition> group by <field name> having <condition> order by<field name>;**

SQL> select distinct(first_name) from employees order by first_name;

FIRST_NAME
---------------
Adam
Alana
Alberto
Alexander
Alexis
Allan
Alyssa
Amit
Anthony
Britney
Bruce
Charles
Christopher
Clara
Curtis
Daniel
Danielle
David
Den
Diana
Donald
Douglas
Eleni
Elizabeth
Ellen
Gerald
Girard
Guy
Harrison
Hazel
Hermann
Irene
Ismael
Jack
James
Janette
Jason
Jean
Jennifer
John
Jonathon
Jose Manuel
Joshua
Julia
Karen
Kelly
Kevin
Ki
Kimberely
Laura
Lex
Lindsey
Lisa
Louise
Luis
Martha
Mattea
Matthew
Michael
Mozhe
Nancy
Nandita
Nanette
Neena
Oliver
Pat
Patrick
Payam
Peter
Randall
Renske
Samuel
Sarah
Sarath
Shanta
Shelley
Shelli
Sigal
Stephen
Steven
Sundar
Sundita
Susan
TJ
Tayler
Timothy
Trenna
Valli
Vance
William
Winston

91 rows selected.

SQL> 
SQL> select count(distinct(first_name)) from employees;

COUNT(DISTINCT(FIRST_NAME))
---------------------------
			 91

1 row selected.

SQL> 
SQL> select first_name,count(*) from employees group by first_name having count(*) > 1;

FIRST_NAME	  COUNT(*)
--------------- ----------
David			 3
Alexander		 2
Randall 		 2
Karen			 2
Julia			 2
William 		 2
Peter			 3
James			 2
Steven			 2
John			 3
Jennifer		 2
Kevin			 2
Michael 		 2

13 rows selected.

SQL> 

SQL> select employee_id "Empno",first_name,last_name,concat(Rpad(first_name,length(first_name)+1),    
  2  last_name) "Full Name",salary,commission_pct "Compct",salary + (salary*commission_pct) "Total Sal"
  3  from employees;

 Empno FIRST_NAME      LAST_NAME       Full Name		SALARY	   Compct  Total Sal
------ --------------- --------------- -------------------- ---------- ---------- ----------
   100 Steven	       King	       Steven King		 24000
   101 Neena	       Kochhar	       Neena Kochhar		 17000
   102 Lex	       De Haan	       Lex De Haan		 17000
   103 Alexander       Hunold	       Alexander Hunold 	  9000
   104 Bruce	       Ernst	       Bruce Ernst		  6000
   105 David	       Austin	       David Austin		  4800
   106 Valli	       Pataballa       Valli Pataballa		  4800
   107 Diana	       Lorentz	       Diana Lorentz		  4200
   108 Nancy	       Greenberg       Nancy Greenberg		 12008
   109 Daniel	       Faviet	       Daniel Faviet		  9000
   110 John	       Chen	       John Chen		  8200
   111 Ismael	       Sciarra	       Ismael Sciarra		  7700
   112 Jose Manuel     Urman	       Jose Manuel Urman	  7800
   113 Luis	       Popp	       Luis Popp		  6900
   114 Den	       Raphaely        Den Raphaely		 11000
   115 Alexander       Khoo	       Alexander Khoo		  3100
   116 Shelli	       Baida	       Shelli Baida		  2900
   117 Sigal	       Tobias	       Sigal Tobias		  2800
   118 Guy	       Himuro	       Guy Himuro		  2600
   119 Karen	       Colmenares      Karen Colmenares 	  2500
   120 Matthew	       Weiss	       Matthew Weiss		  8000
   121 Adam	       Fripp	       Adam Fripp		  8200
   122 Payam	       Kaufling        Payam Kaufling		  7900
   123 Shanta	       Vollman	       Shanta Vollman		  6500
   124 Kevin	       Mourgos	       Kevin Mourgos		  5800
   125 Julia	       Nayer	       Julia Nayer		  3200
   126 Irene	       Mikkilineni     Irene Mikkilineni	  2700
   127 James	       Landry	       James Landry		  2400
   128 Steven	       Markle	       Steven Markle		  2200
   129 Laura	       Bissot	       Laura Bissot		  3300
   130 Mozhe	       Atkinson        Mozhe Atkinson		  2800
   131 James	       Marlow	       James Marlow		  2500
   132 TJ	       Olson	       TJ Olson 		  2100
   133 Jason	       Mallin	       Jason Mallin		  3300
   134 Michael	       Rogers	       Michael Rogers		  2900
   135 Ki	       Gee	       Ki Gee			  2400
   136 Hazel	       Philtanker      Hazel Philtanker 	  2200
   137 Renske	       Ladwig	       Renske Ladwig		  3600
   138 Stephen	       Stiles	       Stephen Stiles		  3200
   139 John	       Seo	       John Seo 		  2700
   140 Joshua	       Patel	       Joshua Patel		  2500
   141 Trenna	       Rajs	       Trenna Rajs		  3500
   142 Curtis	       Davies	       Curtis Davies		  3100
   143 Randall	       Matos	       Randall Matos		  2600
   144 Peter	       Vargas	       Peter Vargas		  2500
   145 John	       Russell	       John Russell		 14000	       .4      19600
   146 Karen	       Partners        Karen Partners		 13500	       .3      17550
   147 Alberto	       Errazuriz       Alberto Errazuriz	 12000	       .3      15600
   148 Gerald	       Cambrault       Gerald Cambrault 	 11000	       .3      14300
   149 Eleni	       Zlotkey	       Eleni Zlotkey		 10500	       .2      12600
   150 Peter	       Tucker	       Peter Tucker		 10000	       .3      13000
   151 David	       Bernstein       David Bernstein		  9500	      .25      11875
   152 Peter	       Hall	       Peter Hall		  9000	      .25      11250
   153 Christopher     Olsen	       Christopher Olsen	  8000	       .2	9600
   154 Nanette	       Cambrault       Nanette Cambrault	  7500	       .2	9000
   155 Oliver	       Tuvault	       Oliver Tuvault		  7000	      .15	8050
   156 Janette	       King	       Janette King		 10000	      .35      13500
   157 Patrick	       Sully	       Patrick Sully		  9500	      .35      12825
   158 Allan	       McEwen	       Allan McEwen		  9000	      .35      12150
   159 Lindsey	       Smith	       Lindsey Smith		  8000	       .3      10400
   160 Louise	       Doran	       Louise Doran		  7500	       .3	9750
   161 Sarath	       Sewall	       Sarath Sewall		  7000	      .25	8750
   162 Clara	       Vishney	       Clara Vishney		 10500	      .25      13125
   163 Danielle        Greene	       Danielle Greene		  9500	      .15      10925
   164 Mattea	       Marvins	       Mattea Marvins		  7200	       .1	7920
   165 David	       Lee	       David Lee		  6800	       .1	7480
   166 Sundar	       Ande	       Sundar Ande		  6400	       .1	7040
   167 Amit	       Banda	       Amit Banda		  6200	       .1	6820
   168 Lisa	       Ozer	       Lisa Ozer		 11500	      .25      14375
   169 Harrison        Bloom	       Harrison Bloom		 10000	       .2      12000
   170 Tayler	       Fox	       Tayler Fox		  9600	       .2      11520
   171 William	       Smith	       William Smith		  7400	      .15	8510
   172 Elizabeth       Bates	       Elizabeth Bates		  7300	      .15	8395
   173 Sundita	       Kumar	       Sundita Kumar		  6100	       .1	6710
   174 Ellen	       Abel	       Ellen Abel		 11000	       .3      14300
   175 Alyssa	       Hutton	       Alyssa Hutton		  8800	      .25      11000
   176 Jonathon        Taylor	       Jonathon Taylor		  8600	       .2      10320
   177 Jack	       Livingston      Jack Livingston		  8400	       .2      10080
   178 Kimberely       Grant	       Kimberely Grant		  7000	      .15	8050
   179 Charles	       Johnson	       Charles Johnson		  6200	       .1	6820
   180 Winston	       Taylor	       Winston Taylor		  3200
   181 Jean	       Fleaur	       Jean Fleaur		  3100
   182 Martha	       Sullivan        Martha Sullivan		  2500
   183 Girard	       Geoni	       Girard Geoni		  2800
   184 Nandita	       Sarchand        Nandita Sarchand 	  4200
   185 Alexis	       Bull	       Alexis Bull		  4100
   186 Julia	       Dellinger       Julia Dellinger		  3400
   187 Anthony	       Cabrio	       Anthony Cabrio		  3000
   188 Kelly	       Chung	       Kelly Chung		  3800
   189 Jennifer        Dilly	       Jennifer Dilly		  3600
   190 Timothy	       Gates	       Timothy Gates		  2900
   191 Randall	       Perkins	       Randall Perkins		  2500
   192 Sarah	       Bell	       Sarah Bell		  4000
   193 Britney	       Everett	       Britney Everett		  3900
   194 Samuel	       McCain	       Samuel McCain		  3200
   195 Vance	       Jones	       Vance Jones		  2800
   196 Alana	       Walsh	       Alana Walsh		  3100
   197 Kevin	       Feeney	       Kevin Feeney		  3000
   198 Donald	       OConnell        Donald OConnell		  2600
   199 Douglas	       Grant	       Douglas Grant		  2600
   200 Jennifer        Whalen	       Jennifer Whalen		  4400
   201 Michael	       Hartstein       Michael Hartstein	 13000
   202 Pat	       Fay	       Pat Fay			  6000
   203 Susan	       Mavris	       Susan Mavris		  6500
   204 Hermann	       Baer	       Hermann Baer		 10000
   205 Shelley	       Higgins	       Shelley Higgins		 12008
   206 William	       Gietz	       William Gietz		  8300

107 rows selected.

SQL> 
SQL> select employee_id "Empno",first_name,last_name,concat(Rpad(first_name,length(first_name)+1),
  2  last_name) "Full Name",salary,commission_pct "Compct",salary +(salary *nvl(commission_pct,0))
  3  "Total Salary" from employees;

 Empno FIRST_NAME      LAST_NAME       Full Name		SALARY	   Compct Total Salary
------ --------------- --------------- -------------------- ---------- ---------- ------------
   100 Steven	       King	       Steven King		 24000			 24000
   101 Neena	       Kochhar	       Neena Kochhar		 17000			 17000
   102 Lex	       De Haan	       Lex De Haan		 17000			 17000
   103 Alexander       Hunold	       Alexander Hunold 	  9000			  9000
   104 Bruce	       Ernst	       Bruce Ernst		  6000			  6000
   105 David	       Austin	       David Austin		  4800			  4800
   106 Valli	       Pataballa       Valli Pataballa		  4800			  4800
   107 Diana	       Lorentz	       Diana Lorentz		  4200			  4200
   108 Nancy	       Greenberg       Nancy Greenberg		 12008			 12008
   109 Daniel	       Faviet	       Daniel Faviet		  9000			  9000
   110 John	       Chen	       John Chen		  8200			  8200
   111 Ismael	       Sciarra	       Ismael Sciarra		  7700			  7700
   112 Jose Manuel     Urman	       Jose Manuel Urman	  7800			  7800
   113 Luis	       Popp	       Luis Popp		  6900			  6900
   114 Den	       Raphaely        Den Raphaely		 11000			 11000
   115 Alexander       Khoo	       Alexander Khoo		  3100			  3100
   116 Shelli	       Baida	       Shelli Baida		  2900			  2900
   117 Sigal	       Tobias	       Sigal Tobias		  2800			  2800
   118 Guy	       Himuro	       Guy Himuro		  2600			  2600
   119 Karen	       Colmenares      Karen Colmenares 	  2500			  2500
   120 Matthew	       Weiss	       Matthew Weiss		  8000			  8000
   121 Adam	       Fripp	       Adam Fripp		  8200			  8200
   122 Payam	       Kaufling        Payam Kaufling		  7900			  7900
   123 Shanta	       Vollman	       Shanta Vollman		  6500			  6500
   124 Kevin	       Mourgos	       Kevin Mourgos		  5800			  5800
   125 Julia	       Nayer	       Julia Nayer		  3200			  3200
   126 Irene	       Mikkilineni     Irene Mikkilineni	  2700			  2700
   127 James	       Landry	       James Landry		  2400			  2400
   128 Steven	       Markle	       Steven Markle		  2200			  2200
   129 Laura	       Bissot	       Laura Bissot		  3300			  3300
   130 Mozhe	       Atkinson        Mozhe Atkinson		  2800			  2800
   131 James	       Marlow	       James Marlow		  2500			  2500
   132 TJ	       Olson	       TJ Olson 		  2100			  2100
   133 Jason	       Mallin	       Jason Mallin		  3300			  3300
   134 Michael	       Rogers	       Michael Rogers		  2900			  2900
   135 Ki	       Gee	       Ki Gee			  2400			  2400
   136 Hazel	       Philtanker      Hazel Philtanker 	  2200			  2200
   137 Renske	       Ladwig	       Renske Ladwig		  3600			  3600
   138 Stephen	       Stiles	       Stephen Stiles		  3200			  3200
   139 John	       Seo	       John Seo 		  2700			  2700
   140 Joshua	       Patel	       Joshua Patel		  2500			  2500
   141 Trenna	       Rajs	       Trenna Rajs		  3500			  3500
   142 Curtis	       Davies	       Curtis Davies		  3100			  3100
   143 Randall	       Matos	       Randall Matos		  2600			  2600
   144 Peter	       Vargas	       Peter Vargas		  2500			  2500
   145 John	       Russell	       John Russell		 14000	       .4	 19600
   146 Karen	       Partners        Karen Partners		 13500	       .3	 17550
   147 Alberto	       Errazuriz       Alberto Errazuriz	 12000	       .3	 15600
   148 Gerald	       Cambrault       Gerald Cambrault 	 11000	       .3	 14300
   149 Eleni	       Zlotkey	       Eleni Zlotkey		 10500	       .2	 12600
   150 Peter	       Tucker	       Peter Tucker		 10000	       .3	 13000
   151 David	       Bernstein       David Bernstein		  9500	      .25	 11875
   152 Peter	       Hall	       Peter Hall		  9000	      .25	 11250
   153 Christopher     Olsen	       Christopher Olsen	  8000	       .2	  9600
   154 Nanette	       Cambrault       Nanette Cambrault	  7500	       .2	  9000
   155 Oliver	       Tuvault	       Oliver Tuvault		  7000	      .15	  8050
   156 Janette	       King	       Janette King		 10000	      .35	 13500
   157 Patrick	       Sully	       Patrick Sully		  9500	      .35	 12825
   158 Allan	       McEwen	       Allan McEwen		  9000	      .35	 12150
   159 Lindsey	       Smith	       Lindsey Smith		  8000	       .3	 10400
   160 Louise	       Doran	       Louise Doran		  7500	       .3	  9750
   161 Sarath	       Sewall	       Sarath Sewall		  7000	      .25	  8750
   162 Clara	       Vishney	       Clara Vishney		 10500	      .25	 13125
   163 Danielle        Greene	       Danielle Greene		  9500	      .15	 10925
   164 Mattea	       Marvins	       Mattea Marvins		  7200	       .1	  7920
   165 David	       Lee	       David Lee		  6800	       .1	  7480
   166 Sundar	       Ande	       Sundar Ande		  6400	       .1	  7040
   167 Amit	       Banda	       Amit Banda		  6200	       .1	  6820
   168 Lisa	       Ozer	       Lisa Ozer		 11500	      .25	 14375
   169 Harrison        Bloom	       Harrison Bloom		 10000	       .2	 12000
   170 Tayler	       Fox	       Tayler Fox		  9600	       .2	 11520
   171 William	       Smith	       William Smith		  7400	      .15	  8510
   172 Elizabeth       Bates	       Elizabeth Bates		  7300	      .15	  8395
   173 Sundita	       Kumar	       Sundita Kumar		  6100	       .1	  6710
   174 Ellen	       Abel	       Ellen Abel		 11000	       .3	 14300
   175 Alyssa	       Hutton	       Alyssa Hutton		  8800	      .25	 11000
   176 Jonathon        Taylor	       Jonathon Taylor		  8600	       .2	 10320
   177 Jack	       Livingston      Jack Livingston		  8400	       .2	 10080
   178 Kimberely       Grant	       Kimberely Grant		  7000	      .15	  8050
   179 Charles	       Johnson	       Charles Johnson		  6200	       .1	  6820
   180 Winston	       Taylor	       Winston Taylor		  3200			  3200
   181 Jean	       Fleaur	       Jean Fleaur		  3100			  3100
   182 Martha	       Sullivan        Martha Sullivan		  2500			  2500
   183 Girard	       Geoni	       Girard Geoni		  2800			  2800
   184 Nandita	       Sarchand        Nandita Sarchand 	  4200			  4200
   185 Alexis	       Bull	       Alexis Bull		  4100			  4100
   186 Julia	       Dellinger       Julia Dellinger		  3400			  3400
   187 Anthony	       Cabrio	       Anthony Cabrio		  3000			  3000
   188 Kelly	       Chung	       Kelly Chung		  3800			  3800
   189 Jennifer        Dilly	       Jennifer Dilly		  3600			  3600
   190 Timothy	       Gates	       Timothy Gates		  2900			  2900
   191 Randall	       Perkins	       Randall Perkins		  2500			  2500
   192 Sarah	       Bell	       Sarah Bell		  4000			  4000
   193 Britney	       Everett	       Britney Everett		  3900			  3900
   194 Samuel	       McCain	       Samuel McCain		  3200			  3200
   195 Vance	       Jones	       Vance Jones		  2800			  2800
   196 Alana	       Walsh	       Alana Walsh		  3100			  3100
   197 Kevin	       Feeney	       Kevin Feeney		  3000			  3000
   198 Donald	       OConnell        Donald OConnell		  2600			  2600
   199 Douglas	       Grant	       Douglas Grant		  2600			  2600
   200 Jennifer        Whalen	       Jennifer Whalen		  4400			  4400
   201 Michael	       Hartstein       Michael Hartstein	 13000			 13000
   202 Pat	       Fay	       Pat Fay			  6000			  6000
   203 Susan	       Mavris	       Susan Mavris		  6500			  6500
   204 Hermann	       Baer	       Hermann Baer		 10000			 10000
   205 Shelley	       Higgins	       Shelley Higgins		 12008			 12008
   206 William	       Gietz	       William Gietz		  8300			  8300

107 rows selected.

SQL> 
SQL> select employee_id "Empno",first_name,last_name,concat(Rpad(first_name,length(first_name)+1),
  2  last_name) "Full Name",salary,nvl(commission_pct,0),commission_pct "Compct",salary +(salary *nvl(commission_pct,0))"Total Salary" from employees;

 Empno FIRST_NAME      LAST_NAME       Full Name		SALARY NVL(COMMISSION_PCT,0)	 Compct Total Salary
------ --------------- --------------- -------------------- ---------- --------------------- ---------- ------------
   100 Steven	       King	       Steven King		 24000			   0		       24000
   101 Neena	       Kochhar	       Neena Kochhar		 17000			   0		       17000
   102 Lex	       De Haan	       Lex De Haan		 17000			   0		       17000
   103 Alexander       Hunold	       Alexander Hunold 	  9000			   0		9000
   104 Bruce	       Ernst	       Bruce Ernst		  6000			   0		6000
   105 David	       Austin	       David Austin		  4800			   0		4800
   106 Valli	       Pataballa       Valli Pataballa		  4800			   0		4800
   107 Diana	       Lorentz	       Diana Lorentz		  4200			   0		4200
   108 Nancy	       Greenberg       Nancy Greenberg		 12008			   0		       12008
   109 Daniel	       Faviet	       Daniel Faviet		  9000			   0		9000
   110 John	       Chen	       John Chen		  8200			   0		8200
   111 Ismael	       Sciarra	       Ismael Sciarra		  7700			   0		7700
   112 Jose Manuel     Urman	       Jose Manuel Urman	  7800			   0		7800
   113 Luis	       Popp	       Luis Popp		  6900			   0		6900
   114 Den	       Raphaely        Den Raphaely		 11000			   0		       11000
   115 Alexander       Khoo	       Alexander Khoo		  3100			   0		3100
   116 Shelli	       Baida	       Shelli Baida		  2900			   0		2900
   117 Sigal	       Tobias	       Sigal Tobias		  2800			   0		2800
   118 Guy	       Himuro	       Guy Himuro		  2600			   0		2600
   119 Karen	       Colmenares      Karen Colmenares 	  2500			   0		2500
   120 Matthew	       Weiss	       Matthew Weiss		  8000			   0		8000
   121 Adam	       Fripp	       Adam Fripp		  8200			   0		8200
   122 Payam	       Kaufling        Payam Kaufling		  7900			   0		7900
   123 Shanta	       Vollman	       Shanta Vollman		  6500			   0		6500
   124 Kevin	       Mourgos	       Kevin Mourgos		  5800			   0		5800
   125 Julia	       Nayer	       Julia Nayer		  3200			   0		3200
   126 Irene	       Mikkilineni     Irene Mikkilineni	  2700			   0		2700
   127 James	       Landry	       James Landry		  2400			   0		2400
   128 Steven	       Markle	       Steven Markle		  2200			   0		2200
   129 Laura	       Bissot	       Laura Bissot		  3300			   0		3300
   130 Mozhe	       Atkinson        Mozhe Atkinson		  2800			   0		2800
   131 James	       Marlow	       James Marlow		  2500			   0		2500
   132 TJ	       Olson	       TJ Olson 		  2100			   0		2100
   133 Jason	       Mallin	       Jason Mallin		  3300			   0		3300
   134 Michael	       Rogers	       Michael Rogers		  2900			   0		2900
   135 Ki	       Gee	       Ki Gee			  2400			   0		2400
   136 Hazel	       Philtanker      Hazel Philtanker 	  2200			   0		2200
   137 Renske	       Ladwig	       Renske Ladwig		  3600			   0		3600
   138 Stephen	       Stiles	       Stephen Stiles		  3200			   0		3200
   139 John	       Seo	       John Seo 		  2700			   0		2700
   140 Joshua	       Patel	       Joshua Patel		  2500			   0		2500
   141 Trenna	       Rajs	       Trenna Rajs		  3500			   0		3500
   142 Curtis	       Davies	       Curtis Davies		  3100			   0		3100
   143 Randall	       Matos	       Randall Matos		  2600			   0		2600
   144 Peter	       Vargas	       Peter Vargas		  2500			   0		2500
   145 John	       Russell	       John Russell		 14000			  .4	     .4        19600
   146 Karen	       Partners        Karen Partners		 13500			  .3	     .3        17550
   147 Alberto	       Errazuriz       Alberto Errazuriz	 12000			  .3	     .3        15600
   148 Gerald	       Cambrault       Gerald Cambrault 	 11000			  .3	     .3        14300
   149 Eleni	       Zlotkey	       Eleni Zlotkey		 10500			  .2	     .2        12600
   150 Peter	       Tucker	       Peter Tucker		 10000			  .3	     .3        13000
   151 David	       Bernstein       David Bernstein		  9500			 .25	    .25        11875
   152 Peter	       Hall	       Peter Hall		  9000			 .25	    .25        11250
   153 Christopher     Olsen	       Christopher Olsen	  8000			  .2	     .2 9600
   154 Nanette	       Cambrault       Nanette Cambrault	  7500			  .2	     .2 9000
   155 Oliver	       Tuvault	       Oliver Tuvault		  7000			 .15	    .15 8050
   156 Janette	       King	       Janette King		 10000			 .35	    .35        13500
   157 Patrick	       Sully	       Patrick Sully		  9500			 .35	    .35        12825
   158 Allan	       McEwen	       Allan McEwen		  9000			 .35	    .35        12150
   159 Lindsey	       Smith	       Lindsey Smith		  8000			  .3	     .3        10400
   160 Louise	       Doran	       Louise Doran		  7500			  .3	     .3 9750
   161 Sarath	       Sewall	       Sarath Sewall		  7000			 .25	    .25 8750
   162 Clara	       Vishney	       Clara Vishney		 10500			 .25	    .25        13125
   163 Danielle        Greene	       Danielle Greene		  9500			 .15	    .15        10925
   164 Mattea	       Marvins	       Mattea Marvins		  7200			  .1	     .1 7920
   165 David	       Lee	       David Lee		  6800			  .1	     .1 7480
   166 Sundar	       Ande	       Sundar Ande		  6400			  .1	     .1 7040
   167 Amit	       Banda	       Amit Banda		  6200			  .1	     .1 6820
   168 Lisa	       Ozer	       Lisa Ozer		 11500			 .25	    .25        14375
   169 Harrison        Bloom	       Harrison Bloom		 10000			  .2	     .2        12000
   170 Tayler	       Fox	       Tayler Fox		  9600			  .2	     .2        11520
   171 William	       Smith	       William Smith		  7400			 .15	    .15 8510
   172 Elizabeth       Bates	       Elizabeth Bates		  7300			 .15	    .15 8395
   173 Sundita	       Kumar	       Sundita Kumar		  6100			  .1	     .1 6710
   174 Ellen	       Abel	       Ellen Abel		 11000			  .3	     .3        14300
   175 Alyssa	       Hutton	       Alyssa Hutton		  8800			 .25	    .25        11000
   176 Jonathon        Taylor	       Jonathon Taylor		  8600			  .2	     .2        10320
   177 Jack	       Livingston      Jack Livingston		  8400			  .2	     .2        10080
   178 Kimberely       Grant	       Kimberely Grant		  7000			 .15	    .15 8050
   179 Charles	       Johnson	       Charles Johnson		  6200			  .1	     .1 6820
   180 Winston	       Taylor	       Winston Taylor		  3200			   0		3200
   181 Jean	       Fleaur	       Jean Fleaur		  3100			   0		3100
   182 Martha	       Sullivan        Martha Sullivan		  2500			   0		2500
   183 Girard	       Geoni	       Girard Geoni		  2800			   0		2800
   184 Nandita	       Sarchand        Nandita Sarchand 	  4200			   0		4200
   185 Alexis	       Bull	       Alexis Bull		  4100			   0		4100
   186 Julia	       Dellinger       Julia Dellinger		  3400			   0		3400
   187 Anthony	       Cabrio	       Anthony Cabrio		  3000			   0		3000
   188 Kelly	       Chung	       Kelly Chung		  3800			   0		3800
   189 Jennifer        Dilly	       Jennifer Dilly		  3600			   0		3600
   190 Timothy	       Gates	       Timothy Gates		  2900			   0		2900
   191 Randall	       Perkins	       Randall Perkins		  2500			   0		2500
   192 Sarah	       Bell	       Sarah Bell		  4000			   0		4000
   193 Britney	       Everett	       Britney Everett		  3900			   0		3900
   194 Samuel	       McCain	       Samuel McCain		  3200			   0		3200
   195 Vance	       Jones	       Vance Jones		  2800			   0		2800
   196 Alana	       Walsh	       Alana Walsh		  3100			   0		3100
   197 Kevin	       Feeney	       Kevin Feeney		  3000			   0		3000
   198 Donald	       OConnell        Donald OConnell		  2600			   0		2600
   199 Douglas	       Grant	       Douglas Grant		  2600			   0		2600
   200 Jennifer        Whalen	       Jennifer Whalen		  4400			   0		4400
   201 Michael	       Hartstein       Michael Hartstein	 13000			   0		       13000
   202 Pat	       Fay	       Pat Fay			  6000			   0		6000
   203 Susan	       Mavris	       Susan Mavris		  6500			   0		6500
   204 Hermann	       Baer	       Hermann Baer		 10000			   0		       10000
   205 Shelley	       Higgins	       Shelley Higgins		 12008			   0		       12008
   206 William	       Gietz	       William Gietz		  8300			   0		8300

107 rows selected.

SQL> 

