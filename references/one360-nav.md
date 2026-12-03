# ONE360 Navigation Guide

Guía para navegar los datasources de ONE360 (MXP) y obtener los datos correctos para el one-pager.

---

## Encontrar la Experiencia ONE360

Llamar `mcp_2d87b21b_get-experiences` con `titleSearch: "ONE360"`. Usar el `id` de la experiencia para todos los pasos siguientes.

---

## Datablocks Clave

Llamar `mcp_2d87b21b_get-experience-datablocks` con el `experienceId`. Buscar por nombre los siguientes datablocks:

### Contratos y Landscape (DS-CAC o similar)
Nombres a buscar: "DS-CAC", "contracts", "contract", "landscape", "active contracts"
Columnas clave:
- `productName` o `product_name`: nombre del producto SAP
- `acvEur` o `acv`: valor contractual anual en EUR
- `endDate` o `end_date`: fecha de vencimiento del contrato
- `consumptionPct` o `consumption`: porcentaje de consumo (0–100 o 0.0–1.0)
- `contractStatus`: estado del contrato

### AI Usage (DS-AI o similar)
Nombres a buscar: "DS-AI", "AI usage", "ai_usage", "joule", "agent"
Columnas clave:
- `productName`: nombre del producto AI (Joule, Agent Builder, etc.)
- `interactions` o `calls` o `usage`: cantidad de interacciones/llamadas
- `environment`: producción vs. desarrollo
- `period`: período de medición

### Perfil de Cuenta (Account Master)
Nombres a buscar: "account", "master", "profile", "metadata"
Columnas clave:
- `accountName`: nombre del cliente
- `industry` o `industryName`: industria
- `segment`: segmento (Large Enterprise, Midmarket, etc.)
- `region` o `globalRegion`: región (LAC, EMEA, etc.)
- `accountOwner` o `ao`: nombre del Account Owner
- `crmId` o `crm_id`: ID en CRM
- `erpId` o `erp_id`: ID en ERP
- `globalUltimate`: nombre del grupo corporativo

---

## Paginación y Filtros

Usar el `searchTerm` o `ACCOUNT_ID` como parámetro de filtro al llamar `mcp_2d87b21b_fetch-data`. El límite recomendado es 100 filas para evitar offloading.

Si el datablock no devuelve datos para el account ID específico, intentar con el `globalUltimate` ID del mismo cliente.

---

## Cuando ONE360 no devuelve datos

Si un datablock no tiene información para el cliente:
1. Intentar con el `GLOBAL_ULTIMATE_ID` en lugar del `ACCOUNT_ID`
2. Si sigue sin datos, indicarlo en el one-pager como "Dato no disponible en ONE360 — validar con AO"
3. No inventar datos — dejar la celda vacía con la nota de fuente
