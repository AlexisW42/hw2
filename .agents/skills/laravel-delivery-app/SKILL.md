---
name: laravel-delivery-app
description: >-
  Blueprint arquitectónico completo en Laravel 13 + Livewire 4 + Flux UI para aplicaciones de delivery y pedidos a domicilio (comida, supermercado, farmacia, restaurantes, marketplace estilo PedidosYa, Rappi o Uber Eats, KDS de cocina y gestión de repartidores). Usar cuando el usuario pida construir una app de delivery, pedidos online, logística de última milla o seguimiento de envíos.
---

# Blueprint: Aplicación de Delivery y Pedidos (Laravel 13 + Livewire 4 + Flux UI)

Lee este documento junto con `AGENTS.md` y `.agents/skills/laravel-teams-architecture/SKILL.md` (**Modo B — Híbrido**: panel comercio bajo `{current_team}/merchant/...`, catálogo/pedidos de cliente y panel repartidor fuera de `{current_team}`, ajuste de `RedirectsToCurrentTeam` para clientes finales y blindaje anti-IDOR) antes de crear migraciones, modelos o pantallas.

---

## 1. Variantes del Dominio (Definir al inicio)

Identifica qué modalidad pidió el usuario para no sobredimensionar:

1. **Comercio único / Cadena propia:** un solo catálogo (con una o varias sucursales `stores`) y repartidores propios. El backoffice corre en el `Team` de la empresa.
2. **Marketplace multi-comercio (tipo PedidosYa / Rappi):** múltiples comercios independientes (`Store` vinculado a `Team`), comisiones por pedido y flota compartida de repartidores (`CourierProfile`).
3. **Modalidades de entrega:** `delivery` (a domicilio) y opcionalmente `pickup` (retiro en local).

---

## 2. Actores, Roles y Límites de Acceso

| Actor | Acceso / Interfaz | Qué puede hacer | Integración con `User` / `Team` |
| :--- | :--- | :--- | :--- |
| **Cliente (`Customer`)** | Rutas públicas y `/orders`, `/addresses` | Explorar comercios/menú, armar carrito, aplicar cupones, confirmar pedido, ver tracking y calificar | Cualquier `User` autenticado (catálogo visible para invitados) |
| **Comercio / Cocina (`Merchant`)** | `/{current_team}/merchant/...` | Administrar menú, modificadores, horarios, zonas; aceptar, preparar y marcar pedidos listos (KDS) | Miembro del `Team` propietario del `Store` (`TeamRole` + `StorePolicy`) |
| **Repartidor (`Courier`)** | `/courier/...` | Alternar disponibilidad (`is_online`), ver ofertas en su zona, aceptar pedido, marcar retiro y confirmar entrega con PIN | `User` con relación `courierProfile` aprobada (`is_verified = true`) |
| **Admin de Plataforma** | `/admin/delivery/...` | Aprobar comercios y repartidores, gestionar categorías globales, disputas, cupones globales y liquidaciones | Flag/rol global (`is_platform_admin` o `PlatformRole`) |

---

## 3. Modelo de Datos y Migraciones (`database/migrations/` y `app/Models/`)

Todos los importes monetarios se almacenan como **enteros en centavos** (`unsignedBigInteger` o `bigInteger` con sufijo `*_cents`).

### 3.1 Catálogo, Comercio y Cobertura
- **`stores`**: `id`, `team_id` (FK `teams`), `name`, `slug` (unique), `description`, `logo_path`, `cover_path`, `phone`, `address`, `lat` (`decimal(10,7)`), `lng` (`decimal(10,7)`), `timezone` (string IANA), `is_active`, `is_open_override` (`nullable boolean`), `prep_time_minutes`, `min_order_cents`, `commission_bps` (entero, ej. `1500` = 15.00%), `rating_avg` (`decimal(3,2)`), `ratings_count`, timestamps, `softDeletes`.
- **`store_schedules`**: `id`, `store_id`, `day_of_week` (`0-6`), `opens_at` (`time`), `closes_at` (`time`). Índice `(store_id, day_of_week)`.
- **`delivery_zones`**: `id`, `store_id` (`nullable` si es zona global de plataforma), `name`, `max_radius_km` (`decimal(6,2)` nullable) o `polygon_geojson` (`json` nullable), `fee_cents`, `min_order_cents`, `estimated_minutes`, `is_active`.
- **`categories`**: `id`, `store_id`, `name`, `slug`, `sort_order`, `is_active`. Índice único `(store_id, slug)`.
- **`products`**: `id`, `store_id`, `category_id`, `name`, `slug`, `description`, `image_path`, `price_cents`, `compare_at_price_cents` (`nullable`), `is_available`, `track_stock` (`boolean`), `stock_qty` (`nullable unsignedInteger`), `sort_order`, timestamps, `softDeletes`. Índice `(store_id, category_id, is_available)`.
- **`modifier_groups`**: `id`, `store_id`, `name` (ej. *"Elegí tu guarnición"*, *"Extras"*), `min_selections` (`unsignedTinyInteger`), `max_selections` (`unsignedTinyInteger`), `is_required` (`boolean`), `sort_order`.
- **`modifier_options`**: `id`, `modifier_group_id`, `name`, `price_delta_cents` (`integer`, default `0`), `is_available`, `sort_order`.
- **`product_modifier_group`** (pivote): `product_id`, `modifier_group_id`, `sort_order`.

