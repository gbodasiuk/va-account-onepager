---
name: va-account-onepager
description: >-
  Genera un HTML One-Pager de 2 páginas A4 apaisado para cualquier cliente SAP. Combina datos de ONE360 (contratos, consumo, AI usage) con hipótesis de mercado de CSE para producir: landscape con semáforo de adopción, tabla de hipótesis de mercado (badges Whitespace/Expansión/Activación), AI use cases (GA/Roadmap/Custom BTP), y resumen de ACV incremental. Output en el idioma del usuario, cambiable en el momento. Requiere conectores ONE360 (MXP) y CSE — se detiene si alguno no está activo. Usar cuando se pida: 'genera el onepager de [cliente]', 'one pager SAP [empresa]', 'arma el brief de cuenta', 'account brief [company]', 'customer value brief', 'build a one pager for [company]', 'HTML account brief', 'value brief [empresa]', 'crea el one pager de [cliente]', 'account one pager [company]'.
allowed-tools: web_search write_file read_file execute task mcp_2d87b21b_search-accounts mcp_2d87b21b_get-experiences mcp_2d87b21b_get-experience-datablocks mcp_2d87b21b_get-datablock-model mcp_2d87b21b_fetch-data mcp_224f70fb_find_company mcp_224f70fb_generate_company_report mcp_224f70fb_get_company_report_status mcp_224f70fb_get_company_synopsis mcp_224f70fb_identify_account_growth_opportunities mcp_224f70fb_get_vally_capability_status mcp_224f70fb_get_company_metadata
metadata:
  author: Gastón Bodasiuk — Value Advisory LAC
  version: 1.0.0
  tags: value-advisory account-intelligence one360 cse html lac one-pager
  required-mcp-servers: "*mxpresso* *cse-mcp*"
---


# VA Account One-Pager

Genera un HTML One-Pager de 2 páginas A4 apaisado para un cliente SAP, combinando datos de ONE360 y CSE. Lee `references/design-rules.md` para las especificaciones de CSS, estructura y reglas de contenido.

---

## Triggers

Activar cuando el usuario diga: "genera el onepager de [cliente]", "one pager SAP [empresa]", "arma el brief de cuenta de [empresa]", "account brief [company]", "customer value brief [company]", "build a one pager for [company]", "HTML one pager [company]", "crea el account brief de [empresa]", "value brief [empresa]", o cualquier frase que pida un brief de una página para un cliente SAP.

---

## Step 0 — Verificar Pre-requisitos

Antes de cualquier otra acción, verificar que ambos conectores estén activos en esta conversación:
- **ONE360 / MXP** (URL contiene `mxpresso`)
- **CSE** (URL contiene `cse-mcp`)

Si alguno falta, DETENER INMEDIATAMENTE y responder (en el idioma del usuario):

> Para ejecutar este skill necesito dos conectores activos:
> - ONE360 (MXP): [✅ conectado / ❌ no detectado]
> - CSE: [✅ conectado / ❌ no detectado]
>
> Habilita el/los conector(es) faltantes desde el panel de Extensiones y vuelve a intentarlo.

No continuar hasta que ambos estén confirmados.

---

## Step 1 — Detectar Idioma

Identificar el idioma del mensaje del usuario:
- Español → output en español
- Portugués → output en portugués
- Inglés → output en inglés
- Ambiguo → español por defecto

Guardar como `OUTPUT_LANG`. Si el usuario pide cambiar idioma después de generar el HTML ("switch to English", "cámbialo a español", "em português"), regenerar el HTML completo en el nuevo idioma con el mismo nombre de archivo.

---

## Step 2 — Resolver la Cuenta

Llamar `mcp_2d87b21b_search-accounts` con:
- `searchTerm`: nombre del cliente que proporcionó el usuario
- `prioritizeAccountType`: true
- `limit`: 5

Si hay múltiples resultados, presentarlos como lista numerada y preguntar al usuario cuál es el correcto. No continuar hasta que el usuario confirme.

En paralelo, llamar `mcp_224f70fb_find_company` con el nombre del cliente para obtener `CANONICAL_COMPANY_NAME` para herramientas CSE. Si el resultado es `ambiguous`, presentar candidatos y pedir confirmación.

→ **Resultado: `ACCOUNT_ID`, `ACCOUNT_NAME`, `CANONICAL_COMPANY_NAME`**

---

## Step 3 — Cargar Datos en Paralelo

