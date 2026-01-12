# Claude Code - Cheat Sheet 📋

## 🚀 Instalación Rápida

```bash
# 1. Instalar extensión en VSCode
# Buscar: "Claude Code" en Extensions (Cmd+Shift+X)

# 2. Configurar API key
# Cmd+Shift+P → "Claude: Set API Key"

# 3. Abrir Claude panel
# Cmd+Shift+P → "Claude: Open"
# O click en ícono de Claude en Activity Bar
```

---

## ⌨️ Comandos Básicos

| Comando | Función | Cuándo usar |
|---------|---------|-------------|
| `/help` | Ver ayuda completa | Cuando estás perdido |
| `/model` | Cambiar modelo (opus/sonnet/haiku) | Ajustar costo/calidad |
| `/clear` | Limpiar conversación | Cambio de contexto/tema |
| `/memory` | Ver qué sabe del proyecto | Debugging, verificar indexación |

---

## 🧠 Selección de Modelo

### Opus 4.5 💰💰💰 (Más caro, más potente)
**Cuándo:**
- Arquitectura compleja
- Algoritmos nuevos
- Debugging muy difícil
- "No sé ni por dónde empezar"

**Ejemplo:**
```
/opus
Diseña un sistema de consensus distribuido para AICFL
que maneje particiones de red y conflictos de estado
```

### Sonnet 3.5 💰 (Balanceado - DEFAULT)
**Cuándo:**
- Trabajo día a día
- Refactorings moderados
- Code reviews
- Features estándar

**Ejemplo:**
```
/sonnet
Refactoriza el método _execute_deletion para mejor legibilidad
y separa la lógica de collection de la de actualización
```

### Haiku ⚡ (Rápido y barato)
**Cuándo:**
- Documentación
- Tests simples
- Cambios repetitivos
- Formateo

**Ejemplo:**
```
/haiku
Genera docstrings estilo Google para todos los métodos
de la clase ClusterManager
```

---

## 📝 Plantillas de Prompts

### Para Lectura/Exploración
```
Lee [archivo.py] y explícame:
1. Qué hace en términos generales
2. Cuáles son las 3 funciones más importantes
3. Qué dependencias externas usa
```

### Para Edición
```
En [archivo.py], modifica el método [nombre_método] para:
- [objetivo específico]
Mantén el estilo existente y respeta los type hints.
```

### Para Debugging
```
Tengo este error: [paste del stack trace]

El contexto es: [breve descripción]

Lee [archivos relevantes] e investiga:
1. Causa raíz
2. Por qué está pasando
3. Cómo arreglarlo sin romper otras cosas
```

### Para Code Review
```
Revisa [archivo o selección] buscando:
1. Bugs potenciales
2. Problemas de performance
3. Issues de seguridad
4. Mejoras de legibilidad

Prioriza por impacto. Dame ejemplos concretos.
```

### Para Git
```
Analiza los cambios actuales (git diff) y crea un commit
con un mensaje que explique QUÉ cambió y POR QUÉ.
Sigue el estilo de commits anteriores (git log).
```

---

## 🛠️ Custom Commands

### Estructura de Archivo
**Ubicación:** `.claude/commands/[nombre].md`

**Template:**
```markdown
---
model: claude-sonnet-4-5-20250929
---

# Título del Comando

Descripción de qué hace este comando.

Instrucciones específicas para Claude:
1. Paso 1
2. Paso 2
3. ...

Formato de output esperado o estilo a seguir.
```

### Ejemplo: /review
```markdown
---
model: claude-sonnet-4-5-20250929
---

# Code Review Command

Analiza el código seleccionado enfocándote en:
1. **Correctness**: Bugs, edge cases
2. **Security**: Vulnerabilidades comunes
3. **Performance**: Bottlenecks obvios
4. **Maintainability**: Legibilidad, complejidad

Prioriza por impacto (🔴 CRITICAL, 🟡 MEDIUM, 🟢 NICE).
No hagas cambios, solo analiza.
```

### Ejemplo: /test
```markdown
---
model: claude-3-5-haiku-20241022
---

# Test Generator

Genera tests unitarios para el código seleccionado usando:
- pytest (Python) / Jest (JS)
- Cobertura: casos normales + edge cases + errores
- Pattern: Arrange-Act-Assert
- Nombres: test_should_do_X_when_Y()
```

---

## 🚫 .claudeignore

**Ubicación:** Raíz del proyecto

**Qué ignorar:**
```
# Build artifacts
__pycache__/
*.pyc
*.pyo
build/
dist/

# Virtual environments
.venv/
venv/
ENV/

# IDEs
.vscode/
.idea/
*.swp

# Data (suelen ser grandes)
*.csv
*.json.gz
data/
datasets/

# Models
*.h5
*.pth
*.pkl
models/
checkpoints/

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db
```

**Por qué:** Reduce costo, acelera búsquedas, mejora enfoque

---

## 💡 Pro Tips

### 1. Context Comments
Guía a Claude con comentarios especiales:
```python
# @claude: Esta función es crítica para el sistema,
# ten mucho cuidado con breaking changes
def critical_function():
    pass
```

