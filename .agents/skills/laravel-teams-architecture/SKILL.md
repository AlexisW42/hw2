---
name: laravel-teams-architecture
description: >-
  Guía técnica definitiva para usar, extender, aislar, probar o desacoplar el sistema de Teams (multi-tenancy) incluido en este starter kit Laravel 13 + Livewire 4 + Flux UI + Fortify. Cubre modos de uso (multi-tenant estricto, híbrido backoffice/público y B2C desacoplado), trait BelongsToTeam, EnsureTeamMembership con rol mínimo, blindaje contra IDOR en route model binding y team-switcher, prevención de N+1 en permisos, redirecciones de Fortify, Jobs en cola y la trampa de URL::defaults en tests Pest. Usar SIEMPRE que se diseñen tablas con team_id, rutas bajo {current_team}, permisos de equipo o cuando se adapte el flujo de login/registro de Teams.
---

# Arquitectura e Implementación de `Teams` (Starter Kit Laravel 13 + Livewire 4)

Lee este documento junto con `AGENTS.md` y el blueprint de dominio correspondiente antes de crear tablas multi-tenant, políticas de acceso, rutas `{current_team}` o cambios en el flujo de autenticación.

---

## 1. Inventario Exacto de lo que ya Incluye el Starter Kit

No dupliques ni reinventes piezas ya presentes en el proyecto:

| Pieza | Ruta real en el repo | Qué hace hoy |
| :--- | :--- | :--- |
| **Modelos** | `app/Models/Team.php`, `Membership.php`, `TeamInvitation.php` | `Team` usa `slug` como `routeKeyName`, `SoftDeletes` y `is_personal`. `Membership` apunta a `team_members` y castea `role` a `TeamRole`. `TeamInvitation` usa `code` (64 chars) como `routeKeyName`. |
| **Trait en `User`** | `app/Concerns/HasTeams.php` | Provee `teams()`, `ownedTeams()`, `teamMemberships()`, `currentTeam()`, `personalTeam()`, `switchTeam()`, `belongsToTeam()`, `isCurrentTeam()`, `ownsTeam()`, `teamRole()`, `hasTeamPermission()`, `toUserTeams()`, `toTeamPermissions()`, `fallbackTeam()`. |
| **Roles y Permisos** | `app/Enums/TeamRole.php`, `app/Enums/TeamPermission.php` | `Owner` (nivel 3), `Admin` (nivel 2), `Member` (nivel 1). Permisos: `team:update`, `team:delete`, `member:add`, `member:update`, `member:remove`, `invitation:create`, `invitation:cancel`. |
| **Autorización** | `app/Policies/TeamPolicy.php` | Protege CRUD de equipos, miembros e invitaciones; impide borrar o abandonar un equipo personal y que un `Owner` abandone su equipo. |
| **Middlewares** | `app/Http/Middleware/EnsureTeamMembership.php`, `SetTeamUrlDefaults.php` | `SetTeamUrlDefaults` corre globalmente en el grupo `web` y rellena `URL::defaults(['current_team' => ..., 'team' => ...])`. `EnsureTeamMembership` valida membresía (`403`), admite rol mínimo opcional y sincroniza `current_team_id` cuando el usuario entra a otro equipo suyo por URL. |
| **Redirecciones Auth** | `app/Http/Responses/Concerns/RedirectsToCurrentTeam.php` y las 5 `*Response.php` | `LoginResponse`, `RegisterResponse`, `TwoFactorLoginResponse`, `PasskeyLoginResponse` y `VerifyEmailResponse` redirigen a `/{team->slug}` + `Fortify::redirects(...)` (`/dashboard`). |
| **Onboarding y Scheduler** | `app/Actions/Fortify/CreateNewUser.php`, `app/Actions/Teams/CreateTeam.php`, `routes/console.php` | Al registrarse, crea un equipo personal (`is_personal: true`) y lo deja activo. `routes/console.php` purga invitaciones expiradas diariamente. |
| **UI incluida** | `resources/views/components/⚡team-switcher.blade.php`, `⚡create-team-modal.blade.php`, `resources/views/pages/teams/⚡*.blade.php` | Selector en sidebar, creación rápida, gestión de miembros/invitaciones en `settings/teams`. |

