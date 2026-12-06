# Instrucciones de Arquitectura y Blueprints Laravel (Antigravity & OpenCode)

Este repositorio sirve como base para construir aplicaciones web sobre **Laravel 13 + Livewire 4 + Flux UI (Free) + Tailwind CSS v4 + Pest 5**.

Cuando el usuario describa la aplicación o módulo que desea construir, **identifica el tipo de aplicación en el catálogo de blueprints y lee el `SKILL.md` correspondiente en `.agents/skills/` ANTES de diseñar tablas, modelos o vistas.**

---

## 1. Catálogo de Blueprints por Tipo de Aplicación

| Tipo de aplicación | Ejemplos / Disparadores | Skill a cargar |
| :--- | :--- | :--- |
| **Delivery y Pedidos** | Delivery de comida, farmacia, súper, PedidosYa, Rappi, Uber Eats, envíos locales, KDS de cocina, repartidores | `.agents/skills/laravel-delivery-app/SKILL.md` |
| **Red Social / Comunidad / Foro** | Estilo Facebook (muro, amigos, grupos, reacciones, chat) o estilo Taringa/Reddit (posts largos, puntos, karma, rangos, categorías, comentarios anidados, moderación) | `.agents/skills/laravel-social-community-app/SKILL.md` |
| **Administrativa / ERP / CRM** | Backoffice, gestión comercial, inventario/stock, ventas, compras, facturación, caja, cuentas corrientes, aprobaciones, reportes, auditoría | `.agents/skills/laravel-admin-erp-app/SKILL.md` |
| **Reservas, Turnos y Citas** | Clínicas, consultorios, barberías, salones, restaurantes/mesas, canchas, salas, agenda por profesional o recurso, lista de espera | `.agents/skills/laravel-booking-appointments-app/SKILL.md` |
| **Arquitectura de `Teams` (Transversal)** | Multi-tenancy, `team_id`, rutas `{current_team}`, roles/permisos de equipo, `team-switcher`, redirecciones de login o desacoplar `Teams` en apps B2C | `.agents/skills/laravel-teams-architecture/SKILL.md` |

> **Regla transversal:** Siempre que el proyecto use `team_id`, rutas bajo `{current_team}`, roles de `Team` o necesite desacoplar las redirecciones de `Teams` (p. ej. Red Social o Delivery consumidor), lee también `.agents/skills/laravel-teams-architecture/SKILL.md`.

### Aplicaciones híbridas
Si el proyecto combina más de un dominio (por ejemplo, **Restaurante con Delivery + Reservas de Mesas**, o **Distribuidora con Sistema Administrativo + Delivery**), lee **todos** los skills involucrados, unifica las entidades compartidas (`User`, `Team`/`Store`/`Location`, `Customer`, `Product`, `Payment`) en un único esquema coherente y evita duplicar tablas.

### Protocolo antes de generar código
Si el usuario no especificó alguno de estos ejes y cambia sustancialmente la arquitectura, pregunta brevemente antes de migrar/codificar:
1. **Alcance multi-tenant:** ¿negocio único o múltiples organizaciones/comercios/sedes (aprovechando `Team`)?
2. **Actores y acceso:** ¿qué roles existen y qué vistas son públicas vs. autenticadas?
3. **Pagos / monetización:** ¿solo registro de estado/efectivo o integración con pasarela (Stripe, Mercado Pago, etc.)?
4. **Tiempo real:** ¿polling ligero con `wire:poll` o WebSockets con Laravel Reverb?
5. **Alcance inicial:** ¿MVP funcional centrado en el flujo principal o módulos completos?

---

## 2. Stack Verificado del Repositorio

