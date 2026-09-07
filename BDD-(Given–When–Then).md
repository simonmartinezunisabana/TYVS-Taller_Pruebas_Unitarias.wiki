| Nombre del test (JUnit) | Escenario BDD |
|---|---|
| `shouldReturnInvalidWhenPersonIsNull` | **Given** la persona es `null`; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| `shouldRejectWhenDocumentIsZeroOrNegative` | **Given** la persona tiene `id ≤ 0` (`0`, `-1` o `-100`), edad 30 y está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID` |
| `shouldRejectDeadPerson` | **Given** la persona no está viva; **When** intento registrarla; **Then** el resultado debe ser `DEAD` |
| `shouldRejectWhenAgeIsOutOfBiologicalRange` | **Given** la persona tiene una edad fuera de `0..120` (`-1`, `121`, `-100` o `200`), id válido y está viva; **When** intento registrarla; **Then** el resultado debe ser `INVALID_AGE` |
| `shouldRejectWhenPersonIsUnderage` | **Given** la persona tiene entre 0 y 17 años (`0` o `17`), id válido y está viva; **When** intento registrarla; **Then** el resultado debe ser `UNDERAGE` |
| `shouldRegisterValidPerson` | **Given** la persona es adulta, está viva y su id es válido y único; **When** intento registrarla; **Then** el resultado debe ser `VALID` |
| `shouldRejectDuplicatedId` | **Given** ya se registró una persona con un `id`; **When** intento registrar otra persona distinta con el mismo `id`; **Then** el resultado debe ser `DUPLICATED` |