---

## 2. Elige el Modo de Uso de `Teams` Según la App

Define desde el inicio en cuál de los 3 modos operará el proyecto:

### Modo A — Multi-Tenant Estricto (Administrativa / ERP / CRM / SaaS B2B)
- `Team` = Empresa / Organización / Estudio.
- **Todas** las tablas de dominio llevan `team_id` obligatorio.
- **Todas** las rutas operativas viven bajo `Route::prefix('{current_team}')->middleware(['auth', EnsureTeamMembership::class])`.
- Se mantienen intactos `RedirectsToCurrentTeam`, `team-switcher` y el grupo `settings/teams`.

### Modo B — Híbrido: Backoffice con `Team` + Portal Público/Consumidor sin `Team` (Reservas, Delivery)
- `Team` = Negocio / Clínica / Restaurante / Comercio.
- El panel administrativo/operativo vive bajo `/{current_team}/...` (ej. `/{current_team}/agenda`, `/{current_team}/merchant/orders`).
- Las rutas del cliente final van **fuera** del prefijo `{current_team}` (ej. `/`, `/stores/{store:slug}`, `/orders/{order:ulid}`, `/book/{location:slug}`).
- **Ajuste crítico de autenticación en Modo B:** si un usuario consumidor final inicia sesión o se registra (sin haber elegido entrar al backoffice de un comercio/clínica), **NO** debe aterrizar en `/{team}/dashboard` si no opera un negocio.
  - Solución limpia: adapta `LoginResponse`, `RegisterResponse`, `TwoFactorLoginResponse` y `PasskeyLoginResponse` para que:
    1. Respeten `redirect()->intended(...)` primero (ej. si venía del checkout o de un enlace de backoffice).
    2. Si el usuario es operador de un negocio/comercio (o tiene rol operativo), redirijan a su backoffice `/{team->slug}/...`; si es consumidor final, redirijan a `/` (o `/orders` / home pública).
  - En layouts públicos de consumidor, **NO incluyas** `<livewire:team-switcher />` ni `<livewire:create-team-modal />`.

### Modo C — Desacoplado (Red Social / Comunidad B2C tipo Facebook o Taringa)
- Los usuarios interactúan con perfil propio (`/@{user:username}`), feed global (`/`), comunidades (`/c/{community:slug}`) y posts (`/p/{post:slug}`). No necesitan `Teams` ni URLs con `{current_team}`.
- **Cómo desacoplar limpiamente sin romper la infraestructura base:**
  1. **No borres** las tablas ni el módulo `Teams` salvo que el usuario pida eliminarlo explícitamente (así los tests existentes siguen pasando).
  2. Crea un layout dedicado para consumidor (`resources/views/layouts/social.blade.php`) sin `<livewire:team-switcher />`.
  3. Reemplaza el destino por defecto en `LoginResponse`, `RegisterResponse`, `TwoFactorLoginResponse` y `PasskeyLoginResponse` (o `config/fortify.php` `'home'`) para redirigir a `/` o `route('feed')` en lugar de `/{team->slug}/dashboard`.
  4. Actualiza las aserciones de redirección en `tests/Feature/Auth/` (`AuthenticationTest`, `RegistrationTest`, `TwoFactorChallengeTest`) si cambias el destino post-login.

---

## 3. Modelado Multi-Tenant y Trait `BelongsToTeam`

En Modo A y Modo B, crea `app/Concerns/BelongsToTeam.php` y úsalo en todo modelo perteneciente a un tenant:

```php
<?php

namespace App\Concerns;

use App\Models\Team;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

/**
 * @mixin Model
 * @property int $team_id
 */
trait BelongsToTeam
{
    /**
     * @return BelongsTo<Team, $this>
     */
    public function team(): BelongsTo
    {
        return $this->belongsTo(Team::class);
    }

    /**
     * @param  Builder<static>  $query
     * @return Builder<static>
     */
    public function scopeForTeam(Builder $query, Team|int $team): Builder
    {
        $teamId = $team instanceof Team ? $team->id : $team;

        return $query->where($this->qualifyColumn('team_id'), $teamId);
    }

    public function belongsToTeam(Team|int $team): bool
    {
        $teamId = $team instanceof Team ? $team->id : $team;

        return $this->team_id === $teamId;
    }
}
```

