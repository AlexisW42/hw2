---
name: laravel-social-community-app
description: >-
  Blueprint arquitectónico completo en Laravel 13 + Livewire 4 + Flux UI para redes sociales, comunidades y foros de contenido: estilo Facebook (perfiles, amigos/seguidores, muro, grupos, reacciones, mensajería directa) y estilo Taringa/Reddit (posts enriquecidos, categorías, puntos diarios, karma, rangos de usuario, comentarios anidados, destacados/top y moderación). Usar cuando el usuario pida construir una red social, foro, comunidad, plataforma de posts o clon de Facebook/Taringa/Reddit.
---

# Blueprint: Red Social y Comunidad (Estilo Facebook / Taringa)

Lee este documento junto con `AGENTS.md` y `.agents/skills/laravel-teams-architecture/SKILL.md` (**Modo C — Desacoplado**: layout social sin `team-switcher`, rutas limpias sin `{current_team}` y ajuste de `LoginResponse`/`RegisterResponse`/`TwoFactorLoginResponse`/`PasskeyLoginResponse` sin romper tests base) antes de crear migraciones, modelos o pantallas.

---

## 1. Modalidades del Dominio (Identificar al inicio)

1. **Red Social Relacional (estilo Facebook):** grafo de amistades bidireccionales (`friendships`) o seguidores (`follows`), feed de actualizaciones cortas con fotos/videos, reacciones variadas (`like`, `love`, `haha`, `wow`, `sad`, `angry`), grupos y mensajería directa.
2. **Comunidad de Posts y Puntos (estilo Taringa! / Reddit):** posts largos con título, portada, formato enriquecido (Markdown seguro), categorías/comunidades, **sistema de puntos diarios** (otorgar +1 a +10 puntos según rango, acumulando karma) o votos (`+1`/`-1`), rankings (*Recientes*, *Destacados / Hot*, *Top semanal*), shouts (micro-posts), rangos/medallas y comentarios anidados.
3. **Híbrido:** muro de seguidores + comunidades temáticas con posts largos y karma.

> **Adaptación del starter kit (`Teams`):** Las rutas de consumidor NO deben usar el prefijo `{current_team}` ni mostrar el `team-switcher`. Usa rutas limpias (`/`, `/@{user:username}`, `/c/{community:slug}`, `/p/{post:slug}`). Conserva Fortify/Passkeys/2FA para la cuenta del usuario.

---

## 2. Actores, Roles y Niveles de Moderación

| Actor | Capacidades principales | Control de acceso |
| :--- | :--- | :--- |
| **Invitado** | Lectura de perfiles, comunidades y posts con visibilidad `public` (si la app permite acceso público) | `Post::visibleTo(null)` |
| **Usuario / Miembro** | Crear posts, comentar, reaccionar o dar puntos (según rango/cuota diaria), seguir/agregar amigos, guardar favoritos, denunciar | `auth`, `verified`, no baneado (`banned_at === null`) |
| **Moderador de Comunidad** | Aprobar miembros en comunidades privadas, fijar (`pin`) posts, cerrar comentarios (`lock`), ocultar posts/comentarios de su comunidad | `community_members.role` (`owner`/`moderator`) + `CommunityPolicy` |
| **Moderador / Admin Global** | Revisar cola de denuncias (`reports`), suspender/banear usuarios, ocultar contenido global, ver `moderation_logs` | `UserRole::Moderator` / `UserRole::Admin` |

---

## 3. Modelo de Datos y Migraciones (`database/migrations/` y `app/Models/`)