### 3.2 Cliente, Direcciones y Carrito
- **`user_addresses`**: `id`, `user_id`, `label` (*Casa*, *Trabajo*), `street_line`, `apartment`, `city`, `reference_notes`, `lat`, `lng`, `is_default`, timestamps.
- **`carts`**: `id`, `user_id` (`nullable`), `session_id` (`nullable`), `store_id` (un carrito activo por comercio para simplificar logística), `coupon_id` (`nullable`), timestamps.
- **`cart_items`**: `id`, `cart_id`, `product_id`, `quantity` (`unsignedSmallInteger`), `notes` (`nullable string(255)`).
- **`cart_item_modifiers`**: `id`, `cart_item_id`, `modifier_option_id`.

### 3.3 Pedidos (Snapshots Inmutables) y Seguimiento
> **Regla crítica:** Una vez creado un pedido, **nunca** dependas de `products.price_cents` ni de `user_addresses` mutables para calcular o mostrar el histórico. Guarda snapshots completos.

- **`orders`**:
  - Identificación: `id`, `ulid` (unique para URLs/tracking), `order_number` (unique legible, ej. `DLV-2026-000142`), `idempotency_key` (`nullable unique`).
  - Relaciones: `customer_id` (FK `users`), `store_id` (FK `stores`), `courier_id` (`nullable` FK `users`), `coupon_id` (`nullable`).
  - Estados: `fulfillment_type` (`delivery`/`pickup`), `status` (`OrderStatus`), `payment_status` (`PaymentStatus`), `payment_method` (`PaymentMethod`).
  - Snapshots: `delivery_address_snapshot` (`json`: calle, depto, lat, lng, notas, teléfono), `customer_notes` (`nullable text`).
  - Montos en centavos: `subtotal_cents`, `delivery_fee_cents`, `service_fee_cents`, `discount_cents`, `tip_cents`, `total_cents`.
  - Seguridad y tiempos: `delivery_pin` (string 4 dígitos), `estimated_delivery_at`, `confirmed_at`, `prepared_at`, `picked_up_at`, `delivered_at`, `cancelled_at`, `cancellation_reason`, timestamps.
  - Índices: `(store_id, status, created_at)`, `(customer_id, created_at)`, `(courier_id, status)`.
- **`order_items`**: `id`, `order_id`, `product_id` (`nullable`, `nullOnDelete`), `product_name_snapshot`, `unit_price_cents`, `modifiers_total_cents`, `quantity`, `line_total_cents`, `notes`.
- **`order_item_modifiers`**: `id`, `order_item_id`, `modifier_group_name_snapshot`, `option_name_snapshot`, `price_delta_cents`.
- **`order_status_events`**: `id`, `order_id`, `from_status` (`nullable`), `to_status`, `actor_id` (`nullable` FK `users`), `note` (`nullable`), `created_at`. (Tabla append-only de auditoría y timeline).

### 3.4 Repartidores, Cupones y Calificaciones
- **`courier_profiles`**: `id`, `user_id` (unique), `vehicle_type` (`bike`/`motorcycle`/`car`/`walking`), `license_plate` (`nullable`), `is_verified`, `is_online`, `current_lat`, `current_lng`, `location_updated_at`, `rating_avg`, `deliveries_count`.
- **`coupons`**: `id`, `store_id` (`nullable` = global), `code` (unique uppercase), `type` (`percent`/`fixed`/`free_delivery`), `value` (`unsignedInteger`), `min_order_cents`, `max_discount_cents` (`nullable`), `usage_limit` (`nullable`), `per_user_limit` (`unsignedTinyInteger` default `1`), `used_count` (`unsignedInteger` default `0`), `starts_at`, `ends_at`, `is_active`.
- **`coupon_redemptions`**: `id`, `coupon_id`, `user_id`, `order_id`, `discount_cents`, `created_at`.
- **`reviews`**: `id`, `order_id` (unique por tipo), `customer_id`, `store_id`, `courier_id` (`nullable`), `store_rating` (`1-5`), `courier_rating` (`nullable 1-5`), `comment` (`nullable text`), `created_at`.

