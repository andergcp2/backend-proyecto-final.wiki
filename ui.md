# UI ABC
Vistas requeridas, tanto móvil como desktop:
* Landing page inicial
  * Incluye descripción de lo que hace ABC Jobs
  * En el navbar tiene 3 botones:
    * Registro candidatos
    * Registro Empresa
    * Iniciar sesión
* [Registro de empresas](https://proyecto-final-miso-g18.atlassian.net/browse/HU-12)
  * Vista de formulario
    * Campos requeridos: email, nombre empresa, contraseña. 
  * En el navbar tiene solo el logo de la empresa para ir landing
* [Registro de candidatos](https://proyecto-final-miso-g18.atlassian.net/browse/HU-28)
  * Vista de formulario
    * Campos: 
* [Registro ABC](https://proyecto-final-miso-g18.atlassian.net/browse/HU-10)
* [Login usuario](https://proyecto-final-miso-g18.atlassian.net/browse/HU-11)
  * Vista básico con usuario y contraseña
* [Creación de proyecto](https://proyecto-final-miso-g18.atlassian.net/browse/HU-31)
  * Formulario: 
* [Búsqueda de candidatos con criterios](https://proyecto-final-miso-g18.atlassian.net/browse/HU-29)
  * Lupa
* [Consulta de resultado de entrevistas](https://proyecto-final-miso-g18.atlassian.net/browse/HU-27)
  * Dentro de la vista del proyecto
* [Consulta entrevistas programadas](https://proyecto-final-miso-g18.atlassian.net/browse/HU-26)
* [Asignación de un candidato a un proyecto](https://proyecto-final-miso-g18.atlassian.net/browse/HU-32)
* [Evaluación de desempeño de un candidato](https://proyecto-final-miso-g18.atlassian.net/browse/HU-33)
* [Registro de prueba técnica](https://proyecto-final-miso-g18.atlassian.net/browse/HU-14)
* [Presentar prueba técnica](https://proyecto-final-miso-g18.atlassian.net/browse/HU-87)
* [Listar pruebas técnicas para presentar](https://proyecto-final-miso-g18.atlassian.net/browse/HU-88) (Esto es del candidato?)
* [Cargue de Banco de preguntas](https://proyecto-final-miso-g18.atlassian.net/browse/HU-92)
* [Asignación de pruebas a candidato](https://proyecto-final-miso-g18.atlassian.net/browse/HU-94) (Esto lo hace ABC?)
Vistas por usuarios
* Vistas para todos los usuarios
  * Landing page
  * Login
  * Navbar
* Vistas empresas
  * Registro
  * Dashboard inicial
    * Vista con botones para ir a las vistas:
* Ver proyectos
* Búsqueda candidatos
* Entrevistas programadas
* Asignación/selección de candidatos
  * Vista Proyectos
    * Creación de proyecto
* Botón en la vista de proyectos
* Formulario de creación de proyectos
    * Resultados de entrevistas
* Botón en la vista de proyectos para ir a resultados
* La entrevista tiene un puntaje (visto en estrellas) y un comentario.
* Listado de personas que presentaron entrevistas para el proyecto
* Filtros: Fechas, Rol, Tipo y Candidato
    * Sección Candidatos contratados
* Un listado de candidatos contratados con un botón al frente que diga calificar
* Al dar clic al botón calificar muestra un modal con estrellas y campo para dejar comentario
  * Vista Búsqueda de candidatos
    * Listado de candidatos según filtros aplicados
    * Panel para escoger y aplicar filtros
    * Modal para ver el detalle de un candidato
  * Vista entrevistas programadas
    * Listado de entrevistas con fecha y hora, nombre candidato, proyecto.
    * Es un maestro detalle que al desplegarlo muestra toda la info
  * Vista de asignación de candidatos
    * Listado de candidatos que participaron en el proceso con nombre, número de cédula y correo electrónico
    * Un check para escogerlos y finalmente guardarlos
* Vistas candidatos
  * Registro
  * Dashboard candidatos
    * Listado de pruebas a presentar 
    * El listado es un maestro detalle con un botón al frente que diga presentar
* Vistas ABC
  * Registro
  * Registro de nueva prueba técnica
  * Cargue de banco de preguntas
  * Asignar pruebas a candidato 
    * Listado de candidatos
    * Un botón asignar pruebas
    * Se despliega una modal con un dropdown para escoger las pruebas disponibles

## Prototipo de papel

Al definir las vistas se optó por crear un prototipo de papel que nos permitió aclarar dudas sobre las interacciones que debería tener el usuario con la aplicación. El proceso que se siguió fue el siguiente:
* Identificar las historias de usuario que se van a implementar en el MVP
* Enumerar las vistas a elaborar
* Definir el contenido de las vistas
* Realizar el cableado entre vistas
* Testear el prototipo con un posible usuario y evaluar las interacciones
* Anotar y corregir

![image](https://github.com/andergcp2/backend-proyecto-final/assets/99229818/9996a130-e38a-42e7-9a6f-3d9122039636)

Las conclusiones a las cuales llegó el equipo a partir del prototipo fueron:
* Falta incluir varias vistas para cargar información de pruebas y preguntas
* Se deben ajustar algunos flujos en la aplicación correspondientes a la asignación de pruebas

## Web
https://www.figma.com/file/DHBjUgakFdVozgwQ3k41lX/Untitled?type=design&node-id=0%3A1&mode=design&t=FVh6FjiqjE9U8By7-1
![image](https://github.com/andergcp2/backend-proyecto-final/assets/99229818/f9b362b5-65d9-45be-81bb-d8fa19439403)

## Mobile
https://www.figma.com/file/wvsMK3VsHfulwpWlnYEBZX/Mobile?type=design&node-id=54496%3A24452&mode=design&t=B3FFhxE4lYvRP3zg-1
![image](https://github.com/andergcp2/backend-proyecto-final/assets/99229818/28744210-bc86-4560-ae9a-558493438d90)






