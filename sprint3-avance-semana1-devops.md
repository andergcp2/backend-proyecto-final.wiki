# Sprint3 - Avance Semana 1- Devops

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

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/5f0351a2-ad4b-4c00-b4cb-f01157f65c7c)

* Proceso de CI/CD corriendo luego de un commit a la rama develop del repo de Github 

![CI-CD-Amplify](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/35988a3e-6a09-49ec-a8c7-fbdae51e2ce7)

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/9ff4a5a2-f5c0-4447-9e71-2ec8d70a4a98)

* Configuración para integración continua:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/75f40c4f-8ae8-4c02-a414-1b4dcc3392e7)

* Monitoreo como práctica de DevOps

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/950cfc2f-6d20-447a-b323-cb419218b056)

### Sprint Backlog y asignación por integrante

Historias en progreso para la semana 1 del tercer sprint, asignadas a cada integrante:
![sprint3-historias](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/03d47326-6336-445f-bed5-e875b1e24ae9)

Tanto a nivel de HU como de las respectivas tareas de la misma (implementación del backend, frontend, pruebas unitarias, pruebas end-to-end, configuración de la infraestructura y del pipeline CI/CD):

- HU-29 Búsqueda de candidatos dados unos criterios
![S3-W1-HU-29](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/1803ddd1-73e4-45aa-a2ab-a7c077a8f8fc)

- HU-93 Cargue de Banco de preguntas
![S3-W1-HU-93](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/77378af1-33eb-44d1-a02d-aeb3c571ca3d)

- HU-94 Asignación de pruebas a candidato
![S3-W1-HU-94](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/1b9d1833-59f9-4f92-9abf-ec13a9401276)

- HU-13 Registro de resultado de prueba técnica
![S3-W1-HU-13](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d4a82809-34ad-4422-b0b2-46e1cd0d6ea4)


### Commits / PullRequests

- Backend Commits
<img width="955" alt="commits" src="https://github.com/andergcp2/backend-proyecto-final/assets/98658496/c9f3468a-2a95-4bd1-b078-c85ffa2d6d0e">

- Backend PRs
<img width="949" alt="pr " src="https://github.com/andergcp2/backend-proyecto-final/assets/98658496/d96bd754-f908-467f-9e41-ede0b6358a81">

- Frontend Commits
<img width="929" alt="cmfront" src="https://github.com/andergcp2/backend-proyecto-final/assets/98658496/021b42d1-928e-4db5-9055-23dd68a7a7ad">

- Frontend PRs
<img width="935" alt="prFront" src="https://github.com/andergcp2/backend-proyecto-final/assets/98658496/c4a2c83b-2669-4514-b26d-db1681e46a9d">



### Ejecución plan de pruebas

Para esta primera semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias, con un coverage superior al 90%, sobre los micros pruebas-cmd y pruebas-qry, encargados del cargue de un archivo con el banco de preguntas de una prueba: 

- Candidatos-tests
![candidatos-test-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/aa7b8c06-992d-432a-9d1c-050e10c1066c)

- Pruebas-cmd
![pruebas-cmd-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8081f762-77b8-463f-824b-c96ce6d86a11)

- Pruebas-qry
![pruebas-qry-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4c9593c7-01ae-46b2-8b2f-2c1336ed9a04)

- Projects
![projects-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/3bfe3335-1b5e-476b-96fb-928d21c3b268)

- Collaborators
![collaborators-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8b9a31ed-3f63-4a85-a05d-6554677994d4)

- Candidatos-cmd
![candidatos-cmd-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e4f41dd-ab31-46a6-8204-7651496dc12d)

- Companies
![companies-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/63556ca9-eb7e-4c85-8651-0cb938410be8)

Adicionalmente se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas durante la primera semana del tercer sprint.

- Búsqueda de candidatos dados unos criterios
![e2e-search-candidates](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/5bb6ca12-b041-4019-9116-fa40f7bcf1e4)

