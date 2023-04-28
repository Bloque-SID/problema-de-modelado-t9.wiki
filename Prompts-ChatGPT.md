# Prompts de ChatGPT para el desarollo de la tarea

===================================================================================
### Prompt 1

Hola te voy a pasar una lista de entidades con sus relaciones. Espero que me devuelvas el código SQL funcional correspondiente.

**Entidades:**
 
* The entity “Client” has the following attributes: IdClient, Name, LastName, Address, Email, telephone, registrationDate. Being IdClient the primary key. 

* The entity “Pet” is a weak entity and has the following attributes: idClient, Name, Age, Breed, Weight, registrarionDate. Being idClient the foreign key to the entity Client, and being idClient and Name the compound primary key. 

* The entity “Employee” has the following attributes: IdEmployee, Name, LastName, HireDate, Salary, Rol. Being IdEmployee the primary key. 

* The entity “Appointment” has the following attributes:IdDate, IdEmployee, Date, PetName, idClient (this attributes is a foreign key to pet’s table’s idClient.). Being idDate the primary key.

* The entity “VeterinaryProduct” has the following attributes: IdProduct, Name, Price, Dose. Being IdProduct the primary key.

* The entity “ProductType” is a secondary entity and has the following attributes: Name, Type. Being these two attributes the compound primary key.

* The entity “Breed” has the following attribute: Name. Being name the primary key. 

* The entity “Species”  is a secondary entity and has the following attribute: Name.

**Relaciones:**

* Each pet is associated with a customer, and each customer can have multiple pets. 1..N relationship between Customer and Pet, identifying the owner of the pet through the customer ID.

* Multiple appointments can be associated with each pet, and each appointment can have only one pet. Furthermore, each appointment is assigned to an employee. Relationship 1..N between Pet and Appointment, and relationship N..1 between Appointment and Employee. relationship of degree 3

* An employee can care for multiple pets, and pets can be cared for by multiple employees. N..N relationship between employee and pets. The associative entity must be called “Attends”.

* Multiple veterinary products may be prescribed at appointments, and veterinary products may be prescribed at multiple appointments. Relationship N..N between Appointment and Veterinary Product. The associative entity must be called “Describe”.

* Each veterinary product can be associated with a type of product, and a type of product can be made up of several veterinary products. Relationship N..1 between Veterinary Product and Product Type.

* Each pet has a breed, and a breed can have multiple pets. Relationship of N..1 between Pet and Breed.

* A race can be associated with a species, and a species can have only one race. Relationship of 1..1 between Race and Species.


===================================================================================
### Respuesta

-- create table Client
CREATE TABLE Client (
  IdClient INT PRIMARY KEY,
  Name VARCHAR(50),
  LastName VARCHAR(50),
  Address VARCHAR(100),
  Email VARCHAR(100),
  Telephone VARCHAR(20),
  RegistrationDate DATE
);

-- create table Pet
CREATE TABLE Pet (
  IdClient INT,
  Name VARCHAR(50),
  Age INT,
  Breed VARCHAR(50),
  Weight FLOAT,
  RegistrationDate DATE,
  PRIMARY KEY (IdClient, Name),
  FOREIGN KEY (IdClient) REFERENCES Client(IdClient)
);

-- create table Employee
CREATE TABLE Employee (
  IdEmployee INT PRIMARY KEY,
  Name VARCHAR(50),
  LastName VARCHAR(50),
  HireDate DATE,
  Salary FLOAT,
  Rol VARCHAR(50)
);

-- create table Appointment
CREATE TABLE Appointment (
  IdDate INT PRIMARY KEY,
  IdEmployee INT,
  Date DATE,
  PetName VARCHAR(50),
  IdClient INT,
  FOREIGN KEY (IdEmployee) REFERENCES Employee(IdEmployee),
  FOREIGN KEY (IdClient, PetName) REFERENCES Pet(IdClient, Name)
);

-- create table VeterinaryProduct
CREATE TABLE VeterinaryProduct (
  IdProduct INT PRIMARY KEY,
  Name VARCHAR(50),
  Price FLOAT,
  Dose VARCHAR(50)
);

-- create table ProductType
CREATE TABLE ProductType (
  Name VARCHAR(50),
  Type VARCHAR(50),
  PRIMARY KEY (Name, Type)
);

-- create table Breed
CREATE TABLE Breed (
  Name VARCHAR(50) PRIMARY KEY
);

-- create table Species
CREATE TABLE Species (
  Name VARCHAR(50) PRIMARY KEY
);

-- create table Attends (entity associative for N..N relationship between Employee and Pet)
CREATE TABLE Attends (
  IdEmployee INT,
  IdClient INT,
  PetName VARCHAR(50),
  PRIMARY KEY (IdEmployee, IdClient, PetName),
  FOREIGN KEY (IdEmployee) REFERENCES Employee(IdEmployee),
  FOREIGN KEY (IdClient, PetName) REFERENCES Pet(IdClient, Name)
);

