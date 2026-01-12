# Quick Start - Master Class Claude Code

## 🚀 Para Comenzar en 5 Minutos

### Si Vas a DAR la Clase:
1. Lee [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md) completo (15 min)
2. Crea slides basados en [SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)
3. Practica demos con [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md)
4. Envía [PRE_CLASS_EMAIL.md](PRE_CLASS_EMAIL.md) 1 semana antes
5. Después de la clase: envía [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)

### Si Vas a TOMAR la Clase:
1. Instala Claude Code en VSCode
2. Configura API key (https://console.anthropic.com)
3. Agrega $5-10 USD de créditos
4. Lee [CHEATSHEET.md](CHEATSHEET.md) como referencia rápida

---

## 📁 Estructura del Repositorio

```
masterclass-demo/
│
├── README.md                    # Overview completo del proyecto
├── QUICK_START.md              # Este archivo (start here!)
│
├── 📚 MATERIALES INSTRUCTOR:
│   ├── MASTERCLASS_GUIDE.md    # Guía detallada (60 min, con timings)
│   ├── SLIDES_OUTLINE.md       # Template de 20 slides
│   ├── LIVE_DEMO_SCRIPT.md     # Scripts de demos con prompts copy-paste
│   ├── PRE_CLASS_EMAIL.md      # Email para enviar 1 semana antes
│   └── POST_CLASS_FOLLOWUP.md  # Email post-clase con tareas
│
├── 📋 MATERIALES ESTUDIANTES:
│   ├── CHEATSHEET.md           # Referencia rápida (comandos, tips)
│   └── .claudeignore           # Template de archivos a ignorar
│
└── 🛠️ CONFIGURACIÓN:
    └── .claude/commands/        # 5 custom commands listos para usar
        ├── review.md           # Code review automático
        ├── debug.md            # Debugging helper
        ├── doc.md              # Generación de documentación
        ├── explain.md          # Teaching mode
        └── test.md             # Generación de tests
```

---

## ⏱️ Tiempos Estimados

### Preparación del Instructor:
- Primera vez dando la clase: **3-4 horas**
  - Lectura de materiales: 1 hora
  - Creación de slides: 1 hora
  - Práctica de demos: 1-2 horas

- Clases subsecuentes: **1 hora** (solo repaso)

### Preparación de Estudiantes:
- Setup básico: **15-20 minutos**
- Lectura opcional: **25 minutos**

---

## 🎯 Objetivos de Aprendizaje

Al terminar la master class, los estudiantes podrán:

**Nivel Básico (Todos):**
- ✅ Usar Claude Code en VSCode
- ✅ Comandos esenciales (`/model`, `/clear`, `/memory`)
- ✅ Hacer ediciones simples con Claude
- ✅ Crear commits con Claude

**Nivel Intermedio (80%):**
- ✅ Configurar custom commands
- ✅ Usar `.claudeignore` efectivamente
- ✅ Seleccionar modelo apropiado (Opus/Sonnet/Haiku)
- ✅ Code reviews automáticos

**Nivel Avanzado (30%):**
- ✅ Plan Mode para features complejas
- ✅ Iterar efectivamente con Claude
- ✅ Optimizar costos de API
- ✅ Enseñar Claude Code a otros

---

## 💡 Top 5 Takeaways

1. **"Claude SIEMPRE lee antes de escribir"**
   - Mejor práctica #1 para ediciones correctas

2. **Custom commands = multiplicadores de productividad**
   - 8 comandos pueden cubrir 80% de tus casos de uso

3. **Model selection = 50-70% ahorro en costos**
   - Haiku para tareas simples, Sonnet para día a día, Opus para arquitectura

4. **`.claudeignore` no es opcional**
   - Reduce tokens 40-60%, acelera búsquedas 10x

5. **Iteración es normal**
   - No esperes perfección en primer intento, Claude es colaborativo

---

## 🎬 Demos Destacadas

Las demos más impactantes (priorizarlas si tienes poco tiempo):

1. **Demo 2: Code Review Automático** (5 min)
   - Detecta bugs que humanos extrañan
   - ROI más obvio

2. **Demo 3: Debugging Interactivo** (7 min)
   - Muestra el "pensamiento" de Claude
   - Muy impresionante para audiencia técnica

3. **Demo 5: Git Integration** (5 min)
   - Casos de uso inmediato
   - Todo developer usa git

4. **Demo 6: Custom Commands** (5 min)
   - El "secreto" de poder users
   - Fácil de replicar

5. **Demo 7: Plan Mode** (7 min)
   - Para problemas complejos
   - Diferenciador vs otras herramientas

---

## 📊 Métricas de Éxito

### Para Instructor:
- [ ] 80%+ de asistentes completan setup durante clase
- [ ] 5+ preguntas de calidad durante sesión
- [ ] Feedback promedio ≥4/5
- [ ] 50%+ completan tarea post-clase

### Para Estudiantes:
- [ ] Pueden usar Claude Code independientemente
- [ ] Configuraron ≥3 custom commands
- [ ] Usaron Claude en 1 tarea real
- [ ] Recomendarían la herramienta a colegas

---

## 🆘 Troubleshooting Rápido

### Problema: Claude Code no responde
**Solución:**
1. Verificar API key: Settings → Extensions → Claude Code
2. Chequear créditos: https://console.anthropic.com
3. Ver logs: Output panel → Claude Code

### Problema: Ediciones incorrectas
**Solución:**
1. Seleccionar código específico antes del prompt
2. Mencionar path completo: `en server/core/archivo.py`
3. Pedir a Claude rehacer con más contexto

### Problema: Muy caro
**Solución:**
1. Configurar `.claudeignore` agresivamente
2. Usar Haiku para tareas simples
3. `/clear` para limpiar contexto innecesario

---

## 📚 Recursos Clave

**Durante la Clase:**
- [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) - Prompts exactos para copiar
- [CHEATSHEET.md](CHEATSHEET.md) - Referencia rápida

**Después de la Clase:**
- [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md) - Tareas y ejercicios
- https://docs.anthropic.com/claude/docs - Docs oficiales

**Soporte Continuo:**
- Discord: discord.gg/anthropic
- GitHub: https://github.com/anthropics/claude-code

---

## ✅ Pre-Flight Checklist

### 30 Minutos Antes de la Clase:

**Setup Técnico:**
- [ ] Claude Code abierto y funcionando
- [ ] Proyecto de ejemplo cargado (AICFL o similar)
- [ ] Custom commands configurados y probados
- [ ] Git limpio (sin uncommitted changes)
- [ ] API key con créditos ($5+ mínimo)

**Presentación:**
- [ ] Screen sharing configurado
- [ ] Zoom al panel de Claude (legible)
- [ ] Terminal visible
- [ ] Notificaciones silenciadas
- [ ] Slides abiertos

**Materiales:**
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) en pantalla secundaria
- [ ] Prompts copy-paste listos
- [ ] Backup screenshots por si API falla