---

## 4. Enums y Máquina de Estados (`app/Enums/`)

Implementa `OrderStatus: string` con `label()`, `color()` y `canTransitionTo(self $next): bool`:

```text
pending_payment ──▶ pending_confirmation ──▶ confirmed ──▶ preparing ──▶ ready_for_pickup
                                                                                │
                              ┌─────────────── (si pickup) ─────────────────────┤
                              ▼                                                 ▼ (si delivery)
                          delivered ◀── on_the_way ◀── picked_up ◀── courier_assigned

Cancelación permitida:
- Cliente: solo en pending_payment o pending_confirmation.
- Comercio: hasta preparing (con motivo obligatorio).
- Admin: en cualquier estado no terminal (con reembolso si payment_status = paid).
```

Otros enums obligatorios:
- `PaymentStatus`: `pending`, `authorized`, `paid`, `failed`, `refunded`.
- `PaymentMethod`: `cash`, `card_on_delivery`, `online_card`, `wallet`.
- `FulfillmentType`: `delivery`, `pickup`.
- `VehicleType`: `walking`, `bike`, `motorcycle`, `car`.

---

## 5. Actions (`app/Actions/Delivery/`) y DTOs (`app/Data/Delivery/`)

Divide la lógica de negocio en Actions atómicas:

1. **`CalculateCartTotals`**: recibe `Cart`, `UserAddress|null`, `FulfillmentType`, `tipCents`; retorna DTO `readonly class CartSummary` (`subtotalCents`, `deliveryFeeCents`, `discountCents`, `tipCents`, `totalCents`, `isEligible`, `errors`).
2. **`CreateOrderFromCart`**:
   - Ejecuta todo dentro de `DB::transaction(...)`.
   - Verifica `idempotency_key` para evitar pedidos duplicados por doble clic.
   - Valida que el comercio esté abierto (`store_schedules` + `is_open_override`), que la dirección esté dentro de una `delivery_zone`, que los productos estén disponibles y que los grupos de modificadores cumplan `min_selections`/`max_selections`.
   - Si `track_stock = true`, bloquea filas de `products` con `lockForUpdate()` y descuenta stock.
   - Si hay cupón, bloquea `coupons` con `lockForUpdate()`, verifica cupos globales y por usuario, incrementa `used_count` y registra `coupon_redemptions`.
   - Crea `orders`, `order_items`, `order_item_modifiers`, primer `order_status_events`, limpia el carrito y despacha notificación al comercio.
3. **`TransitionOrderStatus`**: verifica `OrderStatus::canTransitionTo()`, valida `OrderPolicy`, actualiza estado + timestamps correspondientes, registra `order_status_events` y dispara `OrderStatusChangedNotification`.
4. **`AssignCourier`**: usa `DB::transaction()` + `Order::whereKey($orderId)->lockForUpdate()->firstOrFail()`. Solo asigna si `courier_id === null` y el estado es elegible (`confirmed`/`preparing`/`ready_for_pickup`). Previene que dos repartidores tomen el mismo pedido.
5. **`ConfirmDeliveryWithPin`**: verifica que el repartidor asignado ingrese el `delivery_pin` correcto del cliente (o fallback autorizado por admin), marca `delivered_at` y registra pago en efectivo si aplica.
6. **`CancelOrder`**: valida permisos y estado, revierte stock si `track_stock`, libera repartidor y dispara flujo de reembolso si ya estaba pagado.

---

## 6. Estructura de Rutas y Páginas Livewire 4 (`⚡`) + Flux UI Free

### Rutas sugeridas (`routes/delivery.php` incluido desde `routes/web.php`)
- **Públicas / Cliente:**
  - `GET /` → `pages::delivery.home` (listado/buscador de comercios con filtros de categoría, abierto ahora, envío gratis).
  - `GET /stores/{store:slug}` → `pages::delivery.store` (menú por categorías, modal Flux `flux:modal` para seleccionar modificadores y agregar al carrito, resumen lateral/flotante del carrito).
  - `GET /checkout` (`auth`) → `pages::delivery.checkout` (selector de `user_addresses`, `delivery`/`pickup`, cupón, propina, método de pago y confirmación).
  - `GET /orders` (`auth`) → `pages::delivery.orders-index` (historial y pedidos activos).
  - `GET /orders/{order:ulid}` (`auth`) → `pages::delivery.order-tracking` (stepper de progreso, `delivery_pin` visible al cliente, `wire:poll.5s` mientras el estado no sea terminal, calificación al entregarse).
