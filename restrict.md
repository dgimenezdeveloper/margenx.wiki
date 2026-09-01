
### 1. El Dilema Técnico (¿Por qué choca el `RESTRICT` con el `CASCADE`?)

En una base de datos relacional (PostgreSQL), cuando una tabla tiene una relación en árbol:

$$\text{Account} \xrightarrow{\text{CASCADE}} \text{Ingredient} \xrightarrow{\mathbf{RESTRICT}} \text{ProductIngredient} \xleftarrow{\text{CASCADE}} \text{Product} \xleftarrow{\text{CASCADE}} \text{Account}$$

Si ponés `RESTRICT` en la base de datos:
1. Cuando un usuario de la panadería quiera borrar un insumo suelto, Postgres lo frena (lo cual parece bueno).
2. **Pero cuando el sistema quiere borrar una cuenta entera (`Account`), PostgreSQL colapsa** porque el `RESTRICT` de `Ingredient` bloquea la eliminación antes de que la cascada de `Product` pueda limpiar la tabla intermedia.

---

### 2. ¿Cómo se resuelve esto en la industria real (SaaS Multi-tenant)?

La regla estándar de diseño de software es:

| Nivel | Responsabilidad | Configuración |
| :--- | :--- | :--- |
| **Base de Datos (PostgreSQL)** | **Garantizar la limpieza y el aislamiento multiempresa.** Si una empresa se da de baja, todo su árbol de datos debe poder borrarse en cascada sin bloqueos. | `onDelete: Cascade` |
| **Capa de Aplicación (Backend / API)** | **Garantizar las reglas de negocio y la experiencia de usuario (UX).** No permitir que un colaborador borre un insumo si está en uso, informándole exactamente qué productos lo usan. | Validación en el controlador de Express (`if count > 0 return 400`) |

---

### 3. La diferencia de Experiencia de Usuario (UX)

####  Si lo dejamos con `RESTRICT` en la Base de Datos:
* Cuando el usuario hace clic en "Eliminar Insumo", el backend lanza una **excepción no controlada (Error 500 / Crash)** de PostgreSQL (que fue exactamente lo que le pasó a Leandro en Prisma Studio).
* El usuario en la app móvil ve un cartel genérico feo: *"Error 500: Foreign key constraint violation"*.

####  Si lo hacemos con Validación en Backend + `CASCADE` en Base de Datos:
* En el endpoint `DELETE /api/ingredients/:id`, el backend consulta primero:
  ```typescript
  // backend/src/controllers/ingredient.controller.ts
  export async function deleteIngredient(req: AuthenticatedRequest, res: Response) {
    const { id } = req.params;
    const accountId = req.user!.accountId;

    // 1. Verificamos si el insumo está en uso en alguna receta de esta cuenta
    const usageCount = await prisma.productIngredient.count({
      where: {
        ingredientId: id,
        product: { accountId }, // Seguridad multi-tenant
      },
    });

    if (usageCount > 0) {
      return res.status(400).json({
        error: `No se puede eliminar el insumo porque está siendo utilizado en ${usageCount} receta(s) activa(s).`,
      });
    }

    // 2. Si no está en uso, se borra de forma segura
    await prisma.ingredient.delete({
      where: { id, accountId },
    });

    return res.status(200).json({ message: "Insumo eliminado correctamente" });
  }
  ```
* **Resultado:**
  1. Si intentan borrar un insumo usado, el usuario recibe un mensaje claro y amigable en pantalla (*"No podés borrar Harina 000 porque está en la receta de Pan Francés"*).
  2. Si se da de baja la `Account`, la base de datos se limpia en 1 milisegundo sin errores.

---