---

## 🎓 Certificación (Opcional)

Pueden ofrecer "certificado" simbólico si completan:
1. ✅ Asistencia a clase completa
2. ✅ 4 tareas post-clase completadas
3. ✅ 1 caso de uso real compartido
4. ✅ Encuesta de feedback

**Template:** Ver [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)

---

## 💰 Análisis de Costo-Beneficio

### Inversión:
- Preparación instructor: 3-4 horas (primera vez)
- Tiempo de clase: 1 hora
- Setup estudiantes: 15-20 min
- Créditos API para práctica: $5-10

### Retorno Esperado (por estudiante):
- Tiempo de desarrollo: -30 a -60% en tareas específicas
- Bugs encontrados: +40% antes de producción
- Test coverage: +20-30%
- Documentación: De 0 a completo en minutos

**ROI estimado:** Positivo después de 1-2 semanas de uso

---

## 🔄 Mejora Continua

Después de cada clase:
1. Recolectar feedback (encuesta)
2. Actualizar materiales basado en preguntas frecuentes
3. Agregar demos de casos de uso específicos del equipo
4. Medir impacto real (métricas de productividad)

**Contribuir de vuelta:**
- Compartir custom commands útiles
- Documentar casos de uso interesantes
- Reportar bugs/issues encontrados

---

## 📞 Contacto y Soporte

**Para usar estos materiales:**
- Licencia: MIT (usar libremente)
- Crédito apreciado pero no obligatorio
- Contribuciones bienvenidas vía PR

**Preguntas sobre el material:**
- GitHub Issues: [link-al-repo]/issues
- Email: [tu-email]

---

## 🚀 ¡Adelante!

Tienes todo lo que necesitas para dar una master class exitosa.

**Siguiente paso:**
→ Si vas a dar la clase: Abre [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md)
→ Si vas a tomarla: Abre [CHEATSHEET.md](CHEATSHEET.md)

**¡Mucha suerte! 🎯**
