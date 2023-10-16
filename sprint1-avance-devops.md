# Sprint1 - Avance - Devops

![CI/CD Init](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8fdcee28-2297-47e1-8d3c-47797135ea63)

![CI/CD Done](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e41aaac-d2f1-4e4a-ac33-c360ce43b22a)

## Principos DevOps en el proyecto

### Sprint backlog

Historias de la semana 1 del primer sprint en progreso, asignadas a cada integrante

![Sprint Backlog](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/7b4f1146-0ed3-4a25-905e-c5d6251e6372)

![Sprint Backlog](https://proyecto-final-miso-g18.atlassian.net/jira/software/projects/HU/boards/1/backlog)

### Integración Continua

Ejecución de pruebas unitarias para cada microservicio

![Dev-Pipeline Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4e92d889-4488-411a-b6c9-3a25d388cab2)

![CI/CD Dev-Pipeline](https://github.com/andergcp2/backend-proyecto-final/blob/develop/.github/workflows/ci_pipeline_dev.yml)

### Despliegue Continuo

Construcción de la imagen de cada microservicio y push al repositorio en Elastic Container Registry 

![Dev-Pipeline Image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/a04c0a11-39b3-44a8-aab2-362b1346d1be)

![ECR](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/37f90953-c274-405c-9cc7-3d0aac94f807)

Actualización del servicio asociado al microservicio en Elasctic Container para desplegar la imagen a partir del repositorio en Elastic Container Registry recién actualizado.

![Dev-Pipeline Deploy](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/883fdd40-f4bc-438b-adc2-e390a79a6662)

![ECS](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/c6132a8a-b64b-47bc-b7f1-b3b56fafb289)
