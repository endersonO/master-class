# Script de Demos en Vivo - Master Class Claude Code

Este documento contiene el script exacto para cada demo en vivo, con prompts copy-paste listos.

---

## 🎬 DEMO 1: Exploración de Código (5 min)

### Setup
- Abrir proyecto AICFL en VSCode
- Panel de Claude visible
- Archivo `cluster_manager.py` en el workspace

### Script

**Narración:**
> "Vamos a ver cómo Claude entiende código complejo sin que yo le explique nada."

**Prompt (copy-paste):**
```
Analiza el archivo server/core/cluster_manager.py y dame:

1. ¿Qué hace esta clase en términos generales?
2. ¿Cuáles son los 3 métodos más importantes?
3. ¿Qué patrón de persistencia usa? (describe cómo guarda/carga datos)

Sé conciso, máximo 5 bullet points por pregunta.
```

**Resultado esperado:**
- Claude usa `Read` tool para leer el archivo
- Identifica que es un gestor de clusters para federated learning
- Menciona: `delete_phase()`, `_execute_deletion()`, `find_in()`
- Describe "FEDn v1.0 pattern" con Redis storage

**Punto clave a resaltar:**
> "Noten que Claude no solo leyó el código, sino que entendió el CONTEXTO: federated learning, patrones distribuidos, persistencia. Esto es porque tiene acceso a TODO el proyecto, no solo a un archivo aislado."

---

## 🎬 DEMO 2: Code Review Automático (5 min)

### Setup
- Seleccionar método `_execute_deletion()` (líneas ~230-300)
- Tener custom command `/review` configurado

### Script

**Narración:**
> "Ahora vamos a pedirle que haga un code review. Yo selecciono el código y uso un comando personalizado."

**Acción:**
1. Seleccionar líneas 230-300 en `cluster_manager.py`
2. Escribir en Claude panel: `/review`

**Resultado esperado:**
```
🔴 CRITICAL:
- Race condition posible en línea 267-275: múltiples combiners
  pueden leer messages simultáneamente sin lock

🟡 MEDIUM:
- N+1 queries: Línea 250-260 lee cluster_data individualmente
  en un loop. Considera batch fetch.
- Función muy larga (70+ líneas): dificulta testing y debugging

🟢 NICE TO HAVE:
- Type hints faltantes para cluster_manager dict (línea 245)
- Logging insuficiente en caso de fallo parcial
```

**Punto clave a resaltar:**
> "Esto me tomó 10 segundos. Un code review manual tomaría 20-30 minutos. Y Claude detectó un race condition real que yo no había visto."

---

## 🎬 DEMO 3: Debugging Interactivo (7 min)

### Setup
- Tener preparado un "bug" ficticio (o real del proyecto)
- Comando `/debug` configurado

### Script

**Narración:**
> "Simulemos un bug real que tuve en este proyecto."

**Prompt (copy-paste):**
```
/debug

Tengo un problema donde algunos clusters aparecen como eliminados
en la lista global (cluster_manager.clusters) pero TODAVÍA aparecen
en la lista de un combiner específico (combiner.clusters).

Esto causa que los clients intenten conectarse a clusters inexistentes.

Investiga:
1. ¿Por qué está pasando?
2. ¿En qué parte del código se desincroniza?
3. ¿Cómo arreglarlo?
```

**Resultado esperado:**
Claude debería:
1. Leer `_execute_deletion()` y encontrar líneas 330-340
2. Identificar que se actualiza global cluster list PERO
3. Los per-combiner cluster lists se actualizan después (timing issue)
4. Proponer: actualizar ambos atómicamente o agregar verificación

**Narración durante la demo:**
> "Observen cómo Claude:
> 1. Primero LEE el código relevante (tool Read)
> 2. Luego BUSCA patrones (tool Grep)
> 3. ANALIZA el flujo de datos
> 4. PROPONE solución específica con números de línea
>
> Es como pair programming con alguien que conoce TODO tu codebase."

---

## 🎬 DEMO 4: Edición Colaborativa (5 min)

### Setup
- Método `find_in()` visible
- Tener git clean (sin cambios pendientes)

### Script

**Narración:**
> "Ahora voy a hacer una modificación real al código."