- **Panel Comercio (`/{current_team}/merchant/...` con `EnsureTeamMembership`):**
  - `merchant/orders` → `pages::merchant.orders-board` (KDS por columnas/filtros de estado: *Nuevos*, *En preparación*, *Listos*, *En camino*; botones rápidos de cambio de estado con `flux:badge`, `flux:card`, `flux:modal` para rechazar con motivo y `wire:poll.5s` o Reverb).
  - `merchant/menu` → `pages::merchant.menu-manager` (CRUD de categorías, productos, switch rápido de disponibilidad `flux:switch` y grupos de modificadores).
  - `merchant/settings` → `pages::merchant.store-settings` (horarios semanales, zonas/tarifas de envío, pausa de emergencia).
- **Panel Repartidor (`/courier/...` con middleware `EnsureVerifiedCourier`):**
  - `courier/dashboard` → `pages::courier.dashboard` (switch `is_online`, lista de pedidos disponibles para aceptar, tarjeta de pedido activo con pasos *Retirar* → *En camino* → *Confirmar PIN*).

---

## 7. Seguridad, Concurrencia e Invariantes Críticas

- **Cero confianza en el cliente:** ignora cualquier precio, descuento o total enviado desde el navegador; calcula todo en el servidor.
- **Privacidad de datos personales:** el repartidor solo ve el teléfono y dirección completa del cliente mientras tiene asignado el pedido y su estado NO es terminal (`delivered`/`cancelled`).
- **Prevención de condiciones de carrera:** usa `lockForUpdate()` en `AssignCourier`, descuento de `products.stock_qty` y redención de `coupons`.
- **Autorización estricta (`OrderPolicy`):**
  - `view`: cliente dueño del pedido, miembro del `Team` del comercio, repartidor asignado o admin.
  - `acceptByMerchant` / `markPreparing` / `markReady`: solo miembros del `Team` dueño de `$order->store`.
  - `claimByCourier`: solo repartidor verificado y online cuando `$order->courier_id === null`.
  - `markDelivered`: solo el repartidor asignado (`$order->courier_id === $user->id`).
- **Estados terminales inmutables:** una vez en `delivered`, `cancelled` o `refunded`, bloquear toda transición posterior.

---

## 8. Plan de Implementación Recomendado

1. **Base de datos y dominio:** migraciones + enums (`OrderStatus`, `PaymentStatus`, `PaymentMethod`, `FulfillmentType`) + modelos con PHPDoc y factories + `DatabaseSeeder` con 2 comercios, menú con modificadores y repartidor de prueba.
2. **Reglas de negocio y autorización:** `OrderPolicy`, `StorePolicy`, `CalculateCartTotals`, `CreateOrderFromCart`, `TransitionOrderStatus`, `AssignCourier`, `ConfirmDeliveryWithPin`, `CancelOrder`.
3. **Experiencia Cliente:** `pages::delivery.home`, `pages::delivery.store` (con carrito y modificadores), `pages::delivery.checkout`, `pages::delivery.order-tracking`.
4. **Panel Comercio (KDS) y Repartidor:** `pages::merchant.orders-board`, `pages::merchant.menu-manager`, `pages::courier.dashboard`.
5. **Calidad y pruebas:** suite Pest + `composer test` (Pint + PHPStan nivel 7 + Pest).

---

## 9. Checklist de Pruebas Obligatorias (Pest v5)

- Creación de pedido desde carrito con modificadores obligatorios/opcionales y validación de que cambiar luego el precio del producto **no altera** el total del pedido creado.
- Rechazo si faltan modificadores requeridos, el comercio está cerrado o el cupón alcanzó su límite.
- Máquina de estados: rechazar saltos inválidos (ej. `pending_confirmation` → `delivered`).
- Concurrencia en `AssignCourier`: un segundo repartidor no puede tomar un pedido ya asignado.
- Confirmación de entrega rechaza un `delivery_pin` incorrecto y completa el pedido con el PIN correcto.
- Autorización (`assertForbidden`): un cliente no puede ver pedidos de otro cliente; un comercio no puede operar pedidos de otro comercio; un repartidor no asignado no puede marcar entrega.
