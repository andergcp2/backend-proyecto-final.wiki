# Sprint2 - Cierre - Devops

## Principos DevOps en el proyecto

### Commits / Pull Requests

- Backend Commits 

https://github.com/andergcp2/backend-proyecto-final/commits/main
![backend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/4199899d-3afd-42da-8f55-b45061bbd1e7)

- Backend PRs

https://github.com/andergcp2/backend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed
![backend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/2329f17c-b572-4ea0-9aaf-223ef283c9bc)

- Frontend Commits 

https://github.com/andergcp2/frontend-proyecto-final/commits/main
![frontend-commits](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/48658cd5-25bb-4816-84e8-4c6ba2115505)

- Frontend PRs

https://github.com/andergcp2/frontend-proyecto-final/pulls?q=is%3Apr+is%3Aclosed
![frontend-prs](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/d3d21647-37b8-4f93-8a46-a01be4b1e301)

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

![companies-e2e-file](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/615223e8-8a95-44b3-9d18-4c85562e866c)
![companies-e2e-run](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96)

