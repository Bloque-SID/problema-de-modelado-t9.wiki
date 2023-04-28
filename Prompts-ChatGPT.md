# Prompts de ChatGPT para el desarollo de la tarea

=================================================================================

### Prompt

Eres un experto en los diagramas de Chenn. Contexto: La veterinaria PATAS Y GARRAS ha empezado a tener un mayor flujo de pacientes por lo optaron por modernizar sus métodos de registro y almacenamiento de datos, del tradicional y tedioso almacenamiento con folders a una base de datos digitalizada. Ahora, te daré las entidades con sus atributos de la veterinaria PATAS Y GARRAS en inglés. 

* The entity “Pet” is a weak entity and has the following attributes: IdPet, Name, Age, Breed, Weight, registrarionDate.

* The entity “Client” has the following attributes: IdClient, Name, LastName, Address, Email, telephone, registrationDate.

* The entity “Employee” has the following attributes: IdEmployee, Name, LastName, HireDate, Salary, Rol.

* The entity “Appointment” has the following attributes: IdClient,Date, Hour, IdPet.

* The entity “VeterinaryProduct” has the following attributes: IdProduct, Name, Price, Dose.

* The entity “ProductType” is a secondary entity and has the following attributes: Name, Type.

* The entity “Breed” has the following attribute: Name. 

* The entity “Species”  is a secondary entity and has the following attribute: Name.

Con esa información, quiero que me digas todas las relaciones que existen para hacer un modelo conceptual usando la notación de Chen. 

=================================================================================


=================================================================================
### Prompt 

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


=================================================================================

=================================================================================

### Prompt

Ahora quiero que me reenvies el mismo código que me acabas de enviar pero con los alter table ya incluidos en las tablas y con todos los atributos empezando en letra minúscula.

=================================================================================

