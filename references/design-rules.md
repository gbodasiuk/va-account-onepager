# One-Pager Design Rules

Este archivo define el CSS, la estructura de páginas y las reglas de contenido para el VA Account One-Pager.

---

## CSS Variables

```css
:root {
  --sap-blue: #003865;
  --sap-gold: #F5A623;
  --sap-green: #107E3E;
  --sap-red: #BB0000;
  --sap-yellow: #E9730C;
  --sap-light: #F5F5F5;
  --sap-mid: #EEF2F7;
  --text-dark: #1A1A2E;
  --text-mid: #4A4A6A;
  --border: #D0D8E8;
}
```

---

## Clases Clave

### Semáforo de consumo
```css
.dot { width:14px; height:14px; border-radius:50%; display:inline-block; vertical-align:middle; margin-right:6px; }
.dot.red    { background: #BB0000; box-shadow: 0 0 6px rgba(187,0,0,0.4); }
.dot.yellow { background: #E9730C; box-shadow: 0 0 6px rgba(233,115,12,0.4); }
.dot.green  { background: #107E3E; box-shadow: 0 0 6px rgba(16,126,62,0.4); }
```

### Barras de consumo
```css
.consumption-bar-bg  { background:#E8EEF5; border-radius:4px; height:8px; width:80px; display:inline-block; overflow:hidden; }
.consumption-bar     { height:100%; border-radius:4px; }
.bar-red    { background: #BB0000; }
.bar-yellow { background: #E9730C; }
.bar-green  { background: #107E3E; }
.bar-over   { background: #005FA3; }
```

### Motion badges (columna Solución SAP)
```css
/* Whitespace — solución no está en el landscape */
badge-ws: background:#E8F5E9; color:#1B5E20; border:1px solid #A5D6A7;

/* Expansión — plataforma existente, módulo nuevo */
badge-exp: background:#E3F2FD; color:#0D47A1; border:1px solid #90CAF9;

/* Activación — contratado pero consumo ~0% */
badge-activ: background:#FFF3CD; color:#856404; border:1px solid #FFCD6E;
```
Estilo general para todos los motion badges: `padding:2px 7px; border-radius:8px; font-size:9px; font-weight:700;`

### AI Status badges
```css
/* GA — disponible ahora */
badge-ga: background:#E8F0F8; color:#003865; border:1px solid #B0C8E8;

/* Roadmap */
badge-roadmap: background:#FFF3CD; color:#856404; border:1px solid #FFCD6E;

/* Custom BTP */
badge-custom: background:#F3E8FF; color:#6A0DAD; border:1px solid #C0A0E8;

/* Ya activo en producción */
badge-active: background:#E6F4EA; color:#107E3E; border:1px solid #A8D5B5;
```
Estilo general: `padding:2px 7px; border-radius:10px; font-size:9px; font-weight:700; white-space:nowrap;`

---

## Estructura de Página 1

```
┌─ HEADER (gradient #003865 → #005FA3) ───────────────────────────────────┐
│  h1: Nombre del cliente            Fecha | CRM ID | AO | Confidential │
│  sub: Industria · Región · Grupo                                        │
├─ BODY (padding:14px 20px; gap:10px) ────────────────────────────────────┤
│  KPI ROW: [Industria] [Métrica negocio] [ACV Activo ⚠?] [ACV Incr. 🟡]│
│                                                                         │
│  TWO-COL (1fr 1fr):                                                     │
│  ┌─ Landscape SAP ──────────────┐  ┌─ Adopción por Área ──────────────┐ │
│  │ Tabla: Producto | 🟢 | Fecha │  │ Tabla: Producto | Semáforo | %   │ │
│  │ Leyenda semáforo (abajo)     │  │ Success Plan banner (si >3 rojos)│ │
│  └──────────────────────────────┘  │ Clean Core card (si señales oP)  │ │
│                                    └──────────────────────────────────┘ │
│                                                                         │
│  SKU SUMMARY (ancho completo):                                          │
│  ┌─ Mercado (EUR X) ────────────┬─ AI Use Cases (EUR Y) ──────────────┐│
│  │ badge SKU          ACV       │ badge SKU              ACV          ││
│  ├──────────────────────────────┴────────────────────────────────────┤│
│  │ Total Incremental (sobre base ~EUR Z)              EUR ~[TOTAL]   ││
│  └──────────────────────────────────────────────────────────────────┘│
├─ FOOTER ────────────────────────────────────────────────────────────────┤
│  CRM ID · ERP ID · Global Ultimate · AO · Fuente: ONE360               │
└─────────────────────────────────────────────────────────────────────────┘
```

