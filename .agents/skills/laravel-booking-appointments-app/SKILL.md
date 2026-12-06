---
name: laravel-booking-appointments-app
description: >-
  Blueprint arquitectónico completo en Laravel 13 + Livewire 4 + Flux UI para sistemas de reservas, turnos y citas (clínicas y consultorios médicos, barberías y salones de belleza, restaurantes y mesas, canchas, salas, servicios profesionales). Cubre motor de disponibilidad por slots, buffers, zonas horarias IANA, prevención de doble reserva bajo concurrencia, autogestión por enlace firmado, lista de espera y recordatorios idempotentes. Usar cuando el usuario pida construir un sistema de turnos, reservas, citas o agenda online.
---

# Blueprint: Sistema de Reservas, Turnos y Citas (Laravel 13 + Livewire 4 + Flux UI)

Lee este documento junto con `AGENTS.md` y `.agents/skills/laravel-teams-architecture/SKILL.md` (**Modo B — Híbrido**: backoffice bajo `{current_team}` + portal público `/book/{location:slug}` fuera de `{current_team}`, `BelongsToTeam`, blindaje anti-IDOR y Jobs/recordatorios pasando `current_team` explícitamente) antes de crear migraciones, modelos o pantallas.

---

## 1. Modalidades del Dominio (Identificar al inicio)

El modelo `Location` + `Resource` + `Service` + `Availability` + `Booking` resuelve los tres casos sin reescribir la arquitectura:

1. **Citas 1-a-1 con profesional** (clínicas, médicos, psicólogos, barberías, estudios): `Resource` = Profesional (`capacity = 1`). Soporta elección de profesional específico o *"Cualquier profesional disponible"*.
2. **Reserva de espacios o activos** (canchas deportivas, salas de reuniones, consultorios, equipos): `Resource` = Cancha/Sala (`capacity = 1`, duración fija o bloques de 60/90 min).
3. **Capacidad grupal / Mesas** (restaurantes con `party_size`, clases grupales, tours): `Resource` = Mesa (con `min_capacity`/`max_capacity`) o Clase (`capacity = N`), validando la suma de `party_size` activos en la franja horaria.

---

## 2. Actores, Roles e Integración con `Team`

- **`Team` = Negocio / Clínica / Restaurante / Estudio** (permite múltiples sedes `Location` dentro del mismo `Team`).
- **Backoffice bajo `/{current_team}/...`** (`auth`, `verified`, `EnsureTeamMembership`):
  - `Owner` / `Admin`: configura sedes, servicios, recursos, reglas de horario, feriados, políticas de cancelación/seña y reportes.
  - `Receptionist` / `Staff`: gestiona la agenda global, crea turnos manuales (`phone`/`walk_in`), registra `check-in`, cancelaciones y lista de espera.
  - `Provider` (profesional vinculado a `resources.user_id`): consulta y gestiona su propia agenda y marca turnos como completados o `no_show`.
- **Cliente final (rutas públicas sin prefijo `{current_team}`):**
  - Puede reservar **sin obligación de crear cuenta** (guest booking) o autenticado.
  - Recibe confirmación con código de referencia y un enlace firmado (`URL::signedRoute`) para ver, reprogramar o cancelar su reserva dentro de la ventana permitida.

---

## 3. Modelo de Datos y Migraciones (`database/migrations/` y `app/Models/`)

> **Regla de Oro de Zonas Horarias:** Almacena TODOS los `starts_at`, `ends_at` y `buffer_ends_at` en **UTC** (`timestamp`). Guarda la zona horaria IANA (`America/Argentina/Buenos_Aires`, `America/Mexico_City`, `Europe/Madrid`) en `locations.timezone` y convierte exclusivamente al calcular los slots de un día local y al mostrar horas al usuario.

