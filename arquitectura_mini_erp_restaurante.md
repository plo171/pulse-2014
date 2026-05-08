# Arquitectura funcional completa — Mini ERP gastronómico responsive

## 1) Objetivo del sistema
Construir una aplicación web **simple, visual y operativa** para restaurante/comida rápida, usable por personas sin conocimientos técnicos desde **PC, tablet y celular**, cubriendo operación diaria punta a punta: ventas, cocina, mesas, delivery, inventario, caja y reportes.

---

## 2) Principios de diseño funcional (UX no técnica)
- **Todo por tareas**, no por “menús técnicos”: “Vender”, “Preparar”, “Despachar”, “Cerrar caja”.
- **Botones grandes + fotos + colores por estado** (verde listo, ámbar en preparación, rojo atrasado).
- **Carga mínima de datos**: autocompletado de cliente, productos favoritos, plantillas de pedidos.
- **Alertas claras y accionables**: “Stock crítico de pan”, “Caja descuadrada”, “Pedido #231 atrasado 12 min”.
- **Una sola verdad de datos**: pedido único que cambia de estado y alimenta cocina, caja, inventario y reportes.

---

## 3) Módulos principales

### M1. Dashboard Dueño (control general)
**KPIs en tiempo real**:
- Ventas del día
- Ganancia estimada (ventas - costo receta - gastos)
- Pedidos activos y por canal
- Caja actual (efectivo y no efectivo)
- Stock crítico
- Mesas ocupadas
- Delivery en curso
- Top vendidos / top rentables
- Gastos del día
- Alertas

### M2. Punto de Venta (POS) visual
- Catálogo por categorías con fotos.
- Carrito con modificadores (“sin cebolla”, “extra queso”).
- Métodos de pago: efectivo, transferencia, débito, crédito, mixto, contra entrega.
- Anulación/nota de crédito interna con permiso.
- Confirmación → genera pedido, comanda cocina y movimientos de caja/inventario.

### M3. Central de pedidos multicanal
- Fuentes: caja, mesa, WhatsApp manual, retiro, delivery.
- Tablero con filtros por estado/canal/cliente/pago/horario.
- Máquina de estados única:
  `nuevo -> confirmado -> en_preparacion -> listo -> en_camino -> entregado -> pagado`
  con alternativa `cancelado`.

### M4. Pantalla de cocina (KDS)
- Tarjetas grandes por pedido (hora, canal, observaciones).
- Orden cronológico y semáforo por atraso.
- Botones rápidos: “Tomar”, “En preparación”, “Listo”.

### M5. Gestión de mesas
- Mapa visual del salón.
- Estados: libre, ocupada, en preparación, servida, pendiente pago.
- Cuenta abierta por mesa, agregar ítems, separar cuenta, cerrar a caja.

### M6. WhatsApp manual + evolución a automático
- Formulario rápido para registrar pedido recibido por chat.
- Campos: cliente, teléfono, dirección/referencia, ítems, observaciones, pago, retiro/delivery.
- Más adelante: integración WhatsApp Business API y bot.

### M7. Delivery propio
- Asignación repartidor.
- Dirección, costo de despacho, estado logístico.
- Control de pago contra entrega y cierre de entrega.
- Historial por repartidor (tiempos, pedidos, cumplimiento).

### M8. Clientes (CRM básico)
- Ficha con datos y direcciones.
- Historial y frecuencia de compra.
- Preferencias/restricciones.

### M9. Inventario
- Insumos, unidades, stock actual/mínimo, costo unitario, proveedor preferente.
- Movimientos: compra, consumo por venta/receta, merma, ajuste.
- Alertas por reposición.

### M10. Recetas y costos
- Receta por producto vendible (BOM simple).
- Consumo automático al vender.
- Cálculo de costo teórico, margen y rentabilidad %.

### M11. Compras y proveedores
- Órdenes de compra/registro de compra.
- Ingreso de stock automático al recepcionar.
- Historial de precio por insumo/proveedor.
- Alertas de incremento de costo.

### M12. Caja diaria
- Apertura, fondo inicial, ingresos por medio, egresos/retiros, cierre y diferencia.
- Conciliación de transferencias pendientes.

### M13. Boletas/comandas
- Comanda de cocina (interna) automática.
- Comprobante interno de venta.
- Preparado para futura boleta electrónica Chile (SII o integrador).

### M14. Personal y permisos
- Roles: administrador, cajero, cocina, garzón, repartidor, bodega.
- Permisos por módulo/acción.
- Bitácora de acciones críticas (anulación, ajuste stock, cierre caja).

