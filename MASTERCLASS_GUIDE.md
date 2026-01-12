# Master Class: Claude Code en Acción
## Guía del Instructor - 60 minutos

---

## 🎯 OBJETIVO
Mostrar el uso práctico de Claude Code para desarrollo de software, basado en experiencia real con proyectos complejos (AICFL, federated learning).

---

## 📋 CHECKLIST PRE-CLASE

- [ ] Tener VSCode abierto con Claude Code instalado
- [ ] Proyecto AICFL cargado (`/Users/enderson/Documents/AICFL-module/aicfl-core`)
- [ ] Terminal integrada visible
- [ ] Custom commands configurados (mostrar `.claude/commands/`)
- [ ] Git configurado para demos de commits
- [ ] Tener ejemplo de código con "problema" preparado para debugging

---

## 🗓️ ESTRUCTURA (60 min)

### BLOQUE 1: Fundamentos (10 min)

#### 1.1 ¿Qué es Claude Code? (3 min)
**Mostrar:**
```bash
claude --version
```

**Explicar diferencias clave:**
| Claude Web | Claude Code |
|------------|-------------|
| Chat aislado | Contexto de proyecto completo |
| Copy-paste manual | Edición directa de archivos |
| Sin ejecución | Terminal integrado |
| Gratis/Pro | Requiere API key |

**Demo rápida:**
- Abrir Claude panel en VSCode (Cmd+Shift+P → "Claude")
- Mostrar cómo "ve" el workspace completo

#### 1.2 Mi Caso de Uso Real (4 min)
**Compartir pantalla: `cluster_manager.py`**

Explicar contexto:
- Proyecto: Sistema de Federated Learning adaptativo (AICFL)
- Complejidad: 447 líneas, gestión de estado distribuido
- Desafío: Múltiples patrones ("FEDn v1.0"), sincronización compleja

**Prompt en vivo:**
```
Explícame qué hace el método delete_phase() en cluster_manager.py
y cuáles son las decisiones de diseño más importantes
```

**Resultado esperado:** Claude lee el archivo y explica el algoritmo de eliminación de clusters, mencionando:
- Threshold-based deletion (DF/th_del)
- Coordination entre combiners
- Persistent storage pattern

#### 1.3 Primera Regla de Oro (3 min)
**"Claude siempre lee antes de escribir"**

Mostrar ejemplo MALO vs BUENO:
```
❌ MALO: "Agrega logging al método delete_phase"
✅ BUENO: "Lee cluster_manager.py y agrega logging al método delete_phase
          siguiendo el patrón existente del logger"
```

---

### BLOQUE 2: Flujo de Trabajo Básico (15 min)

#### 2.1 Comandos Esenciales (3 min)
Mostrar en terminal de Claude:
```bash
/help      # Ayuda completa
/model     # Cambiar entre opus/sonnet/haiku
/clear     # Limpiar conversación (útil para cambiar contexto)
/memory    # Ver qué recuerda Claude del proyecto
```

**Demo interactiva:**
- Ejecutar `/memory` para mostrar qué "sabe" del proyecto
- Ejecutar `/model` para enseñar selección de modelo

#### 2.2 Lectura Inteligente (4 min)
**Prompt:**
```
Encuentra todos los lugares donde se actualiza el estado de un cluster
en el codebase. Dame una lista con archivo:línea
```

**Mostrar cómo Claude:**
1. Usa `Grep` tool (ripgrep internamente)
2. Lee archivos relevantes
3. Devuelve referencias clickeables: `[cluster_manager.py:378](server/core/cluster_manager.py#L378)`

#### 2.3 Edición Colaborativa (5 min)
**Caso real: Mejorar un comentario**

Seleccionar líneas 150-160 de `cluster_manager.py` y hacer:

**Prompt:**
```
Este comentario "Defensive check" no es muy claro.
Reescríbelo explicando QUÉ puede fallar y POR QUÉ
```

**Observar:**
- Claude usa `Read` tool primero
- Usa `Edit` tool (no reescribe todo el archivo)
- Respeta la indentación exacta

#### 2.4 Git Integration (3 min)
**Demo de commit inteligente:**

1. Hacer un cambio pequeño (ej: el comentario anterior)
2. Prompt: `Crea un commit de este cambio`
3. Observar cómo Claude:
   - Ejecuta `git status`
   - Ejecuta `git diff`
   - Analiza el cambio
   - Escribe un commit message contextual
   - Ejecuta `git commit` con Co-Authored-By

**Mensaje esperado:**
```
Improve documentation for cluster deletion safety checks

Clarify defensive null checks in delete_phase() to explain
potential failure modes when cluster data is missing or malformed.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

---

### BLOQUE 3: Características Avanzadas (20 min)

#### 3.1 Custom Commands - El Poder Real (7 min)

**Mostrar estructura:**
```bash
tree .claude/
.claude/
└── commands/
    ├── opus.md       # Tareas complejas
    ├── sonnet.md     # Trabajo diario
    ├── haiku.md      # Tareas simples
    ├── review.md     # Code review
    ├── debug.md      # Debugging helper
    ├── doc.md        # Documentación
    ├── explain.md    # Teaching mode
    └── test.md       # Test generation