### 3.1 Sedes, Recursos y Servicios
- **`locations`**: `id`, `team_id` (FK `teams`), `name`, `slug` (unique), `timezone` (string IANA obligatorio), `address`, `phone`, `email`, `slot_interval_minutes` (`unsignedSmallInteger` default `15`), `min_advance_minutes` (`unsignedInteger` default `60`), `max_advance_days` (`unsignedSmallInteger` default `60`), `cancellation_window_hours` (`unsignedSmallInteger` default `24`), `is_active`, timestamps, `softDeletes`.
- **`resources`**: `id`, `team_id`, `location_id` (FK `locations`), `user_id` (`nullable` FK `users` cuando el recurso es un profesional con login), `type` (`ResourceType`: `staff`/`room`/`table`/`court`/`equipment`), `name`, `bio_or_description` (`nullable`), `avatar_path` (`nullable`), `min_capacity` (`unsignedSmallInteger` default `1`), `max_capacity` (`unsignedSmallInteger` default `1`), `color` (`string` para la agenda), `is_active`, `sort_order`, timestamps, `softDeletes`.
- **`services`**: `id`, `team_id`, `name`, `slug`, `description`, `duration_minutes` (`unsignedSmallInteger`), `buffer_before_minutes` (`unsignedSmallInteger` default `0`), `buffer_after_minutes` (`unsignedSmallInteger` default `0`), `price_cents` (`unsignedBigInteger` default `0`), `deposit_cents` (`unsignedBigInteger` default `0`), `max_capacity` (`unsignedSmallInteger` default `1`), `requires_confirmation` (`boolean` default `false`), `is_public` (`boolean` default `true`), `is_active`, `sort_order`, timestamps, `softDeletes`. Unique `(team_id, slug)`.
- **`resource_service`** (pivote): `resource_id`, `service_id`, `custom_duration_minutes` (`nullable`), `custom_price_cents` (`nullable`). Primary `(resource_id, service_id)`.

### 3.2 Reglas de Disponibilidad y Excepciones
- **`availability_rules`** (horarios semanales recurrentes): `id`, `team_id`, `resource_id` (FK `resources`), `day_of_week` (`0 = domingo .. 6 = sábado`), `start_time` (`time`, hora local de la sede), `end_time` (`time`, hora local), `effective_from` (`nullable date`), `effective_until` (`nullable date`). Permite múltiples franjas el mismo día (ej. `09:00-13:00` y `15:00-19:00`). Índice `(resource_id, day_of_week)`.
- **`availability_overrides`** (feriados, vacaciones, bloqueos o aperturas extraordinarias): `id`, `team_id`, `location_id` (FK `locations`), `resource_id` (`nullable` FK `resources`; si es `null` aplica a toda la sede), `date` (`date`), `is_closed` (`boolean` default `true`), `start_time` (`nullable time`), `end_time` (`nullable time`), `reason` (`nullable string`). Índice `(location_id, resource_id, date)`.

### 3.3 Clientes, Reservas, Lista de Espera y Recordatorios
- **`customers`**: `id`, `team_id`, `user_id` (`nullable` FK `users`), `name`, `email`, `phone`, `notes` (`nullable text`, ej. alergias, preferencias), `no_show_count` (`unsignedSmallInteger` default `0`), `is_blocked` (`boolean` default `false`), timestamps, `softDeletes`. Índice `(team_id, email)` y `(team_id, phone)`.
- **`bookings`**:
  - Identificación: `id`, `ulid` (unique), `reference_code` (unique corto legible, ej. `TRN-8492`), `team_id`, `location_id`, `resource_id`, `service_id`, `customer_id`.
  - Intervalo UTC (semiabierto `[effective_starts_at, buffer_ends_at)`): `effective_starts_at` (`timestamp` = `starts_at - buffer_before`), `starts_at` (`timestamp`, inicio visible al cliente), `ends_at` (`timestamp` = `starts_at + duration`), `buffer_ends_at` (`timestamp` = `ends_at + buffer_after`).
  - Operación y montos: `party_size` (`unsignedSmallInteger` default `1`), `status` (`BookingStatus`), `source` (`BookingSource`: `public_web`/`admin`/`phone`/`walk_in`), `price_cents`, `deposit_cents`, `paid_cents` (`unsignedBigInteger` default `0`), `customer_notes` (`nullable text`), `internal_notes` (`nullable text`).
  - Ciclo de vida: `confirmed_at`, `checked_in_at`, `completed_at`, `cancelled_at`, `cancellation_reason`, `cancelled_by_id` (`nullable`), `rescheduled_from_id` (`nullable` FK `bookings`), `manage_token_hash` (`nullable string(64)`), timestamps.
  - **Índice crítico de disponibilidad:** `(resource_id, status, effective_starts_at, buffer_ends_at)` y `(team_id, location_id, starts_at)`.