### M15. Reportes
- Ventas por período/canal/horario.
- Rentabilidad por producto.
- Gastos por categoría.
- Inventario crítico/mermas.
- Caja descuadrada.
- Delivery activo y SLA.

---

## 4) Pantallas necesarias (mapa de UI)

## Núcleo
1. **Login simple** (PIN o usuario/clave según rol).
2. **Home por rol** (no todos ven lo mismo).
3. **Dashboard dueño**.

## Operación venta/pedido
4. **POS visual**.
5. **Central de pedidos** (kanban/lista).
6. **Detalle de pedido** (línea de tiempo + acciones).
7. **KDS cocina**.
8. **Mapa de mesas**.
9. **Cuenta de mesa**.
10. **Checkout/cobro**.

## Canales
11. **Formulario pedido WhatsApp manual**.
12. **Panel delivery despacho**.
13. **Vista repartidor (móvil)**.

## Backoffice
14. **Clientes** (lista + ficha).
15. **Inventario** (lista, movimientos, alertas).
16. **Recetas**.
17. **Compras**.
18. **Proveedores**.
19. **Caja diaria**.
20. **Gastos**.
21. **Reportes**.
22. **Usuarios y permisos**.
23. **Auditoría/bitácora**.
24. **Configuración** (categorías, impuestos, impresoras, etc.).

---

## 5) Flujo de uso diario (operación real)

## Apertura
1. Encargado abre caja (fondo inicial).
2. Cocina valida stock crítico.
3. Dueño revisa dashboard inicial.

## Venta y producción
4. Entra pedido por POS/mesa/WhatsApp/retiro/delivery.
5. Sistema crea pedido único y lo envía a cocina.
6. Cocina cambia estado a “en preparación” y luego “listo”.
7. Si es mesa: servir y marcar pendiente pago.
8. Si es delivery: asignar repartidor, marcar en camino y entregado.
9. Cobro final según método; en contra entrega se cobra al cierre logístico.

## Inventario/costos automáticos
10. Cada ítem vendido descuenta insumos por receta.
11. Se recalcula costo y margen estimado de pedido/día.

## Cierre
12. Registrar gastos y retiros.
13. Cierre de caja (esperado vs real).
14. Dashboard final + reportes diarios.

---

## 6) Estructura de datos (modelo lógico base)

## Entidades maestras
- `users` (id, nombre, rol, activo)
- `roles` y `permissions`
- `products` (vendibles)
- `product_categories`
- `modifiers` (agregados/sin)
- `ingredients` (insumos)
- `units` (g, kg, ml, unidad)
- `suppliers`
- `customers`
- `tables` y `table_areas`
- `couriers`

## Recetas/costos
- `recipes` (producto_id, rendimiento, versión)
- `recipe_items` (ingrediente_id, cantidad)
- `ingredient_cost_history`

## Pedidos y venta
- `orders` (canal, estado, cliente, mesa, totales, timestamps)
- `order_items` (producto, cantidad, precio, costo, observación)
- `order_item_modifiers`
- `payments` (método, monto, estado)
- `cash_sessions` (apertura/cierre)
- `cash_movements` (venta, gasto, retiro, ajuste)

## Inventario/compras
- `inventory_balances`
- `inventory_movements` (compra, consumo_receta, merma, ajuste)
- `purchase_orders`
- `purchase_order_items`
- `goods_receipts`

## Delivery
- `deliveries` (pedido, repartidor, costo despacho, estado, tiempos)
- `delivery_events` (tracking de estado)

## Documentos y auditoría
- `kitchen_tickets` (comandas)
- `receipts` (comprobante interno)
- `audit_logs` (usuario, acción, entidad, antes/después)

### Reglas clave
- Un **pedido** puede tener 1..n pagos (pago mixto).
- Todo cambio crítico genera `audit_log`.
- Todo impacto de stock entra por `inventory_movements` (libro mayor).
- Costo de venta se calcula con costo vigente de insumo al momento de consumo.

---

## 7) Roles y permisos (RBAC práctico)

- **Administrador/Dueño**: acceso total, configuración, reportes, márgenes, anulaciones.
- **Cajero**: POS, cobros, apertura/cierre caja (sin ver costos sensibles).
- **Cocina**: solo KDS y actualización de estados de preparación.
- **Garzón**: mapa de mesas, abrir/agregar/cerrar cuentas (sin anulaciones globales).
- **Repartidor**: solo pedidos asignados, navegación de estado entrega.
- **Bodega**: inventario, compras, recepción, mermas.

