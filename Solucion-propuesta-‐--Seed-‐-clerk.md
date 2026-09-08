### Paso 1. Lo que hace Mauri en Clerk (una única vez, le toma 5 minutos)

Mauri entra a `dashboard.clerk.com` (en el proyecto en modo **Development**) y crea manualmente los 4 usuarios con contraseñas genéricas de desarrollo (ejemplo: `DevPass123!`):

| Empresa | Rol | Email de prueba en Clerk | Contraseña | ¿Qué copiar de Clerk? |
| :--- | :--- | :--- | :--- | :--- |
| **Panadería Central** | ADMIN | `admin.panaderia@margenx.test` | `DevPass123!` | Copiar `User ID` (ej: `user_2pAdmin111...`) |
| **Panadería Central** | COLLABORATOR | `colab.panaderia@margenx.test` | `DevPass123!` | Copiar `User ID` (ej: `user_2pColab222...`) |
| **Química GyJ** | ADMIN | `admin.quimica@margenx.test` | `DevPass123!` | Copiar `User ID` (ej: `user_2qAdmin333...`) |
| **Química GyJ** | COLLABORATOR | `colab.quimica@margenx.test` | `DevPass123!` | Copiar `User ID` (ej: `user_2qColab444...`) |

> **Nota:** En Clerk Development se pueden crear usuarios con emails ficticios como `@margenx.test` y marcarlos como "Verified" directamente desde el panel sin necesidad de recibir un correo real.

---

### Paso 2. Mauri actualiza el `seed.ts` con esos IDs reales

Mauri reemplaza los strings ficticios (`seed_local_...`) por los **User IDs reales** que le entregó Clerk.

```typescript
// seed.ts
const accounts = [
  {
    id: "30a00000-0000-4000-8000-000000000001",
    businessName: "Panadería Central",
    users: [
      {
        id: "30d00001-0000-4000-8000-000000000001",
        email: "admin.panaderia@margenx.test",
        role: Role.ADMIN,
        authProviderId: "user_2pAdmin111...", // <-- ID real de Clerk
      },
      {
        id: "30d00001-0000-4000-8000-000000000002",
        email: "colab.panaderia@margenx.test",
        role: Role.COLLABORATOR,
        authProviderId: "user_2pColab222...", // <-- ID real de Clerk
      },
    ],
    // ... ingredients y products de Panadería
  },
  {
    id: "30a00000-0000-4000-8000-000000000002",
    businessName: "Química GyJ",
    users: [
      {
        id: "30d00002-0000-4000-8000-000000000001",
        email: "admin.quimica@margenx.test",
        role: Role.ADMIN,
        authProviderId: "user_2qAdmin333...", // <-- ID real de Clerk
      },
      {
        id: "30d00002-0000-4000-8000-000000000002",
        email: "colab.quimica@margenx.test",
        role: Role.COLLABORATOR,
        authProviderId: "user_2qColab444...", // <-- ID real de Clerk
      },
    ],
    // ... ingredients y products de Química
  },
];
```

Mauri sube este cambio al repositorio en la rama de trabajo. A partir de este momento, **el seed es universal para todo el equipo**.

---

### Paso 3. Las variables de entorno compartidas

Mauri le pasa a los 3 compañeros (por Discord o canal privado) las API keys del proyecto de Clerk para sus archivos `.env`:

* **En el Frontend (`frontend/.env`):**
  ```bash
  VITE_CLERK_PUBLISHABLE_KEY="pk_test_..."
  ```
* **En el Backend (`backend/.env`):**
  ```bash
  CLERK_SECRET_KEY="sk_test_..."
  DATABASE_URL="postgresql://postgres:postgres@localhost:5432/margenx_dev?schema=public"
  SEED_CONFIRM_TARGET="localhost:5432/margenx_dev"
  ```

---

### Paso 4. El Script de obtención de Token (`get-test-token.ts`)

