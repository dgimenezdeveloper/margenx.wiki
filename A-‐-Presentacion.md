# Presentación del 05/12 — qué mostrar, qué tocar y qué decir

Complementa `guia-defensa.md` (secciones 3 y 4). Ahí está el detalle técnico de cada paso; acá, el orden, las decisiones y el guion hablado.

## Decisiones

| Tema | Decisión | Por qué |
|---|---|---|
| **Video** | El **comercial de ~55 s** abre la presentación, **después** de una frase de gancho (no en frío). El video del campus (3:04) **no se pasa**: se entrega en el campus y queda como **plan B** si falla la demo. | La demo en vivo muestra lo mismo que el video largo; pasarlo entero gasta 3 de los 20 minutos y le quita sorpresa a la demo. |
| **Cómo se reproduce** | Desde el **archivo local**, en pantalla completa (o incrustado en el `.pptx` como archivo, no como enlace de YouTube o Drive). | No depender de la red del aula para lo único que tiene que salir perfecto. |
| **QR** | Aparece **solo al final** (cierre y preguntas) y queda en una esquina de la última lámina durante las preguntas. **No** durante la demo. | Si lo escanean al principio, miran el celular en lugar de la demo. |
| **A dónde lleva el QR y con qué usuario** | Al **login de staging** (`dev.margenx.tech/login`) con el usuario Demo de **staging**, escrito en la lámina (no dentro del QR). **Nunca** el administrador de producción. | La frase es "escaneen y pruébenlo" y las credenciales están en la lámina: `/instalar` es la guía para dejar la app en el inicio, y la landing pide un toque más para llegar al formulario. El login ya tiene el enlace a esa guía al pie. Con el admin de producción, cualquiera del público puede cambiar la contraseña, invitar gente, liberar precios o cargar ventas **mientras ustedes hacen la demo** sobre esa misma cuenta. Staging se puede romper sin consecuencias y se resiembra después. |
| **Staging para el público** | Limpiar la carga de volumen **el 04/12** (`dev volumen-limpiar`, `dev demo`, `dev ventas`). | Hoy el Panel de staging muestra 118 productos con márgenes absurdos: es lo primero que vería el público. |

## Antes de empezar (04/12 a la noche y 05/12 a la mañana)

- [ ] Reseed de la Demo de **producción** (`prod demo` y `prod ventas`) y de **staging** (arriba).
- [ ] Sesiones abiertas: admin en la compu del proyector, colaborador en un celular. No mostrar el login.
- [ ] Borrador del correo con `lista-demo-staging.csv` a `precios-demo-margenx@margenx.tech`, listo para enviar.
- [ ] **n8n:** mandar una lista de prueba esa mañana y confirmar que se procese (el 01/12 el trigger IMAP se colgó y hubo que reiniciar n8n). Después, reseed.
- [ ] Comercial y video del campus en la compu, abiertos y probados con sonido.
- [ ] Datos móviles de respaldo.

## Recorrido (20 min) y guion hablado

Las frases son una guía para decirlas con las propias palabras, no para leerlas. Lo marcado con 🖱️ es lo que se toca en pantalla; con ✏️, lo que **modifica datos** (por eso el reseed antes y después).

### 0:00 — Gancho (Lean, 40 s, sin láminas)

> "Antes de arrancar, una pregunta: ¿alguno sabe cuánto le deja, de verdad, un alfajor que vende? No el precio: lo que le queda después de pagar la manteca, el dulce de leche y todo lo que subió este mes. La mayoría de los comercios que visitamos no lo sabe. Y no porque no les importe: porque los precios cambian todas las semanas y nadie tiene tiempo de recalcular a mano. Para eso hicimos MargenX. Miren."

🖱️ Comercial (55 s).

### 1:30 — El problema real (Daro, 2 min)

> "Esto no lo inventamos. Lean es dueño de Química GyJ, un comercio de verdad. Con sus costos reales, MargenX encontró dos productos que se estaban vendiendo debajo del margen que el propio dueño se había puesto: el suavizante dejaba 28 % cuando él quería 40. Nadie se había dado cuenta."

Lámina "Lo que encontramos en los comercios": listas en formatos distintos, compra por bulto y receta en gramos, el empleado no debería ver los costos.

### 3:30 — La solución en una lámina (Mauri, 1:30)

> "La app es una web que se instala en el celular. Todo el cálculo vive en un solo lugar, el servidor; n8n es el cartero: lee los correos y manda los avisos, pero nunca toca la base. Y lo que ve un empleado lo decide el servidor, no la pantalla."

