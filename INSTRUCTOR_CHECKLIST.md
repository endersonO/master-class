# Master Class Instructor Checklist ✅

Imprime o ten en pantalla secundaria durante la clase.

---

## 📅 1 SEMANA ANTES

- [ ] Enviar [PRE_CLASS_EMAIL.md](PRE_CLASS_EMAIL.md) a todos los asistentes
- [ ] Crear evento en calendario con:
  - Link de Zoom/Meet
  - Link al repositorio de materiales
  - Recordatorio 1 día antes
- [ ] Crear canal de Slack/Discord: #claude-code-masterclass
- [ ] Preparar Google Form para feedback post-clase

---

## 📅 3 DÍAS ANTES

- [ ] Crear slides basados en [SLIDES_OUTLINE.md](SLIDES_OUTLINE.md)
- [ ] Revisar [MASTERCLASS_GUIDE.md](MASTERCLASS_GUIDE.md) completo
- [ ] Practicar demos principales (al menos 2-3 y 6-7)
- [ ] Verificar que custom commands funcionen
- [ ] Preparar proyecto de ejemplo (AICFL o similar)

---

## 📅 1 DÍA ANTES

- [ ] Enviar recordatorio con:
  - Link de la sesión
  - Checklist de preparación
  - Link al cheat sheet
- [ ] Revisar preguntas en Slack (si las hay)
- [ ] Probar screen sharing + audio en Zoom/Meet
- [ ] Descargar backup de slides (por si internet falla)

---

## 🌅 DÍA DE LA CLASE - MAÑANA

- [ ] Revisar [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md)
- [ ] Copiar prompts importantes a documento de notas
- [ ] Hacer dry-run mental de los 3 demos principales
- [ ] Verificar que tienes $5+ de créditos en API
- [ ] Cargar batería de laptop 100%

---

## ⏰ 30 MINUTOS ANTES

### Setup Técnico

**VSCode:**
- [ ] Claude Code abierto y funcionando
- [ ] Proyecto AICFL (o demo) cargado
- [ ] Historial limpio: `/clear` ejecutado
- [ ] Custom commands configurados en `.claude/commands/`
- [ ] `.claudeignore` configurado
- [ ] Panel de Claude visible y con buen zoom
- [ ] Terminal integrado visible

**Git:**
- [ ] Directorio limpio: `git status` sin cambios pendientes
- [ ] Branch nueva para demos: `git checkout -b demo-masterclass`
- [ ] Commit inicial hecho por si necesitas reset

**Sistema:**
- [ ] Cerrar apps innecesarias
- [ ] Silenciar notificaciones (Do Not Disturb)
- [ ] Cerrar email/Slack/mensajes
- [ ] WiFi estable (cable ethernet si es posible)
- [ ] Batería cargada + conectada

### Presentación

- [ ] Zoom/Meet abierto 15 min antes
- [ ] Screen sharing probado (compartir ventana, no toda la pantalla)
- [ ] Audio probado (micrófono + altavoces)
- [ ] Cámara funcionando (opcional)
- [ ] Recording configurado (grabar en la nube)

### Materiales

- [ ] Slides abiertos en pantalla principal
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) en pantalla secundaria
- [ ] [CHEATSHEET.md](CHEATSHEET.md) abierto (por si preguntan)
- [ ] Prompts copy-paste listos en documento de notas
- [ ] Backup screenshots de cada demo (por si API falla)

### Verificaciones Finales

- [ ] API key válida: ejecutar `/memory` en Claude
- [ ] Custom commands funcionan: probar `/review`
- [ ] Git funciona: ejecutar `git status`
- [ ] Screen sharing legible: texto de Claude panel se ve claro
- [ ] Hora correcta: sincronizado para empezar puntual

---

## 🎬 DURANTE LA CLASE (60 min)

### Introducción (10 min)

- [ ] ⏱️ 0:00 - Bienvenida y presentación personal
- [ ] ⏱️ 0:02 - Objetivo de la clase (no repetir tutorial)
- [ ] ⏱️ 0:04 - Quick poll: ¿Quién ya usó Claude Code?
- [ ] ⏱️ 0:05 - Claude Web vs Claude Code (tabla comparativa)
- [ ] ⏱️ 0:07 - Tu caso real: proyecto AICFL (mostrar complejidad)
- [ ] ⏱️ 0:09 - Regla de oro: "Claude lee antes de escribir"
- [ ] ⏱️ 0:10 - Preview de agenda

**Pausar para preguntas rápidas**

---

### Flujo Básico (15 min)

- [ ] ⏱️ 0:10 - Demo 1: Exploración de código (5 min)
  - Prompt: "Analiza cluster_manager.py..."
  - Mostrar herramientas que usa Claude (Read, Grep)
  - Resaltar referencias clickeables

