## BPMN - Flujo de venta completo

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
