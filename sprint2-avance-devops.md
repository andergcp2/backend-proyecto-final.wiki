# Sprint2 - Avance - Devops

## Principos DevOps en el proyecto

### Integración Continua - Backend

Para mejorar el mantenimiento del pipeline, se implementa un workflow reutilizable que permite ejecutar la integración continua (pruebas unitarias) y el despliegue continuo (contruir la imagen del microservicio, desplegarla al repositorio ECR y actualizar el servicio ECS) dependiendo del microservicio con el que sea llamado el workflow: 

![reusable-workflow-1](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/ec88abc3-09ea-4c76-b274-060cc0355928)
![reusable-workflow-2](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/27542dde-a3c8-44f8-a668-52d8b0688b02)
![reusable-workflow-3](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/2313241e-e86a-4c8c-b44f-6ac425b9b573)

De esta manera se puede implementar un pipeline mas limpio y fácil de ajustar con cada micro, pasando los parámetros requeridos por el reusable workflow (nombre y ruta del microservicio):

![reusable-workflow-4](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6f25fb00-ad8d-4c0d-821d-ff61eae5ea32)

- Ejecución del pipeline CI/CD para cada microservicio

![pipeline-micros](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bf618e11-29a7-4182-85a6-c56b33cbd675)

- Despliegue de cada micro en su respectivo servicio del cluster ECS

![services-ECS](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9e9c87be-e4dc-40de-b142-89676ca656d8)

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

Historias en progreso para la semana 1 del sprint 2, asignadas a cada integrante:
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/09c1c2df-2ff8-46dc-9129-7330f282a90c)

Tanto a nivel de HU como de las respectivas tareas de la misma (implementación del backend, frontend, pruebas unitarias, pruebas end-to-end, configuración de la infraestructura y del pipeline CI/CD):
- HU-77 Crear proyecto
![S2-W1-HU-77](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a9a5d6e9-89b7-4878-b205-b93bccb2198f)

- HU-28 Registro de candidatos
![S2-W1-HU-28](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bb9936bd-a388-447b-a8af-5785c98b2a8b)

- HU-10 Registro de usuarios ABC
![S2-W1-HU-10](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/f06e9f1b-e7b4-4f25-8aa6-54cd6553445d)

### Commits / PullRequests

- Backend Commits
![backend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/62d67a44-d031-4680-9c87-ac8cb80c91ae)

- Backend PRs
![backend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d0a23863-429b-43de-9712-8782866d4d18)

- Frontend Commits

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/c6696ac6-be12-449d-9648-7b3516488212)


- Frontend PRs

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98893623/1e500521-2789-40b8-9c82-7bab24ce130a)


### Ejecución plan de pruebas

Para esta primera semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias sobre los micros projects y collaborators, con un coverage superior al 80%: 

- Projects
![projects-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/3bfe3335-1b5e-476b-96fb-928d21c3b268)

- Collaborators
![collaborators-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8b9a31ed-3f63-4a85-a05d-6554677994d4)

- Companies
![companies-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/63556ca9-eb7e-4c85-8651-0cb938410be8)

Se planea la ejecución de pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas durante la semana del cierre del segundo sprint, asi como también pruebas manuales funcionales.