**Prompt (copy-paste):**
```
En el método find_in() de cluster_manager.py:

El comentario en línea 106 dice "Select clients with loss <= cluster boundary"
pero no explica QUÉ PASA si ningún client cumple el threshold.

Mejora ese comentario explicando el fallback behavior (líneas 109-111).
Mantén el estilo de comentarios del archivo.
```

**Resultado esperado:**
```python
# Original:
# Select clients with loss <= cluster boundary
selected_clients = [client["id"] for client in client_objs if client["loss"] <= cb]

# Modificado por Claude:
# Select clients with loss <= cluster boundary (CB).
# If no clients meet the threshold, fall back to selecting
# the best s clients with lowest loss to maintain minimum cluster size.
selected_clients = [client["id"] for client in client_objs if client["loss"] <= cb]
```

**Narración después:**
> "Noten que Claude:
> - Usó `Read` tool primero (SIEMPRE lee antes de escribir)
> - Usó `Edit` tool, no reescribió todo el archivo
> - Respetó la indentación exacta
> - Mantuvo el estilo de comentarios existente (conciso pero claro)"

**Mostrar git diff:**
```bash
git diff server/core/cluster_manager.py
```

---

## 🎬 DEMO 5: Git Integration (5 min)

### Setup
- Tener cambio del Demo 4 sin commitear
- Git configurado correctamente

### Script

**Narración:**
> "Ahora voy a pedirle que haga un commit de este cambio."

**Prompt (copy-paste):**
```
Crea un commit de este cambio.

Analiza el git diff y escribe un commit message que explique
QUÉ cambió y POR QUÉ es importante.

Sigue el estilo de commits anteriores (puedes ver git log).
```

**Observar en pantalla:**
Claude ejecutará:
1. `git status` → ve el archivo modificado
2. `git diff` → analiza el cambio exacto
3. `git log -5 --oneline` → ve estilo de commits previos
4. `git commit -m "..."`

**Resultado esperado:**
```bash
Improve documentation for cluster client selection fallback

Clarify fallback behavior in find_in() when no clients meet the
cluster boundary threshold. This prevents confusion about how
minimum cluster size (s) is maintained during client selection.

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>
```

**Punto clave a resaltar:**
> "El commit message no solo describe QUÉ cambió (mejorar comentario)
> sino POR QUÉ importa (prevenir confusión, explicar comportamiento).
> Claude entendió el contexto del proyecto solo leyendo el código."

---

## 🎬 DEMO 6: Custom Commands (5 min)

### Setup
- Tener custom commands configurados
- Mostrar `.claude/commands/` en explorador

### Script

**Narración:**
> "Los custom commands son como tener asistentes especializados.
> Voy a mostrar 3 que uso constantemente."

### 6A: /explain (Teaching Mode)

**Acción:**
- Seleccionar método `delete_phase()` completo
- Escribir: `/explain`

**Resultado esperado:**
Claude explica en modo "teaching":
```
## ¿Qué hace?
Ejecuta la fase de eliminación de clusters en el algoritmo AICFL.

## ¿Cómo funciona?
1. Itera sobre todos los clusters del combiner actual
2. Para cada cluster, verifica si tiene menos de `s` clientes
3. Incrementa un "deletion factor" (DF) si está bajo threshold
4. Si DF >= th_del, marca el cluster para eliminación
5. Coordina con prime combiner para ejecutar la eliminación global

## ¿Por qué así?
- Threshold-based deletion evita eliminar clusters temporalmente pequeños
- Coordinación centralizada previene race conditions
- DF incremental da tiempo a clusters para recuperarse

## Gotchas
- Empty clusters (0 clients) NO se eliminan inmediatamente (ver línea 160)
- La eliminación es un proceso de 2 fases: propuesta + ejecución
```

**Narración:**
> "Esto es perfecto para onboarding de nuevos devs, o para documentación interna."

### 6B: /test (Test Generation)

**Acción:**
- Seleccionar método `find_in()`
- Escribir: `/test`

