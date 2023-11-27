# Sprint3 - Cierre - Devops

## Principos DevOps en el proyecto

### Commits / Pull Requests

- Backend Commits 

https://github.com/andergcp2/backend-proyecto-final/commits/main

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/0dea9d34-e392-49a2-b747-d3fb17ec7fe6)

- Backend PRs

https://github.com/andergcp2/backend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/25d7f1a1-5380-4c22-b098-628cf8356ab1)

- Frontend Commits 

https://github.com/andergcp2/frontend-proyecto-final/commits/main

<img width="1430" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/ea32b8e0-ebaa-45a6-8989-428d78fc4b8d">


- Frontend PRs

https://github.com/andergcp2/frontend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed

<img width="1430" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/4d3dc1a4-0bab-4135-b480-9d6444aec3ba">

### Ejecución plan de pruebas

- Pruebas unitarias

Se ejecutan pruebas unitarias, dentro del pipeline de integración y despliegue continuo, sobre los micros interviews y projects, con un coverage superior al 80%: 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cd7be0be-9d55-40cd-ad40-542181054b1f)

| Service        |
|----------------|
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4e76365c-732d-432f-b642-9585657aa7df) |
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/15f29746-ee65-41b1-b871-8d3550c518f1) |
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/442db096-bef6-4eb2-8aa3-2eed88d31496) |

- Pruebas end-to-end

Se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las historias de usuario implementadas, utilizando Cypress e implementando los patrones Given-When-Then y Command para la facilidad de mantenimiento de los casos de prueba:

| Service        |
|----------------|
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/5bb6ca12-b041-4019-9116-fa40f7bcf1e4) |
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d6018696-c419-43ef-a951-365faae44e7e) |

### Integración Continua - Backend

- Ejecución del pipeline CI/CD para cada microservicio. Se incluyen el nuevo micro interviews, además de los ajustes al micro projects para la implementación de la asociación de candidatos a proyectos y la evaluación de desempeño: 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cd7be0be-9d55-40cd-ad40-542181054b1f)

- Se actualiza el servicio ECS de cada micro en el cluster ECS (infraestructura previamente creada con terraform): 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/17ccfbb7-a339-4aab-80c6-389b0f46e2a6)

- Además de las reglas del listener del Application Load Balancer:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/3adc5c9f-07b6-43b9-bf83-8ae4cdf2e33d)

- Y los respectivos logs CloudWatch para facilitar el monitoreo de eventos:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6460dee4-3640-44e4-b2e3-cc4af54d0eb9)

### Automatización - Infraestructura as code

Se configura en terraform el nuevo micro interviews para crear los respectivos recursos de infraestructura de manera automatizada (repository, memory-policy, cpu-policy, autoscaling, cloudwatch-log, ecs-task, ecs-service, target-group, listener rule):

https://github.com/andergcp2/backend-proyecto-final/tree/main/aws-tf

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cf43db9a-73e0-43be-9d05-ce695a417ceb)

- Repositorio ECR 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/ea7c810c-9ed0-4cfa-a311-d59629ff842d)

- Servicio ECS

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/14ad52cd-2716-474f-8eab-39d507d4ae66)

- Tarea 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a00841c6-6f20-4d81-b736-e07ec82f286a)