### 2. Selección Inteligente
- Selecciona código → automáticamente en contexto
- Útil para "analiza ESTE método" sin ambigüedad

### 3. Shift+Enter
- Escribe prompts multi-línea sin enviar
- Útil para instrucciones complejas

### 4. Iteración
No esperes perfección en el primer intento:
```
Prompt 1: "Refactoriza esta función"
Claude: [hace cambios]
Prompt 2: "Bien, pero mantén los type hints originales"
Claude: [ajusta]
Prompt 3: "Perfecto, ahora agrega docstring"
```

### 5. Referencias Explícitas
```
❌ "Arregla el bug"
✅ "Arregla el bug en server/core/cluster_manager.py línea 245"
```

---

## 🐛 Troubleshooting

### Claude modificó el archivo equivocado
**Solución:**
- Selecciona el código específico antes del prompt
- O menciona path completo: `en server/core/archivo.py`

### Claude no encuentra mi función
**Solución:**
```
/memory  # Ver qué tiene indexado
# Si falta:
Lee todos los archivos en [directorio] primero
```

### Indentación rota después de edit
**Solución:**
```
La indentación está mal. Reescribe usando exactamente
4 espacios para cada nivel de indentación.
```

### Claude es muy verboso
**Solución:**
- Agregar a custom command: "Respuestas concisas"
- O en prompt: "Responde en máximo 3 bullet points"

### ¿Cómo deshago cambios?
**Solución:**
- `git checkout -- archivo.py` (si está en git)
- `Cmd+Z` en editor (Claude no bloquea undo)
- Pedir a Claude: "Revierte los cambios del archivo X"

---

## 📊 Comparación Rápida

### Claude Code vs GitHub Copilot

| Característica | Claude Code | GitHub Copilot |
|----------------|-------------|----------------|
| **Tipo** | AI assistant | Autocompletado AI |
| **Uso principal** | Refactoring, arquitectura, debugging | Escribir código rápido |
| **Contexto** | Todo el workspace | Archivo actual + algunos vecinos |
| **Edición** | Multiarchivo | Inline |
| **Chat** | Conversacional | Limitado |
| **Git** | Integración completa | Limitada |
| **Costo** | API ($20-50/mes) | $10/mes (individual) |

**Recomendación:** Usa ambos. Son complementarios.

---

## ✅ Checklist de Setup

**Básico:**
- [ ] Extensión instalada
- [ ] API key configurada
- [ ] Panel de Claude abierto
- [ ] Probado con prompt simple

**Intermedio:**
- [ ] Creados 3+ custom commands
- [ ] Configurado .claudeignore
- [ ] Entendido modelo selection
- [ ] Hecho 1 commit con Claude

**Avanzado:**
- [ ] Custom commands para tu stack específico
- [ ] Hooks configurados (pre-commit, etc)
- [ ] Workflow de team definido
- [ ] Métricas de costo monitoreadas

---

## 🎓 Ejercicios de Práctica

### Ejercicio 1: Exploración
```
Objetivo: Familiarizarte con tu codebase
Prompt: "Analiza la estructura del proyecto y dame un resumen
        de qué hace cada directorio principal"
```

### Ejercicio 2: Code Review
```
Objetivo: Encontrar bugs con Claude
Selecciona: Tu función más compleja
Prompt: "/review" (o review manual si no tienes comando)
```

### Ejercicio 3: Refactoring
```
Objetivo: Mejorar legibilidad
Selecciona: Función con >50 líneas
Prompt: "Refactoriza esta función dividiéndola en submétodos
        más pequeños. Mantén el comportamiento exacto."
```

### Ejercicio 4: Testing
```
Objetivo: Aumentar coverage
Selecciona: Función sin tests
Prompt: "/test" (o genera tests manualmente)
Luego: Ejecuta los tests generados
```

### Ejercicio 5: Debugging Real
```
Objetivo: Resolver bug de tu backlog
1. Reproduce el error
2. Copia stack trace
3. Prompt: "Tengo este error: [paste]. Investiga causa raíz."
4. Sigue las sugerencias de Claude
5. Verifica la fix
```

---

## 📚 Recursos Adicionales

**Documentación:**
- https://docs.anthropic.com/claude/docs
- https://github.com/anthropics/claude-code

**Comunidad:**
- Discord: discord.gg/anthropic
- Reddit: r/ClaudeAI
- Twitter: @AnthropicAI

**Aprende más:**
- Anthropic Cookbook: https://github.com/anthropics/anthropic-cookbook
- Prompt Engineering Guide: https://docs.anthropic.com/claude/docs/prompt-engineering

---

## 🆘 Ayuda Rápida

**¿No funciona algo?**
1. Verifica API key: Settings → Extensions → Claude Code
2. Checa logs: Output → Claude Code (dropdown)
3. Reinicia VSCode
4. Reinstala extensión si persiste

**¿Preguntas o bugs?**
- GitHub Issues: https://github.com/anthropics/claude-code/issues
- Discord #claude-code channel

---

**¡Guardá este cheat sheet para consulta rápida! 🚀**
