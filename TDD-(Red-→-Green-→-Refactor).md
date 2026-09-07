El repositorio arranca en el estado descrito por el README al terminar la **Iteración 2** (guiada por el profesor): R1 (persona nula → `INVALID`) y R3 (persona muerta → `DEAD`) ya implementadas, con [`RegistryTest`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java) cubriendo ambos casos y `@BeforeEach` creando una instancia limpia de [`Registry`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java) por prueba.

A partir de ahí, se completaron 4 iteraciones más, cada una con su ciclo completo:

### Iteración 3 — R2: documento inválido (`id ≤ 0` → `INVALID`)

- 🔴 **RED**: `shouldRejectWhenDocumentIsZeroOrNegative`, parametrizada con `{0, -1, -100}`. Falla porque `Registry` todavía aceptaba cualquier `id`.
- 🟢 **GREEN**: se agregó `p.getId() <= 0` a la guarda de `INVALID`, evaluada **antes** que la de `alive` (respeta el orden R1→R7).
- 🔧 **REFACTOR**: se actualizó el comentario de la clase que listaba las reglas pendientes, quitando la que ya quedó resuelta.

### Iteración 4 — R4: rango de edad biológico (`edad < 0` o `edad > 120` → `INVALID_AGE`)

- 🔴 **RED**: `shouldRejectWhenAgeIsOutOfBiologicalRange`, parametrizada con `{-1, 121, -100, 200}` (los dos bordes exactos más dos valores adicionales de la clase inválida).
- 🟢 **GREEN**: guarda `p.getAge() < 0 || p.getAge() > 120` → `INVALID_AGE`, ubicada después de `DEAD` y antes de la lógica de `VALID`.
- 🔧 **REFACTOR**: se limpió nuevamente el comentario de reglas pendientes.

### Iteración 5 — R5: mayoría de edad (`edad < 18` → `UNDERAGE`)

- 🔴 **RED**: `shouldRejectWhenPersonIsUnderage`, parametrizada con los dos bordes de la clase "menor de edad": `{0, 17}`.
- 🟢 **GREEN**: guarda `p.getAge() < 18` → `UNDERAGE` (como `INVALID_AGE` ya filtró los negativos, esta condición cubre exactamente `0 ≤ edad < 18`).
- 🔧 **REFACTOR**: con esto ya no quedaba ninguna regla de edad pendiente, así que se limpiaron tanto el Javadoc de la clase como el `TODO` interno.

### Iteración 6 — R6: documento duplicado (`id` repetido → `DUPLICATED`)

- 🔴 **RED**: `shouldRejectDuplicatedId` — dos personas con el mismo `id` registradas en la **misma instancia** de `Registry`; se espera `VALID` en la primera y `DUPLICATED` en la segunda. Es la única prueba de la suite con dos actos y dos asserts, porque el comportamiento bajo prueba es justamente la relación entre dos llamadas consecutivas.
- 🟢 **GREEN**: se agregó `private final Set<Integer> usedIds = new HashSet<>()` como estado de instancia, con la guarda correspondiente antes del `return VALID`.
- 🔧 **REFACTOR** (el más grande, porque cerraba las 7 reglas): se eliminó el bloque de comentarios de "punto de partida" (ya no aplicaba, el dominio quedó completo) y se extrajeron las constantes `MIN_AGE`, `MAX_AGE` y `UNDERAGE_LIMIT` (`private static final`) en vez de dejar los literales `0`, `120` y `18` sueltos en las condiciones.

### Refactor adicional — cobertura del modelo

Al revisar el reporte de PIT apareció un hallazgo interesante (documentado como Defecto 05 en `defectos.md`): `Person.getName()` y `Person.getGender()` nunca son leídos por `Registry` (solo usa `getId()`, `getAge()` e `isAlive()`), así que esos dos getters quedaban sin cobertura real — la línea se ejecuta al construir la persona, pero ningún assert depende de su valor. Se agregó `PersonTest` para verificarlos directamente sobre el modelo, en vez de forzar a `RegistryTest` a depender de datos que no le corresponden a esa clase.