# Documentación Técnica

A partir del diagrama de despliegue de los servicios de negocio y de infraestructura implementados en el proyecto, se procede con la revisión de los elementos de arquitetectura definidos en la visión.

![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/22a01966-122d-42be-b759-b0f14985c44e)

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

Para múltiples copias de computación, se definen para su respectivo aprovisionamiento en AWS, dentro del archivo de variables terraform https://github.com/andergcp2/backend-proyecto-final/blob/main/aws-tf/terraform.tfvars, dos zonas de disponibilidad dentro de la región `us-east-1`

```
## Application configurations
account      = 101526122836
region       = "us-east-1"
profile      = "default"
app_name     = "abcjobs"
env          = "dev"
app_services = ["interviews", "pruebas-taker", "pruebas-qry", "pruebas-cmd", "candidatos-tests", "candidatos-qry", "candidatos-cmd", "collaborators", "companies", "projects"]

#VPC configurations
cidr               = "10.10.0.0/16"
availability_zones = ["us-east-1a", "us-east-1b"]
public_subnets     = ["10.10.50.0/24", "10.10.51.0/24"]
private_subnets    = ["10.10.0.0/24", "10.10.1.0/24"]
```

además de los parámetros de auto-scaling (capacidad mínima y máxima, además de la política de uso de memoria y cpu) : 

```
  "pruebas-taker" = {
    name             = "pruebas-taker"
    is_public        = true
    container_port   = 80
    host_port        = 80
    cpu              = 256
    memory           = 512
    desired_count    = 1
    alb_target_group = {
      port              = 80
      protocol          = "HTTP"
      path_pattern      = ["/tests-taker*"]
      health_check_path = "/tests-taker/ping"
      priority          = 1
    }
    auto_scaling = {
      max_capacity = 2
      min_capacity = 1
      cpu          = {
        target_value = 75
      }
      memory = {
        target_value = 75
      }
    }
  }
```
![image](https://github.com/andergcp2/backend-proyecto-final/assets/98719877/1c0fd04d-b6bf-4ea0-8318-ad427d575b26)



Patrón CQRS

Usando AWS AuroraDB para Queries y RDS para Commands. Busca optimizar la velocidad de las consultas y las operaciones de modificación, favoreciendo atributos relacionados al desempeño.

Nos permite implementar y optimizar de manera independiente las responsabilidades de comandos y queries, una parte del equipo se puede hacer cargo del modelo de escritura mientras otros se dedican a la interfaz de usuario y al modelo de lectura.
