# Pautas de Presentación — Flujo Operativo Nicovita
## HTML Interactivo · Audiencia: Directores + Equipo Nicovita (cliente)

---

## Concepto central

**El flujo es EL centro de la presentación.** No hay slides separados — hay un único diagrama de flujo interactivo que revela capas de información según el contexto que JC necesite mostrar. Los controles superiores permiten cambiar entre vistas sin perder la referencia visual del proceso.

Esto se abre en navegador y se comparte como link. Tanto el equipo interno como el cliente pueden interactuar con él después de la reunión.

---

## Layout general

```
┌─────────────────────────────────────────────────────────┐
│  HEADER: Logo Ingenia + "Flujo Operativo Nicovita"      │
│         Subtítulo: "Planner Mensual — Plan de Confianza"│
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────┐ ┌───────────────┐ ┌────┐ ┌────┐ ┌────┐   │
│  │ ACTUAL  │ │PUNTOS QUIEBRE │ │PROP│ │ IA │ │KPIs│   │
│  └─────────┘ └───────────────┘ └────┘ └────┘ └────┘   │
│  ▲ toggle buttons — solo uno activo a la vez            │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │                                                 │    │
│  │          DIAGRAMA DE FLUJO CENTRAL              │    │
│  │                                                 │    │
│  │    ① → ② → ③ → ④ → ⑤ → ⑥★ → ⑦ → ⑧ → ⑨       │    │
│  │                                    │            │    │
│  │                              ⑤b → ⑥b★ → ⑦b     │    │
│  │                                                 │    │
│  │    → ⑩★ → ⑪                → ⑧b → ⑨b → ⑩b★→⑪b │    │
│  │                                                 │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  PANEL DE DETALLE (aparece al interactuar)      │    │
│  │  Contenido dinámico según capa + paso clicked   │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌──────────────┐                                       │
│  │  LEYENDA     │ Color-coded por actor                 │
│  └──────────────┘                                       │
└─────────────────────────────────────────────────────────┘
```

---

## Diagrama de flujo — Estructura visual

### Forma del diagrama
- **Horizontal** con bifurcación para Bloque 2
- Bloques como rectángulos redondeados conectados por flechas
- Bloque 1 (S1-S2) en línea superior
- Bloque 2 (S3-S4) bifurca hacia abajo desde el paso ⑨ (en paralelo)
- Las revisiones internas (★) tienen forma diferenciada: borde punteado o doble borde

### Colores por actor (siempre visibles en leyenda)

| Actor | Color de borde/acento | Uso |
|-------|----------------------|-----|
| Equipo Nicovita (cliente) | `#3b82f6` (azul) | Pasos donde Paola participa: ①③⑦⑦b⑪⑪b |
| Ingenia Equipo | `#ff5800` (naranja Ingenia) | Pasos de producción operativa |
| Ingenia Directores | `#ff110a` (rojo Ingenia) | Revisiones internas: ⑥⑩⑥b⑩b |
| Mixto | Degradado o dos bordes | Pasos con participación conjunta |

### Tamaño de bloques
- Cada bloque: ~120px ancho × ~60px alto (desktop)
- Flechas: SVG lines con punta de flecha, color `#999`
- Gap entre bloques: 16px
- Revisiones internas: icono ★ adentro del bloque

---

## Controles superiores (Toggle Buttons)

### Comportamiento
- 5 botones en fila horizontal sobre el diagrama
- Solo uno activo a la vez (radio-button behavior)
- El activo tiene fondo con gradiente Ingenia + texto blanco
- Los inactivos tienen fondo blanco + borde naranja + texto oscuro
- Al cambiar de capa, el diagrama se actualiza con transición suave (0.3s)

### Botón 1: ACTUAL
- Vista por defecto al cargar
- Muestra el flujo tal como está hoy
- Cada bloque tiene color según actor
- Al hacer clic en cualquier bloque → panel inferior muestra:
  - Estado actual del paso
  - Quién participa (actor + personas específicas)
  - Tiempos ideales vs. reales

### Botón 2: PUNTOS DE QUIEBRE
- El flujo se atenúa (opacity 0.4)
- Aparecen 5 marcadores de punto de quiebre como badges flotantes sobre los pasos afectados
- Los pasos afectados recuperan opacity 1.0 y ganan borde rojo pulsante
- Al hacer clic en un badge de PQ:
  - Los pasos afectados se conectan visualmente (líneas rojas discontinuas)
  - Panel inferior muestra: descripción + impacto + fuente textual (cita directa)
  - Las flechas entre pasos afectados se animan brevemente
