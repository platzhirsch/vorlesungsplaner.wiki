## 1. Dozenten anlegen
``INSERT INTO vorlesungsplaner.dozenten (doz_vorname,doz_nachname,doz_mail,doz_tel,doz_mobil)
	VALUES ('Sophia','Durr','SophiaDurr@einrot.com',02624731251, 012345468);``

``INSERT INTO vorlesungsplaner.dozenten (doz_vorname,doz_nachname,doz_mail,doz_tel,doz_mobil)
	VALUES ('Daniela','Mehler','DanielaMehler@cuvox.de',0911314259,1234);``

`INSERT INTO vorlesungsplaner.dozenten (doz_vorname,doz_nachname,doz_mail,doz_tel,doz_mobil)
	VALUES ('Ralph','Decker','RalphDecker@cuvox.de',08207512435,1234569);`
## 2. Zuweisung von Dozent zu Kurs
`INSERT INTO vorlesungsplaner.vorlesungen (vor_name,dozenten_doz_id)
	VALUES ('Mathe',1);`

`INSERT INTO vorlesungsplaner.vorlesungen (vor_name,dozenten_doz_id)
	VALUES ('Französisch',2);`

`INSERT INTO vorlesungsplaner.vorlesungen (vor_name,dozenten_doz_id)
	VALUES ('Katalanisch',3);`

Sophia Durr hält nun die Vorlesung Mathe,
Daniela Mehler Französisch,
Ralph Decker Katalanisch.


## 3. Anlegen eines Kurses

## 4. Anlegen eines Vorstellungstermines
`INSERT INTO vorlesungsplaner.termine (ter_datum,ter_von_uhrzeit,ter_bis_uhrzeit,raum_nr,semester_sem_id,vorlesungen_vor_id)
	VALUES ('2020-02-01','14:30:00','20:00:00',210,2,1);
`

