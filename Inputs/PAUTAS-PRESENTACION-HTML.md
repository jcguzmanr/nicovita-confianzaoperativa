# Pautas de Presentación HTML Interactiva
## Plan de Confianza Operativa — Nicovita · Kickoff 7-abr-2026

---

## Audiencia
Directores de Ingenia + manos derechas operativas. Conocen el contexto general de Nicovita pero NO los detalles del diagnóstico ni la cadena causal. JC es relativamente nuevo para ellos en esta operación.

## Tono
Profesional, directo, sin drama. No estamos "en el hoyo" — estamos en un momento que requiere foco y coordinación. Lenguaje: "oportunidad de mejora", "ajuste necesario", "área de atención". Nunca: "crisis", "desastre", "se agravó".

---

## Estructura de secciones (orden de pantallas)

### PANTALLA 1 — Apertura: Por qué estamos aquí
**Contenido:** Contextualizar la importancia del plan de 30 días para la renovación.
**Mensaje central:** "La renovación se decide por confianza operativa. Este plan es nuestra prueba."
**Interacción:** Ninguna. Pantalla estática con headline impactante.
**Componentes:**
- Headline grande (Space Grotesk 700, ~2.5rem)
- Subtext con contexto (DM Sans 400)
- Borde izquierdo rojo (#ff110a) como acento
- Fondo blanco, limpio

### PANTALLA 2 — Marco: Proceso nuevo, modelo replicable
**Contenido:** Este es un proceso nuevo. Lo que funcione aquí se replica en VitaPro y Trupal. Todos contribuyen al estándar.
**Mensaje central:** "No solo salvamos Nicovita — construimos el modelo."
**Interacción:** Ninguna. Slide informativo.
**Componentes:**
- 3 cards horizontales: Nicovita (activo, rojo) → VitaPro (próximo, naranja) → Trupal (siguiente, naranja claro)
- Flecha de progresión entre cards
- Badge "PILOTO" en card Nicovita

### PANTALLA 3 — Diagnóstico: Diciembre 2025 a Abril 2026
**Contenido:** Timeline horizontal de 4 momentos: Diciembre (referente), Enero (desajuste), Febrero (desfases), Marzo-Abril (compresión).
**Interacción:**
- Timeline horizontal con 4 nodos clickeables
- Al hacer clic en cada nodo, se expande un panel debajo con: qué pasó, dato clave, fuente
- Color de nodo: Diciembre = verde/éxito, Enero = naranja, Febrero = naranja oscuro, Marzo-Abril = rojo
- El nodo activo tiene ring animado
**Componentes:**
- Timeline horizontal con línea conectora
- Nodos circulares con label de mes
- Panel expandible debajo (animación slide-down)
- Cada panel tiene: título, 2-3 bullets, dato clave en highlight box, fuente en gris pequeño
**Nota de tono:** NO usar "se agravó" ni "en el hoyo". Usar: "operación comprimida", "ajustes necesarios", "área que requiere atención".
**Specs técnicas:**
```css
.timeline-node { width: 48px; height: 48px; border-radius: 50%; cursor: pointer; transition: all 0.3s; }
.timeline-node.active { box-shadow: 0 0 0 4px rgba(255,17,10,0.2); }
.detail-panel { max-height: 0; overflow: hidden; transition: max-height 0.4s ease; }
.detail-panel.open { max-height: 400px; }
```

### PANTALLA 3b — Callout lateral: Ideas para conversaciones con cliente
**Contenido:** 4 preguntas/ideas que JC planea explorar en reuniones con Paola.
**Interacción:** Aparece como tooltip, modal flotante, o panel colapsable que NO interrumpe el flujo principal. Es un "sidebar" visual.
**Componentes:**
- Ícono de "nota" o "💡" que al hacer hover/clic abre un panel lateral derecho o modal
- Fondo suave (#fff con borde naranja 1px)
- Título: "Ideas para reuniones con cliente"
- 4 items con icono de conversación
- Botón "cerrar" o clic fuera para ocultar
**Specs técnicas:**
```css
.callout-trigger { position: fixed; right: 24px; bottom: 24px; z-index: 100; }
.callout-panel { position: fixed; right: 0; top: 0; width: 360px; height: 100vh; transform: translateX(100%); transition: transform 0.3s; }
.callout-panel.open { transform: translateX(0); }
```

### PANTALLA 4 — Patrón raíz (interactivo)
**Contenido:** Los 5 eslabones del ciclo causal.
**Interacción CLAVE:**
- Diagrama de flujo vertical con 5 bloques conectados por flechas
- Cada bloque es clickeable
- Al hacer clic en un bloque, aparece un footer/tooltip inferior con:
  - La fuente textual (cita directa de Mercedes o Luis)
  - Timestamp o fecha de la fuente
  - Formato: itálica, fondo gris claro, borde izquierdo naranja
- Solo un footer visible a la vez (clic en otro bloque cierra el anterior)
- Al final, bloque especial "RUPTURA" con borde rojo y el plan de ataque en 1 línea
**Componentes:**
- 5 bloques verticales con flechas descendentes (→ SVG o border trick)
- Bloques: fondo blanco, borde-left por color de severidad, hover = sombra
- Footer de evidencia: slide-up animation
- Bloque final diferenciado (gradiente rojo-naranja)
**Specs técnicas:**
```css
.chain-block { padding: 16px 20px; border-left: 4px solid var(--color-secondary); border-radius: 8px;
               cursor: pointer; transition: box-shadow 0.2s; margin-bottom: 0; }
.chain-block:hover { box-shadow: 0 4px 16px rgba(255,88,0,0.15); }
.chain-arrow { width: 2px; height: 32px; background: var(--color-muted); margin: 0 auto; }
.evidence-footer { background: #f9f9f9; border-left: 3px solid var(--color-accent); padding: 12px 16px;
                   font-style: italic; font-size: 0.85rem; color: var(--color-muted);
                   max-height: 0; overflow: hidden; transition: max-height 0.3s; }
.evidence-footer.visible { max-height: 120px; padding: 12px 16px; }
```

### PANTALLA 5 — Equipo del plan
**Contenido:** Tabla de 4 roles con persona y foco.
**Interacción:** Ninguna. Cards estáticas.
**Componentes:**
- 4 cards en grid (2x2 o 1x4 horizontal)
- Cada card: nombre, rol, foco (1 línea)
- Card de JC con borde rojo (líder), resto con borde naranja
- Nombres: Mercedes = "Supervisora de marca", Luis = "Supervisión estratégica", Rodrigo/Daniel/Carlos = "Revisión de contenido — por definir"

### PANTALLA 6 — KPIs por definir
**Contenido:** Los KPIs agrupados por: Cliente, Equipo, Proceso.
**Interacción:**
- 3 tabs o toggles: "Cliente" | "Equipo" | "Proceso"
- Al cambiar tab, se muestran los KPIs correspondientes con animación fade
- Cada KPI es una card con: nombre, cómo se mide, fuente de data
- Nota al pie: "Conexión con KPIs existentes: revisar con Roder esta semana"
**Specs técnicas:**
```css
.tab-group { display: flex; gap: 0; border-bottom: 2px solid var(--color-light); }
.tab { padding: 12px 24px; cursor: pointer; border-bottom: 3px solid transparent; transition: all 0.2s; }
.tab.active { border-bottom-color: var(--color-primary); color: var(--color-primary); font-weight: 600; }
.kpi-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
.kpi-card { background: white; border-radius: 8px; padding: 16px; border: 1px solid var(--color-light); }
```

### PANTALLA 7 — Plan semana por semana
**Contenido:** Las 4 semanas con acciones.
**Interacción:**
- Timeline VERTICAL a la izquierda con 4 nodos (S1, S2, S3, S4)
- Al seleccionar una semana, el panel derecho muestra las acciones
- Dentro de cada semana, dos columnas diferenciadas:
  - **🔵 Con cliente** (fondo azul muy suave o borde azul)
  - **🟠 Interno** (fondo naranja muy suave o borde naranja)
- Cada acción es un checkbox visual (no funcional, solo estético)
- Quick win de cada semana: highlight box con borde naranja claro
- Semana 1 está abierta por default
**Componentes:**
- Timeline vertical: línea + nodos circulares con "S1", "S2", "S3", "S4"
- Nodo activo: relleno rojo, texto blanco
- Nodo inactivo: borde naranja, fondo blanco
- Panel de contenido: dos columnas (cliente / interno)
- Quick win box: fondo #fff8f0, borde-left naranja claro
**Specs técnicas:**
```css
.vertical-timeline { display: flex; flex-direction: column; width: 80px; }
.week-node { width: 40px; height: 40px; border-radius: 50%; display: flex; align-items: center;
             justify-content: center; cursor: pointer; font-weight: 600; transition: all 0.2s; }
.week-node.active { background: var(--color-primary); color: white; }
.week-node.inactive { background: white; border: 2px solid var(--color-secondary); color: var(--color-secondary); }
.week-content { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
.column-cliente { border-left: 3px solid #3b82f6; padding-left: 16px; }
.column-interno { border-left: 3px solid var(--color-secondary); padding-left: 16px; }
.quick-win { background: #fff8f0; border-left: 3px solid var(--color-accent); padding: 12px 16px; border-radius: 0 8px 8px 0; }
```

### PANTALLA 8 — Temas para renovación (revisión interna)
**Contenido:** Los 5 temas que se preparan internamente, NO se tocan con cliente aún.
**Interacción:** Acordeón — cada tema se expande al clic.
**Componentes:**
- Banner superior: "🔒 Para revisión interna — no compartir con cliente"
- 5 items colapsables: título visible, detalle oculto
- Al expandir: descripción + status (pendiente / en preparación)
- Fondo ligeramente gris para diferenciar de las secciones "activas"
**Specs técnicas:**
```css
.internal-section { background: #fafafa; border: 1px dashed var(--color-muted); border-radius: 12px; padding: 24px; }
.accordion-item { border-bottom: 1px solid var(--color-light); }
.accordion-header { padding: 14px 0; cursor: pointer; display: flex; justify-content: space-between; }
.accordion-body { max-height: 0; overflow: hidden; transition: max-height 0.3s; }
.accordion-body.open { max-height: 200px; }
```

### PANTALLA 9 — Riesgos
**Contenido:** Tabla de 6 riesgos con probabilidad, impacto y mitigación.
**Interacción:**
- Cards con borde izquierdo por nivel: rojo (crítico), naranja (alto), naranja claro (medio)
- Al hover, la card se expande ligeramente mostrando la mitigación completa
**Componentes:**
- Stack vertical de cards
- Cada card: riesgo (bold), probabilidad (badge), impacto (badge), mitigación (texto)
- Badges de probabilidad: alta = rojo, media = naranja, baja = gris
**Specs técnicas:**
```css
.risk-card { display: flex; gap: 16px; padding: 16px; border-radius: 8px;
             border-left: 4px solid; transition: all 0.2s; }
.risk-card:hover { transform: translateX(4px); box-shadow: var(--shadow); }
.badge { padding: 2px 10px; border-radius: 12px; font-size: 0.75rem; font-weight: 600; }
.badge-alta { background: rgba(255,17,10,0.1); color: #ff110a; }
.badge-media { background: rgba(255,88,0,0.1); color: #ff5800; }
.badge-baja { background: rgba(102,102,102,0.1); color: #666; }
```

---

## Lineamientos visuales Ingenia

### Paleta
| Token | Hex | Uso en esta presentación |
|-------|-----|--------------------------|
| `--color-primary` | `#ff110a` | Headers, nodos activos, elementos dominantes |
| `--color-secondary` | `#ff5800` | Bordes, iconos, soporte estructural |
| `--color-accent` | `#ff9400` | Highlights, badges, quick wins |
| `--color-white` | `#ffffff` | Fondos principales |
| `--color-light` | `#eeeeee` | Fondos alternos, separadores |
| `--color-text` | `#1a1a1a` | Texto body |
| `--color-muted` | `#666666` | Labels, footnotes, fuentes |

### Tipografía
```html
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet">
```
- **Headings:** Space Grotesk 600/700
- **Body:** DM Sans 400
- **Labels/fuentes:** DM Sans 300, 0.75rem, color muted

### Gradientes aprobados
- Header/hero: `linear-gradient(135deg, #ff110a, #ff5800)`
- Cards highlight: `linear-gradient(135deg, #ff5800, #ff9400)`

### Layout general
- Max-width: `1200px`, centrado
- Padding lateral: `48px` (desktop)
- Secciones separadas por `64px` de espacio vertical
- Cards: `border-radius: 8px`, `box-shadow: 0 2px 12px rgba(0,0,0,0.08)`

### Navegación
- Barra lateral fija (left) con iconos de sección
- Al hacer clic, scroll suave a la sección (scroll-behavior: smooth)
- Indicador de sección activa: bolita roja al lado del ícono
- Alternativa: navegación por scroll continuo con sticky headers

---

## Interacciones resumen

| Pantalla | Tipo de interacción | Elemento |
|----------|---------------------|----------|
| 3 - Diagnóstico | Click → expand panel | Timeline horizontal, 4 nodos |
| 3b - Ideas cliente | Click → sidebar panel | Botón flotante esquina inferior |
| 4 - Patrón raíz | Click → footer de evidencia | 5 bloques verticales |
| 6 - KPIs | Tabs → fade content | 3 tabs (Cliente/Equipo/Proceso) |
| 7 - Plan semanal | Click nodo → panel contenido | Timeline vertical, 4 semanas |
| 8 - Renovación | Click → accordion expand | 5 items colapsables |
| 9 - Riesgos | Hover → expand mitigación | Cards con borde de riesgo |

---

## Notas para el build

1. **Single-file HTML** — todo en un archivo: CSS inline en `<style>`, JS inline en `<script>`
2. **No dependencias externas** excepto Google Fonts
3. **Responsive** no es prioridad (se presenta en laptop/pantalla), pero no debe romper
4. **Print-friendly** no requerido
5. **Animaciones sutiles** — transitions de 0.2-0.4s, nunca bouncy o llamativas
6. **Datos hardcodeados** — no necesita backend, toda la info está en el MD knowledge base
7. **Navegación fluida** — scroll continuo con sidebar fija o sections con scroll-snap