### 5:00 — Demo en vivo (los cuatro, 9 min)

**Fede (2:30) — el dueño y la carga inicial**
🖱️ Panel → Insumos → Manteca (bulto de 2 kg a $19.000 → $9.500 el kilo) → Productos → Alfajores (29,2 %, mínimo 28 %).
> "El proveedor te vende por bulto, la receta pesa en gramos. MargenX hace la cuenta. Fíjense los alfajores: 29,2 % y el mínimo es 28. Están en el borde. Guarden ese número."

🖱️✏️ (+30 s) Insumos → **Cargar desde planilla** → *Descargar plantilla* (mostrarla un segundo) → subir `lista-insumos.csv` ya completada → la revisión con **Válidas, Repetidas y Con error** → Importar.
> "¿Y cómo empieza un comercio que tiene cien insumos? No los carga de a uno: baja nuestra plantilla, la completa en Excel y la sube. MargenX le muestra antes qué está bien, qué ya tenía cargado y qué tiene un error, y recién ahí importa."

(Preparar el CSV antes: 2 insumos nuevos, 1 repetido —Harina 000 (demo)— y 1 sin costo. Es el mismo que se usó para la captura del manual.)

**Daro (3 min) — la lista por correo**
🖱️✏️ Enviar el correo con la lista.
> "Ahora hago lo que haría el dueño: me llegó la lista del mayorista y la reenvío. Nada más. Mientras viaja, les cuento qué trae: la manteca sube un 10 %, el azúcar un 58 %… y una levadura que esta panadería ni usa. ¿Qué creen que va a pasar con los alfajores?"

(Dejar que contesten. Si tarda, mostrar n8n → Executions.)

🖱️ Insumos (manteca a $10.500) → Alfajores (26,3 %, debajo del mínimo) → Cuarentena (azúcar retenido).
> "La manteca se aplicó sola. El azúcar no: un salto de 58 % es sospechoso, así que queda en cuarentena hasta que el dueño lo mire. Y la levadura ni aparece: solo se toca lo tuyo."

**Mauri (2 min) — del aviso al precio**
🖱️ Correo de alerta → Ajustar → Sugerir 28 % (**no guardar**) → Impacto en el margen.
> "Al dueño le llegó esto. Toca Ajustar, y Sugerir le completa el precio para volver a su mínimo. Ojo: MargenX evalúa; el precio lo decide él, que conoce su mercado."

**Lean (2 min) — el mostrador**
🖱️✏️ Celular como colaborador: Productos sin costos → Ventas: abrir turno, vender, ticket → (admin) Ganancia real → Descargar reporte (PDF).
> "Esto es lo que ve el empleado: precios para cobrar, ni un costo. Y no es que la pantalla los esconda: el servidor directamente no se los manda. Vendo, sale el ticket, y el dueño ve cuánto ganó de verdad hoy: lo cobrado menos lo que le costó cada cosa ese día."

### 14:30 — Calidad y proceso (Lean, 1:30)

> "Ocho sprints, cada cambio con pruebas automáticas y revisión de un compañero antes de entrar. La regresión final no encontró defectos graves. Y les mostramos también lo que no salió perfecto: el Panel tarda en cargar con 4G lenta, lo medimos y está en el plan."

Láminas de métricas y horas. (RNF-01 con los números de Lighthouse en incógnito, después de #514.)

### 16:00 — Qué necesita una PyME y qué sigue (Fede, 1:30)

> "Para arrancar alcanza con un celular, cargar sus insumos y reenviar las listas que ya le llegan. Lo que viene: stock por receta, planes con prueba gratis y la app en Google Play."

### 17:30 — Cierre (Daro, 1 min)

> "El encargado de Química GyJ lo resumió mejor que nosotros: actualizar un costo le llevó 'lo que tardaría en buscar el insumo y modificar el precio'. Eso es MargenX: que saber cuánto ganás no te cueste más que vender. Ahora les toca a ustedes: escaneen el QR y pruébenlo."

🖱️ Lámina de cierre con el QR y el usuario de staging.

### 18:30 — Preguntas

El QR queda en pantalla. Preguntas probables: `guia-defensa.md`, sección 9.

## Después

- [ ] Reseed de producción y staging.
- [ ] Cambiar la contraseña del usuario Demo de staging que se mostró en la lámina, y reactivar en el Clerk de staging los controles que se aflojaron (`guia-defensa.md`, sección 8).
