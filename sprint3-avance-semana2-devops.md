# Sprint3 - Avance Semana 2- Devops

## Principos DevOps en el proyecto

### Infraestuctura como código

Se configuran el nuevo microservicio pruebas-taker en terraform para crear los respectivos recursos de infraestructura de manera automatizada (repositories, tasks, memory-policy, cpu-policy, autoscaling, services, target-groups, rules, etc), además del cluster ElastiCache Redis: 

![terraform](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d0681cb7-fcf2-4de0-8a32-cb9d83ba8e72)

### Integración Continua - Backend

- Ejecución del pipeline CI/CD para cada microservicio. Se incluye el nuevo servicio pruebas-taker: 

![cicd](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c4aca897-4018-41cc-ae76-cfa3889f1741)

- Se actualiza el servicio ECS de cada micro en el cluster ECS (infraestructura previamente creada con terraform): 

![ecs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9f92427b-52d3-4ffb-9f16-98fd043c6393)

- Se habilita el servicio de logs CloudWatch para cada micro en el cluster ECS: 

![cloudwatch-logs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d91a8519-99ed-4976-be01-90c2b3c847b1)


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

- HU-94 Asignación de pruebas a candidato
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/c3811b7f-d06e-4920-80ac-9c4b23a12027)

- HU-88 Listar pruebas técnicas para presentar
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/73120e9f-bc97-482a-a48c-9539aeb2868d)

- HU-13 Registro de resultado de prueba técnica
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/f0c8d4be-568d-45ef-8772-7d380eb9fa66)

- HU-87 Presentar prueba técnica
<img width="1383" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/8079bfb2-d3a2-4996-8470-d615574f4a5f">


- HU-27 Consulta de resultado de entrevistas
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/bc6e5de0-627e-423f-ac3a-8b92ab7f53cf)


### Commits / PullRequests

- Backend Commits
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/24d0c23b-15b3-4734-8e8c-87f955c39cc1)

- Backend PRs
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/116f9d6d-9fce-4018-b092-ec72b88e9c2f)

- Frontend Commits
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/d6b39722-8079-4ab8-b150-5987b8d54b6e)

- Frontend PRs
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/e247b7d6-ad6e-43de-a0c1-027533875603)

### Ejecución plan de pruebas

Para la segunda semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias, con un coverage superior al 90%, sobre los micros pruebas-taker, pruebas-cmd y pruebas-qry, encargados del cargue de un archivo con el banco de preguntas de una prueba para su posterior presentación por parte de un canidato: 

- Pruebas-taker
![pruebas-taker-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8bf3db9d-eb77-421e-b94f-97fee07867f9)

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

Para la siguiente semana se planifica la ejecución de pruebas de carga que nos permitan validar los ASR's de escalabilidad y latencia planteados para el proyecto ABCJobs.
