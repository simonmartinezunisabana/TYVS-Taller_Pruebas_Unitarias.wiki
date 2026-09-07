Ejemplo representativo (`RegistryTest`):

```java
@Test
@DisplayName("Una persona viva y mayor de edad queda registrada")
void shouldRegisterValidPerson() {
    // Arrange: preparar los datos
    Person person = new Person("Ana", 1, 30, Gender.FEMALE, true);

    // Act: ejecutar la accion que queremos probar
    RegisterResult result = registry.registerVoter(person);

    // Assert: verificar el resultado esperado
    assertEquals(RegisterResult.VALID, result);
}
```

La única excepción deliberada es `shouldRejectDuplicatedId`, donde Act y Assert se repiten dos veces porque la regla que se prueba (duplicados) depende de la secuencia de dos llamadas sobre la misma instancia, no de una sola acción aislada.