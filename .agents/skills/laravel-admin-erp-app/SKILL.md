---
name: laravel-admin-erp-app
description: >-
  Blueprint arquitectónico completo en Laravel 13 + Livewire 4 + Flux UI para aplicaciones administrativas, backoffice, ERP, CRM y sistemas de gestión empresarial (clientes, proveedores, inventario con kardex inmutable, presupuestos, ventas, compras, facturación correlativa, caja/tesorería, cuentas corrientes, aprobaciones, reportes en cola y auditoría). Usar cuando el usuario pida construir un sistema administrativo, ERP, CRM, panel de gestión, facturación, inventario o backoffice.
---

# Blueprint: Aplicación Administrativa / ERP / CRM (Laravel 13 + Livewire 4 + Flux UI)

Lee este documento junto con `AGENTS.md` y `.agents/skills/laravel-teams-architecture/SKILL.md` (**Modo A — Multi-Tenant Estricto**: `BelongsToTeam`, blindaje anti-IDOR en `mount()`/`team-switcher`, permisos sin N+1, Jobs con `current_team` explícito y pruebas Pest sin la trampa de `URL::defaults`) antes de crear migraciones, modelos o pantallas.

---

## 1. Arquitectura Base y Multi-Tenancy (`Team` del Starter Kit)

Este tipo de aplicación aprovecha **de forma nativa** la arquitectura `Teams` del repositorio:
- **`Team` = Empresa / Organización** (todas las entidades del negocio llevan `team_id` obligatorio).
- Todas las rutas del sistema viven bajo `Route::prefix('{current_team}')->middleware(['auth', 'verified', EnsureTeamMembership::class])`.
- Crea un trait `app/Concerns/BelongsToTeam.php` que defina `team(): BelongsTo`, `scopeForTeam(Builder $query, Team|int $team)` y asigne el `team_id` de forma segura.
- **Unicidad por tenant:** los campos como `sku`, `code`, `tax_id` (CUIT/RUC/RFC/NIF) o `document_number` llevan índices únicos **compuestos con `team_id`** (`unique(['team_id', 'sku'])`), nunca globales.
- **Diseño modular:** implementa **solo los módulos** que el usuario solicite (p. ej., solo CRM + Ventas, o solo Inventario + Compras, o ERP completo), conservando las interfaces y tablas transversales (`audit_logs`, `document_sequences`).

---

## 2. Roles, Permisos (RBAC) y Gobierno

Extiende `App\Enums\TeamRole` y `App\Enums\TeamPermission` (ya presentes en el repositorio) en lugar de inventar un sistema paralelo:

| Rol (`TeamRole`) | Alcance típico | Permisos sugeridos (`TeamPermission`) |
| :--- | :--- | :--- |
| **`Owner`** | Dirección / Socio | Todos los permisos (`TeamPermission::cases()`), configuración fiscal, borrado de empresa |
| **`Admin`** | Gerencia operativa | Gestión de usuarios/invitaciones, maestros, aprobar documentos, anular comprobantes, ver auditoría |
| **`Accountant`** | Finanzas / Contabilidad | Emitir/anular facturas, registrar pagos/cobros, conciliación de caja, exportar reportes |
| **`Operator` / `Seller`** | Ventas / Depósito | Crear presupuestos, pedidos, clientes y movimientos operativos (sin anular ni borrar histórico) |
| **`Viewer` / `Auditor`** | Solo lectura | Ver tableros, documentos y `audit_logs`; exportar reportes si está habilitado |

Autoriza **cada acción Livewire** con `Gate::authorize(...)` mediante Policies dedicadas (`CustomerPolicy`, `ProductPolicy`, `InvoicePolicy`, `InventoryPolicy`, `ReportPolicy`) que validen tanto el permiso del rol como la pertenencia del registro al tenant (`$record->team_id === $team->id`).

---

## 3. Modelo de Datos Modular (`database/migrations/` y `app/Models/`)

