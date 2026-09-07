Todas viven en [`RegistryPropertiesTest.java`](https://github.com/simonmartinezunisabana/TYVS-Taller_Pruebas_Unitarias/blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java). Además de las 3 propiedades de referencia (R3, determinismo, totalidad), se agregaron:

- **`todoMenorDeEdadEsRechazado`** (regla de negocio, R5): para toda edad en `0..17`, todo nombre, todo id y todo género, una persona viva se rechaza con `UNDERAGE`.
- **`todoAdultoValidoSeRegistra`** (regla de negocio, R7): para toda edad en `18..120`, con id válido y persona viva, el resultado es `VALID`.
- **`elResultadoSiempreEsUnValorDelEnum`** (propiedad estructural, invariante de partición): el resultado siempre es una de las constantes de `RegisterResult`. En Java el propio sistema de tipos ya lo garantiza, pero queda documentado explícitamente como parte de la partición completa del dominio.

### Contraejemplo reducido (shrinking) — evidencia real

Para demostrar el shrinking se comentó temporalmente la guarda de `UNDERAGE` en `Registry` y se corrió `mvn clean test`. jqwik reportó:

```
Original Sample
---------------
  nombre: "naHYmARlNeIVFAjmund"
  id: 145
  edad: 9
  genero: FEMALE

Shrunk Sample (4 steps)
-----------------------
  nombre: ""
  id: 1
  edad: 0
  genero: MALE
```

La entrada aleatoria original (`edad=9`, un nombre de 19 caracteres, `id=145`) ya era suficiente para refutar la propiedad, pero jqwik la redujo a la versión mínima: `edad=0` (el borde exacto de la clase inválida), nombre vacío e `id=1`. Diagnosticar "edad 0" es inmediato; diagnosticar "edad 9 con nombre `naHYmARlNeIVFAjmund`" hubiera requerido descartar primero si el nombre o el id tenían algo que ver. Después de capturar esta evidencia se revirtió el cambio y se confirmó que la suite completa volvía a estar en verde.