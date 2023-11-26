# Sprint3 - Cierre - Devops

## Principos DevOps en el proyecto

### Integración Continua - Backend

- Ejecución del pipeline CI/CD para cada microservicio. Se incluyen el nuevo micro interviews, además de los ajustes al micro projects para la implementación de la asociación de candidatos a proyectos y la evaluación de desempeño: 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cd7be0be-9d55-40cd-ad40-542181054b1f)

- Se actualiza el servicio ECS de cada micro en el cluster ECS (infraestructura previamente creada con terraform): 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/17ccfbb7-a339-4aab-80c6-389b0f46e2a6)

- además de las reglas del listener del Application Load Balancer:

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/3adc5c9f-07b6-43b9-bf83-8ae4cdf2e33d)


### Automatización - Infraestructura as code

En el proceso de mejora continua del proyecto, se logra implementar en AWS los componentes de infraestructura genéricos para el proyecto (vpc, private subnets, public subnets, roles, security groups, application load balancer, elastic container cluster) y los componentes de infraestructura relacionados a cada uno de los microservicios (repositories, task definitions, services, cloud watch logs, cpu profile, memory profile, target groups, rules, etc) utilizando la herramienta de infraestructura como código Terraform.

https://github.com/andergcp2/backend-proyecto-final/tree/main/aws-tf
![terraform](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8c39cdba-a57a-48af-b713-fa7ff59c431a)

Se implementan módulos de cada componente de infraestructura para ser llamados desde el script principal: 
![terraform-main](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/05f2c249-7b77-4f09-b61a-7e5d25f97361)

Terraform se encarga de aprovisionar y administrar la infraestructura definida en los scripts para la nube que se requiera, AWS para el caso de nuestro proyecto, a partir del archivo de variables donde se definen los microservicios y sus características técnicas: 

![tfvars](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bc83f53d-e468-4c98-bb1f-e3c866b556e1)

- repositorios ECR 
...

- definición de tareas
...

- servicios ECS
...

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

Se ejecutan pruebas unitarias, dentro del pipeline de integración y despliegue continuo, sobre los micros del backend (..., ...), con un coverage superior al 80%: 

| Service        |
|----------------|
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9d7b1467-c553-4d27-a4ba-ab4a4edf2d68) |
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/52897b6d-b0e6-4aec-ac40-f8daa0b09f8f) |
| ![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/442db096-bef6-4eb2-8aa3-2eed88d31496) |

- Pruebas end-to-end

Se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las historias de usuario implementadas, utilizando Cypress e implementando los patrones Given-When-Then y Command para la facilidad de mantenimiento de los casos de prueba:

| Service        |
|----------------|
| ![companies-e2e-run](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96) |

- Patrón Command
![command-pattern](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9bbf8d70-a9ef-4eff-81f9-bd4687c2e21b)

- Patrón Given-When-Then
![given-when-then-pattern](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/e9a09e90-32a7-47a7-9b29-fc1455682a35)
