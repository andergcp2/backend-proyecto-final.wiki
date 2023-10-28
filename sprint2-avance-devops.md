# Sprint2 - Avance - Devops

## Principos DevOps en el proyecto

### Integración Continua - Backend

Para mejorar el mantenimiento del pipeline, se implementa un workflow reutilizable que permite ejecutar la integración continua (pruebas unitarias) y el despliegue continuo (contruir la imagen del microservicio, desplegarla al repositorio ECR y actualizar el servicio ECS) dependiendo del microservicio con el que sea llamado el workflow: 

![reusable-workflow-1](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/ec88abc3-09ea-4c76-b274-060cc0355928)
![reusable-workflow-2](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/27542dde-a3c8-44f8-a668-52d8b0688b02)
![reusable-workflow-3](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/2313241e-e86a-4c8c-b44f-6ac425b9b573)

De esta manera se puede implementar un pipeline mas limpio y fácil de ajustar con cada micro, pasando los parámetros requeridos por el reusable workflow (nombre y ruta del microservicio):

![reusable-workflow-3](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c2564883-b7f3-413f-b69e-337914b5af4b)

- Ejecución del pipeline CI/CD para cada microservicio

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/b2b25dad-2893-4642-9968-ae2848a2ce09)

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

Historias en progreso para la semana 1 del sprint 2, asignadas a cada integrante, tanto a nivel de HU como de las respecitvas tareas de la misma (implementación del backend, frontend, pruebas unitarias, pruebas end-to-end, configuración de la infraestructura y del pipeline CI/CD):

![HU-S2-W1](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/917d20ba-971d-4903-96d4-c5a01eb1e0e8)


### Ejecución plan de pruebas

Para esta primera semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias sobre los micros del backend, con un coverage superior al 80%: 

![Comapnies Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e8a2f02-87b5-491c-8a45-a7d44849ddf8)

Adicionalmente se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas: 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96)

 
