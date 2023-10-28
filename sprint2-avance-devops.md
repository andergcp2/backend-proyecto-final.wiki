# Sprint2 - Avance - Devops

## Principos DevOps en el proyecto

Historias de la semana 1 del segundo sprint en progreso, asignadas a cada integrante:

...

### Integración Continua - Backend

- Ejecución de pruebas unitarias para cada microservicio

- Dev-Pipeline init: 

![CI/CD Init](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/8fdcee28-2297-47e1-8d3c-47797135ea63)

- Dev-Pipeline CI/CD OK:
![CI/CD Done](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e41aaac-d2f1-4e4a-ac33-c360ce43b22a)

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


### Ejecución plan de pruebas

Para esta primera semana se ejecutan, dentro del pipeline CI/CD, pruebas unitarias sobre los micros del backend, con un coverage superior al 80%: 

![Comapnies Unit Tests](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/6e8a2f02-87b5-491c-8a45-a7d44849ddf8)

Adicionalmente se ejecutan pruebas de sistema E2E para verificar el correcto funcionamiento de las funcionalidades implementadas: 

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/08d4a099-b771-49f2-82e3-1e72fe943b96)

 
