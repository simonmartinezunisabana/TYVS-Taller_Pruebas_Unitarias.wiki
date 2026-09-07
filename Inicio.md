**Dominio**: servicio de registraduría que registra personas con intención de votar. La clase `Registry` expone `registerVoter(Person)`, que aplica 7 reglas de negocio (R1–R7) en orden estricto y devuelve un `RegisterResult`.

**Alcance del taller**: implementar y probar con TDD las reglas que faltaban sobre el esqueleto guiado (iteraciones 1 y 2 del README, ya resueltas): validación de documento (R2), rango de edad biológico (R4), mayoría de edad (R5) y duplicados (R6). Además: property-based testing con jqwik, cobertura (JaCoCo), pruebas de mutación (PIT) y gestión de defectos.

**Equipo**: Simón Martínez García (trabajo individual).