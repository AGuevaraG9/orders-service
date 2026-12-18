# orders-service · API de pedidos

API REST para gestionar productos, clientes y pedidos, con Java 21 y Spring Boot 3.5.

Proyecto de **Abel Guevara** ([@AGuevaraG9](https://github.com/AGuevaraG9)), desarrollado a partir del curso *Java y Microservicios con Kafka* de [Intevex Academy](https://www.intevexacademy.com).

## Cómo ejecutar

Necesitas JDK 21 y Maven 3.9+.

```bash
mvn clean verify       # compila y corre las pruebas
mvn spring-boot:run    # http://localhost:8081
```

Ejemplo: crear un pedido.

```bash
curl -X POST http://localhost:8081/orders \
  -H "Content-Type: application/json" \
  -d '{ "customerId": "C-1", "items": [ { "sku": "KB-001", "quantity": 1 } ] }'
```

En `requests.http` hay más peticiones listas para lanzar desde IntelliJ.

## Endpoints

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/products` · `/products/{sku}` | Lista los productos o muestra uno |
| POST | `/products` | Crea un producto |
| PUT | `/products/{sku}` | Actualiza un producto |
| DELETE | `/products/{sku}` | Elimina un producto |
| GET | `/customers` · `/customers/{id}` | Lista los clientes o muestra uno |
| POST | `/orders` | Crea un pedido con el descuento del cliente |
| GET | `/orders/{id}` | Muestra un pedido |
| POST | `/orders/{id}/confirm` · `/orders/{id}/cancel` | Confirma o cancela un pedido |
| GET | `/actuator/health` | Estado del servicio |

Los errores de negocio y de validación se responden con `ProblemDetail` (RFC 9457): 400, 404 o 409.

## Estructura

- `domain`, `discount`, `payment`: reglas del negocio en Java puro.
- `application`: casos de uso e interfaces de los repositorios.
- `infrastructure`: controllers, DTOs, configuración y repositorios en memoria.

## Próximos pasos

Base de datos con PostgreSQL y eventos con Apache Kafka. Por ahora los datos viven en memoria y se pierden al reiniciar.
