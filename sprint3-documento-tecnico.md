# Documentación Técnica

A partir del diagrama de despliegue de los servicios de negocio y de infraestructura implementados en el proyecto, se procede con la revisión de los elementos de arquitetectura definidos en la visión.

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/99f1853d-29cf-4608-9d3f-b2d89bd620a8)

## ...

### Tácticas de arquitectura para favorecer la Facilidad de modificación

- Mantener una alta cohesión
- Mantener un bajo acoplamiento
- Reducir el tamaño de los módulos - Dividir módulos.

Para favorecer el atributo de facilidad de modificación, se diseñaron e implementaros componentes tipo microservicios, aplicando tácticas de componentes de de bajo tamaño, con única responsabilidad, bajo acoplamiento y alta cohesión, permitiendo que a futuro los cambios solicitados a futuro impacten solo los servicios requeridos, sin genear impacto en el resto de servicios del sistema. 


### Tácticas de arquitectura para favorecer la Disponibilidad

- Detectar fallas: healthcheck
- Enmascarar fallas: identificar y retirar componente defectuoso
- Recuperación de fallos: reinicio de componente

Para favorecer el atributo de disponibilidad se toma la decisión de implementar el estilo de arquitectura Microservicios y aprovechar las funcionalidades de Elastic Container Service para la detección de fallas, el retiro de componente(s) defectuoso(s) y su respectivo reinicio.


### Tácticas de arquitectura para favorecer la Escalabilidad

- Manejo de recursos compartidos - múltiples copias de computación
- Manejo de recursos compartidos - múltiples copias de datos

Para favorecer la escalabilidad, dentro de la táctica de manejo de recursos compartidos, se implementan múltiples copias de computación y múltiples copias de datos con el objetivo de crecer y decrecer horizontalmente de forma tal que permita atender la demanda de ls diferentes servicios.
