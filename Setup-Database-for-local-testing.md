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
```-- Create ENUM types first
CREATE TYPE access_enum AS ENUM ('public', 'private', 'restricted');
CREATE TYPE state_enum AS ENUM ('pending', 'active', 'closed');

-- Create the "users" table
CREATE TABLE "users" (
                         "id" serial PRIMARY KEY,
                         "name" varchar,
                         "email" varchar,
                         "password" varchar
);

-- Create the "wageritem" table
CREATE TABLE "wageritem" (
                             "id" serial PRIMARY KEY,
                             "money" bool,
                             "amount" double precision,
                             "item" varchar
);

-- Create the "wagers" table
CREATE TABLE "wagers" (
                          "id" serial PRIMARY KEY,
                          "wageritem_id" integer,
                          "description" varchar,
                          "cases" varchar[],
                          "access" access_enum,
                          "state" state_enum,
                          "created" date,
                          "expiration" date,
                          FOREIGN KEY ("wageritem_id") REFERENCES "wageritem" ("id")
);

-- Create the "userwagers" table
CREATE TABLE "userwagers" (
                              "id" serial PRIMARY KEY,
                              "user_id" int,
                              "wager_id" int,
                              FOREIGN KEY ("user_id") REFERENCES "users" ("id"),
                              FOREIGN KEY ("wager_id") REFERENCES "wagers" ("id")
);
```

(The code in the dbinit.sql script: https://github.com/marc-dhbw/WagerMate/blob/main/WagerMate/dbinit.sql)  

# C#
Now you can open the Solution and go into the Wagermate Project folder, where you create a new textfile, named ".env"  
In this file you paste this command:  
`CON_STR=Host=localhost;Port=5432;Database=Database;UserId=Username;Password=Password`  

Now you are abeled to run the Solution(http) and work locally on it.  