-- create table Describes (entity associative for N..N relationship between Appointment and VeterinaryProduct)
CREATE TABLE Describes (
  IdDate INT,
  IdProduct INT,
  PRIMARY KEY (IdDate, IdProduct),
  FOREIGN KEY (IdDate) REFERENCES Appointment(IdDate),
  FOREIGN KEY (IdProduct) REFERENCES VeterinaryProduct(IdProduct)
);

-- add column BreedName to Pet table
ALTER TABLE Pet ADD BreedName VARCHAR(50);

-- create foreign key between Pet and Breed tables
ALTER TABLE Pet ADD FOREIGN KEY (BreedName) REFERENCES Breed(Name);

-- add column SpeciesName to Breed table
ALTER TABLE Breed ADD SpeciesName VARCHAR(50);

-- create foreign key between Breed and Species tables
ALTER TABLE Breed ADD FOREIGN KEY (SpeciesName) REFERENCES Species(Name);

<br>

===================================================================================

### Prompt 2

Ahora quiero que me reenvies el mismo código que me acabas de enviar pero con los alter table ya incluidos en las tablas y con todos los atributos empezando en letra minúscula.

===================================================================================

### Respuesta

-- Creación de la tabla "client"
CREATE TABLE client (
  idclient INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  lastname VARCHAR(50) NOT NULL,
  address VARCHAR(100) NOT NULL,
  email VARCHAR(100) NOT NULL,
  telephone VARCHAR(20) NOT NULL,
  registrationdate DATE NOT NULL,
  PRIMARY KEY (idclient)
);

-- Creación de la tabla "breed"
CREATE TABLE breed (
  name VARCHAR(50) NOT NULL,
  PRIMARY KEY (name)
);

-- Creación de la tabla "species"
CREATE TABLE species (
  name VARCHAR(50) NOT NULL,
  PRIMARY KEY (name)
);

-- Creación de la tabla "pet"
CREATE TABLE pet (
  idclient INT NOT NULL,
  name VARCHAR(50) NOT NULL,
  age INT NOT NULL,
  breed_name VARCHAR(50) NOT NULL,
  weight FLOAT NOT NULL,
  registrationdate DATE NOT NULL,
  PRIMARY KEY (idclient, name),
  FOREIGN KEY (idclient) REFERENCES client(idclient),
  FOREIGN KEY (breed_name) REFERENCES breed(name)
);

-- Creación de la tabla "producttype"
CREATE TABLE producttype (
  name VARCHAR(50) NOT NULL,
  type VARCHAR(50) NOT NULL,
  PRIMARY KEY (name, type)
);

-- Creación de la tabla "veterinaryproduct"
CREATE TABLE veterinaryproduct (
  idproduct INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  price FLOAT NOT NULL,
  dose VARCHAR(50) NOT NULL,
  producttype_name VARCHAR(50) NOT NULL,
  PRIMARY KEY (idproduct),
  FOREIGN KEY (producttype_name) REFERENCES producttype(name)
);

-- Creación de la tabla "employee"
CREATE TABLE employee (
  idemployee INT NOT NULL AUTO_INCREMENT,
  name VARCHAR(50) NOT NULL,
  lastname VARCHAR(50) NOT NULL,
  hiredate DATE NOT NULL,
  salary FLOAT NOT NULL,
  rol VARCHAR(50) NOT NULL,
  PRIMARY KEY (idemployee)
);

-- Creación de la tabla "attends"
CREATE TABLE attends (
  idemployee INT NOT NULL,
  idclient INT NOT NULL,
  pet_name VARCHAR(50) NOT NULL,
  PRIMARY KEY (idemployee, idclient, pet_name),
  FOREIGN KEY (idemployee) REFERENCES employee(idemployee),
  FOREIGN KEY (idclient, pet_name) REFERENCES pet(idclient, name)
);

-- Creación de la tabla "appointment"
CREATE TABLE appointment (
  iddate INT NOT NULL AUTO_INCREMENT,
  idemployee INT NOT NULL,
  date DATE NOT NULL,
  pet_name VARCHAR(50) NOT NULL,
  idclient INT NOT NULL,
  PRIMARY KEY (iddate),
  FOREIGN KEY (idemployee) REFERENCES employee(idemployee),
  FOREIGN KEY (idclient, pet_name) REFERENCES pet(idclient, name)
);

-- Creación de la tabla "describes"
CREATE TABLE describes (
  iddate INT NOT NULL,
  idproduct INT NOT NULL,
  PRIMARY KEY (iddate, idproduct),
  FOREIGN KEY (iddate) REFERENCES appointment(iddate),
  FOREIGN KEY (idproduct) REFERENCES veterinaryproduct(idproduct)
);

