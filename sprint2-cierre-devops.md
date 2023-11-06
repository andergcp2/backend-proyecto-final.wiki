# Sprint2 - Cierre - Devops

## Principos DevOps en el proyecto

### Automatización - Infraestructura as code

En el proceso de mejora continua del proyecto, se logra implementar en AWS los componentes de infraestructura genéricos para el proyecto (vpc, private subnets, public subnets, roles, security groups, application load balancer, elastic container cluster) y los componentes de infraestructura relacionados a cada uno de los microservicios (repositories, task definitions, services, cloud watch logs, cpu profile, memory profile, target groups, rules, etc) utilizando la herramienta de infraestructura como código Terraform.

https://github.com/andergcp2/backend-proyecto-final/tree/main/aws-tf
![terraform](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8c39cdba-a57a-48af-b713-fa7ff59c431a)

Se implementan módulos de cada componente de infraestructura para ser llamados desde el script principal: 
![terraform-main](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/05f2c249-7b77-4f09-b61a-7e5d25f97361)

Terraform se encarga de aprovisionar y administrar la infraestructura definida en los scripts para la nube que se requiera, AWS para el caso de nuestro proyecto, a partir del archivo de variables donde se definen los microservicios y sus características técnicas: 

![tfvars](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/bc83f53d-e468-4c98-bb1f-e3c866b556e1)

- repositorios ECR 
![aws-ecr](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6b0c9a16-c9b6-45a4-90ea-cd227204300b)

- definición de tareas
![aws-tasks](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/cfde90b6-eb0b-475a-8404-8709ae82d657)

- servicios ECS
![aws-services](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/7f6d0438-a742-4994-985f-a4d3340083ea)

### Commits / Pull Requests

![network-graph](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/f7692340-aff3-4f81-83ee-bbab5de96049)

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

Se ejecutan pruebas unitarias, dentro del pipeline de integración y despliegue continuo, sobre los micros del backend (companies, projects, candidates, pruebas, preguntas), con un coverage superior al 80%: 

![pipeline-ci-cd](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/e760afeb-5a86-46f3-9ade-0cae2a5cc9c5)

| Service        |
|----------------|
| ![candidatos-cmd](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/b7a584f7-9556-4617-b023-23d6d7115387) |
| ![collaborators](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/da54e6de-374d-4fe4-a34e-85135a3ee2be)  |
| ![projects](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/07a0ec5c-ddd7-42b1-b349-8c7f146ddd1e)       |
| ![companies](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/68af75af-38ed-4448-9772-ad45bda80172)      |
| ![pruebas-qry](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c319cb2c-e332-4d4c-b963-5fe70573534b)    | 
| ![preguntas-qry](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/b7daf11e-c7c0-4af7-aebd-dfb87c7168b9)  |
| ![candidatos-qry](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8271c39e-bcf6-4bd7-8350-47fc80ed9943) | 

- Pruebas end-to-end

Se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las historias de usuario implementadas, utilizando Cypress e implementando los patrones Given-When-Then y Command para la facilidad de mantenimiento de los casos de prueba:

| Service        |
|----------------|
| ![login-e2e](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/58efbe37-0279-4b9b-9d01-27f79577349b)         |
| ![projects-e2e](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/b6c9f73f-0f36-407d-bdf6-ea61e360d699)      |
| ![candidates-e2e](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/0682d517-dd82-45a7-8727-0c594a468267)    | 
| ![companies-e2e-run](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96) |

- Patrón Command
![command-pattern](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9bbf8d70-a9ef-4eff-81f9-bd4687c2e21b)

- Patrón Given-When-Then
![given-when-then-pattern](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/e9a09e90-32a7-47a7-9b29-fc1455682a35)