- [ ] ⏱️ 0:15 - Comandos esenciales (3 min)
  - Ejecutar `/help`, `/model`, `/memory`
  - Explicar cuándo usar cada uno

- [ ] ⏱️ 0:18 - Demo 4: Edición colaborativa (5 min)
  - Seleccionar código
  - Prompt: "Mejora este comentario..."
  - Mostrar Read → Edit workflow
  - Verificar con `git diff`

- [ ] ⏱️ 0:23 - Demo 5: Git integration (5 min)
  - Prompt: "Crea un commit de este cambio"
  - Observar análisis de Claude
  - Mostrar commit message resultante

- [ ] ⏱️ 0:25 - Buffer para preguntas (2 min)

**Checkpoint: ¿Todos entienden el flujo básico?**

---

### Características Avanzadas (20 min)

- [ ] ⏱️ 0:27 - Intro custom commands (2 min)
  - Mostrar estructura `.claude/commands/`
  - "Son como asistentes especializados"

- [ ] ⏱️ 0:29 - Demo 2: /review (3 min)
  - Seleccionar método complejo
  - Ejecutar `/review`
  - Resaltar bugs encontrados
  - ROI obvio

- [ ] ⏱️ 0:32 - Demo 6B: /test (2 min)
  - Seleccionar función
  - Ejecutar `/test`
  - Mostrar tests generados

- [ ] ⏱️ 0:34 - Demo 6C: Model switching (3 min)
  - Mismo prompt con Haiku, Sonnet, Opus
  - Comparar calidad y costo
  - Tabla de decisión

- [ ] ⏱️ 0:37 - Demo 7: Plan Mode (7 min)
  - Prompt: "Diseña sistema de backup..."
  - Mostrar exploración de Claude
  - Resaltar plan detallado ANTES de codear
  - Punto clave: ahorra refactorings

- [ ] ⏱️ 0:44 - Demo 8: .claudeignore (3 min)
  - Mostrar `/memory` antes
  - Configurar .claudeignore
  - Mostrar `/memory` después
  - Resaltar ahorro de costos

**Pausar para preguntas (2-3 min)**

---

### Tips y Troubleshooting (10 min)

- [ ] ⏱️ 0:47 - Context comments (1 min)
  - Ejemplo: `# @claude: esta función es crítica`

- [ ] ⏱️ 0:48 - Top 5 problemas comunes (3 min)
  - Archivo equivocado → selección
  - No encuentra función → `/memory`
  - Indentación rota → especificar espacios
  - Muy verboso → custom commands
  - Cómo deshacer → git/Cmd+Z

- [ ] ⏱️ 0:51 - Demo 3: Debugging (si hay tiempo) (4 min)
  - Prompt: bug de race condition
  - Mostrar investigación de Claude
  - Resaltar pair programming feeling

- [ ] ⏱️ 0:55 - FAQ rápido (2 min)
  - Costo
  - Seguridad
  - Offline
  - vs Copilot

---

### Cierre (5 min)

- [ ] ⏱️ 0:57 - Caso real completo (2 min)
  - Bug de AICFL resuelto
  - Antes/después con tiempos

- [ ] ⏱️ 0:59 - Recursos y next steps (1 min)
  - Link a repo
  - Tarea de la semana
  - Office hours

- [ ] ⏱️ 1:00 - Top 5 takeaways (30 seg)
  - Lee antes de escribir
  - Custom commands
  - Model selection
  - .claudeignore
  - Iteración es normal

- [ ] ⏱️ 1:00 - Q&A abierto (hasta que se acaben preguntas)

---

## 🚨 Contingencias

### Si API de Claude está lenta/caída:
- [ ] Usar screenshots de backup
- [ ] Explicar el proceso teórico
- [ ] Más tiempo para Q&A
- [ ] Ofrecer demo 1-on-1 después

### Si vas atrasado (más de 5 min):
- [ ] Skip Demo 8 (.claudeignore) - mencionar en slides
- [ ] Skip Demo 3 (debugging) - compartir script
- [ ] Acelerar FAQ - compartir cheat sheet
- [ ] Reducir buffer entre secciones

### Si vas adelantado (sobran >5 min):
- [ ] Demo extra: Multi-file refactoring
- [ ] Q&A extendido
- [ ] Casos de uso específicos del equipo
- [ ] Tour por docs de Anthropic

### Si hay pregunta que no sabes responder:
- [ ] Admitir que no sabes (está bien!)
- [ ] "Excelente pregunta, la investigo y les respondo en Slack"
- [ ] Anotar para follow-up
- [ ] Seguir adelante

---

## 📊 DESPUÉS DE LA CLASE

### Inmediatamente (5 min)

