# Sprint1 - Cierre - Devops

## Principos DevOps en el proyecto

### Commits / Pull Requests

* Backend

https://github.com/andergcp2/backend-proyecto-final/commits/main

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a9b275e1-9c3f-48b8-803f-c448272275a8)

* Frontend

https://github.com/andergcp2/frontend-proyecto-final/commits/main

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c494de68-99a0-415d-9ea4-04ba2b3ddeae)


### Flujo de trabajo y estrategia de versionamiento

- todo1: add ramas hotfixes y releases
- todo2: add estrategia de versionamiento conversada con Laura

- Repositorios

| Nombre            | URL                                                  | Propósito                                     |
|------------------ |------------------------------------------------------|-----------------------------------------------|
| Frontend-Equipo18 | https://github.com/andergcp2/frontend-proyecto-final | Código del frontend de la aplicación ABC Jobs |
| Backend-Equipo18  | https://github.com/andergcp2/backend-proyecto-final  | Código del backend de la aplicación ABC Jobs  |

- Ramas
  
| Nombre    | Propósito   |
|-----------|-------------|
| Main      | Esta rama contiene el paquete de funcionalidades de la aplicación ABC Jobs       |
| Develop   | En esta rama se integran los cambios desarrollados en cada feature               |
| Feature/* | En estas ramas se implementan cada una de las nuevas funcionalidades de ABC Jobs |
| Hotfix    | En esta rama se corrigen los bugs detectados en la aplicación en productivo      |

- Flujo: GitFlow

![gitflow-workflow](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=1274)
![workflow](https://user-images.githubusercontent.com/98893623/187086351-7b0d70fc-5a2b-43b6-8f8d-f5860e43b20f.jpg)

- Acuerdos
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

| Acción   | Quién   | Cuándo   | Dónde   |
|----------|---------|----------|---------|
|Clonar los repositorios de Backend y Frontend en su máquina local   |Todos los desarrolladores  |Al empezar a trabajar en el proyecto  |Repositorios   |
|Crear Rama develop a partir de main   |Anderson Castiblanco |Crear la rama develop para el trabajo de desarrollo|Rama develop   |
|Crear un PR al mezclar cambios de develop a main   |Todos los desarrolladores  |Cuando los cambios estén aprobados en develop y se requiera hacer una entrega de valor al cliente   |Rama main   |
|Ejecutar los tests creados antes de mezclar de develop a main|Github Actions|Cuando se cree un PR para fusionar cambios de develop a main|Rama main   |
|Ejecutar los tests creados antes de mezclar de una rama feature a develop|Github Actions|Cuando se cree un PR para fusionar cambios de feature/* a develop|Rama develop |
|Mezclar cambios de ramas feature/* a rama develop   |Todos los desarrolladores  |Cuando se tenga listo y probado el código de una nueva funcionalidad o HU y se quiera fusionar los cambios a develop |Rama develop   |
|Crear ramas para trabajar en nuevas funcionalidades o HUs con el formato feature/<< nombre funcionalidad o HU >>   |Todos los desarrolladores  |Cuando se empiece a trabajar en una nueva funcionalidad o HU |Ramas feature/*   |

### Ejecución plan de pruebas

Durante el primer sprint ejecutan, dentro del pipeline CI/CD, pruebas unitarias sobre los micros del backend, con un coverage superior al 80%: 

![Companies Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e8a2f02-87b5-491c-8a45-a7d44849ddf8)

Adicionalmente se ejecutan pruebas de sistema E2E para verificar, desde el front, el correcto funcionamiento de las funcionalidades implementadas. 

Se utiliza la herramienta Cypress y se implementan el patrón Given-When-Then:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/615223e8-8a95-44b3-9d18-4c85562e866c)

Y el patrón Command:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/98b75d33-0534-4e5d-905c-709f91dfb9c9)



Finalmente se ejecutan pruebas funcionales manuales, positivas y negativas: 

...