## Estructura de Página 2

```
┌─ HEADER (gradient #1A3A5C → #003865) ───────────────────────────────────┐
│  h1: [Cliente] — Account Strategy: Hipótesis de Mercado & AI          │
│  sub: CSE · ONE360 AI Usage · Fecha          Confidential              │
├─ BODY ───────────────────────────────────────────────────────────────────┤
│  SECTION A: 💡 HIPÓTESIS DE MERCADO (Fuente: CSE)                      │
│  Tabla 7 columnas (header azul oscuro #003865):                        │
│  Hipótesis | Palanca Valor | Interlocutor | Solución+Motion | KPI |    │
│  Rango | Ticket ACV                                                     │
│  Fila alternada FAFBFE / blanco · Fila total: fondo #003865 blanco     │
│                                                                         │
│  SECTION B: 🤖 AI USE CASES                                             │
│  [Banner azul si AI activo en ONE360]                                   │
│  [Leyenda badges: ✅ GA | 🗓️ Roadmap | 🔧 Custom]                       │
│  Grid 3 columnas × 2 filas de tarjetas AI                              │
│  [Fila total AI: fondo violeta gradient]                               │
├─ FOOTER ─────────────────────────────────────────────────────────────────┤
│  Fuentes · Autor · Disclaimer hipótesis orientativas                   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Reglas de Contenido Obligatorias

### Hipótesis (Pág. 2, Sección A)
1. La columna **Hipótesis** SIEMPRE es una premisa de situación de mercado — el problema de negocio. NUNCA el nombre del software.
2. La columna **Solución SAP** SIEMPRE incluye un motion badge (🆕 WS / ➕ Exp. / 🔄 Activ.) comparando contra el landscape activo de ONE360.
3. Cada solución incluye una nota de trade-off breve (font-size:9px, color gris).

### KPI Chip de ACV (Pág. 1, posición 4)
- Border color: `#F5A623` (dorado)
- Background: `linear-gradient(135deg, #FFFBF0, #FFF3CD)`
- Value: siempre con prefijo "+" para indicar incremental
- Incluir base activa y potencial total

### Semáforo — Leyenda
Siempre incluir debajo de la tabla de landscape:
> Semáforo = Consumo real vs. presupuestado (DS-CAC · ONE360):
> 🟢 >70% Adopción saludable · 🟡 30–70% Riesgo moderado · 🔴 <30% Adopción crítica · ⚠️ Fecha = vencimiento urgente (<90 días)

---

## CSS Print — REGLAS CRÍTICAS

```css
@page { size: A4 landscape; margin: 6mm; }
@media print {
  body {
    background: white;
    font-size: 9px;
    line-height: 1.3;
    -webkit-print-color-adjust: exact;
    print-color-adjust: exact;
    color-adjust: exact;
  }
  .page {
    margin: 0;
    box-shadow: none;
    border-radius: 0;
    max-width: 100%;
    width: 100%;
    /* SIN page-break-after ni page-break-before en .page */
  }
  /* NUNCA usar page-break-inside:avoid en elementos grandes (table, .two-col)
     Causa hojas en blanco cuando el elemento es más alto que la página */
}
```

**Regla de oro:** NO usar `page-break-inside: avoid` en tablas ni contenedores grandes. El browser intenta moverlos completos a la página siguiente, generando hojas en blanco. Dejar que el contenido fluya naturalmente entre hojas.

**Separadores entre secciones:** NO usar divs con `page-break-before: always` entre las dos secciones HTML. Si la sección 1 ya termina al final de una hoja, el div forzado genera una hoja en blanco adicional.