- Al hacer clic en otro PQ, el anterior se desactiva

**Mapeo visual de PQ:**
```
PQ1 (Revisiones eliminadas)  → ⑥ ⑩ ⑥b ⑩b      se iluminan en rojo
PQ2 (Recursos compartidos)   → ⑨ ⑨b             se iluminan en naranja
PQ3 (Info técnica incorrecta) → ⑤ ⑤b ⑦ ⑦b       se iluminan en amarillo-naranja
PQ4 (Estatus cancelados)     → ③ + línea transv. se iluminan en naranja
PQ5 (Requerimiento tardío)   → ① + cascada       toda la línea pulsa
```

### Botón 3: PROPUESTO
- El flujo se muestra "enriquecido" — los pasos con propuestas tienen un indicador verde/naranja positivo
- Las revisiones internas (⑥⑩⑥b⑩b) aparecen con borde sólido y badge "RESTAURADA"
- Nuevos elementos aparecen como additions:
  - Alerta de deadline en ① (ícono de campana)
  - Firmante interino en ② (ícono de persona +)
  - Dashboard bidireccional como elemento transversal (barra inferior)
  - Estatus inamovible en ③ (ícono de candado)
- Al hacer clic en un paso enriquecido → panel muestra la propuesta específica
- El flujo "crece" — se ven más componentes que en la vista ACTUAL

### Botón 4: IA
- El flujo se atenúa
- Aparecen íconos de IA (🤖 o ícono SVG) SOLO en los pasos con oportunidad
- Pasos con IA: ①⑤⑤b⑥⑥b⑦⑦b⑩⑩b⑪⑪b + transversal (dashboard)
- Al hacer clic en un ícono IA → panel muestra:
  - Nombre de la oportunidad
  - Descripción en 2 líneas
  - Impacto estimado (badge: Alto / Medio / Bajo)
  - Qué problema resuelve (link a PQ si aplica)

### Botón 5: KPIs
- El flujo se atenúa
- Aparecen badges de KPI en los pasos que tienen métrica vinculada
- Cada badge muestra el nombre corto del KPI
- Al hacer clic → panel muestra:
  - Nombre completo del KPI
  - Cómo se mide
  - Fuente de data (ClickUp, calendar, manual)
  - Meta
  - Estado actual (si se conoce)
  - Nota: "Conexión con KPIs existentes por definir con Roder"

---

## Panel de detalle inferior

### Estructura
```
┌──────────────────────────────────────────────────────┐
│ [Ícono paso] Paso ⑥ — Revisión interna S1-S2        │
│ ─────────────────────────────────────────────────     │
│                                                      │
│  [Contenido dinámico según capa activa]              │
│                                                      │
│  Fuente: Mercedes Lau, 06-abr-2026                   │
│  "si todo eso se elimina, es donde surge el error"   │
└──────────────────────────────────────────────────────┘
```

### Comportamiento
- Aparece con slide-up animation (0.3s) cuando se hace clic en un bloque
- Se cierra al hacer clic en otro bloque o en un ícono ✕
- Máximo 200px de alto para no empujar mucho el contenido
- Si tiene fuente textual (cita), aparece en itálica con borde izquierdo naranja claro
- Scroll interno si el contenido excede

### Contenido por capa

| Capa activa | Qué muestra el panel |
|-------------|---------------------|
| ACTUAL | Estado actual + Quién participa + Tiempos |
| PUNTOS DE QUIEBRE | Descripción del PQ + Impacto + Fuente (cita textual) |
| PROPUESTO | Propuesta concreta + Qué cambia vs. actual |
| IA | Oportunidad + Descripción + Impacto + Problema que resuelve |
| KPIs | Nombre + Cómo se mide + Fuente + Meta |

---

## Leyenda (siempre visible)

### Posición
- Debajo del diagrama, antes del panel de detalle
- Horizontal, compacta

### Contenido
```
[■ azul] Equipo Nicovita    [■ naranja] Ingenia Equipo    [■ rojo] Ingenia Directores    [★] Revisión interna
```

En capa PUNTOS DE QUIEBRE, se agrega:
```
[● rojo pulsante] Paso afectado    [--- rojo] Conexión de impacto
```

En capa PROPUESTO, se agrega:
```
[✦ verde] Mejora propuesta    [🔒] Inamovible    [🔔] Alerta automática
```

---

## Lineamientos visuales Ingenia