Todos los importes se almacenan en **centavos enteros** (`bigInteger` con sufijo `*_cents`); las tasas de impuesto en **basis points** (`tax_rate_bps`, ej. `2100` = 21.00%) y las cantidades de inventario en enteros o `decimal(12, 3)` si hay peso/volumen.

### 3.1 Maestros y CRM
- **`branches`** (opcional multi-sucursal): `id`, `team_id`, `code`, `name`, `address`, `is_active`.
- **`customers`**: `id`, `team_id`, `type` (`individual`/`company`), `code`, `legal_name`, `trade_name` (`nullable`), `tax_id` (`nullable`), `tax_condition`, `email`, `phone`, `billing_address`, `credit_limit_cents` (`unsignedBigInteger` default `0`), `payment_term_days` (`unsignedSmallInteger` default `0`), `balance_cents` (`bigInteger` default `0`), `is_active`, `notes`, timestamps, `softDeletes`. Índice único `(team_id, code)`.
- **`suppliers`**: misma estructura base que `customers` orientada a compras y cuentas por pagar.
- **`contacts`** (polimórfico para `Customer` y `Supplier`): `id`, `team_id`, `contactable_type`, `contactable_id`, `name`, `role_title`, `email`, `phone`, `is_primary`.
- **`tax_rates`**: `id`, `team_id`, `name` (ej. *"IVA 21%"*), `rate_bps`, `is_default`, `is_active`.

### 3.2 Catálogo e Inventario (Kardex Inmutable)
> **Regla crítica de inventario:** Nunca modifiques existencias editando un número suelto sin trazabilidad. Todo cambio de stock **debe** insertarse en `stock_movements` (libro mayor append-only) y actualizar `stock_levels` dentro de la misma `DB::transaction`.

- **`product_categories`**: `id`, `team_id`, `parent_id` (`nullable`), `name`, `slug`.
- **`products`**: `id`, `team_id`, `category_id` (`nullable`), `sku`, `barcode` (`nullable`), `name`, `description`, `unit` (`unit`/`kg`/`lt`/`hr`), `cost_cents`, `sale_price_cents`, `tax_rate_id` (`nullable`), `track_inventory` (`boolean`), `min_stock_qty` (`decimal(12,3)` default `0`), `is_active`, timestamps, `softDeletes`. Unique `(team_id, sku)`.
- **`warehouses`**: `id`, `team_id`, `branch_id` (`nullable`), `code`, `name`, `is_default`, `is_active`.
- **`stock_levels`** (saldo materializado por depósito): `id`, `team_id`, `warehouse_id`, `product_id`, `quantity_on_hand` (`decimal(12,3)`), `quantity_reserved` (`decimal(12,3)` default `0`), `updated_at`. Unique `(warehouse_id, product_id)`.
- **`stock_movements`** (kardex inmutable): `id`, `team_id`, `warehouse_id`, `product_id`, `type` (`StockMovementType`: `purchase_in`, `sale_out`, `adjustment_in`, `adjustment_out`, `transfer_in`, `transfer_out`, `void_reversal`), `quantity_delta` (`decimal(12,3)` con signo), `balance_after` (`decimal(12,3)`), `unit_cost_cents`, `reference_type` (`nullable`), `reference_id` (`nullable`), `reason`, `actor_id` (FK `users`), `created_at`. Índice `(team_id, product_id, warehouse_id, created_at)`.

