# InventarySoft - Diagramas de Arquitectura y Diseño

## 1. BPMN - Flujo de venta completo

```text
TITULO: BPMN - Proceso de venta InventarySoft

POOL: InventarySoft

LANE: Usuario
  [Start] Iniciar venta
  -> Ingresar credenciales

LANE: Frontend
  -> Enviar solicitud de login

LANE: API Gateway
  -> Redirigir autenticacion a Auth Service

LANE: Auth Service
  -> Validar credenciales
  -> [Gateway XOR] Credenciales validas?
      -> No:
         -> Responder error de autenticacion
         -> [End] Venta cancelada por autenticacion fallida
      -> Si:
         -> Generar token/autorizacion
         -> Responder autenticacion exitosa

LANE: Usuario
  -> Seleccionar productos y cantidades
  -> Confirmar venta

LANE: Frontend
  -> Enviar solicitud de venta con token

LANE: API Gateway
  -> Validar token y enrutar a Sales Service

LANE: Sales Service
  -> Recibir solicitud de venta
  -> Validar datos de la venta
  -> Solicitar validacion de stock a Inventory Service

LANE: Inventory Service
  -> Consultar stock disponible
  -> [Gateway XOR] Stock suficiente?
      -> No:
         -> Responder stock insuficiente
      -> Si:
         -> Reservar/descontar stock
         -> Responder stock validado

LANE: Sales Service
  -> [Gateway XOR] Stock validado?
      -> No:
         -> Registrar intento fallido (opcional)
         -> Responder error por stock insuficiente
         -> [End] Venta rechazada
      -> Si:
         -> Registrar venta
         -> Persistir detalle de venta
         -> Responder venta exitosa

LANE: Frontend
  -> Mostrar confirmacion de venta

LANE: Usuario
  -> [End] Venta completada
```

---

## 2. Diagrama de Clases - PlantUML

```plantuml
@startuml
title Diagrama de Clases - InventarySoft

skinparam packageStyle rectangle
skinparam classAttributeIconSize 0

package "Sales Service" {
  class SalesController {
    +createSale(request: SaleRequest): SaleResponse
    +getSaleById(id: Long): SaleResponse
  }

  class SalesService {
    +processSale(request: SaleRequest): SaleResponse
    +getSaleById(id: Long): Sale
    +validateBusinessRules(request: SaleRequest): boolean
  }

  class SalesRepository {
    +save(sale: Sale): Sale
    +findById(id: Long): Sale
  }

  class Sale {
    -id: Long
    -date: DateTime
    -total: Decimal
    -status: String
  }

  class SaleRequest {
    -userId: Long
    -items: List<SaleItem>
  }

  class SaleResponse {
    -saleId: Long
    -message: String
    -status: String
  }

  class SaleItem {
    -productId: Long
    -quantity: int
    -unitPrice: Decimal
  }
}

package "Inventory Service" {
  class InventoryController {
    +checkStock(productId: Long, quantity: int): boolean
    +updateStock(productId: Long, quantity: int): void
    +getProduct(productId: Long): Product
  }

  class InventoryService {
    +validateStock(productId: Long, quantity: int): boolean
    +decreaseStock(productId: Long, quantity: int): void
    +getProduct(productId: Long): Product
  }

  class InventoryRepository {
    +findProductById(id: Long): Product
    +updateStock(productId: Long, quantity: int): void
  }

  class Product {
    -id: Long
    -name: String
    -stock: int
    -price: Decimal
  }
}

package "Auth Service" {
  class AuthController {
    +login(request: LoginRequest): AuthResponse
    +validateToken(token: String): boolean
  }

  class AuthService {
    +authenticate(username: String, password: String): AuthResponse
    +authorize(token: String): boolean
  }

  class AuthRepository {
    +findUserByUsername(username: String): User
    +findRolesByUserId(userId: Long): List<Role>
  }

  class User {
    -id: Long
    -username: String
    -passwordHash: String
    -enabled: boolean
  }

  class Role {
    -id: Long
    -name: String
  }

  class LoginRequest {
    -username: String
    -password: String
  }

  class AuthResponse {
    -token: String
    -message: String
    -role: String
  }
}

database "PostgreSQL" as PostgreSQL

SalesController --> SalesService
SalesService --> SalesRepository
SalesRepository --> Sale
SalesService --> SaleRequest
SalesService --> SaleResponse
SaleRequest *-- SaleItem

InventoryController --> InventoryService
InventoryService --> InventoryRepository
InventoryRepository --> Product

AuthController --> AuthService
AuthService --> AuthRepository
AuthRepository --> User
AuthRepository --> Role
AuthController --> LoginRequest
AuthController --> AuthResponse

SalesService ..> InventoryService : validateStock()
SalesController ..> AuthService : token validation

SalesRepository --> PostgreSQL
InventoryRepository --> PostgreSQL
AuthRepository --> PostgreSQL
@enduml
```

---