### Reglas de diseño de base de datos y scopes
1. **Prefiere `scopeForTeam($team)` explícito sobre Global Scopes automáticos basados en `Auth::user()`:**
   - Un Global Scope que lee `Auth::user()?->current_team_id` falla o filtra silenciosamente mal en **Jobs en cola, comandos Artisan, Webhooks, rutas públicas de reserva/delivery y seeders** donde no hay usuario autenticado.
   - Si aun así necesitas un Global Scope en un módulo puramente autenticado, aplica un contexto explícito (`CurrentTeamContext`) y documenta dónde usar `withoutGlobalScopes()`.
2. **Índices y unicidad SIEMPRE compuestos con `team_id`:**
   - Nunca hagas `$table->string('sku')->unique()` ni `$table->string('code')->unique()` en tablas de tenant. Usa `$table->unique(['team_id', 'sku'])`.
   - Coloca `team_id` al principio de los índices compuestos de consulta: `$table->index(['team_id', 'status', 'created_at'])`.
3. **Política de `onDelete` en `team_id`:**
   - Tablas operativas descartables: `->constrained()->cascadeOnDelete()`.
   - Tablas financieras/fiscales/auditoría (`invoices`, `payments`, `stock_movements`, `audit_logs`): `->constrained()->restrictOnDelete()` (recuerda que `Team` usa `SoftDeletes`, por lo que borrar un equipo en UI hace soft delete y preserva el histórico).

---

## 4. Rutas, `EnsureTeamMembership` y Blindaje contra IDOR

### 4.1 Middleware con rol mínimo incorporado
`EnsureTeamMembership` ya acepta un rol mínimo como argumento (usa `TeamRole::isAtLeast()`):

```php
Route::prefix('{current_team}')
    ->middleware(['auth', EnsureTeamMembership::class])
    ->group(function () {
        // Cualquier miembro del equipo
        Route::livewire('dashboard', 'pages::admin.dashboard')->name('dashboard');

        // Solo Admin o Owner
        Route::middleware(EnsureTeamMembership::class.':admin')->group(function () {
            Route::livewire('audit-logs', 'pages::admin.audit-logs.index')->name('audit-logs.index');
        });
    });
```

> **Nota sobre verificación de email:** Mientras `User` no implemente `MustVerifyEmail` (etapa de desarrollo), el middleware `verified` es un no-op. Puedes conservarlo o dejar `['auth', EnsureTeamMembership::class]`; si agregas `verified`, reactivar verificación en producción será automático.