```

**Demo de cada comando:**

**a) `/review` (2 min)**
Seleccionar método `_execute_deletion()`:
```
/review
```

Resultado esperado: análisis de:
- Bug potencial: race condition en message collection
- Security: validación de delete_clusters input
- Performance: N+1 queries al leer cluster data
- Maintainability: función muy larga (70+ líneas)

**b) `/debug` (2 min)**
Prompt:
```
/debug

Tengo un error donde algunos clusters se eliminan pero siguen
apareciendo en la lista de un combiner. ¿Qué puede estar pasando?
```

Resultado: Claude investiga la sincronización entre:
- Global cluster list (cluster_manager)
- Per-combiner cluster lists (combiner.clusters)
- Timing de updates

**c) `/test` (2 min)**
Seleccionar método `find_in()`:
```
/test
```

Resultado: genera tests tipo:
```python
def test_find_in_should_select_clients_below_threshold():
    """When clients have loss <= CB, they should be selected."""
    # Arrange
    cluster_data = {
        "CB": 0.5,
        "clients": ["client1", "client2", "client3"]
    }
    # ... etc
```

**d) `/explain` (1 min)**
Para documentación o teaching:
```
/explain

Seleccionar el método get_cluster_data()
```

#### 3.2 Plan Mode (5 min)

**Cuándo usarlo:**
- No sabes exactamente cómo implementar algo
- Refactoring grande (>3 archivos)
- Arquitectura de features nuevas

**Demo:**
```
Quiero agregar un mecanismo de backup automático antes de cada
delete_phase. Entra en plan mode y diseña la solución.
```

**Observar cómo Claude:**
1. Lee archivos relevantes
2. Identifica puntos de integración
3. Propone arquitectura
4. Pide aprobación ANTES de escribir código

**Plan esperado:**
```markdown
# Plan: Cluster Deletion Backup System

## 1. Analysis
- Current deletion in `delete_phase()` is irreversible
- State stored in Redis via adapter
- Need point-in-time snapshots

## 2. Proposed Architecture
a) New BackupManager class
b) JSON snapshots before deletion
c) Restore command for recovery

## 3. Files to modify:
- cluster_manager.py (integrate backup call)
- NEW: backup_manager.py
- adapter.py (add backup methods)

## 4. Rollout:
- Step 1: Implement BackupManager
- Step 2: Add pre-deletion hook
- Step 3: Add /restore command
- Step 4: Add tests

Ready to proceed? [y/n]
```

#### 3.3 Model Selection Strategy (3 min)

**Tabla de decisión:**

| Modelo | Cuándo usar | Costo relativo | Ejemplo |
|--------|-------------|----------------|---------|
| **Opus 4.5** | Arquitectura compleja, algoritmos nuevos, debugging difícil | 💰💰💰 100% | Diseñar algorithm AICFL nuevo |
| **Sonnet 3.5** | Trabajo diario, reviews, refactors moderados | 💰 25% | Agregar feature a cluster_manager |
| **Haiku** | Docs, tests, cambios repetitivos | 💰 10% | Escribir docstrings, formatear |

**Demo rápida:**
1. `/haiku` → `"Documenta todos los métodos de ClusterManager"`
2. `/sonnet` → `"Refactoriza _execute_deletion para mejor legibilidad"`
3. `/opus` → `"Diseña un algoritmo de consensus para delete_phase distribuido"`

#### 3.4 Ignore Patterns (2 min)

**Mostrar `.claudeignore`:**
```
# Python
__pycache__/
*.pyc
.venv/

# Data (suelen ser muy grandes)
*.csv
data/
datasets/

# Models
*.pth
*.pkl
checkpoints/
```

**Por qué importa:**
- Reduce tokens/costo
- Acelera búsquedas
- Evita confusión con archivos generados

#### 3.5 Pro Tips Rápidos (3 min)

**1. Context Comments**
```python
# @claude: Esta función se llama desde 3 lugares diferentes,
# ten cuidado con breaking changes
def critical_function():
    pass
