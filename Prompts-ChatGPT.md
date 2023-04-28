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

Hola, te voy a pasar una lista de entidades y relaciones, y con esto quiero que me devuelvas el código SQL correspondiente. 

Entidades:
 
* The entity “Client” has the following attributes: idClient, name, lastName, Address, email, telephone, registrationDate. Being idClient the primary key. 

* The entity “Pet” is a weak entity and has the following attributes: idClient, name, age, breed, weight, registrarionDate. Being idClient the foreign key to the entity Client, and being idClient and Name the compound primary key. 

* The entity “Employee” has the following attributes: idEmployee, name, lastName, hireDate, salary, role. Being IdEmployee the primary key. 

* The entity “Appointment” has the following attributes: dateAppointment, idAppointment, idClient(this attributes is a foreign key to pet’s table’s idClient.) and petName (this attributes is a foreign key to pet’s table’s name). Being idDate the primary key.

* The entity “VeterinaryProduct” has the following attributes: name, price, dose, idType, type. Being idType and type foreign keys to Product type. The primary key is the combination of name, idType, type.

* The entity “ProductType” is a secondary entity and has the following attributes: idType, Type. Being these two attributes the compound primary key.

* The entity “Breed” has the following attribute: idBreed, name. Being these two attributes the compound primary key.

* The entity “Species”  is a secondary entity and has the following attribute: idSpecie, name. Being these two attributes the compound primary key.

Relaciones:
* Cada mascota está asociada a un cliente, y cada cliente puede tener varias mascotas. Relación 1..N entre Cliente y Mascota, identificando el dueño de la mascota a través del Id cliente.

* A cada mascota se le pueden asociar varias citas, y cada cita puede tener una sola mascota. Además, cada cita es asignada a un empleado. Relación 1..N entre Mascota y Cita, y relación N..1 entre Cita y Empleado. Relación de grado 3

* Un empleado puede atender a varias mascotas, y las mascotas pueden ser atendidas por varios empleados. Relación N..N entre empleado y mascotas. La entidad asociativa debe llamarse “Attends”.

* En las citas se pueden recetar varios productos veterinarios, y productos veterinarios pueden ser recetados en varias citas. Relación N..N entre Cita y Producto Veterinario. La entidad asociativa debe llamarse “Describe”.

* A cada producto veterinario se le puede asociar a un tipo de producto, y un tipo de producto se puede componer de varios productos veterinarios. Relación N..1 entre Producto Veterinario y Tipo Producto.

* Cada mascota tiene una raza, y una raza puede tener varias mascotas. Relación de N..1 entre Mascota y Raza.

* A una raza se le puede asociar con una especie, y una especie puede tener una sola raza. Relación de N..1 entre Raza y Especie.

=================================================================================

=================================================================================

crear 50 inserts  en sql para la tabla Client, con sus atributos siendo , idClient que es un entero empezando en 1 y terminando en 50,  name un nombre de una perosna real, lastName siendo un apellido de una personas real, siendo Address una direccion de la ciudad Cali-Colombia aleatoria menor a 100 letras,siendo email con un dominio @gmail.com o @outlook.com o @hotmail.com, telephone siendo 10 dígitos aleatorios empezando con 3, registrationDate con el formato 'YYYY-MM-DD'  y fechas distintas

=================================================================================

=================================================================================

Crear un modelo entidad relación donde se consideren las entidades, sus atributos, y distintas relaciones entre entidades tales como, cliente, mascota, raza, especie, cita, producto entre otras.

=================================================================================