- **`booking_status_events`**: `id`, `booking_id`, `from_status` (`nullable`), `to_status`, `actor_id` (`nullable`), `note` (`nullable`), `created_at`.
- **`waitlist_entries`**: `id`, `team_id`, `location_id`, `service_id`, `resource_id` (`nullable`), `customer_id`, `preferred_date` (`date`), `preferred_start_time` (`nullable time`), `preferred_end_time` (`nullable time`), `party_size` (`unsignedSmallInteger` default `1`), `status` (`waiting`/`notified`/`booked`/`expired`), `notified_at`, `expires_at`, timestamps.
- **`booking_reminders`** (garantiza idempotencia en envíos): `id`, `booking_id`, `channel` (`email`/`sms`/`whatsapp`), `reminder_type` (`24h_before`/`2h_before`/`confirmation`), `sent_at`. Unique `(booking_id, channel, reminder_type)`.

---

## 4. Enums y Máquina de Estados (`app/Enums/`)

Implementa `BookingStatus: string` con `label()`, `color()`, `blocksAvailability(): bool` y `canTransitionTo(self $next): bool`:

- **Estados que BLOQUEAN agenda (`blocksAvailability() === true`):** `pending`, `confirmed`, `checked_in`, `in_progress`.
- **Estados que LIBERAN agenda (`blocksAvailability() === false`):** `completed`, `cancelled`, `no_show`, `rescheduled`.

```text
pending ──▶ confirmed ──▶ checked_in ──▶ in_progress ──▶ completed
   │            │              │
   ├────────────┴──────────────┴──▶ cancelled (libera slot y avisa a waitlist)
   │            ├──▶ no_show (incrementa customers.no_show_count)
   └────────────┴──▶ rescheduled (crea o actualiza franja de forma atómica)
```

Otros enums: `ResourceType`, `BookingSource` (`public_web`, `admin`, `phone`, `walk_in`), `WaitlistStatus`.

---

## 5. Motor de Disponibilidad y Prevención de Doble Reserva (`app/Actions/Booking/`)

### 5.1 `GenerateAvailableSlots` (Retorna `Collection<int, TimeSlot>`)
DTO `app/Data/Booking/TimeSlot.php`: `readonly class TimeSlot(CarbonImmutable $startsAtUtc, CarbonImmutable $endsAtUtc, string $localStartLabel, string $localEndLabel, int $resourceId, int $remainingCapacity)`.