### 3.1 Perfil Social y Grafo de Usuarios
Extiende `users` con una migración dedicada:
- **`users` (columnas adicionales):** `username` (string unique, route key para `/@username`), `bio` (`nullable string(500)`), `avatar_path` (`nullable`), `cover_path` (`nullable`), `website` (`nullable`), `karma_points` (`integer` default `0`), `rank` (`UserRank` enum, ej. `novato`..`leyenda` en modo Taringa), `daily_points_allowance` (`unsignedTinyInteger` calculado o persistido), `role` (`user`/`moderator`/`admin`), `privacy_level` (`public`/`followers_only`/`friends_only`), `is_verified` (`boolean`), `banned_at` (`nullable timestamp`), `ban_reason` (`nullable string`).
- **`follows`** (unidireccional): `follower_id`, `followed_id`, `created_at`. Primary/Unique `(follower_id, followed_id)` + índice `(followed_id, created_at)`.
- **`friendships`** (bidireccional estilo Facebook, opcional según modo): `id`, `requester_id`, `addressee_id`, `status` (`pending`/`accepted`/`declined`), `responded_at`, timestamps. Unique `(requester_id, addressee_id)`.
- **`user_blocks`**: `blocker_id`, `blocked_id`, `created_at`. Primary `(blocker_id, blocked_id)`. **Regla obligatoria:** si A bloquea a B, ni A ni B ven posts, comentarios ni pueden enviarse mensajes entre sí.

### 3.2 Comunidades / Grupos y Categorías
- **`categories`** (estilo Taringa/foro): `id`, `name`, `slug` (unique), `icon`, `description`, `sort_order`.
- **`communities`** (grupos estilo Facebook o sub-comunidades tipo Taringa/Reddit): `id`, `owner_id` (FK `users`), `name`, `slug` (unique), `description`, `rules` (`nullable text`), `avatar_path`, `cover_path`, `visibility` (`public`/`private`/`secret`), `requires_post_approval` (`boolean`), `members_count`, `posts_count`, timestamps, `softDeletes`.
- **`community_members`**: `id`, `community_id`, `user_id`, `role` (`owner`/`moderator`/`member`), `status` (`pending`/`approved`/`banned`), `joined_at`, timestamps. Unique `(community_id, user_id)`.

### 3.3 Publicaciones, Medios, Etiquetas y Comentarios
- **`posts`**:
  - `id`, `ulid` (unique), `slug` (`nullable unique` para posts largos SEO tipo Taringa), `user_id` (FK `users`), `community_id` (`nullable` FK `communities`), `category_id` (`nullable` FK `categories`).
  - `type` (`PostType`: `status`, `article`, `link`, `media`, `poll`, `shout`).
  - `title` (`nullable string(200)`), `body` (`longText`, Markdown/texto plano sanitizado al renderizar), `excerpt` (`nullable string(300)`), `link_url` (`nullable`), `cover_image_path` (`nullable`).
  - `visibility` (`PostVisibility`: `public`, `followers`, `friends`, `community`, `only_me`), `status` (`PostStatus`: `draft`, `pending_review`, `published`, `hidden`, `removed`).
  - Control y contadores denormalizados: `is_nsfw` (`boolean`), `pinned_at` (`nullable`), `comments_locked_at` (`nullable`), `published_at` (`nullable`), `reactions_count` (`unsignedInteger` default `0`), `comments_count` (`unsignedInteger` default `0`), `points_total` (`integer` default `0`), `views_count` (`unsignedBigInteger` default `0`), `hot_score` (`double` indexado para feed "Destacados"), timestamps, `softDeletes`.
  - Índices: `(status, published_at)`, `(community_id, status, pinned_at, published_at)`, `(category_id, status, points_total)`, `(user_id, status, published_at)`.
- **`post_media`**: `id`, `post_id`, `disk`, `path`, `mime_type`, `size_bytes`, `width`, `height`, `alt_text`, `sort_order`, `created_at`.
- **`tags`** (`id`, `name`, `slug` unique, `usage_count`) + **`post_tag`** (`post_id`, `tag_id`).
- **`comments`**:
  - `id`, `post_id`, `user_id`, `parent_id` (`nullable` FK `comments`), `root_id` (`nullable` FK `comments` para traer hilos planos eficientemente), `depth` (`unsignedTinyInteger` default `0`, limitar a máx. `2` o `3`), `body` (`text`), `reactions_count` (`unsignedInteger` default `0`), `status` (`published`/`hidden`/`removed`), timestamps, `softDeletes`.
  - Índice `(post_id, parent_id, created_at)` y `(post_id, root_id, created_at)`.