**Resultado esperado:**
```python
import pytest
from unittest.mock import Mock, MagicMock

class TestClusterManager:

    def test_find_in_should_select_clients_below_threshold(self):
        """When clients have loss <= CB, they should be selected."""
        # Arrange
        manager = ClusterManager(adapter=Mock(), logger=Mock(), s=2, th_del=2)
        manager.adapter.get_attr_value = MagicMock(return_value={
            "clients": [
                {"id": "client1", "loss": 0.3},
                {"id": "client2", "loss": 0.5},
                {"id": "client3", "loss": 0.7}
            ]
        })
        cluster_data = {
            "CB": 0.6,
            "clients": ["client1", "client2", "client3"]
        }

        # Act
        result = manager.find_in(cluster_data)

        # Assert
        assert set(result) == {"client1", "client2"}

    def test_find_in_should_fallback_to_best_s_clients_when_none_qualify(self):
        """When no clients meet CB threshold, select best s clients."""
        # Arrange
        manager = ClusterManager(adapter=Mock(), logger=Mock(), s=2, th_del=2)
        manager.adapter.get_attr_value = MagicMock(return_value={
            "clients": [
                {"id": "client1", "loss": 0.8},
                {"id": "client2", "loss": 0.9},
                {"id": "client3", "loss": 0.7}
            ]
        })
        cluster_data = {
            "CB": 0.5,  # All clients above threshold
            "clients": ["client1", "client2", "client3"]
        }

        # Act
        result = manager.find_in(cluster_data)

        # Assert
        assert len(result) == 2
        assert "client3" in result  # Lowest loss
        assert "client1" in result  # Second lowest
```

**Narración:**
> "En 10 segundos generó tests con:
> - Arrange-Act-Assert pattern
> - Mocking apropiado
> - Casos edge incluidos (fallback behavior)
> - Nombres descriptivos
>
> Esto me ahorra 30-45 minutos de escribir tests manualmente."

### 6C: Model Switching (/haiku, /sonnet, /opus)

**Acción:**
Mostrar diferencia de respuesta entre modelos para la misma tarea.

**Prompt 1 (con Haiku):**
```
/haiku
Resume en 1 párrafo qué hace la clase ClusterManager
```

**Resultado esperado (rápido, conciso):**
```
ClusterManager gestiona clusters y asignaciones de clients en AICFL.
Implementa lógica de delete_phase con thresholds, coordina entre
combiners, y persiste estado en Redis vía adapter.
```

**Prompt 2 (con Opus):**
```
/opus
¿Qué patrones de diseño usa ClusterManager y cuáles son sus trade-offs?
```

**Resultado esperado (profundo, analítico):**
```
ClusterManager implementa varios patrones:

1. **Repository Pattern** (adapter)
   - Pro: Abstrae persistencia, facilita testing
   - Con: Overhead de indirección, requiere sincronización

2. **Coordinator Pattern** (prime combiner)
   - Pro: Previene race conditions en operaciones distribuidas
   - Con: Single point of failure, latencia de coordinación

3. **Threshold-based State Machine** (DF/th_del)
   - Pro: Tolerancia a transientes, evita flapping
   - Con: Delays en respuesta a cambios reales

Los trade-offs principales son consistencia vs performance...
```

**Narración:**
> "Haiku ($0.001 per 1k tokens) para respuestas rápidas.
> Opus ($0.075 per 1k tokens) para análisis profundo.
> Esto me ahorra 50-70% en costos de API."

---

## 🎬 DEMO 7: Plan Mode (7 min)

### Setup
- Tener una feature compleja preparada (o usar ejemplo ficticio)

### Script

**Narración:**
> "Para cambios complejos, uso Plan Mode. Claude explora el código,
> diseña una solución, y me pide aprobación ANTES de escribir nada."

**Prompt (copy-paste):**
```
Quiero agregar un mecanismo de backup automático antes de cada
delete_phase(), para poder restaurar clusters eliminados por error.

Requisitos:
- Backup debe incluir: cluster data, client list, model checkpoints
- Formato: JSON con timestamp
- Almacenamiento: mismo Redis que usa el adapter
- Comando de restore: /restore [timestamp]

Usa Plan Mode para diseñar esta feature.
```

**Resultado esperado:**

Claude debería:
1. Entrar en Plan Mode automáticamente (o usar `EnterPlanMode` tool)
2. Leer archivos relevantes: `cluster_manager.py`, `adapter.py`
3. Proponer arquitectura:

