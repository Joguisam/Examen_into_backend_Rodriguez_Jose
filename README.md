# Examen final introduccion a backend y base de datos 

A continuacion se presenta el examen final de introduccion al backend

## Parte 1: Normalizacion

### Primera forma normal

![alt text](<img/Captura desde 2026-04-22 12-20-50.png>)

Decidi no hacer ningun cambio en la tabla ya que esta con los datos ya ingresados 

### Segunda forma normal

![alt text](img/clientes.png)

En esta tabla coloque los datos que involucran a mi ID cliente como llave primaria

![alt text](img/Libros.png)

Datos atomicos de libros como llave primaria ID libro

![alt text](img/factura.png)

Datos atomicos de Factura como llave primaria ID Factura

![alt text](<img/metodos de pago.png>)

Datos Atomicos de metodos de pago como ID la llave primaria 

### Tercera forma normal

![alt text](img/pedidos.png)

Atomicidad de datos en pedidos con llave primaria ID_pedido y llaves foraneas ID_cliente ID_Libro ID_Factura monto y stock

## Parte 2 Diagrama Conceptual de Entidad-Relación

![alt text](<img/diagrama er.png>)

A continuacion se describen entidades relaciones

Cliente:

- Id cliente PK
- Telefono
- Correo
- Direccion
- monto

Libros:

-   Id Libros PK
- Stock
- Categoria
- editorial 
- precio
- autor
- titulo
- isbn
- fecha de publicacion

Metodos de pago:
- ID_metodos PK
- pago

Factura:
- Id Factura PK
- ID_Pago FK
- Id_cliente FK

Relaciones entre ellos:

Cliente puede tener una factura
- cliente 1:1 factura

Un cliente puede tener muchos libros
- cliente 1:N libros


Muchos clientes pueden tener muchos metodos de pago 
- clientes N:M Metodos de pago

### Parte 3: Diagrama ER ULM

![alt text](<img/DIagrama UML.png>)

El diagrama UML ER con la identificacion de cada una de las llaves foraneas