### 3.4 Reacciones (Facebook), Puntos/Votos (Taringa/Reddit) y Guardados
Implementa uno o ambos según la variante:
- **`reactions`** (polimórfica: `Post` y `Comment`): `id`, `user_id`, `reactable_type`, `reactable_id`, `type` (`ReactionType`), `created_at`. Unique `(user_id, reactable_type, reactable_id)`.
- **`post_points`** (estilo Taringa — otorgar 1..10 puntos): `id`, `post_id`, `giver_id` (FK `users`), `points` (`unsignedTinyInteger`, 1..10), `awarded_on` (`date` para auditar límite diario), `created_at`. Unique `(post_id, giver_id)` para evitar duplicar puntuación en el mismo post.
- **`votes`** (alternativa Reddit `+1`/`-1`): `id`, `user_id`, `votable_type`, `votable_id`, `value` (`tinyInteger`: `1` o `-1`), timestamps. Unique `(user_id, votable_type, votable_id)`.
- **`bookmarks`**: `user_id`, `post_id`, `created_at`. Primary `(user_id, post_id)`.

### 3.5 Mensajería Directa, Notificaciones y Moderación
- **`conversations`**: `id`, `type` (`direct`/`group`), `title` (`nullable`), `last_message_at`, timestamps.
- **`conversation_participants`**: `conversation_id`, `user_id`, `last_read_at`, `muted_at`, `joined_at`. Primary `(conversation_id, user_id)`.
- **`messages`**: `id`, `conversation_id`, `sender_id`, `body` (`text`), `attachment_path` (`nullable`), `created_at`, `softDeletes`. Índice `(conversation_id, id)`.
- **`notifications`**: usar tabla nativa de Laravel (`php artisan make:notifications-table`) para menciones `@usuario`, respuestas a comentarios, reacciones, puntos recibidos y solicitudes de amistad.
- **`reports`** (denuncias polimórficas sobre `Post`, `Comment`, `User`, `Community`): `id`, `reporter_id`, `reportable_type`, `reportable_id`, `reason` (`ReportReason`), `details` (`nullable text`), `status` (`open`/`under_review`/`actioned`/`dismissed`), `moderator_id` (`nullable`), `resolution_note` (`nullable`), `resolved_at`, timestamps. Índice `(status, created_at)`.
- **`moderation_logs`**: `id`, `moderator_id`, `target_type`, `target_id`, `action` (`hide_post`/`delete_comment`/`warn_user`/`ban_user`/`unban_user`/`lock_comments`), `reason`, `metadata` (`json`), `created_at`.

---

## 4. Enums Clave (`app/Enums/`)

- `PostType`: `status`, `article`, `link`, `media`, `poll`, `shout`.
- `PostVisibility`: `public`, `followers`, `friends`, `community`, `only_me`.
- `PostStatus`: `draft`, `pending_review`, `published`, `hidden`, `removed`.
- `ReactionType`: `like`, `love`, `haha`, `wow`, `sad`, `angry` (con `label()`, `emoji()`, `color()`).
- `UserRank` (modo Taringa): `novato` (0 pts, 0 o 5 pts diarios), `regular` (50+ karma, 10 pts diarios), `avanzado` (500+ karma, 15 pts diarios), `colaborador` (2000+ karma, 20 pts diarios) con métodos `dailyPointsLimit(): int` y `fromKarma(int $karma): self`.
- `CommunityVisibility`: `public`, `private`, `secret`.
- `ReportReason`: `spam`, `harassment`, `hate_speech`, `nsfw`, `misinformation`, `copyright`, `other`.

---

## 5. Actions (`app/Actions/Social/`) y Reglas de Negocio