- [ ] Parar grabación
- [ ] Guardar chat de preguntas
- [ ] Anotar feedback recibido en vivo
- [ ] Agradecer a asistentes

### Mismo Día (30 min)

- [ ] Subir grabación (YouTube/Drive)
- [ ] Enviar [POST_CLASS_FOLLOWUP.md](POST_CLASS_FOLLOWUP.md)
- [ ] Compartir link a materiales
- [ ] Publicar Google Form de feedback

### Próximos 3 Días

- [ ] Responder preguntas en Slack
- [ ] Consolidar feedback de encuesta
- [ ] Actualizar materiales según feedback
- [ ] Preparar office hours (si ofreciste)

### 1 Semana Después

- [ ] Enviar recordatorio de tarea
- [ ] Revisar quién completó ejercicios
- [ ] Compartir best practices descubiertas por el equipo
- [ ] Planear sesión avanzada (si hay interés)

### 1 Mes Después

- [ ] Pedir métricas de impacto
- [ ] Casos de éxito del equipo
- [ ] Identificar power users para future trainings
- [ ] Documentar ROI real

---

## 📈 Métricas de Éxito de la Sesión

Al terminar, evalúa:

**Engagement:**
- [ ] 80%+ de asistentes con cámara encendida (si aplicable)
- [ ] 5+ preguntas de calidad durante la sesión
- [ ] Ningún asistente abandonó temprano
- [ ] Chat activo con comentarios/reacciones

**Técnico:**
- [ ] Todos los demos funcionaron (o se manejaron contingencias)
- [ ] Timing: ±5 min del planeado
- [ ] Audio/video sin problemas técnicos mayores
- [ ] Grabación exitosa

**Follow-up:**
- [ ] Encuesta de feedback: 70%+ de respuestas
- [ ] Rating promedio: ≥4/5
- [ ] 50%+ completan tarea de la semana
- [ ] 3+ casos de uso compartidos en Slack

---

## 💡 Tips de Presentación

**Durante demos:**
- 🗣️ Narrar en voz alta QUÉ estás haciendo
- 👁️ Pausar cuando Claude usa herramientas (explicar tool)
- 📊 Resaltar números de línea en resultados
- ⏸️ Pausa después de cada resultado para asimilación
- ❓ "¿Alguna pregunta hasta aquí?" cada 10 min

**Manejo de energía:**
- ☕ Tener agua/café visible
- 💪 Pararte de vez en cuando (más energía)
- 😊 Sonreír (se escucha en la voz)
- 🎭 Variar tono para mantener atención
- 🎉 Celebrar cuando algo funciona bien

**Lenguaje corporal (si cámara on):**
- 👀 Ver directamente a la cámara
- 👐 Usar manos para enfatizar puntos
- 😌 Respirar profundo antes de empezar
- 🙌 Asentir cuando asistentes hablan

---

## 🎬 Frases Clave para Usar

**Aperturas:**
- "Perfecto, vamos a ver algo interesante..."
- "Este es mi demo favorito porque..."
- "Noten cómo Claude..."
- "Esto me ahorra X horas cada semana..."

**Transiciones:**
- "Pasemos a algo más avanzado..."
- "Ahora, la parte más útil..."
- "Momento de preguntas antes de continuar..."
- "¿Todos me siguen hasta aquí? ✋"

**Cuando algo falla:**
- "Interesante, la API está lenta hoy..."
- "No hay problema, tengo un backup..."
- "Aprovechemos esto para explicar..."
- "Esto es real, no todo siempre funciona perfecto..."

**Cierres:**
- "El punto clave aquí es..."
- "Recuerden que..."
- "Lo más importante de esta sección..."
- "¿Preguntas sobre esto?"

---

## ✅ Checklist Final - 5 Min Antes

**Respira profundo 3 veces** 🧘

- [ ] Agua/café al alcance
- [ ] Teléfono en modo avión
- [ ] Recording ON
- [ ] Screen sharing ON
- [ ] Audio confirmado
- [ ] [LIVE_DEMO_SCRIPT.md](LIVE_DEMO_SCRIPT.md) visible
- [ ] Timer/reloj visible
- [ ] Energía alta
- [ ] Sonrisa

---

## 🎯 Recuerda

✨ **Eres el experto.** Has usado Claude Code en proyectos reales.

✨ **Es OK no saber todo.** Admítelo y sigue adelante.

✨ **La práctica importa más que perfección.** Tus demos reales > teoría.

✨ **La audiencia quiere aprender.** Están de tu lado.

✨ **Diviértete.** Tu entusiasmo es contagioso.

---

## 🚀 ¡VAMOS!

**Tienes esto. Vas a dar una master class increíble.** 🎓

**Última verificación:** ¿Recording ON? ✅

**¡Empieza cuando estés listo!** 🎬
