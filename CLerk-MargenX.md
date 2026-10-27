
### 📋 GUÍA PARA EL EQUIPO: Sincronización Local post-Migración Clerk (`#276`)

Chicos, acabamos de migrar toda la infraestructura de autenticación de Clerk a la cuenta institucional definitiva (`margenx.saas@gmail.com`). Para levantar el proyecto actualizado en su entorno local y evitar errores `401 Unauthorized` o conflictos de base de datos, sigan estrictamente estos pasos:

#### 1. Actualizar la rama y traer los últimos cambios
```bash.
git checkout develop
git pull origin develop
git checkout <su-rama-en-desarrollo>
git merge origin/develop
```

#### 2. Actualizar sus archivos `.env` locales (Frontend y Backend)
Las claves de Clerk cambiaron a la nueva cuenta institucional. 
Les deje los archivo en canal de ds "CREDENCIALES".
Ademas les dejo los key id de clrek en otro archivo tmabien por las dudas.

#### 3. Formatear y re-sembrar la Base de Datos Local (Vital)
Como actualizamos los IDs de Clerk vinculados en los scripts de seed de Panadería y Demo, **deben formatear su base de datos local** para que se recree con los identificadores limpios y correctos:

```bash
cd backend
npx prisma migrate reset --force
```
*(Este comando borra la base local, aplica todas las migraciones pendientes y ejecuta automáticamente el seed corregido con los nuevos usuarios de Clerk)*.

#### 4. Re-instalar dependencias (por si hubo cambios de paquetes)
```bash
# En backend
cd /workspace/backend && npm install

# En frontend
cd /workspace/frontend && npm install
```

#### 5. Iniciar la aplicación
Levanten los servicios de forma habitual:
* Terminal 1 (Backend): `cd backend && npm run dev`
* Terminal 2 (Frontend): `cd frontend && npm run dev`

> **Nota para el login:** Recuerden iniciar sesión en `http://localhost:5173/login` usando las cuentas oficiales de prueba (ej. `admin.panaderia@hotmail.com`) utilizando las contraseñas estandarizadas del equipo.

---


1. **`npx prisma migrate reset --force`** soluciona de un plumazo cualquier residuo de IDs viejos de Mauri que hayan quedado colgados en sus computadoras.
2. Al actualizar los `.env`, sus frontends y backends sabrán consultar a la nueva app de Clerk bajo `margenx.saas`.
3. El `git merge origin/develop` les garantiza que ya tienen el ternario de GitHub Actions y los seeds actualizados en sus propias ramas de trabajo.