### Paleta
```css
:root {
  --color-primary:   #ff110a;
  --color-secondary: #ff5800;
  --color-accent:    #ff9400;
  --color-white:     #ffffff;
  --color-light:     #eeeeee;
  --color-text:      #1a1a1a;
  --color-muted:     #666666;
  --color-cliente:   #3b82f6;
  --color-success:   #22c55e;

  --font-heading: 'Space Grotesk', 'Trebuchet MS', sans-serif;
  --font-body:    'DM Sans', 'Segoe UI', Arial, sans-serif;
  --radius:       8px;
  --shadow:       0 2px 12px rgba(0,0,0,0.08);
}
```

### Tipografía
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet">
```

### Gradientes aprobados
- Toggle activo: `linear-gradient(135deg, #ff110a, #ff5800)`
- Cards highlight: `linear-gradient(135deg, #ff5800, #ff9400)`
- PQ pulsante: `box-shadow: 0 0 0 4px rgba(255,17,10,0.3)` con keyframe pulse

### Animaciones

```css
@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(255,17,10,0.4); }
  70% { box-shadow: 0 0 0 8px rgba(255,17,10,0); }
  100% { box-shadow: 0 0 0 0 rgba(255,17,10,0); }
}

@keyframes slideUp {
  from { transform: translateY(20px); opacity: 0; }
  to { transform: translateY(0); opacity: 1; }
}

.panel-enter { animation: slideUp 0.3s ease-out; }
.pulse { animation: pulse 2s infinite; }
```

---

## Responsive

- **Desktop (>1024px):** Flujo horizontal completo. Panel debajo.
- **Tablet (768-1024px):** Flujo horizontal con scroll horizontal si necesario. Toggles en 2 filas.
- **Móvil (<768px):** Flujo vertical (cada bloque en stack). Toggles como dropdown. Panel como modal bottom-sheet.

Prioridad: Desktop. Se presenta en laptop/pantalla.

---

## Specs técnicas de bloques del flujo

```css
.flow-block {
  width: 130px;
  min-height: 56px;
  border-radius: 10px;
  border: 2px solid var(--color-light);
  background: white;
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
}

.flow-block.cliente { border-color: var(--color-cliente); }
.flow-block.ingenia-equipo { border-color: var(--color-secondary); }
.flow-block.ingenia-directores { border-color: var(--color-primary); }
.flow-block.revision-interna { border-style: dashed; border-width: 2px; }

.flow-block.highlighted { opacity: 1; transform: scale(1.05); }
.flow-block.dimmed { opacity: 0.3; }

.flow-block .step-number {
  position: absolute;
  top: -8px;
  left: -8px;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--color-text);
  color: white;
  font-size: 0.6rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Flechas entre bloques */
.flow-arrow {
  width: 24px;
  height: 2px;
  background: #ccc;
  position: relative;
}
.flow-arrow::after {
  content: '';
  position: absolute;
  right: 0;
  top: -3px;
  border-left: 6px solid #ccc;
  border-top: 4px solid transparent;
  border-bottom: 4px solid transparent;
}

/* Bifurcación Bloque 2 */
.flow-branch {
  position: relative;
  margin-top: 32px;
  padding-top: 16px;
  border-top: 2px dashed var(--color-light);
}
```

### Badges overlay (PQ, IA, KPI)

```css
.badge-overlay {
  position: absolute;
  top: -12px;
  right: -12px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.6rem;
  font-weight: 700;
  color: white;
  z-index: 10;
  cursor: pointer;
}

.badge-pq { background: var(--color-primary); }
.badge-ia { background: #7c3aed; }  /* purple for AI */
.badge-kpi { background: var(--color-accent); }
.badge-propuesta { background: var(--color-success); }
```

---

## Notas de build

1. **Single-file HTML** — CSS en `<style>`, JS en `<script>`, data en objeto JS
2. **Sin dependencias** excepto Google Fonts
3. **Data hardcodeada** en un objeto `FLOW_DATA` con toda la información por paso y por capa
4. **Estado global:** `activeLayer` (actual | quiebre | propuesto | ia | kpis) + `selectedStep` (null | step id) + `selectedPQ` (null | pq id)
5. **Render reactivo:** Función `render()` que actualiza clases CSS según estado global
6. **No framework** — vanilla JS con DOM manipulation
7. **El diagrama se dibuja con CSS flexbox/grid** (no canvas, no SVG complejo)
8. **Las flechas pueden ser pseudo-elements o divs** — evitar SVG path complejo