1. **`PublishPost`**:
   - Valida permisos en comunidad (membresía aprobada y no baneado), adjuntos (mime y tamaño permitidos) y contenido.
   - Sanitiza/normaliza texto, extrae `#hashtags` (sincroniza `tags`) y `@menciones` (valida usuarios existentes y no bloqueados).
   - Calcula `hot_score` inicial, incrementa `communities.posts_count` y despacha notificaciones de mención en cola.
2. **`ToggleReaction`** (modo Facebook):
   - En `DB::transaction`: si existe reacción igual la elimina (`decrement('reactions_count')`); si existe distinta cambia el `type`; si no existe la inserta (`increment('reactions_count')`).
3. **`AwardPostPoints`** (modo Taringa):
   - En `DB::transaction` con `lockForUpdate()` sobre el usuario emisor:
     - Prohíbe auto-puntuación (`$post->user_id === $giver->id`).
     - Valida que no haya puntuado ya ese post.
     - Suma los puntos otorgados hoy (`awarded_on = today()`) y verifica que no supere `$giver->rank->dailyPointsLimit()`.
     - Inserta `post_points`, incrementa `posts.points_total`, incrementa `users.karma_points` del autor, recalcula `rank` del autor y actualiza `posts.hot_score`.
4. **`CreateComment`**:
   - Verifica que `$post->comments_locked_at === null`, que el autor no esté bloqueado y que la profundidad no exceda el límite (si `parent->depth >= 2`, adjunta al mismo `parent_id` o `root_id` para mantener el árbol legible).
   - Incrementa `posts.comments_count` y notifica al autor del post/comentario padre.
5. **`ToggleFollow` / `SendFriendRequest` / `RespondFriendRequest`**:
   - Prohíbe auto-seguimiento y respeta `user_blocks`.
6. **`BlockUser`**:
   - Crea `user_blocks`, elimina `follows`/`friendships` existentes en ambos sentidos.
7. **`SubmitReport` & `ResolveModerationReport`**:
   - Evita spam de reportes duplicados del mismo usuario sobre el mismo objeto en estado `open`.
   - Al resolver, ejecuta la acción (ocultar contenido, advertir o banear) y registra obligatoriamente un `moderation_logs`.

---

## 6. Feed, Rendimiento y Seguridad (Puntos Críticos)

### 6.1 Scope de Visibilidad Centralizado (OBLIGATORIO)
Define `Post::scopeVisibleTo(Builder $query, ?User $viewer)` y úsalo en **todas** las consultas de feed, búsquedas, perfiles y comunidades:
- Solo `status = published` (salvo el propio autor viendo sus borradores o moderadores).
- Excluye autores con `banned_at !== null`.
- Si `$viewer` existe, excluye autores que tengan bloqueo mutuo con `$viewer` en `user_blocks`.
- Aplica visibilidad: `public`, o `followers` (si sigue al autor), o `friends` (amistad `accepted`), o `community` (comunidad pública o miembro `approved`), o `only_me` (solo autor).

### 6.2 Escalabilidad y Prevención de N+1
- Usa `cursorPaginate(20)` en feeds y comentarios para evitar saltos por nuevas inserciones.
- Usa `with(['author:id,name,username,avatar_path,rank,is_verified', 'community:id,name,slug', 'media', 'tags'])` y `withExists(...)` para saber si el usuario actual dio like/guardó sin consultas N+1.
- En comentarios borrados que ya tienen respuestas, usa `SoftDeletes` y muestra un placeholder neutro (*"Comentario eliminado"*) para no romper el hilo.
- Activa `Model::preventLazyLoading(! app()->isProduction())` en `AppServiceProvider`.

### 6.3 Seguridad Anti-XSS y Anti-Abuso
- **Nunca** renderices contenido de usuario con `{!! $post->body !!}` sin sanitizar. Si soportas Markdown (modo Taringa), usa `Str::markdown($body, ['html_input' => 'strip', 'allow_unsafe_links' => false])` y escapa todo lo demás con `{{ ... }}`.
- Valida estrictamente las URLs de enlaces externos (solo esquemas `http`/`https`).
- Aplica `RateLimiter` en creación de posts, comentarios, mensajes directos, puntos y denuncias.