### 3.3 Documentos Comerciales y Numeración Correlativa
- **`document_sequences`**: `id`, `team_id`, `document_type` (`quote`/`invoice`/`credit_note`/`purchase_order`/`receipt`), `prefix` (ej. `FAC-A-`), `next_number` (`unsignedBigInteger` default `1`), `padding` (`unsignedTinyInteger` default `6`). Unique `(team_id, document_type, prefix)`.
- **`commercial_documents`** (o tablas separadas `quotes`, `invoices`, `purchase_orders` si el dominio es amplio):
  - `id`, `team_id`, `branch_id` (`nullable`), `warehouse_id` (`nullable`), `type` (`quote`/`sales_order`/`invoice`/`credit_note`/`purchase_order`), `document_number` (`nullable` en `draft`, asignado al emitir), `status` (`DocumentStatus`).
  - Contraparte: `customer_id` (`nullable`), `supplier_id` (`nullable`), `counterparty_snapshot` (`json`: razón social, CUIT/NIF, domicilio fiscal al momento de emisión).
  - Fechas: `issue_date`, `due_date`, `issued_at`, `voided_at`, `void_reason`.
  - Importes en centavos: `subtotal_cents`, `discount_cents`, `tax_cents`, `total_cents`, `paid_cents`, `balance_due_cents`.
  - Metadatos: `currency` (`string(3)`, ej. `USD`/`ARS`/`MXN`), `source_document_id` (`nullable`, ej. factura generada desde presupuesto o nota de crédito vinculada a factura), `notes`, `created_by`, `approved_by`, timestamps.
  - Índices: `(team_id, type, status, issue_date)`, unique `(team_id, type, document_number)`.
- **`commercial_document_items`**: `id`, `document_id`, `product_id` (`nullable`), `sku_snapshot`, `description_snapshot`, `quantity` (`decimal(12,3)`), `unit_price_cents`, `discount_bps`, `tax_rate_bps`, `tax_cents`, `line_total_cents`, `sort_order`.

### 3.4 Tesorería, Pagos y Cuentas Corrientes
- **`financial_accounts`**: `id`, `team_id`, `name` (*Caja Principal*, *Banco Nación CC*), `type` (`cash`/`bank`/`wallet`), `currency`, `balance_cents`, `is_active`.
- **`payments`**: `id`, `team_id`, `payment_number`, `direction` (`inflow`/`outflow`), `financial_account_id`, `customer_id` (`nullable`), `supplier_id` (`nullable`), `method` (`cash`/`bank_transfer`/`card`/`check`), `amount_cents`, `paid_at`, `reference`, `notes`, `status` (`posted`/`voided`), `actor_id`, timestamps.
- **`payment_allocations`** (imputación de un pago a una o varias facturas): `id`, `payment_id`, `document_id`, `amount_cents`, `created_at`.

### 3.5 Aprobaciones, Auditoría y Exportaciones
- **`approval_requests`** (opcional para compras mayores a umbral, descuentos especiales o ajustes de stock): `id`, `team_id`, `approvable_type`, `approvable_id`, `requested_by`, `assigned_role`, `status` (`pending`/`approved`/`rejected`), `decided_by`, `decision_note`, `decided_at`, timestamps.
- **`audit_logs`** (inmutable, nunca se edita ni elimina): `id`, `team_id`, `actor_id` (`nullable`), `event` (`created`/`updated`/`issued`/`voided`/`approved`/`exported`/`permission_changed`), `auditable_type`, `auditable_id`, `old_values` (`json` nullable), `new_values` (`json` nullable), `ip_address`, `user_agent`, `created_at`. Índice `(team_id, created_at)` y `(auditable_type, auditable_id)`.
- **`export_jobs`**: `id`, `team_id`, `user_id`, `report_type`, `filters` (`json`), `status` (`queued`/`processing`/`ready`/`failed`), `file_path`, `rows_count`, `error_message`, `completed_at`, timestamps.

---

## 4. Enums y Flujo de Estados (`app/Enums/`)

- **`DocumentStatus`**:
  ```text
  draft ──▶ pending_approval (opcional) ──▶ issued ──▶ partially_paid ──▶ paid
    │                                         │
    └──▶ cancelled (borrador descartado)      └──▶ voided (mediante contra-asiento / nota de crédito)
  ```