```markdown
# Implementation Plan: Cluster Deletion Backup System

## 1. Analysis
- Current state: delete_phase() es irreversible (línea 147)
- Storage: Redis via adapter (FEDn v1.0 pattern)
- Scope: ~150 líneas de código nuevo + modificaciones

## 2. Proposed Architecture

### New Components:
**A. BackupManager class** (nuevo archivo: `backup_manager.py`)
- `create_backup()`: serialize cluster state
- `list_backups()`: query available backups
- `restore_backup(timestamp)`: deserialize and apply state

**B. Integration points:**
- `delete_phase()`: llamar backup ANTES de proponer deletions
- `adapter.py`: agregar methods `save_backup()`, `get_backup()`

### Data Structure:
```python
backup = {
    "timestamp": "2026-01-12T10:30:00Z",
    "clusters": [...],  # from cluster_manager
    "clients": [...],
    "cluster_data": {...},  # individual cluster states
    "models": {...}  # refs to model checkpoints
}
```

## 3. Implementation Steps

### Step 1: BackupManager skeleton
- Create `server/core/backup_manager.py`
- Implement serialization logic
- Unit tests for backup/restore

### Step 2: Adapter integration
- Add `save_backup()` to FEDnAdapter
- Add `get_backup()`, `list_backups()`
- Use same Redis client

### Step 3: ClusterManager integration
- Modify `delete_phase()` line 147
- Add try/catch for backup failures
- Log backup operations

### Step 4: Restore command
- Add custom command `.claude/commands/restore.md`
- Implement restore logic
- Add safety checks (confirm dialog)

### Step 5: Testing
- Integration test: backup → delete → restore
- Edge cases: concurrent backups, corrupted data
- Performance test: backup size/time

## 4. Files to Modify
- `server/core/cluster_manager.py` (+15 lines)
- `server/core/adapter.py` (+30 lines)
- NEW: `server/core/backup_manager.py` (~100 lines)
- NEW: `tests/test_backup_manager.py` (~80 lines)

## 5. Risk Assessment
🔴 **Risks:**
- Backup overhead may slow delete_phase (~100-200ms)
- Redis storage growth (mitigation: TTL on old backups)
- Race condition if backup happens during cluster update

🟢 **Mitigations:**
- Async backup (non-blocking)
- Auto-cleanup backups older than 7 days
- Lock cluster state during backup creation

## 6. Estimated Effort
- Implementation: ~2-3 hours
- Testing: ~1 hour
- Documentation: ~30 min

---

**Ready to proceed with this plan?**
Options:
A) Yes, implement as proposed
B) Modify the approach (specify changes)
C) Show me alternative architectures
```

**Narración después:**
> "Esto es INCREÍBLE. Claude:
> 1. Entendió mi codebase existente
> 2. Propuso una arquitectura coherente con mis patrones
> 3. Identificó riesgos que yo no había pensado
> 4. Me dio una estimación de esfuerzo
> 5. Y todo ANTES de escribir una línea de código
>
> Si yo empezara a codear directamente, probablemente cambiaría
> de enfoque 2-3 veces. Esto me ahorra horas de refactoring."

**Acción final:**
```
Claude: ¿Proceder con el plan?
Tú: "A) Yes, implement as proposed"
```

Claude empezará a implementar, archivo por archivo, consultándote en decisiones ambiguas.

---

## 🎬 DEMO 8: .claudeignore Optimization (3 min)

### Setup
- Tener un proyecto con muchos archivos
- Mostrar uso de tokens ANTES y DESPUÉS

### Script

**Narración:**
> "Un error común es dejar que Claude lea TODO. Esto cuesta dinero
> y hace búsquedas lentas. Les muestro la diferencia."

**ANTES (sin .claudeignore):**

**Prompt:**
```
/memory
```

**Resultado:**
```
Indexed files: 1,247
Total size: 45 MB
Includes:
- __pycache__/ (327 files) ← ❌ innecesario
- .venv/ (892 files) ← ❌ innecesario
- data/ (18 files, 30 MB) ← ❌ innecesario
- Actual source: 28 files
```

**Acción:**
Crear `.claudeignore`:
```
__pycache__/
*.pyc
.venv/
data/
*.csv
*.log
```

**DESPUÉS (con .claudeignore):**

**Prompt:**
```
/memory
```

**Resultado:**
```
Indexed files: 28
Total size: 1.2 MB
All relevant source code ✅
```

