# Sprint1 - Avance - Devops

- Dev-Pipeline CI/CD inicio: 

![CI/CD Init](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8fdcee28-2297-47e1-8d3c-47797135ea63)

- Dev-Pipeline CI/CD listo:

![CI/CD Done](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e41aaac-d2f1-4e4a-ac33-c360ce43b22a)

## Principos DevOps en el proyecto

### Sprint backlog

Historias de la semana 1 del primer sprint en progreso, asignadas a cada integrante

![Sprint Backlog](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/7b4f1146-0ed3-4a25-905e-c5d6251e6372)
https://proyecto-final-miso-g18.atlassian.net/jira/software/projects/HU/boards/1/backlog

### Integración Continua

- Ejecución de pruebas unitarias para cada microservicio

![Dev-Pipeline Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4e92d889-4488-411a-b6c9-3a25d388cab2)
https://github.com/andergcp2/backend-proyecto-final/blob/develop/.github/workflows/ci_pipeline_dev.yml

### Despliegue Continuo

- Construcción de la imagen de cada microservicio y push al repositorio en Elastic Container Registry 

![Dev-Pipeline Image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a04c0a11-39b3-44a8-aab2-362b1346d1be)

- Repositorios ECR
![ECR Repositories](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/eca61a12-fe18-489b-8fb0-0c98e3e4f73a)

- Repositorio del microservicio
![ECR](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/37f90953-c274-405c-9cc7-3d0aac94f807)

- Actualización del servicio asociado al microservicio en Elasctic Container para desplegar la imagen a partir del repositorio en Elastic Container Registry recién actualizado.

![Dev-Pipeline Deploy](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/883fdd40-f4bc-438b-adc2-e390a79a6662)

- Cluster ECS - ambiente desarrollo:
![Cluster-Services](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8f9fd39a-f205-47fd-8d3c-acdae272ad70)

- Servicio microservicio
![ECS service](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/9ce4d2dc-2f0d-4e8b-8e81-667de2dc9dab)
