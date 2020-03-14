

`create database vorlesungsplaner;
`
***
`create table Dozenten (
doz_id int not null AUTO_INCREMENT,
doz_vorname varchar(30) not null,
doz_nachname varchar(30) not null,
doz_mail varchar(100),
doz_tel int,
doz_mobil int,
primary key (doz_id)
)
`
***
`create table vorlesungen (
vor_id int not null AUTO_INCREMENT,
doz_id int,
vor_name varchar(50),
primary key (vor_id),
foreign key (doz_id) references dozenten (doz_id)
)
`
***
`create table kurs (
kur_id int not null auto_increment,
kur_bezeichnung varchar(15),
primary key (kur_id)
)
`
***
`create table semester (
sem_id int not null auto_increment,
kurs_id int,
primary key(sem_id),
foreign key(kurs_id) references kurs (kur_id)
)
`
***
`create table termine (
ter_id int not null auto_increment,
vor_id int,
ter_datum date,
ter_von_uhrzeit time,
ter_bis_uhrzeit time,
sem_id int,
raum_nr int,
verfügbar bool,
primary key(ter_id),
foreign key(vor_id) references vorlesungen (vor_id),
foreign key(sem_id) references semester (sem_id)
)
`