- **Runtime y Framework:** PHP `^8.3`, Laravel `^13.17` (`Date::use(CarbonImmutable::class)` activo en `AppServiceProvider`), Fortify `^1.37` (auth, 2FA y Passkeys con `@laravel/passkeys`; **verificación de email desactivada en desarrollo** en `User` y `config/fortify.php`).
- **Frontend:** Livewire `^4.1` (componentes Single-File `⚡`), `livewire/blaze`, Flux UI **Free** `^2.13`, Tailwind CSS `^4.0`, Vite+.
- **Multi-tenancy incluido:** `Team`, `Membership`, `TeamInvitation`, `TeamRole`, `TeamPermission`, middleware `EnsureTeamMembership` y `SetTeamUrlDefaults` con prefijo de ruta `{current_team}`.
- **Calidad:** `laravel/pint` (preset `laravel`), `larastan/larastan` (**nivel 7** en `phpstan.neon`), `pestphp/pest` `^5.3` (`RefreshDatabase` activo en `tests/Feature`).

### Restricción crítica de Flux UI (Edición Free)
Solo utiliza componentes existentes en `livewire/flux` Free:
`avatar`, `badge`, `brand`, `breadcrumbs`, `button`, `callout`, `card`, `checkbox`, `container`, `description`, `dropdown`, `error`, `field`, `fieldset`, `flag`, `footer`, `header`, `heading`, `icon`, `input`, `item`, `label`, `legend`, `link`, `main`, `menu`, `modal`, `navbar`, `navlist`, `navmenu`, `otp`, `pagination`, `profile`, `progress`, `radio`, `select`, `separator`, `sidebar`, `skeleton`, `spacer`, `subheading`, `switch`, `table`, `text`, `textarea`, `toast`, `toggle`, `tooltip`.

**NO uses componentes de Flux Pro** (`flux:chart`, `flux:calendar`, `flux:date-picker`, `flux:editor`, `flux:kanban`, `flux:command`, `flux:tabs`, `flux:autocomplete`). Construye pestañas, calendarios, selectores de fecha o tableros usando Tailwind CSS + Livewire + Alpine.js nativo (o inputs HTML estándar con estilos Flux).

---

## 3. Convenciones Estructurales Obligatorias (Modelo Laravel del Proyecto)

Mantén estrictamente la organización ya presente en este starter kit:

| Capa | Ruta | Reglas y convenciones |
| :--- | :--- | :--- |
| **Modelos** | `app/Models/` | Usa atributos de Laravel 13 (`#[Fillable([...])]`, `#[Hidden([...])]`), método `protected function casts(): array`, `/** @use HasFactory<XFactory> */`, relaciones tipadas con PHPDoc genérico (`HasMany<Child, $this>`, `BelongsTo<Parent, $this>`) y anotaciones `@property` para pasar **PHPStan nivel 7**. |
| **Enums** | `app/Enums/` | Enums backed (`string`) para estados, roles y tipos. Incluye `label(): string`, `color(): string` (colores Flux válidos: `zinc`, `red`, `orange`, `amber`, `yellow`, `lime`, `green`, `emerald`, `teal`, `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`, `fuchsia`, `pink`, `rose`) y métodos de transición (`canTransitionTo`) o permisos. |
| **Actions** | `app/Actions/<Dominio>/` | Una clase por operación de negocio (`CreateOrder`, `PublishPost`, `IssueInvoice`, `CreateBooking`) con método `handle(...)`. Toda escritura que toque más de una tabla o requiera exclusividad debe ir dentro de `DB::transaction(...)` (y `lockForUpdate()` cuando haya contención). |
| **DTOs** | `app/Data/` | `readonly class` para datos de entrada estructurados o proyecciones de vista (como `App\Data\UserTeam`). |
| **Policies** | `app/Policies/` | Toda mutación o lectura sensible debe autorizarse con `Gate::authorize(...)` dentro del componente Livewire o controlador. Nunca confíes solo en ocultar botones en Blade. |
| **Rules & Concerns** | `app/Rules/`, `app/Concerns/` | Extrae validaciones complejas y traits compartidos (p. ej. `BelongsToTeam`, generación de slugs/códigos). |
| **Páginas Livewire 4** | `resources/views/pages/<modulo>/⚡<vista>.blade.php` | Componentes Single-File (`new #[Title('...')] class extends Component { ... }; ?>`). Registra rutas con `Route::livewire('ruta', 'pages::modulo.vista')`. Usa `#[Computed]`, `Flux::toast(...)`, `wire:navigate` y atributos `data-test="..."` en elementos interactivos clave. |
| **Componentes UI** | `resources/views/components/⚡<nombre>.blade.php` | Widgets/modales Livewire reutilizables (`<livewire:nombre />`) o componentes Blade anónimos para presentación pura. |
| **Notificaciones y Jobs** | `app/Notifications/`, `app/Jobs/` | Tareas pesadas (exportaciones, correos masivos, recordatorios, procesamiento de medios) siempre con `ShouldQueue`. |
| **Rutas** | `routes/web.php` y archivos por módulo | Agrupa rutas de tenant bajo `Route::prefix('{current_team}')->middleware(['auth', 'verified', EnsureTeamMembership::class])` cuando la app sea multi-organización. Mantén rutas públicas o de consumidor fuera del prefijo `{current_team}`. |
| **Tests** | `tests/Feature/<Dominio>/` y `tests/Unit/` | Pest v5 con factories y `Livewire::test('pages::modulo.vista')`. Prueba camino feliz, validación, autorización (`assertForbidden`), aislamiento multi-tenant y casos borde/concurrencia. |

