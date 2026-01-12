---
model: claude-3-5-haiku-20241022
---

# Test Generator

Genera tests unitarios para el código seleccionado:

- Framework: pytest (Python) / Jest (JS) / según lenguaje detectado
- Cobertura: casos normales, edge cases, errores
- Mocking: dependencias externas cuando necesario
- Nombres descriptivos: `test_should_do_X_when_Y()`

Sigue el patrón Arrange-Act-Assert. Incluye docstrings en tests complejos.