Lanzar **3 subagentes en paralelo** en un único mensaje con 3 llamadas `task`. No tienen dependencias entre sí.

### Subagente A — ONE360: Landscape + AI Usage
Con `ACCOUNT_ID`:
1. Buscar la experiencia ONE360 con `mcp_2d87b21b_get-experiences` (titleSearch "ONE360")
2. Con el `experienceId`, llamar `mcp_2d87b21b_get-experience-datablocks` para listar datablocks disponibles
3. Leer `references/one360-nav.md` para identificar los datablocks correctos de contratos, consumo (DS-CAC) y AI usage (DS-AI)
4. Hacer fetch en paralelo de los 3 datablocks con `mcp_2d87b21b_fetch-data`

Retornar: lista de contratos activos (producto, ACV EUR, fecha fin, % consumo), métricas de AI usage (Joule interacciones, Agent Builder calls, otros), y perfil de cuenta (industria, segmento, región, Global Ultimate, AO name, CRM ID, ERP ID).

### Subagente B — CSE: Hipótesis y Estrategia
Con `CANONICAL_COMPANY_NAME`:
1. `mcp_224f70fb_generate_company_report` — análisis completo; si devuelve `pending`, llamar `mcp_224f70fb_get_company_report_status` una vez
2. `mcp_224f70fb_get_company_synopsis` — sinopsis ejecutiva
3. `mcp_224f70fb_identify_account_growth_opportunities` con prompt: "Identify the top 5 value hypotheses and growth opportunities for [ACCOUNT_NAME] in [INDUSTRY], focusing on SAP solutions that address their strategic priorities. For each, provide: business situation premise, value driver, key stakeholder, recommended SAP solution, impacted KPI, improvement range, and estimated ACV."

Retornar: 5 hipótesis de mercado estructuradas + sinopsis + oportunidades de crecimiento.

### Subagente C — Perfil Público
Dos búsquedas web en paralelo:
1. `web_search`: "[ACCOUNT_NAME] annual report strategy 2025 2026 digital transformation"
2. `web_search`: "[ACCOUNT_NAME] [INDUSTRY] SAP technology investment"

Retornar: revenue, empleados, estrategia declarada, noticias relevantes, contexto competitivo.

Esperar que los 3 subagentes retornen antes de continuar.

---

## Step 4 — Clasificar Landscape

Con los datos del Subagente A, para cada contrato activo aplicar:

**Semáforo de consumo** (fuente: DS-CAC):
- 🟢 Verde: consumo > 70%
- 🟡 Amarillo: consumo 30–70%
- 🔴 Rojo: consumo < 30% → marcar para Success Plan
- ⚠️ Urgente: fecha fin < 90 días desde hoy

**Calcular:**
- `BASE_ACV_EUR` = suma de ACVs de todos los contratos activos
- `SUCCESS_PLAN_FLAG` = true si hay 3 o más productos con consumo < 30%
- `RENEWAL_ALERTS` = productos con fecha fin < 90 días (máximo urgencia si también tienen consumo = 0%)

**Señales de Clean Core:**
Verificar si existe contrato de tipo "ERP on-premise" o "S/4HANA oP" en ONE360. Si existe junto con un contrato de S/4HANA Cloud con consumo 0%, generar hipótesis de Clean Core en la página 1.

---

## Step 5 — Construir Hipótesis de Mercado

Usando datos del Subagente B (CSE), construir 5 hipótesis. Aplicar estas reglas **sin excepción**:

**Columna "Hipótesis"** = premisa de situación de mercado. Debe describir el PROBLEMA DE NEGOCIO o condición del mercado que justifica la necesidad. NUNCA el nombre del software. Ejemplo correcto: "El cliente opera joint ventures sin un modelo centralizado de control de CAPEX, generando riesgos de reconciliación entre socios." Ejemplo incorrecto: "Joint Venture Accounting."

**Columna "Palanca de Valor"** = el driver de valor específico (5–10 palabras). Conciso.

**Columna "Interlocutor Clave"** = rol ejecutivo (CFO, COO, CPO, CTO, etc.)

**Columna "Solución SAP — Motion"** = solución SAP recomendada + badge de motion:
- Comparar cada solución recomendada contra la lista de contratos activos del Subagente A
- Si la solución NO está en el landscape actual → badge 🆕 Whitespace (verde)
- Si la plataforma base ya está contratada pero este módulo/add-on no → badge ➕ Expansión (azul)
- Si la solución está contratada pero con consumo < 10% → badge 🔄 Activación (amarillo)
- Incluir una nota de trade-off breve (riesgo de implementación, dependencia, timeline)