---

## 4. Decisiones sobre el Módulo `Teams` Incluido

El starter kit trae `Team` preconfigurado. Adáptalo según el dominio siguiendo en detalle `.agents/skills/laravel-teams-architecture/SKILL.md`:
- **Modo A — Multi-Tenant Estricto (Administrativa / ERP-CRM):** `Team` = Empresa / Organización. Todas las tablas del negocio llevan `team_id` obligatorio y se accede bajo `{current_team}`.
- **Modo B — Híbrido (Reservas y Turnos / Delivery Marketplace):** `Team` = Negocio / Clínica / Comercio. Las rutas de backoffice van bajo `{current_team}`; las rutas públicas de reserva o compra del cliente van fuera del prefijo `{current_team}` (y se ajustan las redirecciones de login/registro para consumidores).
- **Modo C — Desacoplado (Red Social / Comunidad B2C):** El consumidor NO usa `team-switcher` ni prefijo `{current_team}` (`/@{user:username}`, `/c/{community:slug}`, `/p/{post:slug}`). Se conserva el módulo intacto para no romper tests base y se ajustan las respuestas de autenticación (`RedirectsToCurrentTeam` / `*Response.php`).

---

## 5. Invariantes Transversales de Ingeniería

1. **Dinero:** Nunca uses `float` en base de datos ni en cálculos. Almacena importes en enteros menores (`*_cents` en `unsignedBigInteger` / `bigInteger`) o `decimal(12, 2)` operado de forma exacta; calcula siempre subtotales, impuestos, descuentos y totales **en el servidor**.
2. **Fechas y zonas horarias:** Persiste todos los timestamps en **UTC**. Guarda la zona horaria IANA (`America/...`, `Europe/...`) en la entidad de negocio (`Location`, `Store`, `Team`) o usuario y convierte solo al calcular disponibilidad local o al renderizar.
3. **Rendimiento y N+1:** Usa `with(...)`, `withCount(...)`, `withExists(...)`, índices compuestos en claves de consulta frecuentes (`(team_id, status, created_at)`, `(resource_id, starts_at, ends_at)`), y `cursorPaginate()` en feeds o listados grandes.
4. **Seguridad:** Valida siempre en servidor; sanitiza cualquier Markdown/HTML generado por usuarios; protege rutas de autogestión pública con `URL::signedRoute` o tokens hasheados; registra auditoría en operaciones financieras o de moderación.

---

## 6. Verificación Obligatoria al Terminar Cambios

Antes de dar por finalizada cualquier implementación, ejecuta y verifica en verde:

```bash
composer test
```

Esto corre automáticamente:
1. `php artisan config:clear`
2. `vendor/bin/pint --parallel --test` (formateo; corrige con `composer lint`)
3. `vendor/bin/phpstan analyse` (análisis estático nivel 7)
4. `php artisan test` (suite Pest)
