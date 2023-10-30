# Sprint2 - Avance - Devops

## Principos DevOps en el proyecto

### Integración Continua - Backend

Para mejorar el mantenimiento del pipeline, se implementa un workflow reutilizable que permite ejecutar la integración continua (pruebas unitarias) y el despliegue continuo (contruir la imagen del microservicio, desplegarla al repositorio ECR y actualizar el servicio ECS) dependiendo del microservicio con el que sea llamado el workflow: 

![reusable-workflow-1](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/ec88abc3-09ea-4c76-b274-060cc0355928)
![reusable-workflow-2](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/27542dde-a3c8-44f8-a668-52d8b0688b02)
![reusable-workflow-3](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/2313241e-e86a-4c8c-b44f-6ac425b9b573)

De esta manera se puede implementar un pipeline mas limpio y fácil de ajustar con cada micro, pasando los parámetros requeridos por el reusable workflow (nombre y ruta del microservicio):

![pipeline-dev](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/905ed8af-417b-45c0-a809-0d4abfa8c4f2)

- Ejecución del pipeline CI/CD para cada microservicio

![pipeline-micros](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/404e5410-51d5-4531-b553-0ddb69f1a220)

- Despliegue de cada micro en su respectivo servicio del cluster ECS

![services-ECS](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/25228151-36e1-4a83-87b8-a1fd7f1c66ea)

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
![S2-W1-HU-28](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/879167b9-82ef-4b7a-988f-15b6fc95fdb9)

- HU-10 Registro de usuarios ABC
![S2-W1-HU-10](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/f06e9f1b-e7b4-4f25-8aa6-54cd6553445d)

### Commits / PullRequests

- Backend Commits
![backend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c3d74473-58f6-40d7-b246-442ba9acea3c)

- Backend PRs
![backend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/191f75b4-ceca-4ef4-bc4e-f7d95cec2162)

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

- Candidatos-cmd
![candidatos-cmd-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e4f41dd-ab31-46a6-8204-7651496dc12d)

- Companies
![companies-unit-tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/63556ca9-eb7e-4c85-8651-0cb938410be8)

Se planea la ejecución de pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas durante la semana del cierre del segundo sprint, asi como también pruebas manuales funcionales.