**Columna "KPI que Impactaría"** = 1–2 KPIs medibles específicos para la industria del cliente

**Columna "Rango de Mejora"** = rango cuantificado (ej: "-15% costos operativos", "+2% margen")

**Columna "Ticket ACV"** = ACV estimado en EUR para esta solución

**Fila Total** = `MARKET_ACV_EUR` = suma de los 5 tickets

---

## Step 6 — Generar AI Use Cases

Generar 5–6 casos de uso de AI relevantes para la **industria y situación específica** del cliente. Basar en el perfil de ONE360 (industria, región) y datos de AI usage del Subagente A.

**Badge de status** (asignar según conocimiento del roadmap SAP AI):
- ✅ **GA** (verde): disponible ahora — citar producto SAP y año de release
- 🗓️ **Roadmap** (amarillo): incluir trimestre/año estimado de disponibilidad
- 🔧 **Custom BTP** (violeta): construible via Agent Builder — si el cliente ya tiene BTP EA activo, indicarlo

**Cada tarjeta incluye:**
- Nombre del caso de uso (específico para la industria, no genérico)
- Descripción del escenario para este cliente (1–2 oraciones)
- Hipótesis de valor cuantificada ("-X%", "+Y%", "acceso a Z")
- Solución SAP base
- ACV estimado

Si `AI_USAGE > 0` (Joule o Agent Builder activos en ONE360), mostrar banner al inicio de la sección: "[ACCOUNT_NAME] ya es usuario activo de SAP AI — estos casos construyen sobre esa base instalada."

`AI_ACV_EUR` = suma de ACVs estimados de los 6 casos

---

## Step 7 — Calcular ACV Incremental

```
INCREMENTAL_ACV = MARKET_ACV_EUR + AI_ACV_EUR
TOTAL_POTENTIAL = BASE_ACV_EUR + INCREMENTAL_ACV
```

**KPI Chip superior derecho (página 1)** — formato exacto:
- Label: "ACV Incremental Estimado (Whitespace + AI)"
- Value: "+EUR ~[INCREMENTAL_ACV]" (con el prefijo "+")
- Detail línea 1: "Mercado EUR [MARKET_ACV_EUR] · AI EUR [AI_ACV_EUR]"
- Detail línea 2: "sobre base activa ~[BASE_ACV_EUR] → potencial total ~[TOTAL_POTENTIAL]"
- Detail línea 3: "[Segmento] · si hipótesis validadas" (en letra pequeña, opacidad 70%)

---

## Step 8 — Generar el HTML

Leer `references/design-rules.md` para las definiciones de CSS, estructura de páginas y convenciones de color.

Generar el HTML completo con estas secciones:

**Página 1:**
- Header: nombre del cliente, industria, región, grupo corporativo, fecha, CRM ID, AO name, badge confidencial
- KPI Row (4 chips): chip industria/métrica principal · chip revenue/tamaño · chip ACV activo (alerta si renovación < 30 días) · chip ACV incremental (dorado, prefijo "+")
- Dos columnas: landscape table izquierda + semáforo adopción + Clean Core (derecha)
- Tabla resumen SKUs (ancho completo): columna Mercado | columna AI, fila total incremental

**Página 2:**
- Header: subtítulo estrategia de cuenta, fuentes CSE + ONE360, fecha
- Sección A: tabla hipótesis de mercado (7 columnas, ver Step 5) con fila total
- Sección B: banner AI usage (si aplica) + leyenda de badges + grid 3×2 de AI use cases + fila total AI

**Print:** `@page { size: A4 landscape; margin: 8mm; }` con `print-color-adjust: exact`

**Idioma:** Todo el contenido textual en `OUTPUT_LANG`

Guardar como `[ACCOUNT_NAME]_OnePager_SAP.html` en el directorio de trabajo.

---

## Step 9 — Entregar

Confirmar que el archivo fue guardado y proporcionar:

1. Nombre del archivo
2. Resumen ejecutivo de 3 hallazgos críticos:
   - Riesgo de adopción: cuántos productos con consumo < 30%
   - Renovación más urgente: producto + fecha + ACV en riesgo
   - ACV incremental total estimado
3. Acción sugerida con el Account Owner

Si algún dato de ONE360 o CSE no estuvo disponible, indicarlo claramente: qué faltó y cómo afecta la completitud del one-pager.
