# Documento de Especificación de Requisitos de Software
## Proyecto "Aymara"

### Versión 1.0
Fecha: 16/09/2023

### Equipo de Desarrollo
- JoaquinCamino12 - Camino Alonso Joaquin Nicolas - [joaquincamino09@gmail.com](mailto:joaquincamino09@gmail.com) [Backend] [Scrum Master]

- Figueroa Damián Nicolás - [conichan139@gmail.com](mailto:conichan139@gmail.com) [Backend]

- Camino Walter Daniel - [waltercamino@hotmail.com](mailto:waltercamino@hotmail.com) [Frontend]

- Cecilia Edith Cogot - [ceciliacogot@gmail.com](mailto:ceciliacogot@gmail.com) [Frontend]

- Nicolás Emanuel Martin - [nicolas.emanuel.martin@gmail.com](mailto:nicolas.emanuel.martin@gmail.com) [Backend]

- Andres Della Porta - [andresdellaporta@outlook.com](mailto:andresdellaporta@outlook.com) [Backend]

- Gabriel Ignacio Bonzon - [nachobonzon1@gmail.com](mailto:nachobonzon1@gmail.com) [Frontend]

- Antonella Acosta Gómez - [antonellacosta_93@hotmail.com](mailto:antonellacosta_93@hotmail.com) [Frontend]

- Sebastian Balestri - [balestri@gmail.com](mailto:balestri@gmail.com) [Frontend]

### Tabla de Contenido
1. **Introducción**
   1.1 Propósito
   1.2 Ambito del Sistema
   1.3 Definiciones, Acrónimos y Abreviaturas
   1.4 Referencias
   1.5 Visión General

2. **Descripción General**
   2.1 Perspectiva del Producto
   2.2 Funciones del Producto
   2.3 Características de los Usuarios
   2.4 Restricciones
   2.5 Suposiciones y Dependencias
   2.6 Requisitos Futuros

3. **Requisitos Específicos**
   3.1 Interfaces Externas
   3.2 Funcionales
      - 3.2.1 Registro de Usuarios
      - 3.2.2 Búsqueda y Visualización de Productos
      - 3.2.3 Agregar Productos al Carrito
      - 3.2.4 Proceso de Compra
   3.3 Requisitos de Rendimiento del Sitio
   3.4 Restricciones de Diseño
   3.5 Atributos del Sistema
   3.6 Otros Requisitos
    

**1. Introducción**
Este documento describe los requisitos iniciales para el desarrollo de la página web "Aymara", una tienda en línea que se especializa en la venta de productos naturales destinados al consumo. El objetivo de este primer sprint es establecer las funcionalidades básicas necesarias para el funcionamiento del sitio.

### 1.1 Propósito
El objetivo principal de este documento es proporcionar una descripción completa y detallada del proyecto, dirigida a inspección por parte de profesores del ISPC, advirtiendo que el presente proyecto se trata de una tienda en línea especializada en la venta de productos naturales destinados al consumo. Contamos con un diseño integrado por clases que conectan tanto al administrador como al usuario con la base de datos para distintas finalidades ya sea de quien acceda. Entonces, el proyecto tiene como finalidad ofrecer a clientes, mediante una web, una plataforma intuitiva y segura para adquirir una amplia variedad de productos naturales, como alimentos orgánicos, suplementos dietéticos, productos de cuidado personal y más; y al administrador la seguridad en la recolección de datos.

### 1.2 Ambito del Sistema.
El nombre del proyecto es "Aymara" y abarca todo el desarrollo de la página web de comercio electrónico, desde su diseño y programación hasta la implementación y puesta en marcha. Los usuarios podrán registrarse en la plataforma, explorar el catálogo de productos, realizar compras agregando productos al carrito y marcando productos como favoritos para futuras compras. El sistema también permitirá a los administradores gestionar el catálogo de productos y los pedidos de los clientes. No es una plataforma de intercambio de bienes, servicios y productos, y tampoco es una plataforma para la oferta de usuarios, ni subastas. La pagina web representará beneficios para su administrador en cuanto a la venta que realice y para el usuario el beneficio estará en la facilitación del producto con todas las comodidades que el comprar online conlleva. Se espera primordialmente lograr conectar en este primer sprint el backend con el frontend, enlazados conjuntamente con la base de datos, y llevarlos a su funcionalidad.

### 1.3 Definiciones, Acrónimos y Abreviaturas
()

### 1.4 Referencias
()

### 1.5 Visión General
()

**2. Descripción General**
### 2.1 Perspectiva del Producto
La página web "Aymara" será un sitio de comercio electrónico independiente que permitirá a los usuarios explorar y comprar una variedad de productos naturales, como alimentos orgánicos, suplementos dietéticos y productos de cuidado personal. El sistema está compuesto por varias clases que interactúan para ofrecer esta funcionalidad y, luego de la unión del barckend con el frontend, será independiente de cualquier otro proyecto.



### 2.2 Funciones del Producto
Las funciones clave del producto para este primer sprint incluirán un bosquejo de como los usuarios y administradores interactuarían con en el entorno para adquirir sus productos. A continuación, se presenta una descripción de las clases que forman parte del sistema:

