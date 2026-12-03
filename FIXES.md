# Frinder - Correcciones Críticas

## Archivos modificados y sus fallos resueltos

### 1. `index.tsx`
- **FALLO**: Importaba `./src/styles.css` pero el archivo está en `./styles.css` (sin `/src/`)
- **FIX**: Corregida la ruta de importación

### 2. `types.ts`
- **FALLO**: `User` no tenía `username`, `theme`, `isPremium` en el tipo
- **FALLO**: `Group` no tenía `_id`, `createdBy`, `roles`, `stats`, `joinRequests` — campos que el backend devuelve
- **FALLO**: `Chat` no tenía `_id` opcional
- **FIX**: Añadidos todos los campos que el backend devuelve. Añadidas interfaces `GroupMemberRole` y `GroupStats`

### 3. `App.tsx`
- **FALLO**: `renderScreen()` buscaba chat solo por `c.id` ignorando `c._id`
- **FALLO**: `handleAddGroup` llamaba `api.groups.create()` pero `Groups.tsx` ya lo crea, causando doble creación en la BD
- **FALLO**: `handleSendMessage` solo comparaba `chat.id === chatId` ignorando `_id`
- **FIX**: Búsqueda de chat ahora compara tanto `id` como `_id`
- **FIX**: `handleAddGroup` ahora solo actualiza el estado local sin volver a llamar la API

### 4. `Discover.tsx`
- **FALLO**: No excluía al propio usuario de la lista de perfiles a descubrir
- **FALLO**: `currentUser` tenía fallback a `users[0]` que podría ser el propio usuario
- **FALLO**: El `currentIndex` podía quedar out-of-bounds cuando `filteredUsers` cambiaba
- **FIX**: Se filtra el usuario actual de la lista
- **FIX**: Eliminado fallback problemático a `users[0]`
- **FIX**: Añadido `safeIndex` para evitar out-of-bounds

### 5. `ChatDetail.tsx`
- **FALLO**: `chatId` solo usaba `chat?.id`, ignorando que podría ser `_id`
- **FIX**: `chatId = chat?.id || (chat as any)?._id`

### 6. `ChatList.tsx`
- **FALLO**: `unreadCount` usaba `.filter().length` en lugar de buscar el objeto correcto con `.find().count`
- **FIX**: Ahora usa `unreadBy.find(u => u.userId === currentUserId)?.count || 0`

### 7. `Groups.tsx`
- **FALLO**: `handleInviteMember` buscaba usuarios por `u.username` que no existe en el modelo
- **FALLO**: `loadGroupData` usaba `user?.username` para mostrar nombres
- **FALLO**: `activity.username` usaba `username` en lugar de `name`
- **FIX**: Búsqueda de usuario usa `u.name` o `u.discord`
- **FIX**: Nombres de miembros y actividad usan `user?.name`

### 8. `seed.ts` (servidor)
- **FALLO**: Los grupos de seed no tenían los campos obligatorios del schema: `createdBy`, `roles`, `stats`, `activity`
- **FIX**: Los grupos seed ahora incluyen todos los campos requeridos

## Instrucciones de aplicación

Reemplaza cada archivo en su ubicación correspondiente:
- `index.tsx` → raíz del proyecto frontend
- `types.ts` → raíz del proyecto frontend
- `App.tsx` → raíz del proyecto frontend
- `Discover.tsx` → `components/Discover.tsx`
- `ChatDetail.tsx` → `components/ChatDetail.tsx`
- `ChatList.tsx` → `components/ChatList.tsx`
- `Groups.tsx` → `components/Groups.tsx`
- `seed.ts` → `server/seed.ts`

Después de aplicar, ejecuta `npm run seed` para repoblar la base de datos con datos válidos.