Algoritmo exacto para una fecha local `$date` en `$location->timezone`:
1. Resuelve la duración efectiva (`pivot.custom_duration_minutes ?? service.duration_minutes`), `buffer_before_minutes` y `buffer_after_minutes`.
2. Comprueba `availability_overrides` para `$date`: primero del recurso, luego global de sede (`resource_id = null`). Si `is_closed = true`, devuelve colección vacía; si define horario especial, reemplaza las reglas semanales de ese día.
3. Si no hay override, carga `availability_rules` del `day_of_week` local vigentes (`effective_from`/`effective_until`).
4. Convierte los límites del día local a UTC (usando `CarbonImmutable::createFromFormat(..., $location->timezone)->utc()`) y carga en **una sola consulta** todos los `bookings` del recurso cuyo `status` tenga `blocksAvailability() === true` y se solapen con el día.
5. Recorre cada franja en pasos de `$location->slot_interval_minutes` generando candidatos `[slotStart, slotEnd)` y su intervalo bloqueante `[effectiveStart, bufferEnd)`:
   - Descarta candidatos anteriores a `now()->addMinutes($location->min_advance_minutes)` o posteriores a `now()->addDays($location->max_advance_days)`.
   - Verifica solapamiento con fórmula de intervalo semiabierto: `existing.effective_starts_at < candidate.buffer_ends_at && existing.buffer_ends_at > candidate.effective_starts_at`.
   - En modo 1-a-1: cualquier solapamiento descarta el slot.
   - En modo capacidad grupal: suma `party_size` de reservas solapadas y verifica `occupied + requestedPartySize <= min(resource.max_capacity, service.max_capacity)`.
6. Si el usuario eligió *"Cualquier profesional disponible"*, combina los slots de todos los recursos habilitados para el servicio y deduplica por hora de inicio eligiendo el recurso con menor carga del día.

### 5.2 `CreateBooking` (Anti Double-Booking Obligatorio)
Nunca confíes en que un slot "seguía libre" cuando el usuario abrió el formulario hace 3 minutos:
1. Abre `DB::transaction(...)`.
2. Adquiere lock pesimista sobre el recurso: `Resource::query()->whereKey($resourceId)->lockForUpdate()->firstOrFail()`.
3. Valida que el recurso pertenezca a `$location` y ofrezca `$service`, que el cliente no esté bloqueado (`customers.is_blocked`), y que el horario caiga dentro de la disponibilidad vigente (reglas + overrides + anticipación).
4. **Re-verifica colisiones en base de datos dentro de la transacción** (`Booking::where('resource_id', $resourceId)->blocking()->overlapping($effectiveStartsAt, $bufferEndsAt)->exists()` o suma de `party_size`). Si hay colisión, lanza `SlotUnavailableException` y muestra mensaje claro en Livewire refrescando los horarios disponibles.
5. Inserta `bookings`, primer `booking_status_events` y envía `BookingConfirmedNotification` en cola con enlace firmado de autogestión.
> *Nota PostgreSQL:* Si el proyecto usa PostgreSQL en producción, se puede reforzar además con un constraint `EXCLUDE USING gist` sobre `tstzrange(effective_starts_at, buffer_ends_at)`.

### 5.3 Otras Actions Obligatorias
- **`RescheduleBooking`**: dentro de `DB::transaction`, bloquea los `Resource` involucrados **ordenados por `id` ascendente** (previene deadlocks si cambia de recurso), verifica disponibilidad en el nuevo horario excluyendo el propio `$booking->id`, actualiza el intervalo (o crea enlace `rescheduled_from_id`), registra `booking_status_events` y limpia `booking_reminders` pendientes para volver a programar recordatorios.
- **`CancelBooking`**: si es iniciado por el cliente, verifica `now()->diffInHours($booking->starts_at, false) >= $location->cancellation_window_hours` (el staff/admin puede anular fuera de ventana con motivo); marca `cancelled`, registra evento y despacha `NotifyWaitlistForFreedSlot` en cola.
- **`CheckInBooking` & `MarkNoShow`**: actualiza estado, timestamps y (en `no_show`) incrementa atómicamente `customers.no_show_count`.
- **`DispatchDueReminders`**: comando programado en `routes/console.php` (cada 10-15 min) que busca reservas confirmadas próximas (24h / 2h) que NO tengan registro en `booking_reminders` para ese canal/tipo, inserta el registro con `firstOrCreate` y encola la notificación.

---

## 6. Estructura de Rutas y Páginas Livewire 4 (`⚡`) + Flux UI Free

