Este documento cubre dos cosas: qué necesita tener instalado/configurado cada integrante del equipo antes de levantar el proyecto, y cómo se consume la API protegida desde el frontend (o desde cualquier cliente).

Corresponde al spike técnico de la historia "Como arquitecto de backend, quiero investigar y crear una prueba de concepto con Clerk, para asegurar que podamos validar tokens JWT y obtener el rol del usuario en los endpoints".

---

## 1. Requisitos previos

Antes de levantar el proyecto, cada integrante necesita:

- **Node.js** y **npm** instalados (versión acorde a `@types/node` del proyecto).
- **PostgreSQL** corriendo localmente (vía DevContainer o Docker, según lo definido en el Sprint 1).
- **Cuenta propia en [Clerk](https://clerk.com)**, con un proyecto creado en modalidad **B2B** ("Designed for teams with roles and permissions").
  - No activar **Organizations (multi-tenancy)** al crear el proyecto: el aislamiento por cuenta/comercio de MargenX se resuelve contra nuestra propia tabla `Account` en Postgres, no contra el concepto de Organization de Clerk. Activarlo generaría una segunda fuente de verdad para "a qué cuenta pertenece cada usuario" que no usamos.
  - Cada integrante del equipo usa **su propio proyecto de Clerk** (con sus propias keys) — no se comparte una única cuenta de Clerk entre todos.

### 1.1 Variables de entorno — Backend

En `backend/.env`:

```env
DATABASE_URL="postgresql://usuario:password@localhost:5432/margenx?schema=public"
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxx
```

`CLERK_SECRET_KEY` se obtiene desde el dashboard de Clerk, en **Configure → API Keys** (sección "Secret key"). No depende del framework seleccionado en las pantallas de "Add authentication to your app" — esas pantallas solo cambian los snippets de ejemplo que muestra el dashboard, no el valor de la key.

**Nota sobre entornos con salida de red restringida (DevContainers):** `verifyToken` necesita poder resolver la clave pública (JWKS) de Clerk por red la primera vez. Si el contenedor tiene una lista de dominios de salida permitidos, agregar `api.clerk.com` y `*.clerk.accounts.dev` a esa lista. Si no es posible modificar la política de red, la alternativa es fijar la clave pública localmente:

```env
CLERK_JWT_KEY="-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB...\n-----END PUBLIC KEY-----"
```

(se obtiene también desde **API Keys** → "Show JWT public key"; debe copiarse en una sola línea con `\n` literales, no como bloque multilínea real, para evitar problemas de parseo con `dotenv`).

### 1.2 Variables de entorno — Frontend

En `frontend/.env`:

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxx
```

Se obtiene del mismo lugar que la Secret Key, es la otra clave listada en **API Keys** ("Publishable key"). Vite solo lee el `.env` al arrancar el proceso — si se agrega o modifica esta variable con el servidor ya corriendo, hay que reiniciarlo (`Ctrl+C` y `npm run dev` de nuevo) para que la tome.

### 1.3 Instalar dependencias

```bash
# Backend
cd backend
npm install

# Frontend
cd frontend
npm install
```

Confirmar que `backend/package.json` tenga `@clerk/backend` en `dependencies` (no `@clerk/react`, que es el paquete de frontend y no aplica al backend) y que `frontend/package.json` tenga `@clerk/clerk-react`.

### 1.4 Migraciones

```bash
cd backend
npx prisma migrate dev
```

Esto crea las 5 tablas (`Account`, `User`, `Ingredient`, `Product`, `ProductIngredient`) según `schema.prisma`.

### 1.5 Crear un usuario de prueba

**Importante:** todavía no existe sincronización automática entre Clerk y nuestra tabla `User` (no hay webhook `user.created` implementado). Hasta que esa historia se resuelva, cada integrante tiene que:

1. Crear una `Account` en la base local (a mano en Prisma Studio, o vía el seed del proyecto si ya está armado por el equipo).
2. Crear un usuario en **su propio** dashboard de Clerk (**Users → Create user**), con "Ignore password policies" tildado y una contraseña no genérica (Clerk rechaza passwords encontradas en filtraciones conocidas, tipo `Test1234!`).
3. Copiar el **User ID** de ese usuario (`user_xxxxx`).
4. Crear manualmente la fila `User` en Prisma Studio, con:
   - `accountId`: el UUID de la `Account` creada en el paso 1.
   - `email`: el mismo que se usó al crear el usuario en Clerk.
   - `role`: `ADMIN` o `COLLABORATOR` según lo que se quiera probar.
   - `authProviderId`: el `User ID` copiado en el paso 3, **exacto**, sin espacios.

Si el usuario de Clerk se borra y se recrea (por ejemplo al resetear una contraseña rechazada), el `User ID` cambia — hay que actualizar `authProviderId` en la base o el login va a fallar con 401 aunque el token sea válido.

---

## 2. Cómo funciona la autenticación (resumen del flujo)

1. El frontend, envuelto en `<ClerkProvider>`, maneja el login/registro con los componentes de Clerk (`SignInButton`, etc.).
2. Una vez logueado, el frontend obtiene un JWT de sesión llamando a `getToken()` (hook `useAuth()` de `@clerk/clerk-react`).
3. Ese token se envía en cada request al backend, en el header `Authorization: Bearer <token>`.
4. El backend (`authMiddleware`) valida la firma del token contra Clerk (`verifyToken`), extrae el `sub` (el `authProviderId` del usuario), y busca la fila correspondiente en nuestra tabla `User`.
5. Si el usuario existe, el middleware adjunta `req.user` (con `id`, `accountId`, `email`, `role` — resueltos desde **nuestra** base, no desde el token) y deja continuar el request.
6. Si el token es inválido, está vencido, o no hay ningún `User` local con ese `authProviderId`, el backend responde `401` de forma genérica, sin distinguir el motivo exacto al cliente (por seguridad).

El `role` y el `accountId` de negocio **nunca** se leen desde el token — siempre se resuelven contra la base propia. Clerk resuelve identidad ("quién sos"), Postgres resuelve autorización ("a qué cuenta pertenecés y con qué rol").

---

## 3. Cómo consumir la API protegida

### 3.1 Endpoint disponible

```
GET /api/auth/me
```

Requiere el header:
```
Authorization: Bearer <token JWT de Clerk>
```

**Respuesta con token válido (200 OK):**
```json
{
  "user": {
    "id": "uuid-del-user",
    "accountId": "uuid-de-la-account",
    "email": "test@margenx.com",
    "role": "ADMIN"
  }
}
```

**Respuesta sin token, con token inválido, o con `authProviderId` sin `User` asociado (401 Unauthorized):**
```json
{ "error": "No autorizado" }
```
El backend nunca expone el motivo exacto del rechazo (firma inválida, token vencido, usuario inexistente) en la respuesta — todos esos casos devuelven el mismo mensaje genérico.

### 3.2 Desde el frontend (uso real)

```tsx
import { useAuth } from '@clerk/clerk-react';

function useApiFetch() {
  const { getToken } = useAuth();

  return async function apiFetch(path: string, options: RequestInit = {}) {
    const token = await getToken();
    return fetch(`http://localhost:3000${path}`, {
      ...options,
      headers: {
        ...options.headers,
        Authorization: `Bearer ${token}`,
      },
    });
  };
}
```

Cualquier componente que necesite consumir un endpoint protegido usa este patrón: pedir el token con `getToken()` justo antes del fetch (nunca guardarlo en estado ni reutilizar uno viejo).

### 3.3 Desde `curl` (para debugging manual)

```bash
curl -i http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer <token>"
```

**Advertencia sobre expiración:** el session token estándar de Clerk (el que devuelve `getToken()` sin parámetros) tiene una validez corta (del orden de 60 segundos). En uso normal desde el frontend esto es transparente porque el SDK lo refresca solo. Para debugging manual con `curl`, hay que copiar el token y ejecutar el comando de inmediato — si pasa demasiado tiempo entre medio, el token expira y el request da 401 aunque todo esté bien configurado. Al copiar el token desde `console.log()`, asegurarse de copiar solo el string entre comillas (empieza con `eyJ...`) — el navegador antepone la ubicación del log (ej. `App.tsx:18`) al valor, y si se copia junto, el header queda corrupto.

### 3.4 Diagnóstico de errores comunes

| Síntoma | Causa probable |
|---|---|
| `401` en todos los casos, incluso con token recién generado | Revisar logs del backend (no del navegador) — el middleware loguea la excepción real en el `catch`. |
| `Failed to resolve JWK during verification` | El backend no puede salir a internet a buscar la clave pública de Clerk (típico en DevContainers con red restringida). Configurar `CLERK_JWT_KEY` o habilitar el dominio de Clerk en la lista de salida permitida. |
| `JWT signature is invalid` | La `pk_test_...` del frontend y la `sk_test_...`/`CLERK_JWT_KEY` del backend no pertenecen al mismo proyecto de Clerk, o el `CLERK_JWT_KEY` quedó mal copiado/truncado en el `.env`. |
| `Usuario no encontrado para authProviderId: ...` (log del backend) | El token es válido, pero no existe ningún `User` en la base con ese `authProviderId`. Revisar que el valor guardado en Prisma coincida exactamente con el `User ID` actual en el dashboard de Clerk (recordar que cambia si el usuario se borra y se recrea). |
| Login rechazado con "This password has been found as part of a breach" | Clerk valida contraseñas contra bases de credenciales filtradas, independientemente del check "Ignore password policies" (que solo cubre reglas de complejidad). Usar una contraseña no genérica. |

---

## 4. Pendiente fuera del alcance de este spike

- Sincronización automática Clerk → `User` (webhook `user.created`), para no tener que crear usuarios a mano en cada entorno local.
- Definición de a qué `Account` se asocia un usuario nuevo al registrarse (¿crea su propia cuenta como Administrador, o es invitado a una existente como Colaborador?) — decisión de producto pendiente para una historia posterior.
- Middleware de autorización por rol (bloquear campos de margen/precio a `COLLABORATOR` a nivel de respuesta de la API) — este spike solo resuelve autenticación (quién sos), no autorización por endpoint.
