

`create database vorlesungsplaner;
`
***
`create table Dozenten (doz_id int not null AUTO_INCREMENT, doz_vorname varchar(30) not null, doz_nachname varchar(30) not null, doz_mail varchar(100), doz_tel varchar(20), doz_mobil varchar(20), primary key (doz_id));
`
***
`create table vorlesungen ( vor_id int not null AUTO_INCREMENT, vor_name varchar(50), primary key (vor_id));
`
***
`create table kurs (kur_id int not null auto_increment, kur_bezeichnung varchar(15), primary key (kur_id));
`
***
`create table semester (sem_id int not null auto_increment, sem_bez int, primary key(sem_id));
`
***
`create table termine ( ter_id int not null auto_increment, ter_datum date, ter_von_uhrzeit time, ter_bis_uhrzeit time,  raum_nr int, verfügbar bool, primary key(ter_id) )
`
***
`
create table user (user_id int not null auto_increment, user_password varchar(50), user_role boolean, primary key(user_id));
`
***
Datenbank Architektur: [Bild](https://imgur.com/G03Y5QE)