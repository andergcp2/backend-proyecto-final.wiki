# Sprint3 - Avance Semana 2- Devops

## Principos DevOps en el proyecto

### Infraestuctura como código

Se configuran los nuevos microservicios candidatos-tests, pruebas-cmd y pruebas-qry en terraform para crear los respectivos recursos de infraestructura de manera automatizada (repositories, tasks, memory-policy, cpu-policy, autoscaling, services, target-groups, rules, etc): 

![terraform](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/28a9b7af-f49a-4ea4-9b7f-73c8ed1a3852)

### Integración Continua - Backend

- Ejecución del pipeline CI/CD para cada microservicio. Se incluyen los nuevos servicios candidatos-tests, pruebas-cmd y pruebas-qry, además de los ajustes a los micros candidates-cmd y candidates-qry: 

<img width="809" alt="devops1" src="https://github.com/andergcp2/backend-proyecto-final/assets/98658496/6d9970b2-f234-45c0-882c-8c294990562d">

- Se actualiza el servicio ECS de cada micro en el cluster ECS (infraestructura previamente creada con terraform): 

![servicios-ECS](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cec1bbf4-075c-48ec-9729-156cdf32a091)

- Se habilita el servicio de logs CloudWatch para cada micro en el cluster ECS: 

![cloudwatch-logs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6a6c4b89-329f-434c-9623-b5020d14ae30)

Para facilitar el monitoreo de errores: 

![error-log](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bb6257dd-6622-4356-a8e4-563d628e9649)

y el monitoreo de eventos:

![pruebas-cmd-logs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9950ed4b-32d8-4ad3-bf31-bdba37246be5)


### Integración y Despliegue Continuo - Frontend

- Se configura una aplicación para NextJs con SSR en Amplify de AWS, el cual es un servicio que administra la integración y despliegue continuo de aplicaciones.

* Configuración del CI/Cd en Amplify

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/bebcb319-1ad3-4952-b4d7-2796b60b310c)


* Proceso de CI/CD corriendo luego de un commit a la rama develop del repo de Github 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/c067cf6b-2e4b-4e22-a73e-5edfdc697b29)

* Configuración para integración continua:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/499cf8b2-4bda-4645-804c-d4b4c7be3237)


* Monitoreo como práctica de DevOps

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/950cfc2f-6d20-447a-b323-cb419218b056)

### Sprint Backlog y asignación por integrante

Historias en progreso para la semana 2 del tercer sprint, asignadas a cada integrante:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/e7bb53cb-a5a6-4472-a1ba-b49294def2ad)

Tanto a nivel de HU como de las respectivas tareas de la misma (implementación del backend, frontend, pruebas unitarias, pruebas end-to-end, configuración de la infraestructura y del pipeline CI/CD):

- HU-29 Búsqueda de candidatos dados unos criterios
![S3-W1-HU-29](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/28eeb078-f2ae-4855-8f8d-452e185ae8ff)

- HU-93 Cargue de Banco de preguntas
![S3-W1-HU-93](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/e0146bc3-06fe-429e-b920-8d0a57f05851)

- HU-94 Asignación de pruebas a candidato
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/c3811b7f-d06e-4920-80ac-9c4b23a12027)

- HU-88 Listar pruebas técnicas para presentar
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/73120e9f-bc97-482a-a48c-9539aeb2868d)

- HU-13 Registro de resultado de prueba técnica
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/f0c8d4be-568d-45ef-8772-7d380eb9fa66)

- HU-27 Consulta de resultado de entrevistas
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/bc6e5de0-627e-423f-ac3a-8b92ab7f53cf)


### Commits / PullRequests

- Backend Commits
![backend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/3460b154-e7a9-48e2-93c7-bdec5ac271c1)

- Backend PRs
![backend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/67603c6d-6e2a-42aa-a147-299fd8dfe15f)

- Frontend Commits
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/d6b39722-8079-4ab8-b150-5987b8d54b6e)

- Frontend PRs
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/e247b7d6-ad6e-43de-a0c1-027533875603)

### Ejecución plan de pruebas

Para esta primera semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias, con un coverage superior al 90%, sobre los micros pruebas-cmd y pruebas-qry, encargados del cargue de un archivo con el banco de preguntas de una prueba: 

- Candidatos-tests
![candidatos-tests-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/aa7b8c06-992d-432a-9d1c-050e10c1066c)

- Pruebas-cmd
![pruebas-cmd-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8081f762-77b8-463f-824b-c96ce6d86a11)

- Pruebas-qry
![pruebas-qry-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4c9593c7-01ae-46b2-8b2f-2c1336ed9a04)

- Candidatos-cmd
![candidatos-cmd-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d87fcd20-0acc-4f45-9bbd-0fdad56b8124)

- Candidatos-qry
![candidatos-qry-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c1926acb-9d8d-4891-97b9-4f4f7ff3e3d0)

Adicionalmente se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas durante la primera semana del tercer sprint.

- Búsqueda de candidatos dados unos criterios
![e2e-search-candidates](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/5bb6ca12-b041-4019-9116-fa40f7bcf1e4)

- Cargue de Banco de preguntas
![e2e-questions-bank](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d6018696-c419-43ef-a951-365faae44e7e)
