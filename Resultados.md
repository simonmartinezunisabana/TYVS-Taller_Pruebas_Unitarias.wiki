**Cobertura (JaCoCo)**

| Momento | Cobertura global | `domain.service` (dominio real) | `domain.model` |
|---|---|---|---|
| Después de agregar las 6 propiedades jqwik | 95% instrucciones / 100% ramas | 100% | 93% (`Person.getName()`/`getGender()` sin ejercitar) |
| Después de agregar `PersonTest` | **100%** | 100% | 100% |
<img width="1136" height="158" alt="image" src="https://github.com/user-attachments/assets/873bd79d-e809-4e88-b287-c74f00139c79" />

**Mutación (PIT)**

| Momento | Mutation score global | `domain.service` | `domain.model` |
|---|---|---|---|
| Antes de `PersonTest` | 91% (21/23) | 100% (17/17) | 67% (4/6) |
| Después de `PersonTest` | **100%** | 100% | 100% |
<img width="968" height="332" alt="image" src="https://github.com/user-attachments/assets/43b74843-3d5c-4a28-b946-af8ad38e04a6" />

**Mutante analizado**: los 2 mutantes sin cubrir en `domain.model` correspondían a cambiar el retorno de [`Person.getName()`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java) (por `""`) y `Person.getGender()` (por `null`). Ninguna prueba fallaba porque [`Registry.registerVoter`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java) nunca lee esos dos campos — no forman parte de ninguna regla de negocio (R1–R7), solo de `getId()`, `getAge()` e `isAlive()`. Se eliminaron agregando [`PersonTest.shouldExposeConstructorData`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/model/PersonTest.java), que verifica los 5 getters de `Person` directamente sobre el modelo.

Este hallazgo es en sí mismo un buen ejemplo de por qué la cobertura sola no basta (tal como explica el README): antes de `PersonTest`, la cobertura de instrucciones ya mostraba el hueco (93%), pero fue el mutation score el que confirmó *qué tan real* era ese hueco — dos mutantes viviendo tranquilamente porque ninguna prueba dependía de esos valores.