

**[Metadatos del Tablero]**
* **Assignee:** Federico Paal (@FedericoPaal)
* **Priority:** P1 (Alta)
* **Estimate:** 5 SP
* **Size:** M
* **Sprint / Milestone:** Sprint 2 — MVP Core (19/09/2026 al 02/10/2026)

---

### Historia de Usuario
Como usuario y administrador del comercio, quiero que la plataforma recuerde mi preferencia de modo oscuro, cierre mi sesión de forma segura por inactividad o al cerrar el navegador, navegue sin saltos bruscos de pantalla ni pestañeos de nombres provisionales ("Mi Comercio"), y me permita acceder a los canales de soporte desde el pie de página, para contar con una experiencia de uso fluida, profesional y confiable.

---

### Alcance Técnico

#### 1. Persistencia y Unificación de Tema (Dark/Light Mode)
* Unificar el manejo de tema en un hook/provider centralizado `useTheme` con persistencia en `localStorage.getItem('theme')` / `localStorage.setItem('theme', ...)`.
* Refactorizar los componentes `ThemeToggle` en `frontend/src/components/navbar.tsx` y `frontend/src/app/page.tsx` para consumir este hook compartido.
* Inyectar la inicialización temprana del tema en `frontend/index.html` / `frontend/src/main.tsx` para sincronizar la clase `.dark` en el elemento `<html>` antes de que React monte el árbol, eliminando el destello blanco (FOUC) al navegar entre Landing, Login y la App autenticada.

#### 2. Seguridad de Sesión (Temporizador de Inactividad + Cierre de Pestaña)
* **Temporizador de Inactividad (30 minutos):**
  * Implementar el hook `useSessionSecurity` escuchando eventos de usuario (`mousemove`, `keydown`, `touchstart`, `scroll`).
  * Al cumplirse 30 minutos continuos sin interacción, invocar `signOut()` de Clerk, limpiar el estado local y redirigir a `/login` con un toast informativo: *"Sesión cerrada por inactividad por motivos de seguridad."*
* **Protección ante Cierre de Pestaña / Navegador:**
  * Implementar un control de sesión basado en `sessionStorage` (`margenx_active_session`): si el usuario cierra la pestaña o ventana del navegador, el token de sesión se invalida en el cliente para impedir accesos desatendidos posteriores si otra persona abre el navegador.

#### 3. Modal In-App de Soporte y Documentación
* Crear el componente modal accesible `frontend/src/components/SupportDocsModal.tsx`.
* Conectar los enlaces del pie de escritorio en `frontend/src/components/desktop-footer.tsx` (`Soporte` y `Documentación`) para abrir este modal.
* **Contenido estructurado:**
  * **Canal WhatsApp Oficial:** Enlace directo interactivo a `https://wa.me/5491162193426` con mensaje predeterminado.
  * **Correo de Asistencia:** Enlace `mailto:soporte@margenx.tech`.
  * **Guía de Usuario:** Enlace con estado provisional *"Guía oficial en PDF (Disponible en versión 1.0)"*.

#### 4. Eliminación de Saltos de Layout (Scrollbar Shift)
* Configurar en `frontend/src/app/globals.css` e `index.css`:
  ```css
  html {
    scrollbar-gutter: stable;
  }
  ```
* Asegurar que la aparición o desaparición de la barra de desplazamiento vertical entre vistas con mucho contenido (ej. `/insumos`) y vistas compactas (ej. `/perfil`) no modifique el ancho del contenedor principal ni desplace los elementos horizontales (eliminación de CLS).

#### 5. Optimización de Estado de Usuario y Supresión de Pestañeos ("Mi Comercio")
* **Cache Centralizado de Sesión:** Refactorizar `frontend/src/lib/useCurrentUser.ts` (o crear `useUserStore` en Zustand) para que la llamada a `authService.getMe(getToken)` se realice una única vez por sesión.
* **Eliminar Múltiples Fetches:** Evitar que `Navbar` y `ProfilePage` disparen llamadas duplicadas y concurrentes a `GET /api/auth/me`.
* **Skeletons en lugar de Mocks Temporales:** Eliminar los textos por defecto `"Mi Comercio"` y `"usuario@comercio.com"` mientras los datos están en vuelo (`isLoading === true`). Renderizar placeholders con efecto `animate-pulse` tanto en la cabecera del Navbar como en la vista `/perfil`.

#### 6. Estabilidad Visual en Buscadores
* En `frontend/src/app/insumos/page.tsx` y `frontend/src/app/productos/page.tsx`, desvincular el contenedor del icono de búsqueda (`Search`) de los estados condicionales de lista vacía, garantizando que el input mantenga su tamaño fijo y sin parpadeos de renderizado.

