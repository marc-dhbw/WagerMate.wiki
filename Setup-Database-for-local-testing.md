# DockerDesktop:
Download the official Postgres Image  
Start this image and open the optional settings dropdown menu  
Settings:  
* Container name: "Chose a name you like"  
* Host port: 5432  
Enviroment variables:  
* POSTGRES_USER : "Username"  
* POSTGRES_PASSWORD : "Password"  
* POSTGRES_DB : "Database"  
(When you change the values, you have to change it everywhere else they are used)  


# PGAdmin  
With PGAdmin you can see the database and what it consists of.  
Add a new connection:  
* Name : "Chose a name you like"  
Switch the Tab to Connection:  
* Host name/address : "localhost"  
* Port : "5432"  
* Maintenance database : "Database"  
* Username : "Username"  
* Password : "Password"  
Then you can click save.  
After that you can go and open the dropdown menus until you reach "Schemas", which you can rightclick and and open a Query Tool.  
There you paste and run these Command to create the corresponding tables (You can also, if you have put something into the database query for it with "SELECT * FROM tablename":  
```CREATE TABLE "user"
(
    "id"       serial PRIMARY KEY,
    "name"     varchar,
    "email"    varchar,
    "password" varchar
);

CREATE TABLE "userbet"
(
    "id"      serial PRIMARY KEY,
    "user_id" int,
    "bet_id"  int,
    "amount"  double precision,
    "case_id" int
);

CREATE TABLE "winner"
(
    "id"         serial PRIMARY KEY,
    "bet_id"     int,
    "userbet_id" int
);

CREATE TABLE "bet"
(
    "id"              serial PRIMARY KEY,
    "title"           varchar,
    "description"     varchar,
    "invitation_code" varchar,
    "access"          int,
    "state"           int,
    "created"         date,
    "expiration"      date
);

CREATE TABLE "case"
(
    "id"       serial PRIMARY KEY,
    "bet_id"   integer,
    "casetype" varchar
);

ALTER TABLE "userbet"
    ADD FOREIGN KEY ("bet_id") REFERENCES "bet" ("id");

ALTER TABLE "userbet"
    ADD FOREIGN KEY ("user_id") REFERENCES "user" ("id");

ALTER TABLE "userbet"
    ADD FOREIGN KEY ("case_id") REFERENCES "case" ("id");

ALTER TABLE "winner"
    ADD FOREIGN KEY ("bet_id") REFERENCES "bet" ("id");

ALTER TABLE "winner"
    ADD FOREIGN KEY ("userbet_id") REFERENCES "userbet" ("id");

ALTER TABLE "case"
    ADD FOREIGN KEY ("bet_id") REFERENCES "bet" ("id");
```

(The code in the dbinit.sql script: https://github.com/marc-dhbw/WagerMate/blob/main/WagerMate/dbinit.sql)  

# C#
Now you can open the Solution and go into the Wagermate Project folder, where you create a new textfile, named ".env"  
In this file you paste this command:  
`CON_STR=Host=localhost;Port=5432;Database=Database;UserId=Username;Password=Password`  

Now you are abeled to run the Solution(http) and work locally on it.  