```

**2. Shift+Enter para Multi-línea**
(Mostrar escribiendo prompt largo sin enviarlo)

**3. Selection Matters**
- Seleccionar código → automáticamente en contexto
- Útil para "analiza ESTE método específico"

**4. Drag & Drop**
- Arrastrar imagen de diagrama
- Claude lo analiza y genera código

---

### BLOQUE 4: Troubleshooting y FAQs (10 min)

#### 4.1 Problemas Comunes (5 min)

**Problema 1: "Claude modificó el archivo equivocado"**
- ✅ Solución: Siempre selecciona el código o menciona el path exacto
- Prompt mejorado: `"Modifica SOLAMENTE el método delete_phase() en server/core/cluster_manager.py"`

**Problema 2: "Claude no encuentra mi función"**
- ✅ Solución: Usar `/memory` para ver si el archivo está indexado
- Si no: `"Lee todos los archivos en server/core/ primero"`

**Problema 3: "Las ediciones rompieron la indentación"**
- ✅ Solución: Pedir rehacer: `"La indentación está mal, usa exactamente 4 espacios"`

**Problema 4: "Claude es muy verboso"**
- ✅ Solución: Comandos custom con instrucciones de brevedad
- O: `"Responde en máximo 3 bullet points"`

**Problema 5: "Cómo deshago un cambio malo"**
- ✅ Git es tu amigo: `git checkout -- archivo.py`
- O Cmd+Z en editor (Claude no bloquea undo)

#### 4.2 Preguntas Frecuentes (5 min)

**Q: ¿Cuánto cuesta?**
A: Depende del plan API de Anthropic. Para desarrollo activo ~$20-50/mes.
   Tips para reducir costo:
   - Usa Haiku para tareas simples
   - `.claudeignore` bien configurado
   - `/clear` para limpiar contexto innecesario

**Q: ¿Es seguro? ¿Anthropic entrena con mi código?**
A: No. API comercial ≠ Claude Web. Tu código NO se usa para entrenamiento.
   Ref: https://www.anthropic.com/legal/commercial-terms

**Q: ¿Funciona offline?**
A: No, requiere conexión a API de Anthropic.

**Q: ¿Reemplaza a GitHub Copilot?**
A: Son complementarios:
   - Copilot: autocompletado inline, snippets rápidos
   - Claude Code: refactoring, arquitectura, debugging, revisión

**Q: ¿Puedo usar con otros lenguajes?**
A: Sí, soporta todos los lenguajes mainstream: Python, JS/TS, Go, Rust, Java, etc.

**Q: ¿Límite de tamaño de proyecto?**
A: No hay límite duro, pero proyectos >100k líneas necesitan `.claudeignore` bien configurado.

---

### BLOQUE 5: Caso Real y Cierre (5 min)

#### 5.1 Caso Real Completo (3 min)

**Historia:**
"En AICFL tuve un bug donde clusters vacíos se eliminaban inmediatamente,
causando race conditions cuando devices intentaban unirse.
Veamos cómo lo resolví con Claude."

**Demo:**
1. Mostrar el código ANTES (línea comentada con eliminación inmediata)
2. Prompt usado:
   ```
   Los clusters vacíos se eliminan inmediatamente pero deberían
   tener chance de recibir devices en EST phase.
   Modifica la lógica para usar DF/th_del también para clusters vacíos.
   ```
3. Mostrar código DESPUÉS (la versión actual con MODIFICATION comment)
4. Explicar que Claude:
   - Entendió el contexto del algoritmo AICFL
   - Mantuvo el patrón existente (DF/th_del)
   - Agregó comentarios explicativos

#### 5.2 Recursos y Next Steps (2 min)

**Dónde aprender más:**
- Docs oficiales: https://docs.anthropic.com/claude/docs/intro-to-claude
- GitHub: https://github.com/anthropics/claude-code
- Discord comunidad: https://discord.gg/anthropic

**Tarea para audiencia:**
1. Instalar Claude Code en VSCode
2. Configurar al menos 3 custom commands
3. Crear `.claudeignore` para su proyecto
4. Hacer 1 commit con Claude

**Mi configuración de ejemplo:**
Compartir link a:
- Repo con custom commands demo
- `.claudeignore` template
- Guía rápida de modelos

---

## 🎬 CIERRE

**Mensaje final:**
"Claude Code no reemplaza tu expertise como developer, la amplifica.
Es como tener un senior engineer disponible 24/7 para:
- Code review instantáneo
- Explorar codebases desconocidos
- Prototipar rápido
- Aprender patrones nuevos

La clave está en:
1. **Contexto claro** (comandos custom, selección, prompts específicos)
2. **Iteración** (no esperes perfección en primer intento)
3. **Validación** (TÚ sigues siendo responsable del código final)

¡Preguntas?"

---

## 📊 MÉTRICAS DE ÉXITO

Al final de la clase, la audiencia debería poder:
- [ ] Instalar y configurar Claude Code
- [ ] Usar comandos básicos (/model, /clear, /help)
- [ ] Crear al menos 1 custom command
- [ ] Entender cuándo usar cada modelo
- [ ] Hacer ediciones básicas con Claude
- [ ] Integrar con su workflow de git

---

## 🛠️ BACKUP SLIDES/DEMOS

Si sobra tiempo o hay preguntas específicas:

### Demo Extra 1: Multi-file Refactoring
Mostrar refactor que toca 3+ archivos simultáneamente

### Demo Extra 2: Test-Driven Development
Escribir test primero, pedir a Claude implementar

### Demo Extra 3: Documentation Generation
Generar README completo para módulo

### Demo Extra 4: CLI Integration
Usar claude desde terminal: `claude "refactor this function"`

---

## 📝 NOTAS DEL INSTRUCTOR

- Mantén prompts VISIBLES en pantalla grande
- Pausa después de cada demo para preguntas
- Comparte tu pantalla con zoom al panel de Claude
- Ten ejemplos de código preparados por si API es lenta
- Graba la sesión para compartir después

**¡Éxito con tu master class! 🚀**