---

### Criterios de Aceptación (Gherkin)

```gherkin
Escenario: Persistencia del modo oscuro al iniciar y cerrar sesión
  Dado que el usuario navega la Landing en modo oscuro y presiona "Iniciar sesión"
  Cuando ingresa sus credenciales y es redirigido al Dashboard
  Entonces la interfaz debe permanecer en modo oscuro sin destellos blancos intermedios
  Y si posteriormente presiona "Cerrar Sesión", la Landing debe continuar en modo oscuro respetando localStorage

Escenario: Cierre de sesión automático por 30 minutos de inactividad
  Dado un usuario autenticado que permanece sin interactuar con la app (sin clicks, teclado ni touch)
  Cuando transcurren exactamente 30 minutos de inactividad
  Entonces el sistema debe ejecutar el cierre de sesión mediante Clerk
  Y debe redirigir a "/login" notificando que la sesión expiró por inactividad

Escenario: Invalidación de sesión al cerrar y reabrir el navegador
  Dado un usuario autenticado que cierra la pestaña o ventana del navegador sin hacer click en "Salir"
  Cuando abre nuevamente una ventana del navegador e ingresa a "https://dev.margenx.tech/dashboard"
  Entonces el sistema debe requerir que vuelva a autenticarse en lugar de mantener la sesión abierta

Escenario: Apertura del modal de Soporte y Documentación desde el Footer
  Dado que el usuario se encuentra en una vista de escritorio y hace click en "Soporte" o "Documentación" en el footer
  Cuando se dispara la acción
  Entonces debe desplegarse un modal con el botón de WhatsApp directo a "+5491162193426", el correo "soporte@margenx.tech" y el estado de la guía de usuario

Escenario: Cero pestañeos de "Mi Comercio" al cargar la aplicación
  Dado que el usuario ingresa a la plataforma autenticado como "Panadería Central"
  Cuando la aplicación resuelve los datos del usuario en segundo plano
  Entonces el Navbar y la vista de Perfil deben mostrar un Skeleton animado durante la carga
  Y en ningún momento debe verse en pantalla el texto provisional "Mi Comercio" ni "usuario@comercio.com"

Escenario: Estabilidad visual sin saltos horizontales de layout
  Dado que el usuario navega entre la vista "/insumos" (con scroll vertical) y "/perfil" (sin scroll vertical)
  Cuando se produce la transición de ruta
  Entonces el contenedor principal no debe sufrir saltos horizontales de ancho gracias a scrollbar-gutter stable
```

---

### Estrategia de Pruebas (QA - Verificación)
- [ ] Conmutar a modo oscuro en la Landing, hacer login con `admin.panaderia@hotmail.com` y constatar que todo el Dashboard conserve el tema oscuro.
- [ ] Ejecutar logout y comprobar que la Landing continúe en modo oscuro. Recargar con `F5` para auditar 0 destellos blancos.
- [ ] Acelerar el temporizador de inactividad en consola y comprobar que transcurrido el tiempo se invoque `signOut()` y redirija a `/login`.
- [ ] Cerrar la pestaña del navegador con la sesión iniciada, abrir una nueva pestaña y constatar que no acceda directo a rutas protegidas sin validar sesión.
- [ ] Hacer click en "Soporte" y "Documentación" en el footer de escritorio y validar que abra el modal con el enlace a WhatsApp `+5491162193426` y mailto `soporte@margenx.tech`.
- [ ] Inspeccionar en la pestaña Network de DevTools que al ingresar a `/perfil` se emita **una única petición** a `/api/auth/me`.
- [ ] Verificar con Slow 3G que el Navbar muestre el Skeleton y nunca el string `"Mi Comercio"`.
- [ ] Navegar entre vistas con y sin scroll vertical comprobando que el margen superior y el Navbar no tengan saltos de píxeles horizontales.

---

### Definition of Done (DoD)
- [ ] Persistencia de tema (`light`/`dark`) en `localStorage` implementada y libre de FOUC.
- [ ] Hook de seguridad de sesión (inactividad 30 min + validación de pestaña) activo y probado.
- [ ] Modal `SupportDocsModal` creado y vinculado en `desktop-footer.tsx`.
- [ ] `scrollbar-gutter: stable` incorporado en el CSS global.
- [ ] Eliminación de llamadas duplicadas a `/api/auth/me` y reemplazo de strings de fallback por Skeletons animados.
- [ ] 0 errores y 0 warnings en `npm run lint` y `npm run build`.
- [ ] PR abierto por Federico (@FedericoPaal) hacia `develop` con pipeline de CI en verde.