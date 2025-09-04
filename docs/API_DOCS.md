# Documentación manual de la API - Inventory Demo

## Obtener todos los productos
- **Ruta:** /api/products
- **Método:** GET
- **Descripción:** Devuelve todos los productos
- **Request Body:** ninguno
- **Response (ejemplo JSON):**
[
  {
    "id": 1,
    "name": "Producto 1",
    "sku": "SKU001",
    "price": 100.0,
    "description": "Descripción opcional",
    "quantity": 50
  }
]
- **Códigos HTTP:** 200 OK, 500 Internal Server Error
- **Ejemplo curl:**
curl -X GET http://localhost:8080/api/products

## Obtener producto por ID
- **Ruta:** /api/products/{id}
- **Método:** GET
- **Descripción:** Devuelve un producto específico
- **Request Body:** ninguno
- **Response (ejemplo JSON):**
{
  "id": 1,
  "name": "Producto 1",
  "sku": "SKU001",
  "price": 100.0,
  "description": "Descripción opcional",
  "quantity": 50
}
- **Códigos HTTP:** 200 OK, 404 Not Found
- **Ejemplo curl:**
curl -X GET http://localhost:8080/api/products/1

...y así con los endpoints POST, PUT y DELETE