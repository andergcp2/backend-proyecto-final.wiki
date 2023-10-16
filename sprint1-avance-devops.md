# Sprint1 - Avance - Devops

## Principos DevOps en el proyecto

### Sprint backlog

Historias de la semana 1 del primer sprint en progreso, asignadas a cada integrante

![Sprint Backlog](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/7b4f1146-0ed3-4a25-905e-c5d6251e6372)
https://proyecto-final-miso-g18.atlassian.net/jira/software/projects/HU/boards/1/backlog

### Integración Continua - Backend

- Ejecución de pruebas unitarias para cada microservicio

![Dev-Pipeline Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4e92d889-4488-411a-b6c9-3a25d388cab2)
https://github.com/andergcp2/backend-proyecto-final/blob/develop/.github/workflows/ci_pipeline_dev.yml

- Dev-Pipeline init: 

![CI/CD Init](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8fdcee28-2297-47e1-8d3c-47797135ea63)

### Despliegue Continuo - Backend

- Construcción de la imagen de cada microservicio y push al repositorio en Elastic Container Registry 

![Dev-Pipeline Image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a04c0a11-39b3-44a8-aab2-362b1346d1be)

- Repositorios ECR
![ECR Repositories](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a4b91f06-f67c-4c4e-976f-a81bce75877f)

- Repositorio del microservicio
![ECR](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/baad413d-07d3-4837-ac33-c2b3671374ff)

- Actualización del servicio asociado al microservicio en Elastic Container para desplegar la imagen a partir del repositorio en ECR recién actualizado.

![Dev-Pipeline Deploy](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/883fdd40-f4bc-438b-adc2-e390a79a6662)

- Cluster ECS - ambiente desarrollo:
![Cluster-Services](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8f9fd39a-f205-47fd-8d3c-acdae272ad70)

- Servicio en el cluster ECS del microservicio
![ECS service](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9ce4d2dc-2f0d-4e8b-8e81-667de2dc9dab)

- Dev-Pipeline CI/CD OK:
![CI/CD Done](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e41aaac-d2f1-4e4a-ac33-c360ce43b22a)

### Integración y Despliegue Continuo - Frontend

- Se configura una aplicación para NextJs con SSR en Amplify de AWS, el cual es un servicio que administra la integración y despliegue continuo de aplicaciones.

* Configuración del CI/Cd en Amplify

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/5f0351a2-ad4b-4c00-b4cb-f01157f65c7c)


* Proceso de CI/CD corriendo luego de un commit a la rama develop del repo de Github 

![CI-CD-Amplify](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/35988a3e-6a09-49ec-a8c7-fbdae51e2ce7)

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/9ff4a5a2-f5c0-4447-9e71-2ec8d70a4a98)

* Configuración para integración continua:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/75f40c4f-8ae8-4c02-a414-1b4dcc3392e7)

* Monitoreo como práctica de DevOps

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/950cfc2f-6d20-447a-b323-cb419218b056)



### Flujo de trabajo y estrategia de versionamiento

- Repositorios

| Nombre            | URL                                                  | Propósito                                     |
|------------------ |------------------------------------------------------|-----------------------------------------------|
| Backend-Equipo18  | https://github.com/andergcp2/backend-proyecto-final  | Código del backend de la aplicación ABC Jobs  |
| Frontend-Equipo18 | https://github.com/andergcp2/frontend-proyecto-final | Código del frontend de la aplicación ABC Jobs |

- Ramas
  
| Nombre rama | Propósito   |
|-------------|-------------|
| Main        | Esta rama contiene el paquete de funcionalidades de la aplicación ABC Jobs |
| Develop     | En esta rama se integran los cambios desarrollados en cada feature         |
| Feature/*   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario |

- Flujo

GitFlow (Sin ramas release)

![Flujo de trabajo](https://user-images.githubusercontent.com/98893623/187086351-7b0d70fc-5a2b-43b6-8f8d-f5860e43b20f.jpg)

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

Para esta primera semana se ejecutan dentro del pipeline CI/CD pruebas unitarias sobre los micros del backend, con un coverage superior al 80%: 

![Comapnies Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e8a2f02-87b5-491c-8a45-a7d44849ddf8)

Para el cierre del sprint se plantea ejecutar pruebas de sistema E2E para verificar desde el frontend, el correcto funcionamiento de las funcionalidades implementadas.