Para que Leandro (QA), Daro (DevOps) o el mismo Mau puedan pedir tokens JWT de cualquiera de los 4 usuarios sin tener que abrir el navegador ni consultar a Mauri, adaptamos el script para admitir un parámetro por consola:

```typescript
// backend/scripts/get-test-token.ts
import dotenv from 'dotenv';
dotenv.config();
import { createClerkClient } from '@clerk/backend';

const clerkClient = createClerkClient({
  secretKey: process.env.CLERK_SECRET_KEY!,
});

// Mapa de los 4 usuarios del Seed
const USERS: Record<string, string> = {
  'panaderia-admin': 'user_2pAdmin111...',
  'panaderia-colab': 'user_2pColab222...',
  'quimica-admin':   'user_2qAdmin333...',
  'quimica-colab':   'user_2qColab444...',
};

async function main() {
  // Toma el usuario por argumento: ej. npx tsx scripts/get-test-token.ts panaderia-admin
  const target = process.argv[2] || 'panaderia-admin';
  const userId = USERS[target];

  if (!userId) {
    console.error(`❌ Usuario inválido. Opciones disponibles: ${Object.keys(USERS).join(', ')}`);
    process.exit(1);
  }

  const session = await clerkClient.sessions.createSession({ userId });
  const { jwt } = await clerkClient.sessions.getToken(session.id);

  console.log(`\n🔑 Token generado para [${target}] (Válido ~60s):`);
  console.log(`Bearer ${jwt}\n`);
}

main().catch(console.error);
```

---

### Paso 5. Cómo opera cada integrante en el día a día

Una vez hecho esto, **nadie depende de Mauri para el trabajo diario**:

#### 🎨 Federico (Frontend / UI):
1. Levanta la app con `npm run dev`.
2. En la pantalla de login de Clerk usa:
   * `admin.panaderia@margenx.test` + `DevPass123!` ➔ Ve la app como **Dueño de Panadería** (márgenes visibles, insumos como Harina y Manteca).
   * Cierra sesión y entra con `colab.panaderia@margenx.test` ➔ Verifica la vista de **Colaborador** (pantalla `/precios-vigentes`, costos ocultos).
   * Entra con `admin.quimica@margenx.test` ➔ Comprueba que ve los insumos de Química (Pasta suavi, Soda) y **no los de la panadería** (validación del aislamiento multi-tenant).

#### 🧪 Leandro (QA / Postman / Playwright):
1. Para probar la API en Postman (Issues #37 y #38), ejecuta en la terminal:
   ```bash
   npx tsx scripts/get-test-token.ts panaderia-admin
   ```
2. Pega el token en el header `Authorization` de Postman.
3. Para validar que el Colaborador reciba un `403 Forbidden` al consultar márgenes:
   ```bash
   npx tsx scripts/get-test-token.ts panaderia-colab
   ```
   Hace el request y valida la respuesta del middleware RBAC.

#### 🤖 Darío (DevOps / n8n / CI):
1. Para probar la ingesta en n8n o webhooks, sabe que el `accountId` de Panadería es `30a00000-0000-4000-8000-000000000001`.
2. En los tests de GitHub Actions (`ci.yml`), el seed corre de manera determinista sin fallar porque los IDs son consistentes en cualquier entorno.

#### 🛠️ Mauricio (Backend Architect):
1. Corre `npm run seed` cuantas veces quiera: como el script tiene `upsert`, resetea la base de datos a un estado conocido sin duplicar registros ni romper foreign keys.

### Conclusión
* **Mauri solo trabaja 5 minutos en Clerk:** Crea los 4 usuarios y pega los 4 IDs en `seed.ts`.
* **Cero conflictos:** Nadie pisa a nadie porque cada desarrollador tiene su propia base de datos PostgreSQL local dentro de su DevContainer.
* **El sistema queda 100% probado** con las dos empresas piloto del proyecto (*Panadería Central* y *Química GyJ*) en ambos roles (`ADMIN` y `COLLABORATOR`).