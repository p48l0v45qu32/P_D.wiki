Script SQL
Un script SQL est un fichier ayant l'extension ".sql" et contenant une suite de requêtes SQL permettant d'effectuer différentes actions lorsqu'il est importé dans l'interface PhpMyAdmin du serveur web. Le fait de créer un script SQL de la base de données que vous souhaitez créer vous permet de pouvoir l'importer n'importe où sans devoir tout recréer manuellement.

`DROP TABLE IF EXISTS appuser;
DROP TABLE IF EXISTS GrpUser;
DROP TABLE IF EXISTS Ng_global;
DROP TABLE IF EXISTS ExtApp;
DROP TABLE IF EXISTS ExtAppRight;
DROP TABLE IF EXISTS AppRight;
DROP TABLE IF EXISTS link_appUser_grpUser;
DROP TABLE IF EXISTS link_grpUser_appRight;
DROP TABLE IF EXISTS link_ngGlobal_extApp_extAppRight;
DROP TABLE IF EXISTS consult;
DROP TABLE IF EXISTS erase;
DROP TABLE IF EXISTS modifier;
DROP TABLE IF EXISTS ajouter;
​
​​CREATE TABLE AppUser(
   id_appUser INT PRIMARY KEY auto_increment,
   lastname VARCHAR(100),
   firstname VARCHAR(100)
);
​
CREATE TABLE GrpUser(
   id_grpUser INT PRIMARY KEY auto_increment,
   name VARCHAR(50)
);
​
CREATE TABLE Ng_global(
   id_ngGlobal INT PRIMARY KEY auto_increment,
   login_status VARCHAR(75),
   lastname VARCHAR(100),
   firstname VARCHAR(100) NOT NULL,
   login VARCHAR(50),
   mail VARCHAR(200),
   phone VARCHAR(100),
   airbus_sigle VARCHAR(100),
   pc_asset_number VARCHAR(100),
   altran_pc_series_number VARCHAR(100),
   account_creation_date VARCHAR(100),
   localisation VARCHAR(100),
   airbus_order_giver VARCHAR(200),
   contract_workpackage_number VARCHAR(100),
   altran_manager VARCHAR(200),
   request_mail_sender VARCHAR(200),
   anexs_zone_state VARCHAR(100),
   anexs_limitations VARCHAR(100),
   start_date VARCHAR(100),
   mg_validation VARCHAR(100)
);
​
CREATE TABLE ExtApp(
   id_extApp INT PRIMARY KEY auto_increment,
   name VARCHAR(50)
);
​
CREATE TABLE ExtAppRight(
   id_extAppRight INT PRIMARY KEY auto_increment,
   name VARCHAR(50)
);
​
CREATE TABLE AppRight(
   id_appRight INT PRIMARY KEY auto_increment,
   name VARCHAR(50)
);
​
CREATE TABLE link_appUser_grpUser(
   id_appUser INT REFERENCES AppUser(id_appUser),
   id_grpUser INT REFERENCES GrpUser(id_grpUser),
   PRIMARY KEY(id_appUser, id_grpUser)
);
​
CREATE TABLE link_grpUser_appRight(
   id_grpUser INT REFERENCES GrpUser(id_grpUser),
   id_appRight INT REFERENCES AppRight(id_appRight),
   PRIMARY KEY(id_grpUser, id_appRight)
);
​
CREATE TABLE link_ngGlobal_extApp_extAppRight(
   id_ngGlobal INT REFERENCES Ng_global(id_ngGlobal),
   id_extApp INT REFERENCES ExtApp(id_extApp),
   id_extAppRight INT REFERENCES ExtAppRight(id_extAppRight),
   PRIMARY KEY(id_ngGlobal, id_extApp, id_extAppRight)
);
​
CREATE TABLE consult(
   id_appUser INT REFERENCES AppUser(id_appUser),
   id_ngGlobal INT REFERENCES Ng_global(id_ngGlobal),
   PRIMARY KEY(id_appUser, id_ngGlobal)
);
​
CREATE TABLE erase(
   id_appUser INT REFERENCES AppUser(id_appUser),
   id_ngGlobal INT REFERENCES Ng_global(id_ngGlobal),
   PRIMARY KEY(id_appUser, id_ngGlobal)
);
​
CREATE TABLE modifier(
   id_appUser INT REFERENCES AppUser(id_appUser),
   id_ngGlobal INT REFERENCES Ng_global(id_ngGlobal),
   PRIMARY KEY(id_appUser, id_ngGlobal)
);
​
CREATE TABLE ajouter(
   id_appUser INT REFERENCES AppUser(id_appUser),
   id_ngGlobal INT REFERENCES Ng_global(id_ngGlobal),
   PRIMARY KEY(id_appUser, id_ngGlobal)
);`