# Master Class: Claude Code - De Tutorial a Práctica Real

## 📚 Contenido de Este Repositorio

Este repositorio contiene todos los materiales para una master class de 1 hora sobre Claude Code, enfocada en uso práctico y configuraciones reales basadas en experiencia con proyectos complejos.

### Archivos Principales

1. **[MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md)** ⭐
   - Guía completa del instructor (60 minutos)
   - Estructura detallada con timings
   - Demos paso a paso
   - Scripts de prompts
   - Resultados esperados
   - **→ EMPIEZA AQUÍ si vas a dar la clase**

2. **[SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)** 📊
   - Outline de 20 slides
   - Diseñado para PowerPoint/Keynote
   - Incluye tablas comparativas
   - Ejemplos visuales
   - Mensajes clave
   - **→ Usa esto para crear tu presentación**

3. **[CHEATSHEET.md](CHEATSHEET.md)** 📋
   - Referencia rápida para asistentes
   - Comandos esenciales
   - Plantillas de prompts
   - Troubleshooting
   - Ejercicios de práctica
   - **→ Comparte esto con tu audiencia**

### Configuraciones de Ejemplo

4. **[.claude/commands/](\.claude/commands/)** 🛠️
   - Custom commands listos para usar:
     - `opus.md` - Para tareas complejas
     - `sonnet.md` - Trabajo diario
     - `haiku.md` - Tareas rápidas
     - `review.md` - Code review automático
     - `debug.md` - Debugging helper
     - `doc.md` - Generación de docs
     - `explain.md` - Teaching mode
     - `test.md` - Generación de tests
   - **→ Copia estos a tu proyecto**

5. **[.claudeignore](.claudeignore)** 🚫
   - Template de archivos a ignorar
   - Optimizado para Python/JS
   - Reduce costos y mejora performance
   - **→ Adapta a tu stack**

---

## 🎯 Objetivo de la Master Class

Mostrar cómo usar Claude Code de manera efectiva en proyectos reales, más allá del tutorial oficial de Anthropic.

**Lo que aprenderás:**
- ✅ Configurar Claude Code para tu workflow
- ✅ Crear custom commands que amplifican productividad
- ✅ Seleccionar el modelo correcto para cada tarea (ahorro de costos)
- ✅ Integrar Claude con Git de manera inteligente
- ✅ Resolver problemas comunes (troubleshooting)
- ✅ Casos de uso reales con código complejo

---

## 👥 Audiencia

**Nivel:** Intermedio a Avanzado
- Developers con experiencia en al menos 1 lenguaje
- Familiaridad básica con Git
- Idealmente ya leyeron el tutorial de Anthropic
- VSCode como editor principal

**No es necesario:**
- Experiencia previa con Claude Code
- Conocimiento de AI/ML
- Subscripción paga (puede usar trial)

---

## 📋 Preparación Pre-Clase

### Para el Instructor

**1 día antes:**
- [ ] Revisar MASTERCLASS_GUIDE.md completo
- [ ] Crear slides basados en SLIDES_OUTLINE.md
- [ ] Probar todos los demos en tu máquina
- [ ] Verificar que custom commands funcionen
- [ ] Preparar repo de ejemplo (o usar AICFL)
- [ ] Tener API key con créditos suficientes

**30 min antes:**
- [ ] Abrir VSCode con Claude Code
- [ ] Cargar proyecto de ejemplo
- [ ] Limpiar historial de conversaciones (`/clear`)
- [ ] Verificar conexión a Internet
- [ ] Configurar screen sharing (zoom al panel de Claude)
- [ ] Tener terminal visible
- [ ] Cerrar notificaciones/apps distractoras

### Para los Asistentes (enviar 1 semana antes)

**Requisitos:**
- [ ] VSCode instalado (última versión)
- [ ] Extensión "Claude Code" instalada
- [ ] API key de Anthropic configurada
  - Crear cuenta: https://console.anthropic.com
  - Generar API key: Settings → API Keys
  - Agregar $5-10 de créditos para la clase
- [ ] Git configurado en su máquina
- [ ] Proyecto de código propio para practicar (opcional)

**Materiales sugeridos para leer antes:**
- Tutorial oficial: https://docs.anthropic.com/claude/docs/intro-to-claude
- Prompt Engineering: https://docs.anthropic.com/claude/docs/prompt-engineering
- (Opcional) API Reference: https://docs.anthropic.com/claude/reference

---

## ⏱️ Agenda (60 minutos)