**Clases del Sistema**
- *Clase Main:* Esta clase sirve como punto de entrada del programa y controla el flujo principal de la aplicación. Permite el ingreso con usuario y contraseña.
- *Clase Producto:* Representa los productos que se venden en la tienda, con atributos como nombre, descripción, precio, imagenes, stock y categoría.
- *Clase Categoría de Producto:* Define las categorías a las que pertenecen los productos, lo que ayuda en la organización y búsqueda de productos. Contiene atributos como id y nombre.
- *Clase Usuario:* ()
- *Clase Administrador:* ()
- *Clase Cliente:* Gestiona la información de los clientes registrados en el sitio, incluyendo datos como nombre, apellido, dirección de correo electrónico, dni, domicilio y contraseña.
- *Clase Pedido:* Administra los pedidos realizados por los clientes considerando su id, id_usuario y estado, incluyendo información de envío y detalles de los productos pedidos.
- *Clase Conexión:* Esta clase se encarga de la comunicación con la base de datos, permitiendo el almacenamiento y recuperación de datos. Para este primer sprint se enlazaría con datos del host, usuario y contraseña, dejando abierta la inclusión a futuro de productos, clientes y pedidos.

Estas clases forman parte de la estructura central del sistema y son esenciales para el funcionamiento de la página web "Aymara".



## 2.3 Características de los Usuarios
Para la utilidad del proyecto solo puede ser accedido ser personas capaces, mayores de edad, que posean domicilio y seleccionen un medio de pago, en el caso de ser usuario. Así, los usuarios de "Aymara" se dividen en dos categorías:
- *Clientes:* Los clientes son usuarios registrados que pueden comprar productos. Deben poseer un mínimo de conocimiento de entorno web. 
- *Administradores:* Los administradores pueden gestionar el catálogo de productos y los pedidos. Deben poseer conocimiento, control y manejo de herramientas informaticas.

## 2.4 Restricciones 
El sitio web "Aymara" deberá cumplir con las regulaciones locales de comercio electrónico y garantizar la seguridad de los datos de los usuarios.
Políticas de la empresa. Aymará_inc hace reserva de los derechos de propiedad intelectual.
Limitaciones del hardware. Ninguno.
Interfaces con otras aplicaciones. Requiere la instalacion previa de un explorador de internet: edge; chrome; firefox; brave; etc.
Lenguaje(s) de programacion. Python; HTML; CSS.
Protocolos de comunicación. ___
Requisitos de habilidad. ___
Dificultad de la aplicacion. Minima.
Consideraciones acerca de la seguridad. ___

## 2.5 Suposiciones y Dependencias
El producto final solo guarda relación de dependencia, para su acceso, con un programa de acceso a internet. No depende de ningun otro software ni con ningun sistema operativo ya que es un aplicativo que tendrá su alojamiento en un servidor, por lo que la modificación, instalación o eliminación de cualquier programa no tendrá efectos sobre el proyecto. Se salva el detalle que el unico requisito será poseer una dispositivo con un explorador con acceso a internet.

## 2.6 Requisitos Futuros
No se prevé el compromiso de requisitos futuros.

**3. Requisitos Específicos**
### 3.1 Interfaces Externas
1 . Dispositivo electronico (PC, notebook, smartphone)
2 . Conexión a internet

### 3.2 Funcionales
##### 3.2.1 Registro de Usuarios
- **RF1:** Los usuarios pueden registrarse proporcionando un nombre de usuario, dirección de correo electrónico y contraseña.
- **RF2:** El sistema debe verificar la unicidad de las direcciones de correo electrónico.

##### 3.2.2 Búsqueda y Visualización de Productos
- **RF3:** Los usuarios pueden buscar productos por categoría.
- **RF4:** Los usuarios pueden ver detalles de los productos, incluyendo imágenes y descripciones.

##### 3.2.3 Agregar Productos al Carrito
- **RF5:** Los usuarios pueden agregar productos al carrito de compras.
- **RF6:** Los usuarios pueden editar la cantidad de productos en el carrito.

##### 3.2.4 Proceso de Compra
- **RF7:** Los usuarios pueden realizar pedidos y proporcionar información de envío.
- **RF8:** Los usuarios pueden seleccionar un método de pago.
- **RF9:** Los usuarios reciben una confirmación de pedido por correo electrónico.
- **RNF10:** El sitio web debe guardar el registro de compra.

#### 3.3 Rendimiento del Sitio
- **RNF1:** El sitio web debe cargar páginas principales en menos de 3 segundos.
- **RNF2:** El sitio web debe ser escalable para manejar al menos 1000 usuarios simultáneos.
- **RNF3:** El sitio web debe soportar un número de 10 transacciones por segundo.
- **RNF4:** Los datos de los usuarios deben almacenarse de forma segura utilizando cifrado.
- **RNF5:** Se debe implementar una política de seguridad para proteger la información del cliente.

#### 3.4 Restricciones de Diseño
N/A

#### 3.5 Atributos del Sistema 
Estan habilitado al ingreso y navegacion en la pagina web a cualquier usuario aun sin estar registrado.
Se prevé un mecanismo identificatorio basado en el cotejo de datos como usuario, correo elecronico y contraseña, creando un "login".
Estan habilitados a realizar compras aquellos usuarios registrados en la base de datos con correo electronico y contraseña que tengan habilitado un medio de pago.
Estan habiliados para la modificacion y gestion de productos, tanto para agregar, eliminar o modificar, los administradores.
Estan habilitados al ingreso como administrador el usuario que posea nombre identificador "admin" y contraseña "123456".


#### 3.6 Otros Requisitos
N/A