- **`StockMovementType`**: `purchase_in`, `sale_out`, `adjustment_in`, `adjustment_out`, `transfer_in`, `transfer_out`, `void_reversal`.
- **`PaymentDirection`**: `inflow`, `outflow`.
- **`PaymentMethod`**: `cash`, `bank_transfer`, `card`, `check`, `digital_wallet`.
- **`ApprovalStatus`**: `pending`, `approved`, `rejected`.

---

## 5. Actions (`app/Actions/Admin/`) y Garantías Transaccionales

1. **`GenerateNextDocumentNumber`**: dentro de `DB::transaction`, ejecuta `DocumentSequence::where(...)->lockForUpdate()->firstOrFail()`, formatea el número correlativo e incrementa `next_number`. Evita huecos y colisiones bajo concurrencia.
2. **`RecordStockMovement`**: dentro de `DB::transaction`, bloquea la fila de `stock_levels` con `lockForUpdate()`, valida que no quede stock negativo (si la política del tenant lo prohíbe), actualiza `quantity_on_hand` e inserta el registro inmutable en `stock_movements`.
3. **`IssueCommercialDocument`**:
   - Valida que el documento esté en `draft` (o `approved`) y tenga al menos una línea.
   - Recalcula todos los importes (`subtotal_cents`, `tax_cents`, `total_cents`) en servidor.
   - Asigna `document_number` correlativo vía `GenerateNextDocumentNumber`.
   - Congela `counterparty_snapshot`.
   - Si es factura de venta con productos inventariables, descuenta stock vía `RecordStockMovement`; si supera `credit_limit_cents` del cliente, rechaza o exige aprobación.
   - Actualiza `customers.balance_cents` y registra `audit_logs`.
4. **`VoidCommercialDocument`**:
   - **Prohibido hacer `DELETE`** de documentos emitidos.
   - Verifica que no tenga pagos activos sin revertir (o revierte imputaciones), marca `status = voided` + `void_reason`, genera movimientos inversos (`void_reversal`) en `stock_movements`, corrige saldo de cuenta corriente y registra `audit_logs`.
5. **`RecordPaymentAndAllocate`**:
   - Bloquea cuenta financiera y facturas destino con `lockForUpdate()`, valida que las imputaciones no excedan ni el pago ni el `balance_due_cents` de cada factura, actualiza `paid_cents`, `balance_due_cents` y estado (`partially_paid` / `paid`), actualiza `financial_accounts.balance_cents` y `customers.balance_cents`, y registra `audit_logs`.
6. **`QueueReportExport`**: crea `export_jobs`, despacha Job `ShouldQueue` que genera CSV/XLSX en disco privado (`storage/app/private/exports/...`) y notifica al usuario con descarga firmada (`URL::temporarySignedRoute`).

---

## 6. Patrones de Interfaz Livewire 4 (`⚡`) + Flux UI Free

Mantén la navegación lateral del starter kit (`resources/views/layouts/app/sidebar.blade.php`) organizada en `flux:sidebar.group` por área (*Resumen*, *Comercial*, *Inventario*, *Tesorería*, *Reportes y Auditoría*).

### Páginas estándar bajo `/{current_team}/...`
- **`dashboard`** (`pages::admin.dashboard`): tarjetas KPI (`flux:card`) de ventas del período, cuentas por cobrar, saldo de caja y alertas (`flux:callout` para stock bajo y facturas vencidas), tabla compacta de actividad reciente y filtro rápido de período (*Hoy*, *7d*, *Mes actual*, *Rango*). **Sin `flux:chart` Pro** (usa KPI cards, `flux:progress` y tablas resumen; si el usuario pide gráficos explícitamente, integra Chart.js ligero por Alpine).
- **Listados CRUD de alta productividad** (`pages::admin.customers.index`, `products.index`, `invoices.index`, `payments.index`):
  - Tabla `flux:table` con columnas ordenables mediante **whitelist** explícita de columnas permitidas (previene SQL injection en `orderBy`).
  - Filtros sincronizados con la URL (`#[Url]`) y búsqueda reactiva (`wire:model.live.debounce.300ms`).
  - Paginación con `flux:pagination` y estados vacíos claros con CTA.
  - Acciones rápidas por fila en `flux:dropdown` + modales `flux:modal` para creación rápida y confirmaciones destructivas/anulaciones con motivo obligatorio.