---

## 7. Estructura de Rutas y Páginas Livewire 4 (`⚡`) + Flux UI Free

- `GET /` → `pages::social.feed` (barra superior de filtros *Recientes* / *Destacados* / *Siguiendo* / *Top semanal*, compositor rápido de post/shout en `flux:card`, tarjetas de post con acciones reactivas).
- `GET /c` y `GET /c/{community:slug}` → `pages::social.communities-index` y `pages::social.community-show` (reglas en sidebar, botón unirse/salir, posts fijados).
- `GET /p/create` (`auth`) → `pages::social.post-editor` (editor completo para artículos/posts largos con título, categoría, comunidad, tags, portada, vista previa Markdown y borrador/publicar).
- `GET /p/{post:slug}` (o `{post:ulid}`) → `pages::social.post-show` (contenido completo, barra de reacciones y/o selector de puntos `+1..+10` estilo Taringa, botón guardar/denunciar, árbol de comentarios con respuestas).
- `GET /@{user:username}` → `pages::social.profile` (cabecera con portada, avatar, bio, karma/rango, botón seguir/amistad/bloquear, pestañas *Posts*, *Comentarios*, *Guardados* construidas con botones Tailwind + Livewire, sin `flux:tabs`).
- `GET /messages` y `/messages/{conversation}` (`auth`) → `pages::social.messages` (bandeja 2 columnas con `wire:poll.4s` o Reverb).
- `GET /notifications` (`auth`) → `pages::social.notifications`.
- `GET /moderation` (`auth`, middleware de moderador) → `pages::moderation.queue` (tabla `flux:table` de denuncias abiertas, modal de resolución y vista de `moderation_logs`).

---

## 8. Plan de Implementación Recomendado

1. **Identidad y grafo:** migración de columnas sociales en `users`, `follows`/`friendships`, `user_blocks`, `categories`, `communities`, `community_members`.
2. **Contenido e interacción:** `posts`, `post_media`, `tags`, `comments`, `reactions` y/o `post_points`, `bookmarks`, `reports`, `moderation_logs`.
3. **Núcleo de dominio:** `Post::scopeVisibleTo`, `PostPolicy`, `CommentPolicy`, `CommunityPolicy` y Actions (`PublishPost`, `ToggleReaction`/`AwardPostPoints`, `CreateComment`, `BlockUser`, `ResolveModerationReport`).
4. **Interfaz principal:** layout social (sin `team-switcher`), `pages::social.feed`, `pages::social.post-editor`, `pages::social.post-show`, `pages::social.profile`, `pages::social.community-show`.
5. **Mensajería y moderación:** `pages::social.messages`, notificaciones y `pages::moderation.queue`.
6. **Verificación:** suite Pest + `composer test`.

---

## 9. Checklist de Pruebas Obligatorias (Pest v5)

- Visibilidad y privacidad: un post `only_me` o `followers`/`friends` o de comunidad privada NO es visible para usuarios no autorizados ni invitados.
- Bloqueo mutuo (`BlockUser`): tras bloquear, ninguno ve publicaciones del otro ni puede comentar o enviarle mensajes.
- Interacción: `ToggleReaction` mantiene exacto `reactions_count`; en modo Taringa, `AwardPostPoints` rechaza auto-puntuación, doble puntuación al mismo post y exceder el límite diario del rango, y promueve el rango al cruzar umbral de karma.
- Comentarios: no se puede comentar si `comments_locked_at` está activo; borrar un comentario padre con respuestas conserva el árbol con soft delete.
- Anti-XSS: un post con `<script>alert(1)</script>` o enlace `javascript:` se renderiza sanitizado sin etiquetas ejecutables.
- Moderación: solo moderadores acceden a `/moderation`; ocultar un post lo quita del feed y crea un registro en `moderation_logs`.