## 3. Diagrama de Despliegue - PlantUML

```plantuml
@startuml
title Diagrama de Despliegue - InventarySoft

node "Cliente" as client {
  artifact "Navegador Web" as browser
}

node "Frontend Node" as frontend_node {
  artifact "React App" as react_app
}

node "API Gateway Node" as gateway_node {
  artifact "Spring Cloud Gateway" as api_gateway
}

node "Sales Service Node" as sales_node {
  artifact "Sales Service" as sales_service
}

node "Inventory Service Node" as inventory_node {
  artifact "Inventory Service" as inventory_service
}

node "Auth Service Node" as auth_node {
  artifact "Auth Service" as auth_service
}

database "PostgreSQL Shared DB" as postgres

browser --> react_app : HTTPS
react_app --> api_gateway : REST/JSON
api_gateway --> sales_service : REST
api_gateway --> inventory_service : REST
api_gateway --> auth_service : REST

sales_service --> inventory_service : REST\nvalidar stock
sales_service --> postgres : JDBC/SQL
inventory_service --> postgres : JDBC/SQL
auth_service --> postgres : JDBC/SQL
@enduml
```

---

## 4. Diagrama de Paquetes - PlantUML

```plantuml
@startuml
title Diagrama de Paquetes - Bounded Contexts InventarySoft

skinparam packageStyle rectangle

package "Frontend Context" {
  package "ui" {
    class LoginView
    class DashboardView
    class SalesView
    class InventoryView
  }

  package "api-client" {
    class GatewayClient
  }
}

package "Gateway Context" {
  package "routing" {
    class ApiGateway
  }
}

package "Sales Bounded Context" {
  package "controller" {
    class SalesController
  }
  package "service" {
    class SalesService
  }
  package "repository" {
    class SalesRepository
  }
  package "domain" {
    class Sale
    class SaleItem
  }
}

package "Inventory Bounded Context" {
  package "controller" {
    class InventoryController
  }
  package "service" {
    class InventoryService
  }
  package "repository" {
    class InventoryRepository
  }
  package "domain" {
    class Product
  }
}

package "Auth Bounded Context" {
  package "controller" {
    class AuthController
  }
  package "service" {
    class AuthService
  }
  package "repository" {
    class AuthRepository
  }
  package "domain" {
    class User
    class Role
  }
}

database "Shared PostgreSQL" as db

LoginView --> GatewayClient
DashboardView --> GatewayClient
SalesView --> GatewayClient
InventoryView --> GatewayClient

GatewayClient --> ApiGateway
ApiGateway --> SalesController
ApiGateway --> InventoryController
ApiGateway --> AuthController

SalesController --> SalesService
SalesService --> SalesRepository
SalesRepository --> db

InventoryController --> InventoryService
InventoryService --> InventoryRepository
InventoryRepository --> db

AuthController --> AuthService
AuthService --> AuthRepository
AuthRepository --> db

SalesService ..> InventoryService : stock validation
@enduml
```

---

## 5. Diagrama de Secuencia - Realizar una venta

```plantuml
@startuml
title Diagrama de Secuencia - Realizar una venta

actor Usuario
participant Frontend
participant "API Gateway" as Gateway
participant "Auth Service" as Auth
participant "Sales Service" as Sales
participant "Inventory Service" as Inventory
database "PostgreSQL" as DB

Usuario -> Frontend : Ingresar credenciales
Frontend -> Gateway : POST /login
Gateway -> Auth : POST /auth/login
Auth -> DB : Consultar usuario y roles
DB --> Auth : Datos de usuario
Auth --> Gateway : Token JWT / sesion valida
Gateway --> Frontend : Login exitoso

Usuario -> Frontend : Confirmar venta
Frontend -> Gateway : POST /sales\n(token, items)
Gateway -> Auth : Validar token
Auth --> Gateway : Token valido
Gateway -> Sales : Crear venta
Sales -> Inventory : Validar stock(items)
Inventory -> DB : Consultar stock
DB --> Inventory : Stock disponible

alt Stock suficiente
  Inventory -> DB : Actualizar stock
  Inventory --> Sales : Stock validado
  Sales -> DB : Guardar venta
  DB --> Sales : Venta registrada
  Sales --> Gateway : Venta exitosa
  Gateway --> Frontend : 201 Created
  Frontend --> Usuario : Mostrar comprobante
else Stock insuficiente
  Inventory --> Sales : Error de stock
  Sales --> Gateway : 400 Stock insuficiente
  Gateway --> Frontend : Error de negocio
  Frontend --> Usuario : Mostrar alerta
end
@enduml
```

---

## 6. Diagrama de Casos de Uso - PlantUML

