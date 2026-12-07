# OrdersAPI — Documentación Técnica

> **Versión:** 1.0.0  
> **Base URL:** `/ordersapi/v1`  
> **Formato de mensajes:** JSON  
> **Plataforma:** IBM App Connect Enterprise 13 (ACE 13)

---

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Arquitectura del Flujo de Mensajes](#2-arquitectura-del-flujo-de-mensajes)
3. [Endpoints](#3-endpoints)
4. [Esquemas de Datos](#4-esquemas-de-datos)
5. [Lógica de Procesamiento](#5-lógica-de-procesamiento)
6. [Validaciones y Controles de Error](#6-validaciones-y-controles-de-error)
7. [Diagramas de Secuencia](#7-diagramas-de-secuencia)
8. [Mensajes de Ejemplo](#8-mensajes-de-ejemplo)
9. [Tabla de Códigos de Error](#9-tabla-de-códigos-de-error)
10. [Notas de Implementación](#10-notas-de-implementación)

---

## 1. Visión General

**OrdersAPI** es una API REST desarrollada en IBM App Connect Enterprise que recibe una lista de productos, valida sus campos, calcula el subtotal, aplica un **10% de impuesto** y devuelve el resumen completo del pedido.

### Características principales

| Característica       | Detalle                                        |
|----------------------|------------------------------------------------|
| Protocolo            | HTTP/HTTPS                                     |
| Formato de entrada   | `application/json`                             |
| Formato de salida    | `application/json`                             |
| Cálculo de impuesto  | 10% sobre el subtotal                          |
| Validación           | Presencia, tipo y rango de cada campo          |
| Respuesta de error   | HTTP 400 con `codigo` y `descripcion`          |
| Respuesta exitosa    | HTTP 200 con líneas de producto y totales      |

---

## 2. Arquitectura del Flujo de Mensajes

### 2.1 Estructura de archivos ACE

```
OrdersAPI/
├── openapi.json                  ← Especificación OpenAPI 3.0.3
├── restapi.descriptor            ← Descriptor de la REST API
├── CreateOrder_Compute.esql      ← Módulo ESQL de validación y cálculo
├── createOrder.subflow           ← Subflow: encapsula el nodo Compute
└── gen/
    └── OrdersAPI.msgflow         ← Message Flow generado (no editar)
```

### 2.2 Diagrama del Message Flow

```
┌──────────────┐    ┌────────────────┐    ┌────────────────────┐    ┌────────────┐
│  HTTP Input  │───▶│ Route To Label │───▶│  createOrder Label  │───▶│  Subflow   │
│ /ordersapi/  │    │                │    │  (createOrder)      │    │  createOrder│
│  v1*  (JSON) │    └────────────────┘    └────────────────────┘    └─────┬──────┘
└──────────────┘                                                           │
                                                                     ┌─────▼──────┐
                                                                     │ Compute    │
                                                                     │ CreateOrder│
                                                                     │ _Compute   │
                                                                     └─────┬──────┘
                                                                           │
                                                               ┌───────────▼───────────┐
                                                               │      HTTP Reply        │
                                                               │  200 OK / 400 Error   │
                                                               └───────────────────────┘
```

### 2.3 Nodos del Message Flow

| Nodo                          | Tipo                   | Descripción                                                        |
|-------------------------------|------------------------|--------------------------------------------------------------------|
| `HTTP Input`                  | `ComIbmWSInput`        | Recibe peticiones HTTP en `/ordersapi/v1*`. Dominio JSON.          |
| `Route To Label`              | `ComIbmRouteToLabel`   | Enruta la petición al label correspondiente según la operación.    |
| `createOrder (Label)`         | `ComIbmLabel`          | Punto de entrada del subflow `createOrder`.                        |
| `createOrder (Implementation)`| `createOrder.subflow`  | Subflow que contiene el nodo Compute ESQL.                         |
| `HTTP Reply`                  | `ComIbmWSReply`        | Devuelve la respuesta HTTP al cliente (200 o 400).                 |

> ⚠️ El archivo `gen/OrdersAPI.msgflow` es **generado automáticamente**. No debe editarse manualmente; los cambios serán sobreescritos.

---

## 3. Endpoints

### `POST /ordersapi/v1/orders`

**Descripción:** Recibe una lista de productos, valida cada campo, calcula el total de cada línea, el subtotal, el impuesto (10%) y el total final.

| Atributo     | Valor                  |
|--------------|------------------------|
| Método       | `POST`                 |
| Path         | `/ordersapi/v1/orders` |
| Content-Type | `application/json`     |
| Accept       | `application/json`     |

#### Respuestas

| Código HTTP | Descripción                        | Schema            |
|-------------|------------------------------------|-------------------|
| `200`       | Pedido calculado exitosamente.     | `OrderResponse`   |
| `400`       | Error de validación en la entrada. | `ErrorResponse`   |

---

## 4. Esquemas de Datos

### 4.1 `OrderRequest` — Petición de entrada

```json
{
  "products": [ <ProductInput>, ... ]
}
```

| Campo      | Tipo             | Requerido | Descripción                           |
|------------|------------------|-----------|---------------------------------------|
| `products` | array de objetos | ✅        | Lista de productos. Mínimo 1 elemento.|

---

### 4.2 `ProductInput` — Producto de entrada

```json
{
  "id": 1,
  "quantity": 2,
  "unitPrice": 15.50
}
```

| Campo       | Tipo    | Requerido | Restricciones                    |
|-------------|---------|-----------|----------------------------------|
| `id`        | integer | ✅        | Entero positivo > 0              |
| `quantity`  | integer | ✅        | Entero positivo > 0, máximo 10 000 |
| `unitPrice` | number  | ✅        | Número > 0, máximo 1 000 000.00  |

---

### 4.3 `OrderResponse` — Respuesta exitosa (HTTP 200)

```json
{
  "products": [ <ProductLine>, ... ],
  "subtotal": 31.00,
  "tax":       3.10,
  "total":    34.10
}
```

| Campo      | Tipo             | Descripción                              |
|------------|------------------|------------------------------------------|
| `products` | array de objetos | Líneas de producto con totales calculados|
| `subtotal` | number (decimal) | Suma de todos los `lineTotal`            |
| `tax`      | number (decimal) | 10% del subtotal                         |
| `total`    | number (decimal) | `subtotal` + `tax`                       |

---

### 4.4 `ProductLine` — Línea de producto en la respuesta

```json
{
  "id":        1,
  "quantity":  2,
  "unitPrice": 15.50,
  "lineTotal": 31.00
}
```

| Campo       | Descripción                        |
|-------------|------------------------------------|
| `id`        | Identificador del producto         |
| `quantity`  | Cantidad solicitada                |
| `unitPrice` | Precio unitario                    |
| `lineTotal` | `quantity × unitPrice`             |

---

### 4.5 `ErrorResponse` — Respuesta de error (HTTP 400)

```json
{
  "codigo":      1001,
  "descripcion": "El campo products es requerido y debe ser un arreglo de productos."
}
```

| Campo        | Tipo    | Descripción                            |
|--------------|---------|----------------------------------------|
| `codigo`     | integer | Código numérico secuencial del error   |
| `descripcion`| string  | Descripción legible del error          |

> Los códigos de error comienzan en **1001** y se incrementan secuencialmente según el tipo de fallo de validación.

---

## 5. Lógica de Procesamiento

El módulo ESQL `CreateOrder_Compute` ejecuta la lógica en cuatro fases:

```
Fase 1: Validar existencia y no-vacío del arreglo "products"
   │
   ▼
Fase 2: Por cada producto → validar presencia, tipo y rango de id, quantity y unitPrice
   │
   ▼
Fase 3: Segunda pasada → calcular lineTotal y construir la respuesta JSON
   │
   ▼
Fase 4: Calcular tax (10%) y total → escribir HTTP 200
```

### 5.1 Fase 1 — Validación del arreglo `products`

```
IF products NO existe        → error 1001, HTTP 400, RETURN
IF products.CARDINALITY = 0  → error 1002, HTTP 400, RETURN
```

### 5.2 Fase 2 — Validación de cada producto (loop WHILE)

Para cada `Item[i]` del arreglo:

```
┌─ ¿Existe id?         NO  → error 100X, HTTP 400, RETURN
│   ¿Es entero?        NO  → error 100X, HTTP 400, RETURN
│   ¿Es > 0?           NO  → error 100X, HTTP 400, RETURN
│
├─ ¿Existe quantity?   NO  → error 100X, HTTP 400, RETURN
│   ¿Es entero?        NO  → error 100X, HTTP 400, RETURN
│   ¿Es > 0?           NO  → error 100X, HTTP 400, RETURN
│   ¿Es ≤ 10000?       NO  → error 100X, HTTP 400, RETURN
│
└─ ¿Existe unitPrice?  NO  → error 100X, HTTP 400, RETURN
    ¿Es numérico?      NO  → error 100X, HTTP 400, RETURN
    ¿Es > 0?           NO  → error 100X, HTTP 400, RETURN
    ¿Es ≤ 1000000?     NO  → error 100X, HTTP 400, RETURN

NEXT Item
```

### 5.3 Fase 3 — Construcción de la respuesta

```esql
lineTotal = quantity × unitPrice
subtotal  = subtotal + lineTotal
```

Cada producto se escribe en `OutputRoot.JSON.Data.products.Item[n]` con sus cuatro campos.

### 5.4 Fase 4 — Cálculo de impuesto y total

```esql
tax   = subtotal × 0.10
total = subtotal + tax

OutputRoot.JSON.Data.subtotal = subtotal
OutputRoot.JSON.Data.tax      = tax
OutputRoot.JSON.Data.total    = total

ReplyStatusCode = 200
```

---

## 6. Validaciones y Controles de Error

### 6.1 Árbol de validaciones completo

```
POST /orders
│
├── [1001] products ausente
├── [1002] products vacío (arreglo sin elementos)
│
└── Para cada producto (posición i, id=X):
    ├── id
    │   ├── [100X] id ausente              (posición i)
    │   ├── [100X] id no es entero         (posición i)
    │   └── [100X] id ≤ 0                  (posición i)
    │
    ├── quantity
    │   ├── [100X] quantity ausente        (producto id=X)
    │   ├── [100X] quantity no es entero   (producto id=X)
    │   ├── [100X] quantity ≤ 0            (producto id=X)
    │   └── [100X] quantity > 10 000       (producto id=X)
    │
    └── unitPrice
        ├── [100X] unitPrice ausente       (producto id=X)
        ├── [100X] unitPrice no es número  (producto id=X)
        ├── [100X] unitPrice ≤ 0           (producto id=X)
        └── [100X] unitPrice > 1 000 000   (producto id=X)
```

> La validación se detiene en el **primer error encontrado** (fail-fast). Se devuelve HTTP 400 con el código y mensaje correspondiente.

### 6.2 Procedimiento `SetErrorResponse`

```esql
CREATE PROCEDURE SetErrorResponse(IN pCodigo INTEGER, IN pDescripcion CHARACTER)
BEGIN
    SET OutputRoot.Properties = InputRoot.Properties;
    CREATE LASTCHILD OF OutputRoot DOMAIN 'JSON';
    CREATE FIELD OutputRoot.JSON.Data;
    SET OutputRoot.JSON.Data.codigo      = pCodigo;
    SET OutputRoot.JSON.Data.descripcion = pDescripcion;
    SET OutputLocalEnvironment.Destination.HTTP.ReplyStatusCode = 400;
END;
```

---

## 7. Diagramas de Secuencia

### 7.1 Flujo exitoso (HTTP 200)

```mermaid
sequenceDiagram
    participant C  as Cliente
    participant HI as HTTP Input
    participant RT as Route To Label
    participant LB as createOrder Label
    participant SF as createOrder Subflow
    participant ES as CreateOrder_Compute (ESQL)
    participant HR as HTTP Reply

    C  ->>  HI : POST /ordersapi/v1/orders (JSON body)
    HI ->>  RT : Mensaje parseado (dominio JSON)
    RT ->>  LB : Enruta a label "createOrder"
    LB ->>  SF : Propaga mensaje al subflow
    SF ->>  ES : Ejecuta Main()

    Note over ES: Fase 1: Valida arreglo products
    Note over ES: Fase 2: Valida cada producto (loop)
    Note over ES: Fase 3: Calcula lineTotal por producto
    Note over ES: Fase 4: tax = subtotal × 0.10 / total = subtotal + tax

    ES ->>  SF : OutputRoot con products, subtotal, tax, total
    SF ->>  HR : HTTP 200 OK
    HR ->>  C  : 200 OK + OrderResponse (JSON)
```

---

### 7.2 Flujo de error — `products` ausente (HTTP 400)

```mermaid
sequenceDiagram
    participant C  as Cliente
    participant HI as HTTP Input
    participant RT as Route To Label
    participant LB as createOrder Label
    participant SF as createOrder Subflow
    participant ES as CreateOrder_Compute (ESQL)
    participant HR as HTTP Reply

    C  ->>  HI : POST /ordersapi/v1/orders {}
    HI ->>  RT : Mensaje parseado (sin campo "products")
    RT ->>  LB : Enruta a label "createOrder"
    LB ->>  SF : Propaga mensaje al subflow
    SF ->>  ES : Ejecuta Main()

    Note over ES: LASTMOVE(productsRef) = FALSE
    ES ->>  ES : SetErrorResponse(1001, 'El campo products es requerido...')
    Note over ES: ReplyStatusCode = 400

    ES ->>  SF : OutputRoot con error JSON
    SF ->>  HR : HTTP 400 Bad Request
    HR ->>  C  : 400 Bad Request + ErrorResponse (JSON)
```

---

### 7.3 Flujo de error — campo inválido en producto (HTTP 400)

```mermaid
sequenceDiagram
    participant C  as Cliente
    participant ES as CreateOrder_Compute (ESQL)
    participant HR as HTTP Reply

    C  ->>  ES : products[0].quantity = -5

    loop Validación por producto (itemIndex = 1..N)
        ES ->> ES : CAST(quantity AS INTEGER) = -5
        Note over ES: quantityVal ≤ 0 → condición verdadera
        ES ->> ES : SetErrorResponse(100X, 'El campo quantity debe ser un entero positivo...')
        ES ->> ES : RETURN TRUE (fail-fast)
    end

    ES ->>  HR : HTTP 400 Bad Request
    HR ->>  C  : 400 Bad Request + ErrorResponse (JSON)
```

---

## 8. Mensajes de Ejemplo

### 8.1 Petición exitosa — un producto

**Request**
```http
POST /ordersapi/v1/orders HTTP/1.1
Content-Type: application/json

{
  "products": [
    {
      "id": 1,
      "quantity": 2,
      "unitPrice": 15.50
    }
  ]
}
```

**Response — HTTP 200**
```json
{
  "products": [
    {
      "id": 1,
      "quantity": 2,
      "unitPrice": 15.50,
      "lineTotal": 31.00
    }
  ],
  "subtotal": 31.00,
  "tax": 3.10,
  "total": 34.10
}
```

---

### 8.2 Petición exitosa — múltiples productos

**Request**
```http
POST /ordersapi/v1/orders HTTP/1.1
Content-Type: application/json

{
  "products": [
    { "id": 1, "quantity": 3, "unitPrice": 10.00 },
    { "id": 2, "quantity": 1, "unitPrice": 50.00 },
    { "id": 3, "quantity": 5, "unitPrice": 8.00  }
  ]
}
```

**Cálculo esperado:**

| id | quantity | unitPrice | lineTotal |
|----|----------|-----------|-----------|
| 1  | 3        | 10.00     | 30.00     |
| 2  | 1        | 50.00     | 50.00     |
| 3  | 5        | 8.00      | 40.00     |
| —  | —        | subtotal  | **120.00** |
| —  | —        | tax (10%) | **12.00**  |
| —  | —        | **total** | **132.00** |

**Response — HTTP 200**
```json
{
  "products": [
    { "id": 1, "quantity": 3, "unitPrice": 10.00, "lineTotal": 30.00 },
    { "id": 2, "quantity": 1, "unitPrice": 50.00, "lineTotal": 50.00 },
    { "id": 3, "quantity": 5, "unitPrice": 8.00,  "lineTotal": 40.00 }
  ],
  "subtotal": 120.00,
  "tax":       12.00,
  "total":    132.00
}
```

---

### 8.3 Error — `products` ausente

**Request**
```http
POST /ordersapi/v1/orders HTTP/1.1
Content-Type: application/json

{}
```

**Response — HTTP 400**
```json
{
  "codigo": 1001,
  "descripcion": "El campo products es requerido y debe ser un arreglo de productos."
}
```

---

### 8.4 Error — `products` vacío

**Request**
```http
POST /ordersapi/v1/orders HTTP/1.1
Content-Type: application/json

{
  "products": []
}
```

**Response — HTTP 400**
```json
{
  "codigo": 1002,
  "descripcion": "El arreglo products no puede estar vacio. Debe contener al menos un producto."
}
```

---

### 8.5 Error — campo `id` ausente

**Request**
```json
{
  "products": [
    { "quantity": 2, "unitPrice": 15.00 }
  ]
}
```

**Response — HTTP 400**
```json
{
  "codigo": 1003,
  "descripcion": "El campo id es requerido en todos los productos (producto en posicion 1)."
}
```

---

### 8.6 Error — `quantity` negativa

**Request**
```json
{
  "products": [
    { "id": 1, "quantity": -5, "unitPrice": 15.00 }
  ]
}
```

**Response — HTTP 400**
```json
{
  "codigo": 1006,
  "descripcion": "El campo quantity debe ser un entero positivo mayor que cero (producto id=1)."
}
```

---

### 8.7 Error — `quantity` supera el máximo

**Request**
```json
{
  "products": [
    { "id": 1, "quantity": 15000, "unitPrice": 15.00 }
  ]
}
```

**Response — HTTP 400**
```json
{
  "codigo": 1007,
  "descripcion": "El campo quantity supera el valor maximo permitido de 10000 (producto id=1)."
}
```

---

### 8.8 Error — `unitPrice` supera el máximo

**Request**
```json
{
  "products": [
    { "id": 1, "quantity": 1, "unitPrice": 2000000.00 }
  ]
}
```

**Response — HTTP 400**
```json
{
  "codigo": 1010,
  "descripcion": "El campo unitPrice supera el valor maximo permitido de 1000000 (producto id=1)."
}
```

---

## 9. Tabla de Códigos de Error

Los códigos se asignan secuencialmente a partir de 1000. La tabla siguiente refleja el orden de validación implementado en el módulo ESQL:

| Código | Campo        | Condición de error                                      |
|--------|--------------|---------------------------------------------------------|
| 1001   | `products`   | El campo no existe en el body                           |
| 1002   | `products`   | El arreglo existe pero está vacío                       |
| 1003   | `id`         | Campo ausente (producto en posición i)                  |
| 1004   | `id`         | No es un entero válido                                  |
| 1005   | `id`         | Valor ≤ 0                                               |
| 1006   | `quantity`   | Campo ausente (producto id=X)                           |
| 1007   | `quantity`   | No es un entero válido                                  |
| 1008   | `quantity`   | Valor ≤ 0                                               |
| 1009   | `quantity`   | Valor > 10 000                                          |
| 1010   | `unitPrice`  | Campo ausente (producto id=X)                           |
| 1011   | `unitPrice`  | No es un número válido                                  |
| 1012   | `unitPrice`  | Valor ≤ 0                                               |
| 1013   | `unitPrice`  | Valor > 1 000 000                                       |

> **Nota:** Si el payload contiene N productos y el primer error ocurre en el producto M, el código resultante puede diferir del mostrado arriba ya que el contador `errorCode` se incrementa una sola vez por error y la ejecución se detiene (fail-fast). Los valores de la tabla son válidos para un payload con un único producto.

---

## 10. Notas de Implementación

### 10.1 Dominio de mensajes

El nodo `HTTP Input` está configurado con `messageDomainProperty="JSON"`, lo que significa que ACE parsea automáticamente el body de la petición en el árbol lógico `InputRoot.JSON.Data`. No se requiere nodo `JSON Parser` adicional.

### 10.2 Uso de `REFERENCE` y `LASTMOVE`

```esql
DECLARE productsRef REFERENCE TO InputRoot.JSON.Data.products;
IF NOT LASTMOVE(productsRef) THEN ...
```

El patrón `LASTMOVE` es la forma idiomática en ACE ESQL para verificar si un nodo del árbol de mensajes existe sin lanzar una excepción.

### 10.3 Iteración con `MOVE ... NEXTSIBLING`

```esql
DECLARE itemRef REFERENCE TO InputRoot.JSON.Data.products.Item[1];
WHILE LASTMOVE(itemRef) DO
    -- procesamiento
    MOVE itemRef NEXTSIBLING NAME 'Item';
END WHILE;
```

Los elementos de un array JSON en ACE se representan como nodos repetidos con nombre `Item`. La navegación se realiza moviendo la referencia al siguiente hermano con el mismo nombre.

### 10.4 Precisión numérica

Los cálculos de `lineTotal`, `subtotal`, `tax` y `total` se realizan en tipo `DECIMAL` para evitar errores de precisión de punto flotante propios de `FLOAT`.

### 10.5 Separación de responsabilidades

| Artefacto                     | Responsabilidad                                            |
|-------------------------------|------------------------------------------------------------|
| `gen/OrdersAPI.msgflow`       | Routing HTTP generado (no editar)                          |
| `createOrder.subflow`         | Encapsulación del nodo Compute                             |
| `CreateOrder_Compute.esql`    | Toda la lógica de negocio: validación, cálculo y respuesta |
| `openapi.json`                | Contrato de la API (OpenAPI 3.0.3)                         |

---

*Documentación generada para IBM App Connect Enterprise 13 — OrdersAPI v1.0.0*
