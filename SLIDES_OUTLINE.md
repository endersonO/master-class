# Slides Outline - Claude Code Master Class

## Slide 1: Portada
**Claude Code: De Tutorial a Práctica Real**
- Tu nombre
- Fecha
- "1 hora de experiencia hands-on"

---

## Slide 2: ¿Qué NO es esta clase?
❌ Repetir el tutorial de Anthropic
❌ Teoría sin práctica
❌ "Claude puede hacer todo"

✅ Uso real en proyecto complejo (AICFL)
✅ Configuraciones que SÍ importan
✅ Errores comunes y cómo evitarlos

---

## Slide 3: Claude Web vs Claude Code

| Característica | Claude Web | Claude Code |
|----------------|------------|-------------|
| **Acceso** | Browser | VSCode integrado |
| **Contexto** | Solo lo que copias | Todo el workspace |
| **Edición** | Manual copy-paste | Directa en archivos |
| **Git** | No integrado | Commits inteligentes |
| **Terminal** | No | Sí (ejecución de tests, etc) |
| **Costo** | Free/Pro ($20/mes) | API ($20-50/mes según uso) |

---

## Slide 4: Mi Caso Real - AICFL
**Proyecto:** Sistema de Federated Learning adaptativo
- **Complejidad:** 447 líneas en cluster_manager.py
- **Desafío:** Estado distribuido, sincronización entre nodos
- **Resultado:** Claude entendió patrones "FEDn v1.0" sin explicación

```python
# Ejemplo de complejidad manejada
def delete_phase(self):
    """Execute cluster deletion phase logic."""
    # Coordination entre múltiples combiners
    # Persistent storage pattern
    # Threshold-based deletion (DF/th_del)
```

---

## Slide 5: La Regla de Oro
# "Claude SIEMPRE lee antes de escribir"

**❌ Prompt malo:**
```
Agrega logging al método delete_phase
```

**✅ Prompt bueno:**
```
Lee cluster_manager.py y agrega logging al método delete_phase
siguiendo el patrón existente del self.logger
```

**Por qué:** Mantiene consistencia, entiende contexto, respeta estilo

---

## Slide 6: Comandos Esenciales
```bash
/help      # Ayuda completa
/model     # Cambiar entre opus/sonnet/haiku
/clear     # Nueva conversación (cambio de contexto)
/memory    # Qué sabe del proyecto
```

**Demo en vivo de cada uno**

---

## Slide 7: Custom Commands - El Verdadero Poder

```
.claude/commands/
├── opus.md       🧠 Arquitectura compleja
├── sonnet.md     ⚖️ Trabajo diario
├── haiku.md      ⚡ Tareas rápidas
├── review.md     🔍 Code review
├── debug.md      🐛 Debugging
├── doc.md        📝 Documentación
├── explain.md    👨‍🏫 Teaching mode
└── test.md       🧪 Test generation
```

**"Son como tener 8 asistentes especializados"**

---

## Slide 8: Demo - Custom Command /review

**Input:** Seleccionar código + `/review`

**Output esperado:**
```
🔴 CRITICAL:
- Race condition en message collection (línea 234)

🟡 MEDIUM:
- N+1 queries en cluster data reads
- Función _execute_deletion muy larga (70+ líneas)

🟢 NICE TO HAVE:
- Agregar type hints para cluster_data dict
```

---

## Slide 9: Model Selection Strategy

| Modelo | Cuándo | Costo | Ejemplo |
|--------|--------|-------|---------|
| **Opus 4.5** | Arquitectura nueva, algoritmos complejos | 💰💰💰 | "Diseña sistema de consensus distribuido" |
| **Sonnet 3.5** | Día a día, refactors, reviews | 💰 | "Mejora legibilidad de esta función" |
| **Haiku** | Docs, tests, repetitivos | 💸 | "Genera docstrings para todos los métodos" |

**Regla práctica:** Empieza con Sonnet, sube a Opus si se traba, baja a Haiku para tareas simples

---

## Slide 10: Plan Mode - Cuándo Usarlo

**SÍ usar Plan Mode:**
- ❓ No sabes exactamente cómo implementar
- 📁 Refactoring > 3 archivos
- 🏗️ Arquitectura de feature nueva
- 🤔 Múltiples enfoques posibles

**NO usar Plan Mode:**
- ✏️ Cambios obvios/pequeños
- 🐛 Bug fix simple
- 📝 Documentación

**Demo:** "Diseña sistema de backup antes de delete_phase"

---

## Slide 11: Git Integration