```plantuml
@startuml
title Diagrama de Casos de Uso - InventarySoft
left to right direction

actor "Usuario" as user
actor "Administrador" as admin
actor "Vendedor" as seller

admin --|> user
seller --|> user

rectangle "InventarySoft" {
  usecase "Iniciar sesion" as UC_Login
  usecase "Gestionar inventario" as UC_Inventory
  usecase "Realizar venta" as UC_Sale
  usecase "Validar stock" as UC_Stock
  usecase "Autenticarse" as UC_Auth
  usecase "Registrar venta" as UC_Register
}

user --> UC_Login
admin --> UC_Inventory
seller --> UC_Sale

UC_Sale .> UC_Auth : <<include>>
UC_Sale .> UC_Stock : <<include>>
UC_Sale .> UC_Register : <<include>>
@enduml
```

---

## 7. Mockups - Wireframes en texto

### 7.1 Pantalla Login

```text
+--------------------------------------------------+
|                  INVENTARYSOFT                   |
+--------------------------------------------------+
|                                                  |
|               [ Logo de la aplicacion ]          |
|                                                  |
|  Usuario / Email                                 |
|  [_______________________________]               |
|                                                  |
|  Contrasena                                      |
|  [_______________________________]               |
|                                                  |
|  [ Iniciar sesion ]                              |
|                                                  |
|  Mensaje: Credenciales invalidas / Bienvenido    |
|                                                  |
+--------------------------------------------------+
```

### 7.2 Dashboard

```text
+--------------------------------------------------------------------------------+
| INVENTARYSOFT | Dashboard                                      Usuario: Admin  |
+--------------------------------------------------------------------------------+
| Menu lateral      | Resumen general                                           |
|-------------------|------------------------------------------------------------|
| - Inicio          | [ Ventas del dia ]   [ Productos ]   [ Stock bajo ]       |
| - Ventas          |      25                  180              12               |
| - Inventario      |                                                            |
| - Usuarios        | Grafico de ventas                                          |
| - Reportes        | +------------------------------------------------------+   |
| - Salir           | |                                                      |   |
|                   | |                  Area de metricas                    |   |
|                   | |                                                      |   |
|                   | +------------------------------------------------------+   |
+--------------------------------------------------------------------------------+
```

### 7.3 Gestion de Inventario

```text
+--------------------------------------------------------------------------------+
| INVENTARYSOFT | Gestion de Inventario                                          |
+--------------------------------------------------------------------------------+
| Buscar producto: [____________________] [Buscar] [Nuevo Producto]              |
|                                                                                |
| +----+------------------+----------+----------+-----------------------------+  |
| | ID | Producto         | Stock    | Precio   | Acciones                    |  |
| +----+------------------+----------+----------+-----------------------------+  |
| | 1  | Teclado          | 25       | 20.00    | [Editar] [Eliminar]         |  |
| | 2  | Mouse            | 40       | 10.00    | [Editar] [Eliminar]         |  |
| | 3  | Monitor          | 8        | 180.00   | [Editar] [Eliminar]         |  |
| +----+------------------+----------+----------+-----------------------------+  |
|                                                                                |
| Detalle / Edicion                                                              |
| Nombre: [____________________]  Stock: [_____]  Precio: [_______]             |
| [Guardar cambios] [Cancelar]                                                   |
+--------------------------------------------------------------------------------+
```

### 7.4 Pantalla de Venta

```text
+--------------------------------------------------------------------------------+
| INVENTARYSOFT | Nueva Venta                                                    |
+--------------------------------------------------------------------------------+
| Cliente: [__________________________] Fecha: [27/03/2026]                      |
|                                                                                |
| Buscar producto: [____________________] [Agregar]                              |
|                                                                                |
| +----+----------------+----------+------------+-------------+---------------+  |
| | ID | Producto       | Cantidad | Precio U.  | Subtotal    | Accion        |  |
| +----+----------------+----------+------------+-------------+---------------+  |
| | 1  | Teclado        | 2        | 20.00      | 40.00       | [Quitar]      |  |
| | 2  | Mouse          | 1        | 10.00      | 10.00       | [Quitar]      |  |
| +----+----------------+----------+------------+-------------+---------------+  |
|                                                                                |
| Total: 50.00                                                                   |
|                                                                                |
| [Validar Stock]   [Confirmar Venta]   [Cancelar]                               |
|                                                                                |
| Estado: Stock validado / Venta registrada / Error de stock                     |
+--------------------------------------------------------------------------------+
```

---

## BONUS - Mejoras arquitectonicas sugeridas

```text
1. Separar la base de datos por microservicio para reducir acoplamiento y mejorar autonomia.
2. Incorporar un servicio de descubrimiento/configuracion centralizada si el ecosistema crece.
3. Centralizar observabilidad con logs, metricas y trazas distribuidas.
4. Implementar mensajeria asincrona para eventos de venta e inventario si aumenta la carga.
5. Formalizar contratos API con OpenAPI para gateway y microservicios.
6. Aplicar JWT + RBAC de forma explicita entre gateway y Auth Service.
7. Considerar patron Saga o compensaciones si la venta y el descuento de stock requieren mayor consistencia.
```
