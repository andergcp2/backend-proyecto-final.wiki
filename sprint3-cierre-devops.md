# Sprint3 - Cierre - Devops

## Principos DevOps en el proyecto

### Commits / Pull Requests

- Backend Commits 

https://github.com/andergcp2/backend-proyecto-final/commits/main
![backend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cb755114-e027-48bd-bdfa-132090ae411b)

- Backend PRs

https://github.com/andergcp2/backend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed
![backend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/47c568af-7fbf-43ad-b5e6-e7ecf2e31032)

- Frontend Commits 

https://github.com/andergcp2/frontend-proyecto-final/commits/main
![frontend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4fa7e85d-50af-413a-a970-f921a727ac6c)

<img width="1234" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/91cffdd7-2fd4-42b0-908e-a73c3bbf4520">

Rama Main

<img width="1234" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/9d12c9c4-30b2-4e15-bbdd-253412058f2c">

- Frontend PRs

https://github.com/andergcp2/frontend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed

<img width="1234" alt="image" src="https://github.com/andergcp2/backend-proyecto-final/assets/98893623/20e5bad4-37de-497e-b9c1-df7cb227baa9">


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
| ![companies-e2e-run](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96) |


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

Se configura en terraform el nuevo micro interviews para crear los respectivos recursos de infraestructura de manera automatizada (repository, memory-policy, cpu-policy, autoscaling, ecs-task, ecs-service, target-group, listener rule):

https://github.com/andergcp2/backend-proyecto-final/tree/main/aws-tf

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cf43db9a-73e0-43be-9d05-ce695a417ceb)

Terraform se encarga de aprovisionar y administrar la infraestructura definida en los scripts para la nube que se requiera, AWS para el caso de nuestro proyecto, a partir del archivo de variables donde se definen los microservicios y sus características técnicas: 

![tfvars](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bc83f53d-e468-4c98-bb1f-e3c866b556e1)

- Repositorio ECR 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/ea7c810c-9ed0-4cfa-a311-d59629ff842d)

- Servicio ECS

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/14ad52cd-2716-474f-8eab-39d507d4ae66)