### Rutas públicas de reserva (`routes/booking.php`)
- `GET /book/{location:slug}` → `pages::booking.public-wizard`: asistente en pasos claros (1. Servicio y cantidad → 2. Profesional o "Cualquiera" → 3. Selector de fecha con calendario ligero hecho en Tailwind + grilla de horarios disponibles → 4. Datos del cliente y resumen con zona horaria visible).
- `GET /book/manage/{booking:ulid}` (`middleware('signed')`) → `pages::booking.manage`: ver detalles de la reserva, descargar `.ics` (calendario iCalendar), reprogramar o cancelar si está dentro de la ventana permitida.

### Rutas de backoffice (`/{current_team}/...` con `EnsureTeamMembership`)
- `agenda` → `pages::booking.agenda`: vista diaria (columnas = recursos, filas = franjas horarias en CSS Grid Tailwind) y vista lista/semanal con filtro por sede, recurso y estado. **No uses `flux:calendar` ni `flux:date-picker` Pro**; construye la grilla con Tailwind CSS + Livewire y usa `flux:modal` para crear reserva manual (`walk_in`/teléfono), ver detalles, hacer `check-in`, reprogramar o cancelar.
- `services` → `pages::booking.services-index`: CRUD de servicios con duración, buffers, precio/seña y asignación a recursos.
- `resources` → `pages::booking.resources-index` y `resources/{resource}/availability`: gestión de profesionales/salas/mesas, reglas semanales y feriados/bloqueos (`availability_overrides`).
- `customers` → `pages::booking.customers-index`: directorio de clientes con historial de visitas, contador de `no_show` y bloqueo opcional.
- `waitlist` → `pages::booking.waitlist-index`: lista de espera con botón rápido para convertir en reserva.

---

## 7. Plan de Implementación Recomendado

1. **Esquema y dominio:** migraciones (`locations`, `resources`, `services`, `resource_service`, `availability_rules`, `availability_overrides`, `customers`, `bookings`, `booking_status_events`, `waitlist_entries`, `booking_reminders`), Enums, Modelos con `BelongsToTeam` y factories.
2. **Motor de agenda:** DTO `TimeSlot`, `GenerateAvailableSlots`, `CreateBooking`, `RescheduleBooking`, `CancelBooking`, `MarkNoShow` y `BookingPolicy`.
3. **Flujo público:** `pages::booking.public-wizard`, `pages::booking.manage` (con `signed` URL y exportación `.ics`) y notificaciones por correo.
4. **Backoffice operativo:** `pages::booking.agenda` (grilla por recurso + modal rápido), gestión de servicios, recursos y disponibilidad/feriados.
5. **Automatizaciones y calidad:** comando programado `bookings:send-reminders`, lista de espera, suite Pest + `composer test`.

---

## 8. Checklist de Pruebas Obligatorias (Pest v5)

- **Generación de slots:** respeta reglas semanales, horarios partidos, `buffer_before`/`buffer_after`, feriados globales y bloqueos por recurso, `min_advance_minutes`, `max_advance_days` y conversión exacta con `location.timezone` (UTC en DB vs. hora local).
- **Prevención de doble reserva:** rechaza solapamientos exactos, parciales al inicio, parciales al final, contenidos y solapamientos dentro del buffer; en modo grupal rechaza cuando supera `max_capacity`.
- **Liberación de agenda:** cancelar o marcar `no_show` vuelve a habilitar exactamente ese horario en `GenerateAvailableSlots`.
- **Ventana de cancelación y autogestión:** rechaza cancelación pública fuera de `cancellation_window_hours` y rechaza acceso a `/book/manage/{booking}` con firma inválida (`403`); permite cancelación al admin con motivo.
- **Reprogramación atómica:** mantiene el turno original intacto si el nuevo horario choca con otra reserva.
- **Recordatorios idempotentes:** ejecutar `bookings:send-reminders` dos veces consecutivas solo envía **una** notificación por reserva y tipo.
- **Aislamiento multi-tenant:** un equipo no puede ver ni modificar sedes, recursos ni reservas de otro `Team`.