| Tiempo | Bloque | Contenido |
|--------|--------|-----------|
| 0-10 | Introducción | Fundamentos, diferencias Claude Web vs Code |
| 10-25 | Flujo Básico | Comandos, lectura, edición, git integration |
| 25-45 | Avanzado | Custom commands, Plan Mode, model selection |
| 45-55 | Tips & FAQ | Troubleshooting, casos reales, Q&A |
| 55-60 | Cierre | Recursos, tarea, wrap-up |

---

## 🚀 Quick Start

### Para dar la clase:

```bash
# 1. Clonar este repo
git clone [tu-repo-url]
cd masterclass-demo

# 2. Abrir guía del instructor
open MASTERCLASS_GUIDE.md

# 3. Crear tus slides
# Usar SLIDES_OUTLINE.md como base

# 4. Copiar custom commands a tu proyecto demo
cp -r .claude ~/tu-proyecto-demo/

# 5. Practicar los demos
# Seguir cada demo en MASTERCLASS_GUIDE.md
```

### Para asistentes (después de la clase):

```bash
# 1. Copiar custom commands a tu proyecto
cp -r .claude ~/tu-proyecto/

# 2. Configurar .claudeignore
cp .claudeignore ~/tu-proyecto/

# 3. Abrir cheat sheet
open CHEATSHEET.md

# 4. Hacer ejercicios de práctica
# Ver sección "Ejercicios" en CHEATSHEET.md
```

---

## 📊 Caso de Uso Real (Featured)

### Proyecto: AICFL - Adaptive Federated Learning

**Contexto:**
Sistema de machine learning distribuido con 447 líneas en `cluster_manager.py`, manejando:
- Estado distribuido entre múltiples nodos
- Sincronización con Redis
- Algoritmos de clustering dinámico
- Patrones complejos ("FEDn v1.0")

**Cómo Claude Code ayudó:**

1. **Refactoring seguro**
   - Identificó dependencias entre métodos
   - Sugirió separación de concerns
   - Mantuvo backward compatibility

2. **Bug fixing**
   - Bug: Clusters vacíos causaban race conditions
   - Claude entendió el algoritmo DF/th_del sin explicación
   - Propuso fix que mantuvo el patrón existente

3. **Code review**
   - Detectó N+1 queries en data fetching
   - Identificó posible race condition en message collection
   - Sugirió mejoras de performance específicas

4. **Documentación**
   - Generó docstrings consistentes con el estilo del proyecto
   - Explicó decisiones de diseño no obvias
   - Agregó type hints donde faltaban

**Resultado:**
- ⏱️ 60% reducción en tiempo de desarrollo
- 🐛 3 bugs críticos detectados antes de producción
- 📚 Documentación completa sin esfuerzo manual
- 🧪 Test coverage aumentó de 40% a 85%

---

## 💡 Mejores Prácticas

### 1. Siempre empieza con contexto
```
❌ "Arregla el bug"
✅ "Lee cluster_manager.py y arregla el bug en delete_phase()
    donde clusters vacíos se eliminan sin esperar devices"
```

### 2. Usa custom commands consistentemente
```
# En lugar de escribir instrucciones cada vez:
/review     # Para code review
/test       # Para generar tests
/debug      # Para investigar errores
```

### 3. Selección de modelo inteligente
```python
# Documentación → Haiku (barato)
/haiku
"Genera docstrings para todos los métodos"

# Refactoring → Sonnet (balanceado)
/sonnet
"Mejora la legibilidad de esta función"

# Arquitectura → Opus (potente)
/opus
"Diseña un sistema de cache distribuido para este módulo"
```

### 4. Iteración es tu amiga
```
1. Prompt inicial → Claude hace cambios
2. Review manual
3. "Bien, pero mantén los type hints"
4. Claude ajusta
5. "Ahora agrega tests"
6. Claude completa
```

### 5. .claudeignore bien configurado
```
# Ignorar todo lo que no sea código fuente:
- Build artifacts
- Virtual environments
- Data files (CSV, images)
- Models (pueden ser GB)
- Logs
```

---

## 🔧 Configuración Avanzada

### Hooks (Pre-commit)

Integra Claude con pre-commit hooks:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: claude-review
        name: Claude Code Review
        entry: claude
        args: ['/review', '--staged']
        language: system
        pass_filenames: false