### 4.2 Trampa crítica: Route Model Binding + `team-switcher` en páginas de detalle
Observa cómo funciona [⚡team-switcher.blade.php](file:///home/david/repos/hw2/resources/views/components/%E2%9A%A1team-switcher.blade.php): cuando el usuario cambia de `equipo-a` a `equipo-b` estando en `/equipo-a/invoices/42`, el componente redirige a `/equipo-b/invoices/42`.

**Reglas obligatorias en TODA vista de detalle y acción Livewire bajo `{current_team}`:**
1. **Valida pertenencia en `mount()` antes de exponer datos:**
   ```php
   public function mount(Invoice $invoice): void
   {
       $team = $this->currentTeam;

       abort_unless($invoice->belongsToTeam($team), 404);
       Gate::authorize('view', [$invoice, $team]);

       $this->invoice = $invoice;
   }
   ```
   *Por qué `404` y no `403` al no pertenecer al team:* evita filtrar si el ID `42` existe en otro tenant y maneja con elegancia el cambio de equipo desde `team-switcher`.
2. **Nunca confíes en un ID recibido desde el cliente en acciones Livewire:**
   En lugar de `Invoice::findOrFail($invoiceId)`, usa SIEMPRE:
   ```php
   $invoice = Invoice::forTeam($this->currentTeam)->findOrFail($invoiceId);
   Gate::authorize('void', [$invoice, $this->currentTeam]);
   ```
3. **Helper tipado para PHPStan nivel 7 en componentes Livewire:**
   `Auth::user()->currentTeam` devuelve `Team|null`, lo que falla en Larastan nivel 7 si se pasa donde se espera `Team`. Usa una propiedad computada (o trait `InteractsWithCurrentTeam` en `app/Concerns/`):
   ```php
   #[Computed]
   public function currentTeam(): Team
   {
       $team = Auth::user()?->currentTeam;

       abort_if(! $team instanceof Team, 403);

       return $team;
   }
   ```

### 4.3 Validación segura de claves foráneas y unicidad
Toda regla `exists` o `unique` sobre tablas del tenant DEBE filtrar por `team_id` para impedir que un usuario asocie un `customer_id` o `product_id` del Team B en un formulario del Team A:

```php
'customer_id' => [
    'required',
    Rule::exists('customers', 'id')
        ->where('team_id', $team->id)
        ->whereNull('deleted_at'),
],
'sku' => [
    'required',
    'string',
    'max:64',
    Rule::unique('products', 'sku')
        ->where('team_id', $team->id)
        ->ignore($product?->id),
],
```

---

## 5. Extensión de Roles, Permisos y Prevención de N+1

### 5.1 Cómo extender `TeamRole` y `TeamPermission` sin romper tests existentes
- **Conserva siempre** los casos `Owner`, `Admin` y `Member` en `TeamRole` y los 7 permisos originales en `TeamPermission` (los tests de `tests/Feature/Teams/` dependen de ellos).
- Al añadir nuevos roles de dominio (ej. `Accountant`, `Operator`, `Receptionist`, `Viewer`):
  1. Agrega los permisos nuevos en `TeamPermission` (convención `recurso:accion`, ej. `invoice:issue`, `invoice:void`, `booking:manage`).
  2. Actualiza `TeamRole::label()`, `permissions()`, `level()` y `assignable()`.
  3. **Regla importante sobre jerarquía vs. permisos:** `TeamRole::isAtLeast()` asume una jerarquía lineal (`Owner > Admin > ... > Member`). Si tu app tiene roles **paralelos** (ej. `Accountant` y `WarehouseOperator`, donde ninguno engloba al otro), **NO uses `EnsureTeamMembership:role` ni `isAtLeast()`** para esos módulos; autoriza siempre por **`TeamPermission` explícito** dentro de la `Policy` (`$user->hasTeamPermission($team, TeamPermission::IssueInvoice)`).
- Al añadir permisos propios del dominio, mantén `TeamPermissions` DTO limpio (o crea DTOs de permisos por módulo, ej. `App\Data\BillingPermissions`).

### 5.2 Evita N+1 al evaluar permisos en tablas y listados
`HasTeams::teamRole($team)` ejecuta una consulta SQL a `team_members` en cada invocación.
- **MAL (causa N+1):** llamar `@if(auth()->user()->hasTeamPermission($team, ...))` dentro de un `@foreach ($this->invoices as $invoice)`.
- **BIEN:** calcula el rol y los permisos **una sola vez** en `#[Computed]` dentro del componente Livewire (o en un DTO de permisos cargado una vez):
  ```php
  #[Computed]
  public function role(): ?TeamRole
  {
      return Auth::user()?->teamRole($this->currentTeam);
  }

  #[Computed]
  public function canVoidInvoices(): bool
  {
      return $this->role?->hasPermission(TeamPermission::VoidInvoice) ?? false;
  }
  ```

---

## 6. Jobs en Cola, Notificaciones, Comandos y Webhooks

Fuera de una petición HTTP autenticada (`ShouldQueue`, `artisan`, cron, webhooks):
- `Auth::user()` es `null`.
- `SetTeamUrlDefaults` **NO se ejecuta**, por lo que `URL::defaults(['current_team' => ...])` está vacío.

**Reglas obligatorias:**
1. Pasa siempre `int $teamId` (o `Team $team` con `SerializesModels`) en el constructor del Job/Notification/Mailable.
2. En cualquier llamada a `route(...)` hacia una ruta bajo `{current_team}` dentro de un correo, notificación o Job, pasa explícitamente `current_team`:
   ```php
   route('invoices.show', [
       'current_team' => $team->slug,
       'invoice' => $invoice,
   ]);
   ```
3. En comandos programados que recorren múltiples tenants, procesa por lotes (`Team::query()->chunkById(100, ...)`) y aísla cada iteración para que un error en un equipo no detenga a los demás.

---

## 7. Equipo Personal (`is_personal`) e Invitaciones

El starter kit crea un equipo personal al registrar cada usuario (`CreateNewUser`). Decide explícitamente cómo tratarlo:
- **Apps donde cada usuario arranca su propio espacio** (ERP pyme, consultorio individual, comercio): el equipo personal sirve como primer espacio listo para usar (el usuario puede renombrarlo en `settings/teams` o crear equipos adicionales).
- **Apps donde un empleado se registra desde una invitación (`?invitation=<code>`):** el starter kit ya muestra el banner en login/registro (`FortifyServiceProvider::teamInvitation()`) y permite aceptar invitaciones desde `pending-invitations-modal`. Si el negocio requiere aceptación automática tras el registro por invitación, impleméntalo en `CreateNewUser` verificando que el email coincida con la invitación pendiente y no expirada, marcando `accepted_at`, adjuntando el usuario al equipo invitado y ejecutando `$user->switchTeam($invitedTeam)`.
- **Regla inmutable del starter kit:** nunca permitas borrar ni abandonar un equipo con `is_personal = true`, ni dejar a un usuario con `current_team_id` apuntando a un equipo al que ya no pertenece (usa `$user->fallbackTeam($team)`).

---

## 8. Testing Multi-Tenant en Pest v5 (y la Trampa de `URL::defaults`)

### 8.1 Trampa crítica de `UserFactory` + `URL::defaults`
En `database/factories/UserFactory.php`, el callback `afterCreating` crea un equipo personal y llama `$user->switchTeam($team)`, lo que ejecuta `URL::defaults(['current_team' => $team->slug])`.

**Consecuencia en tests con 2 o más usuarios:**
```php
// ¡CUIDADO! $userB sobrescribe URL::defaults['current_team'] con el equipo de B:
$userA = User::factory()->create();
$userB = User::factory()->create();

// ESTO FALLA con 403 porque route('invoices.index') usa el slug de $userB:
$this->actingAs($userA)->get(route('invoices.index'));

// CORRECTO: pasa current_team explícitamente (o llama $userA->switchTeam($teamA)):
$this->actingAs($userA)
    ->get(route('invoices.index', ['current_team' => $userA->currentTeam->slug]))
    ->assertOk();
```

En tests de componentes Livewire (`Livewire::test(...)`), recuerda que `EnsureTeamMembership` no corre automáticamente si montas el componente directo en memoria: asegúrate de que `$user->switchTeam($team)` haya dejado activo el equipo correcto antes de llamar `Livewire::test(...)`.

### 8.2 Suite mínima obligatoria por cada módulo multi-tenant
Incluye estos 5 tests en cada módulo con `team_id`:
1. **Camino feliz en propio equipo:** miembro autorizado lista, crea y edita registros de su `Team` (`assertOk` / `assertHasNoErrors`).
2. **Bloqueo de acceso a URL de otro equipo:** usuario del Team A accede a `/{teamB->slug}/recurso` → `assertForbidden()`.
3. **Bloqueo de IDOR cross-tenant en detalle y acciones:** usuario del Team A intenta abrir `/{teamA->slug}/recurso/{idDeTeamB}` o llamar una acción Livewire con `{idDeTeamB}` → `assertNotFound()` (o `ModelNotFoundException` / `assertForbidden()`).
4. **Bloqueo de referencia cruzada en validación:** usuario del Team A intenta crear una factura/reserva pasando un `customer_id` o `product_id` perteneciente al Team B → `assertHasErrors(['customer_id'])`.
5. **Autorización por rol/permiso dentro del mismo equipo:** `Member` o `Viewer` del mismo `Team` intenta ejecutar una acción restringida a `Admin`/`Owner` → `assertForbidden()`.
