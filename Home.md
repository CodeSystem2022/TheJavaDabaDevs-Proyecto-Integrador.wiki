Welcome to the TheJavaDabaDevs-Proyecto-Integrador wiki!


Bienvenido a Wiki de The JavaDabaDev´s!

Introducción

Esta wiki proporciona información detallada sobre el desarrollo de código.

El repositorio abarca el Proyecto Integrador que trabaja interdisciplinariamente en las asignaturas para la Tecnicatura de Programación de la UTN Regional Mendoza. El proyecto se trata de un programa para sacar turnos, que puede ser muy util de aplicar para cuando se requiere manejar o hacer turnos, utilizando registros de usuarios, alta y baja, etc. Todo esto en el lenguaje de Python con una conexión a la base de datos MySql, la cuál es una base de datos relacional que permite crear, gestionar y consultar base de datos relacionales.

Team

:heavy_check_mark: Ciro Valentin Martinez Gonzalez (https://github.com/pilochincho)

:heavy_check_mark: David Esteche (https://github.com/Davo-e)

:heavy_check_mark: Johana Martínez (https://github.com/JohanaMM)

:heavy_check_mark: Sofía Aguirre Zelay

:heavy_check_mark: Araceli Pintos (https://github.com/AraceliPintos)

:heavy_check_mark: Augusto Casado (https://github.com/Augustonc)

:heavy_check_mark: Gilda Carolina Mamani Condori (https://github.com/CMCNY)

:heavy_check_mark: Margarita Luisa Campos (https://github.com/vrunito2021)

:heavy_check_mark: Marcelo Alejandro Boujón (https://github.com/boujonmarcelo)




¿Qué funciones tiene el programa para registros de turnos?


1.Registro de usuarios
- Tiene una función que solicita al usuario un nombre, un email y un password.

- Verifica si el usuario existe y almacena esta información en la base.

- Si no existe sale el siguiente mensaje de error ('Ya existe un usuario con ese nombre o correo electrónico.').

- Existe una tabla para almacenar los usuarios.



Definición de la función registrar_socio:

Esta función se llama cuando se hace clic en el botón "Registrar Socio". Obtiene los datos ingresados por el usuario en los campos de entrada y se conecta a una base de datos MySQL. Luego, inserta los datos del socio en la tabla "socios". Si la operación tiene éxito, muestra un mensaje de éxito y borra los campos de entrada. Si ocurre un error, muestra un mensaje de error.

Definición de la función buscar_socio:

Esta función se llama cuando se hace clic en el botón "Buscar Socio". Obtiene el nombre ingresado por el usuario en el campo de búsqueda y se conecta a la base de datos MySQL. Busca socios con el nombre dado en la tabla "socios" y muestra los resultados en una ventana emergente. Si no se encuentran socios, muestra un mensaje que indica que no se encontraron socios. Si ocurre un error, muestra un mensaje de error.

Definición de la función eliminar_socio:

Esta función se llama cuando se hace clic en el botón "Eliminar Socio". Obtiene el nombre ingresado por el usuario en el campo de eliminación y se conecta a la base de datos MySQL. Elimina al socio con el nombre dado de la tabla "socios". Si la operación tiene éxito, muestra un mensaje de éxito y borra el campo de entrada. Si ocurre un error, muestra un mensaje de error.

Definición de la función mostrar_registros:

Esta función se llama cuando se hace clic en el botón "Mostrar Registros". Se conecta a la base de datos MySQL y recupera todos los registros de la tabla "socios". Luego, crea una nueva ventana para mostrar los registros en un widget de texto. Si ocurre un error, muestra un mensaje de error.


Creación de la ventana principal:

La ventana principal se crea utilizando la clase Tk del módulo Tkinter. Se establece el título de la ventana y la geometría.


Creación de etiquetas y campos de entrada para el registro de socios:

Se crean etiquetas y campos de entrada para el nombre del socio, apellido, DNI, dirección, correo electrónico y número de teléfono.


Creación del botón "Registrar Socio":

Se crea un botón con el texto "Registrar Socio" y el comando se establece en la función registrar_socio.


Creación de la etiqueta y el campo de entrada para buscar un socio:

Se crea una etiqueta y un campo de entrada para buscar socios por nombre.


Creación del botón "Buscar Socio":

Se crea un botón con el texto "Buscar Socio" y el comando se establece en la función buscar_socio.


Creación de la etiqueta y el campo de entrada para eliminar un socio:

Se crea una etiqueta y un campo de entrada para eliminar socios por nombre.


Creación del botón "Eliminar Socio":

Se crea un botón con el texto "Eliminar Socio" y el comando se establece en la función eliminar_socio.


Creación del botón "Mostrar Registros":

Se crea un botón con el texto "Mostrar Registros" y el comando se establece en la función mostrar_registros.


Ejecución del bucle de eventos principal:

Se llama al método mainloop en la ventana principal para iniciar el bucle de eventos y mantener la aplicación GUI en funcionamiento.


Se debe tener presente que, para continuar con la ejecución de este código, se requiere tener instaladas las bibliotecas tkinter y mysql-connector-python.
Estas bibliotecas proporcionan las funcionalidades necesarias para crear la interfaz gráfica y realizar operaciones con la base de datos MySQL, respectivamente.  Este código muestra una interfaz gráfica básica donde se pueden registrar, buscar y eliminar socios en una base de datos MySQL.  Utiliza la biblioteca Tkinter para crear la GUI y la biblioteca mysql-connector-python para interactuar con la base de datos MySQL.

Se debe tener en cuenta que este código debe incorporar una base de datos MySQL configurada y que se han establecido los parámetros correctos (como el host, usuario, contraseña y nombre de la base de datos) para conectarse a la base de datos en las secciones relevantes del código.  Hay que asegurarse de adaptar esos parámetros según la configuración de base de datos.

Este código solo proporciona una funcionalidad básica y puede requerir modificaciones y mejoras adicionales para adaptarse a las necesidades específicas.



