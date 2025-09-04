# Documentación de la API - Inventory Demo

Esta documentación describe todos los endpoints disponibles en la API de inventario.

Base URL: `http://localhost:8080`


- **Ruta:** /products
- **Método:** GET
- **Descripción:** Devuelve todos los productos.
- **Request Body:** ninguno
- **Response (ejemplo JSON):**
[
  {
    "id": 1,
    "name": "Producto 1",
    "sku": "SKU001",
    "price": 100.0
  }
]
- **Códigos HTTP esperados:** 200 OK, 500 Internal Server Error
- **Ejemplo de curl:**
curl -X GET http://localhost:8080/products

### Obtener todos lo# Documentación de la API - Inventory

## Listar productos

- **Ruta:** /products
- **Método:** GET
- **Descripción:** Devuelve la lista completa de productos.
- **Request Body:** ninguno
- **Response (ejemplo JSON):**
```json
[
  {
    "id": 1,
    "name": "Producto 1",
    "sku": "SKU001",
    "price": 100.0,
    "description": "Descripción del producto",
    "quantity": 50
  }
]

## Listar productos
{
  "id": 1,
  "name": "Producto 1",
  "sku": "SKU001",
  "price": 100.0,
  "description": "Descripción del producto",
  "quantity": 50
}