Permisos especiales con confirmación:
- Anular pedido pagado.
- Ajuste manual de stock.
- Cierre de caja con diferencia alta.

---

## 8) MVP recomendado (8–12 semanas)

## Alcance MVP (lo mínimo que da valor real)
1. POS visual + métodos de pago + comandas.
2. Central de pedidos unificada (incluye WhatsApp manual).
3. Pantalla cocina básica con estados.
4. Inventario básico + recetas + descuento automático.
5. Caja diaria (apertura/cierre/gastos/retiros).
6. Dashboard dueño con KPIs críticos.
7. Reportes esenciales (ventas, top vendidos, stock crítico, caja).
8. Roles base (admin, cajero, cocina).

## Post-MVP inmediato
- Mapa de mesas completo.
- Delivery con repartidores y tiempos.
- Compras/proveedores avanzados.
- Reportes de rentabilidad más finos.

---

## 9) Recomendación técnica (PC + tablet + celular)

## Arquitectura sugerida
- **Frontend**: SPA/PWA responsive (React + Next.js o Vue + Nuxt).
- **UI**: design system con componentes grandes, alto contraste y estados visuales.
- **Backend**: API REST (Node.js/NestJS o Django/FastAPI).
- **DB**: PostgreSQL.
- **Tiempo real**: WebSockets para KDS, pedidos y dashboard.
- **Cache/colas**: Redis (eventos, tareas, impresión, notificaciones).
- **Auth**: JWT + refresh + control de sesión por dispositivo.
- **Impresión**: servicio de impresión local o nube para comandas.

## Consideraciones mobile-first
- PWA instalable (ícono en pantalla de inicio).
- Offline parcial para POS (cola local y sincronización al reconectar).
- Botones táctiles (44px+), tipografía legible, modo oscuro opcional.
- Layout adaptativo:
  - Desktop: paneles múltiples.
  - Tablet: 2 columnas.
  - Celular: flujo por pasos (wizard).

## Observabilidad y seguridad
- Logs centralizados.
- Métricas de negocio y técnicas.
- Backups automáticos.
- Control de permisos en backend (nunca solo en frontend).

---

## 10) Escalabilidad futura (roadmap)

## Fase A — WhatsApp automático
- Integrar WhatsApp Business API vía proveedor (Meta BSP).
- Webhook de mensajes entrantes -> normalización -> creación de pedido.
- Plantillas de confirmación y estado automático.
- Bot asistido por menú guiado (con opción “hablar con humano”).

## Fase B — Delivery avanzado
- App repartidor con geolocalización y prueba de entrega (foto/firma).
- Optimización de despacho (zonas, prioridades, batching).
- ETA al cliente y alertas de atraso.
- Métricas SLA: tiempo preparación, salida, entrega.

## Fase C — Boleta electrónica Chile
- Conector tributario desacoplado (módulo `fiscal_connector`).
- Estrategia dual:
  1) Integración directa SII (mayor complejidad), o
  2) Integrador certificado (más rápido de implementar).
- Flujo: venta pagada -> documento tributario -> folio/acuse -> almacenamiento XML/PDF.
- Manejo de contingencia (caída SII) con cola de reintento.

## Fase D — Inteligencia operativa
- Pronóstico de demanda por franja horaria.
- Sugerencia de compras automáticas por rotación.
- Alertas predictivas de quiebre de stock.

---

## 11) Recomendación de implementación por etapas
1. **Semana 1–2**: diseño UX/UI y modelo de datos base.
2. **Semana 3–6**: POS + pedidos + cocina + caja.
3. **Semana 7–8**: inventario + recetas + costos.
4. **Semana 9–10**: dashboard + reportes.
5. **Semana 11–12**: hardening, permisos, pruebas en local real.

---

## 12) Indicadores de éxito (para validar adopción)
- Tiempo promedio de toma de pedido.
- Tiempo de preparación por canal.
- Porcentaje de pedidos con error.
- Diferencia de caja diaria.
- Quiebres de stock por semana.
- Margen bruto promedio por producto.
- Tasa de recompra de clientes.

---

## 13) Resumen ejecutivo
La clave es construir un **núcleo transaccional único** (pedido-caja-inventario-receta) con experiencia visual simple. Con eso, el restaurante obtiene control operativo real desde el día 1 y queda listo para escalar a automatización de WhatsApp, delivery inteligente y boleta electrónica sin rehacer el sistema.