**Narración:**
> "Pasé de 45 MB a 1.2 MB. Eso es:
> - 97% menos tokens
> - Búsquedas 10x más rápidas
> - ~$15-20/mes de ahorro
>
> Configurar .claudeignore lleva 2 minutos. Es la mejor
> optimización de costo/beneficio que puedes hacer."

---

## 🎬 DEMO 9: Error Recovery (3 min)

### Setup
- Preparar prompt que causará error intencional

### Script

**Narración:**
> "¿Qué pasa si Claude se equivoca? Les muestro cómo iterar."

**Prompt inicial (intencionalmente vago):**
```
Mejora la performance de ClusterManager
```

**Resultado esperado (malo):**
Claude hace cambios genéricos sin entender contexto real.

**Narración:**
> "Esto está mal. Claude no sabe QUÉ optimizar. Voy a iterarlo."

**Prompt 2 (específico):**
```
Espera, deshacer esos cambios.

Lo que realmente necesito es optimizar el N+1 query problem
en _execute_deletion() líneas 250-260.

En lugar de leer cluster_data individualmente en el loop,
batch-fetch todos los clusters de una vez.
```

**Resultado esperado (bueno):**
```python
# ANTES (N+1 queries):
for cluster_id in all_clusters:
    cluster_data = self.adapter.get_attr_value(
        self.adapter.prime_combiner,
        f"cluster_manager_{cluster_id}"
    )
    # procesar...

# DESPUÉS (1 query):
cluster_ids_keys = [f"cluster_manager_{cid}" for cid in all_clusters]
all_cluster_data = self.adapter.get_batch_attr_values(
    self.adapter.prime_combiner,
    cluster_ids_keys
)
clusters_by_id = dict(zip(all_clusters, all_cluster_data))

for cluster_id in all_clusters:
    cluster_data = clusters_by_id[cluster_id]
    # procesar...
```

**Narración:**
> "Punto clave: La iteración es NORMAL. No esperen perfección
> en el primer prompt. Claude es una herramienta colaborativa,
> no mágica. Ustedes siguen siendo los expertos de su dominio."

---

## 🎯 TIPS PARA EJECUTAR DEMOS

### Antes de cada demo:
1. ✅ Tener el archivo/código ya abierto
2. ✅ Prompt pre-escrito en notas (copy-paste rápido)
3. ✅ Limpiar historial con `/clear` si cambia contexto
4. ✅ Zoom al panel de Claude (debe ser legible)

### Durante demos:
1. 🗣️ Narrar QUÉ estás haciendo MIENTRAS lo haces
2. 👁️ Pausa cuando Claude use tools (explica qué tool es)
3. 📊 Resalta números de línea cuando Claude los mencione
4. ⏸️ Pausa después de cada resultado para preguntas

### Si algo falla:
1. 🆘 Tener backup demo preparado (screenshot del resultado)
2. 🔄 Explicar que API puede ser lenta a veces
3. 💬 Usar el tiempo para explicar conceptos
4. 📹 Recordar que hay grabación para revisar después

### Timing:
- ⏱️ Cada demo debe ser 3-7 minutos MAX
- ⏱️ Dejar buffer de 2-3 min entre demos para Q&A
- ⏱️ Si vas retrasado, skip Demo 8 o 9 (menos críticos)

---

## 📋 CHECKLIST PRE-DEMOS

**15 minutos antes:**
- [ ] Claude Code abierto y funcionando
- [ ] Proyecto AICFL cargado
- [ ] Historial limpio (`/clear`)
- [ ] Custom commands configurados y probados
- [ ] .claudeignore configurado
- [ ] Git clean (no uncommitted changes) para Demo 5
- [ ] Conexión a Internet estable
- [ ] API key con créditos suficientes ($5 mínimo)
- [ ] Screen sharing configurado
- [ ] Zoom al panel de Claude (legible)
- [ ] Terminal visible
- [ ] Notificaciones silenciadas
- [ ] Este script abierto en pantalla secundaria

**Prompts copy-paste listos en:**
- [ ] Demo 1: Exploración
- [ ] Demo 3: Debugging
- [ ] Demo 4: Edición
- [ ] Demo 5: Git
- [ ] Demo 7: Plan Mode

---

**¡Éxito con tus demos! 🎬**