- **Editor Maestro-Detalle** (`pages::admin.invoices.form`): selección de cliente, almacén, líneas dinámicas (producto, cantidad, precio, descuento, alícuota), cálculo en vivo de subtotales/impuestos y botones *Guardar borrador* vs. *Emitir documento*.
- **Detalle y Kardex** (`pages::admin.products.show`, `invoices.show`): ficha con historial de movimientos, pagos imputados, botón de descarga/impresión y timeline de `audit_logs`.
- **Auditoría y Reportes** (`pages::admin.audit-logs.index`, `reports.index`): visor solo lectura filtrable por actor/entidad/fecha y cola de exportaciones asíncronas.

---

## 7. Integridad, Seguridad y Rendimiento

- **Aislamiento multi-tenant absoluto:** toda consulta, búsqueda, exportación y validación `Rule::exists(...)` / `Rule::unique(...)` DEBE incluir `where('team_id', $team->id)`. Un ID válido de otro `Team` debe devolver `403` o `404`, nunca revelar datos.
- **Cero borrado físico en registros financieros/contables:** documentos emitidos, pagos y movimientos de stock solo se corrigen mediante anulación o contra-asiento.
- **Exportaciones seguras:** nunca generes CSV de 50.000 filas de forma síncrona en Livewire; usa `ShouldQueue` + `cursor()` / `lazyById()` y neutraliza fórmulas de hoja de cálculo (`=`, `+`, `-`, `@` al inicio de celda) para prevenir CSV Injection.
- **Auditoría centralizada:** crea un helper/action `RecordAuditLog` invocado desde las Actions de negocio para registrar actor, IP, estado previo y nuevo estado.

---

## 8. Plan de Implementación Recomendado

1. **Multi-tenancy y permisos:** `BelongsToTeam`, extensión de `TeamRole`/`TeamPermission`, `AuditLog` y `DocumentSequence`.
2. **Maestros solicitados:** migraciones, modelos, factories, Policies y pantallas CRUD (`customers`, `suppliers`, `products`, `warehouses`).
3. **Núcleo transaccional:** `RecordStockMovement`, `GenerateNextDocumentNumber`, `IssueCommercialDocument`, `VoidCommercialDocument`, `RecordPaymentAndAllocate`.
4. **Pantallas operativas:** editor maestro-detalle de documentos, vista de detalle/impresión, panel de caja/pagos y `dashboard` KPI.
5. **Reportes, auditoría y pruebas:** visor `audit_logs`, exportación en cola, suite Pest + `composer test`.

---

## 9. Checklist de Pruebas Obligatorias (Pest v5)

- **Aislamiento multi-tenant:** usuario del Team A no puede ver, editar, emitir, anular ni asociar un cliente/producto/factura perteneciente al Team B (`assertForbidden` / `assertNotFound`).
- **Matriz RBAC:** `Viewer` no puede crear/emitir; `Operator` no puede anular facturas emitidas ni cambiar permisos; `Accountant`/`Admin` sí.
- **Integridad de stock y kardex:** emitir factura descuenta `stock_levels` y crea `stock_movements` (`sale_out`); anular la factura revierte exactamente el saldo (`void_reversal`); impide stock negativo cuando está restringido.
- **Integridad financiera y numeración:** emitir dos facturas asigna números correlativos consecutivos sin duplicados; pagos parciales cambian estado a `partially_paid` y el saldo exacto pasa a `paid`; no permite sobre-imputar un pago mayor al saldo pendiente.
- **Auditoría:** emitir, anular y registrar pagos crean entradas en `audit_logs` con `team_id`, `actor_id` y snapshot de valores.
