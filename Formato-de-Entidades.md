#Formato de entidades y atributos

| Nombre | Descripción | Tipo de entidad |
| ------ | ----------- | --------------- |
| Mascota | Animal de compañía doméstica | Débil |
| Cliente | Persona que requiere el servicio de veterinaria para su mascota  | Fundamental |
| Empleado | Trabajador de la veterinaria | Fundamental |
| Cita | Momentos programados para la atención de una mascota | Fundamental |
| Raza | Representa las razas de las mascotas  | Débil |
| Especie | Categoría para clasificar las mascotas, tal que comparten características similares  | Secundaria |
| Producto veterinario | Productos diseñados específicamente para su uso en animales  | Débil | 
| Tipo producto | Producto que se el cliente puede comprar para su mascota  | Secundaria |

---

<br>

¡Por supuesto! A continuación, encontrarás las tablas en español para cada una de las entidades:

## Entidad: Mascota
| Nombre del atributo | Definición | Dominio | Clave primaria | Único |
| ------------------ | ---------- | ------- | -------------- | ----- |
| idClient           | Identificador del dueño de la mascota | Entero | X |   |
| Nombre             | Nombre de la mascota | Cadena de caracteres |   |   |
| Edad               | Edad de la mascota | Entero |   |   |
| Raza               | Raza de la mascota | Cadena de caracteres |   |   |
| Peso               | Peso de la mascota | Decimal |   |   |
| fechaRegistro      | Fecha en que se registró la mascota | Fecha |   |   |

## Entidad: Cliente
| Nombre del atributo | Definición | Dominio | Clave primaria | Único |
| ------------------ | ---------- | ------- | -------------- | ----- |
| IdCliente          | Identificador único del cliente | Entero | X | X |
| Nombre             | Primer nombre del cliente | Cadena de caracteres |   |   |
| Apellido           | Apellido del cliente | Cadena de caracteres |   |   |
| Dirección          | Dirección del cliente | Cadena de caracteres |   |   |
| Correo electrónico | Dirección de correo electrónico del cliente | Cadena de caracteres |   | X |
| Teléfono           | Número de teléfono del cliente | Cadena de caracteres |   | X |
| fechaRegistro      | Fecha en que se registró el cliente | Fecha |   |   |

## Entidad: Empleado
| Nombre del atributo | Definición | Dominio | Clave primaria | Único |
| ------------------ | ---------- | ------- | -------------- | ----- |
| IdEmpleado         | Identificador único del empleado | Entero | X | X |
| Nombre             | Primer nombre del empleado | Cadena de caracteres |   |   |
| Apellido           | Apellido del empleado | Cadena de caracteres |   |   |
| Fecha de contratación | Fecha en que se contrató al empleado | Fecha |   |   |
| Salario            | Salario del empleado | Decimal |   |   |
| Rol                | Rol del empleado en la empresa | Cadena de caracteres |   |   |

## Entidad: Cita
| Nombre del atributo | Definición | Dominio | Clave primaria | Único |
| ------------------ | ---------- | ------- | -------------- | ----- |
| IdCliente          | Identificador del cliente que hizo la cita | Entero | X |   |
| Fecha              | Fecha de la cita | Fecha | X |   |
| Hora               | Hora de la cita | Hora |   |   |
| IdMascota          | Identificador de la mascota con la cita | Entero | X |   |

## Entidad: ProductoVeterinario
| Nombre del atributo | Definición | Dominio | Clave primaria | Único |
| ------------------ | ---------- | ------- | -------------- | ----- |
| IdProducto         | Identificador único del producto | Entero | X | X |
| Nombre             | Nombre del producto | Cadena de caracteres |   |   |
| Precio             | Precio del producto | Decimal |   |   |
| Dosis              | Dosis del producto | Cadena de caracteres |   |   |


## Entidad: Tipo_producto
| Nombre del Atributo | Definición | Dominio | Clave Primaria | Único |
| -------------- | ---------- | ------ | ----------- | ------ |
| Nombre           | Nombre del tipo de producto | Cadena de caracteres | X | X |
| Tipo           | Tipo del producto | Cadena de caracteres |   |   |

## Entidad: Raza
| Nombre del Atributo | Definición | Dominio | Clave Primaria | Único |
| -------------- | ---------- | ------ | ----------- | ------ |
| Nombre           | Nombre de la raza | Cadena de caracteres | X |   |

## Entidad: Especie
| Nombre del Atributo | Definición | Dominio | Clave Primaria | Único |
| -------------- | ---------- | ------ | ----------- | ------ |
| Nombre           | Nombre de la especie | Cadena de caracteres | X | X |