**Claude puede:**
1. Analizar `git diff`
2. Leer `git log` para estilo de commits
3. Escribir mensajes contextuales
4. Ejecutar `git commit` con Co-Authored-By

**Demo en vivo:**
```
Prompt: "Crea un commit de este cambio"

Resultado:
✅ git status
✅ git diff
✅ Análisis del cambio
✅ Commit message profesional
```

---

## Slide 12: .claudeignore - Optimización Crucial

```
# Python
__pycache__/
*.pyc
.venv/

# Data (muy grandes)
*.csv
*.parquet
data/

# Models
*.pth
checkpoints/
```

**Beneficios:**
- ⚡ Búsquedas más rápidas
- 💰 Menos tokens = menos costo
- 🎯 Mejor enfoque (sin ruido)

---

## Slide 13: Pro Tips

**1. Context Comments**
```python
# @claude: Esta función es crítica, cuidado con breaking changes
def critical_function():
    pass
```

**2. Shift+Enter** → Multi-línea sin enviar

**3. Selection matters** → Código seleccionado = automáticamente en contexto

**4. Drag & Drop** → Imágenes/diagramas → Claude los analiza

---

## Slide 14: Troubleshooting - Top 5 Problemas

| Problema | Solución |
|----------|----------|
| "Modificó archivo equivocado" | Selecciona código o menciona path exacto |
| "No encuentra mi función" | `/memory` para ver indexación |
| "Indentación rota" | `"Usa exactamente 4 espacios"` |
| "Muy verboso" | `"Responde en max 3 bullet points"` |
| "¿Cómo deshago?" | `git checkout --` o Cmd+Z |

---

## Slide 15: FAQ

**¿Cuánto cuesta?**
$20-50/mes para desarrollo activo. Tips: usa Haiku, configura .claudeignore

**¿Es seguro?**
Sí. Tu código NO se usa para entrenamiento (API comercial)

**¿Offline?**
No, requiere API de Anthropic

**¿Reemplaza Copilot?**
Complementario. Copilot = autocompletado. Claude = arquitectura/debugging

---

## Slide 16: Caso Real - Bug en AICFL

**Problema:**
Clusters vacíos se eliminaban inmediatamente → race conditions

**Solución con Claude:**
```
Prompt: "Los clusters vacíos deberían usar DF/th_del
también, no eliminarse inmediatamente"

Resultado: ✅ Modificó lógica correctamente
          ✅ Mantuvo patrón existente
          ✅ Agregó comentarios explicativos
```

**Tiempo:** 2 minutos vs ~30 minutos manualmente

---

## Slide 17: Recursos

**Oficial:**
- https://docs.anthropic.com/claude/docs
- https://github.com/anthropics/claude-code

**Mi configuración de ejemplo:**
- github.com/[tu-repo]/claude-configs
- Custom commands
- .claudeignore templates

**Comunidad:**
- Discord: discord.gg/anthropic

---

## Slide 18: Tarea Post-Clase

**Para hoy/mañana:**
1. ✅ Instalar Claude Code
2. ✅ Configurar 3 custom commands mínimo
3. ✅ Crear .claudeignore
4. ✅ Hacer 1 commit con Claude

**Para esta semana:**
1. Usar Plan Mode para 1 feature compleja
2. Comparar costos: Opus vs Sonnet vs Haiku
3. Compartir tu mejor custom command en Discord

---

## Slide 19: Mensaje Final

# Claude Code amplifica tu expertise, no la reemplaza

**Es tu:**
- 🔍 Code reviewer 24/7
- 📚 Explorador de codebases desconocidos
- ⚡ Prototipador rápido
- 👨‍🏫 Mentor para aprender patrones

**Las claves:**
1. **Contexto claro** → comandos custom, prompts específicos
2. **Iteración** → no esperes perfección en el primer intento
3. **Validación** → TÚ eres responsable del código final

---

## Slide 20: Q&A

# ¿Preguntas?

**Contáctame:**
- Email: [tu email]
- GitHub: [tu usuario]
- Discord: [tu usuario]

**Recursos compartidos:**
- Repositorio con ejemplos
- Grabación de esta clase
- Guía detallada (PDF)

---

## Slide Extra: Métricas de Éxito

**Si hoy aprendiste a:**
- ✅ Configurar Claude Code básico
- ✅ Usar /model para cambiar contextos
- ✅ Crear 1 custom command
- ✅ Entender cuándo usar cada modelo
- ✅ Integrar con tu workflow git

**¡La clase fue exitosa! 🎉**