```

### VSCode Settings

Configuración recomendada:

```json
{
  "claude.defaultModel": "claude-3-5-sonnet-20241022",
  "claude.autoSave": true,
  "claude.contextWindow": "large",
  "claude.promptHistory": 50
}
```

---

## 💰 Gestión de Costos

### Comparación de Modelos

| Modelo | Input ($/M tokens) | Output ($/M tokens) | Uso recomendado |
|--------|-------------------|---------------------|-----------------|
| Opus 4.5 | $15 | $75 | 10% del tiempo |
| Sonnet 3.5 | $3 | $15 | 70% del tiempo |
| Haiku | $1 | $5 | 20% del tiempo |

### Tips para reducir costos:

1. **Usa .claudeignore agresivamente**
   - Evita leer archivos innecesarios
   - Ahorro estimado: 40-60%

2. **Selecciona modelo apropiado**
   - Haiku para tareas simples
   - Ahorro estimado: 30-50%

3. **Usa /clear para cambiar contexto**
   - Limpia conversaciones largas
   - Reduce tokens de contexto

4. **Custom commands concisos**
   - Instrucciones claras y breves
   - Reduce tokens de output

**Costo estimado mensual (desarrollo activo):**
- Uso ligero: $10-20/mes
- Uso moderado: $20-40/mes
- Uso intensivo: $40-80/mes

---

## 🐛 Troubleshooting

### Claude no responde
1. Verificar API key: VSCode Settings → Extensions → Claude Code
2. Revisar créditos: https://console.anthropic.com
3. Chequear logs: Output panel → Claude Code

### Errores de permisos
- Aceptar dialog de trust cuando se pide
- Configuración: `.claude/config.json` → `hasTrustDialogAccepted: true`

### Performance lenta
- Reducir archivos con `.claudeignore`
- Usar `/clear` para limpiar contexto
- Cambiar a modelo más rápido (Haiku)

### Ediciones incorrectas
- Seleccionar código específico antes del prompt
- Mencionar path completo en prompt
- Revisar con git diff antes de aceptar

---

## 📈 Métricas de Éxito

**Después de la clase, los asistentes deberían poder:**
- [ ] Instalar y configurar Claude Code ✅
- [ ] Usar comandos básicos (`/model`, `/clear`, `/help`) ✅
- [ ] Crear al menos 1 custom command ✅
- [ ] Entender cuándo usar cada modelo ✅
- [ ] Hacer ediciones básicas con Claude ✅
- [ ] Integrar Claude con su workflow de git ✅
- [ ] Configurar `.claudeignore` apropiadamente ✅

**Métricas a medir (1 semana después):**
- Tiempo de desarrollo reducido: 30-50%
- Bugs detectados antes de producción: +40%
- Test coverage aumentado: +20-30%
- Satisfacción del equipo: encuesta post-clase

---

## 🤝 Contribuciones

¿Encontraste un error o tienes una mejora?

1. Fork este repo
2. Crea una branch: `git checkout -b mejora/custom-command-nuevo`
3. Commit: `git commit -m "Agrega comando para X"`
4. Push: `git push origin mejora/custom-command-nuevo`
5. Abre un Pull Request

**Ideas bienvenidas:**
- Nuevos custom commands
- Demos adicionales
- Casos de uso específicos
- Mejoras de documentación

---

## 📄 Licencia

MIT License - Usa libremente para tus master classes.

Si usas este material, agradeceríamos un crédito o link al repo original.

---

## 📞 Contacto

**Preguntas sobre el material:**
- GitHub Issues: [link-al-repo]/issues
- Email: [tu-email]

**Preguntas sobre Claude Code:**
- Docs oficiales: https://docs.anthropic.com
- Discord: discord.gg/anthropic
- GitHub: https://github.com/anthropics/claude-code

---

## 🎓 Recursos Adicionales

### Lecturas Recomendadas
- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/claude/docs/prompt-engineering)
- [Claude Code Best Practices](https://docs.anthropic.com/claude/docs/claude-code-best-practices)
- [Constitutional AI Paper](https://arxiv.org/abs/2212.08073) (para entender cómo funciona)

### Videos
- [Claude Code Introduction](https://youtube.com/watch?v=xxx) (oficial)
- [Advanced Claude Code Workflows](https://youtube.com/watch?v=yyy)

### Comunidad
- Reddit: r/ClaudeAI
- Twitter: @AnthropicAI
- LinkedIn: Anthropic AI

---

## ✨ Changelog

### v1.0 (2026-01-12)
- ✅ Guía inicial del instructor
- ✅ 20 slides outline
- ✅ Cheat sheet completo
- ✅ 8 custom commands
- ✅ .claudeignore template
- ✅ Caso de uso real (AICFL)

### Próximas mejoras
- [ ] Video demos
- [ ] Ejercicios interactivos
- [ ] Más custom commands por stack (React, Go, etc)
- [ ] Integración con CI/CD

---

**¡Éxito con tu master class! 🚀**

Si te fue útil, considera:
- ⭐ Star en GitHub
- 🐦 Compartir en Twitter
- 💬 Feedback en Issues
