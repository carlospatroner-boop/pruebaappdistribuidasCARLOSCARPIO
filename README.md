

## Cómo ejecutar

```bash
docker compose up --build -d
docker compose ps        # esperar a que todos los servicios estén "healthy"
```

Solo Nginx publica un puerto al host (`80`). Todos los endpoints se consumen a través
de `http://localhost/api/v1/...`. Los microservicios y las bases de datos solo son
alcanzables dentro de la red interna `mercadoquevedo-net`.

Para detener y limpiar (incluye volúmenes de datos):

```bash
docker compose down -v
```

## API — svc-catalogo (`/api/v1/productos`)

| Método | Ruta                     | Descripción                    | Éxito | Errores               |
|--------|--------------------------|---------------------------------|-------|------------------------|
| POST   | `/api/v1/productos`      | Crear producto                  | 201 + `Location` | 400, 409, 422 |
| GET    | `/api/v1/productos`      | Listar productos                | 200   | —                      |
| GET    | `/api/v1/productos/{id}` | Obtener un producto              | 200   | 404                    |
| PUT    | `/api/v1/productos/{id}` | Reemplazar producto (idempotente)| 200   | 404, 409, 422          |
| DELETE | `/api/v1/productos/{id}` | Eliminar producto (idempotente)  | 204   | 404                    |

### Ejemplos `curl`

```bash
# Alta exitosa -> 201 Created + Location
curl -i -X POST http://localhost/api/v1/productos \
  -H "Content-Type: application/json" \
  -d '{"sku":"SKU-001","nombre":"Cacao en grano 1kg","precio":5.50,"stock":100}'

# SKU duplicado -> 409 Conflict
curl -i -X POST http://localhost/api/v1/productos \
  -H "Content-Type: application/json" \
  -d '{"sku":"SKU-001","nombre":"Otro producto","precio":3.00,"stock":10}'

# JSON malformado -> 400 Bad Request
curl -i -X POST http://localhost/api/v1/productos \
  -H "Content-Type: application/json" \
  -d '{"sku": "SKU-002", "nombre": '

# Validación de dominio (precio faltante) -> 422 Unprocessable Entity
curl -i -X POST http://localhost/api/v1/productos \
  -H "Content-Type: application/json" \
  -d '{"sku":"SKU-003","nombre":"Producto sin precio","stock":5}'

# Consulta inexistente -> 404 Not Found
curl -i http://localhost/api/v1/productos/9999

# Eliminación -> 204 No Content (idempotente: repetirla también da 404, nunca error 500)
curl -i -X DELETE http://localhost/api/v1/productos/1
```

## API — svc-pedidos (`/api/v1/pedidos`)

| Método | Ruta                   | Descripción                                   | Éxito | Errores          |
|--------|------------------------|------------------------------------------------|-------|-------------------|
| POST   | `/api/v1/pedidos`      | Crear pedido (verifica productos en catálogo)   | 201 + `Location` | 400, 422, 503 |
| GET    | `/api/v1/pedidos`      | Listar pedidos                                  | 200   | —                 |
| GET    | `/api/v1/pedidos/{id}` | Consultar estado de un pedido                    | 200   | 404               |

### Ejemplos `curl`

```bash
# Pedido válido -> 201 Created, con subtotales y total calculados
curl -i -X POST http://localhost/api/v1/pedidos \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productoId":1,"cantidad":2}]}'

# Producto inexistente en el catálogo -> 422 Unprocessable Entity
curl -i -X POST http://localhost/api/v1/pedidos \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productoId":9999,"cantidad":1}]}'

# Cantidad mayor al stock disponible -> 422 Unprocessable Entity
curl -i -X POST http://localhost/api/v1/pedidos \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productoId":1,"cantidad":100000}]}'

# Consultar estado de un pedido
curl -i http://localhost/api/v1/pedidos/1
```

### Simular la caída del catálogo (manejo de fallos, Parte C)

```bash
docker compose stop svc-catalogo
curl -i -X POST http://localhost/api/v1/pedidos \
  -H "Content-Type: application/json" \
  -d '{"items":[{"productoId":1,"cantidad":1}]}'
# -> 503 Service Unavailable (timeout explícito de 2s configurado en CatalogoClient)

docker compose start svc-catalogo
```

## Documentación OpenAPI / Swagger UI

En el `docker-compose.yml` de despliegue final, únicamente Nginx expone un puerto al
host, por lo que Swagger UI de cada microservicio no es accesible directamente desde
fuera de la red Docker. Para explorarla en desarrollo, publica temporalmente el puerto
del servicio que quieras inspeccionar, por ejemplo:

```bash
docker compose run --rm -p 8081:8080 svc-catalogo
# Swagger UI:  http://localhost:8081/swagger-ui.html
# OpenAPI 3.0: http://localhost:8081/v3/api-docs
```

(análogo para `svc-pedidos` en el puerto que prefieras). También puedes correr cada
servicio localmente con `mvn spring-boot:run` apuntando a una base de datos Postgres
local para desarrollo iterativo.


# pruebaappdistribuidasCARLOSCARPIO
