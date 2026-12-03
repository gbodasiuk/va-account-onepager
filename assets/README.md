# va-account-onepager

> **SAP Value Advisory — HTML One-Pager Generator for Joule Desktop**

Generates an A4 landscape HTML One-Pager for any SAP customer account, combining live data from ONE360 and CSE into a print-ready executive brief.

---

## What it produces

**Section 1 — Account Landscape**
- System landscape with adoption semaphore (green/yellow/red based on actual consumption vs. budget)
- Adoption risk table with consumption bars per solution area
- Clean Core hypothesis card (when on-premise signals are detected)
- SKU summary table: Market Hypotheses vs. AI Use Cases side-by-side
- Incremental ACV chip: `+EUR ~X` over active base `~EUR Y` → total potential `~EUR Z`

**Section 2 — Account Strategy**
- Market Hypotheses table (7 columns): situation premise · value driver · key stakeholder · SAP solution with motion badge · impacted KPI · improvement range · ticket ACV
- AI Use Cases grid: 6 cards with status badges (✅ GA / 🗓️ Roadmap / 🔧 Custom BTP), value hypothesis, and ACV estimate

**Key design rules enforced automatically:**
- Hypothesis column = market situation premise (never the software name)
- Each SAP solution auto-classified as 🆕 Whitespace / ➕ Expansion / 🔄 Activation based on current ONE360 landscape
- ACV is always shown as incremental over the active base — not as a total replacement

---

## Prerequisites

Both connectors must be active in Joule Desktop before running:

| Connector | URL pattern |
|-----------|-------------|
| ONE360 / MXP | `*mxpresso*` |
| CSE | `*cse-mcp*` |

The skill checks for both at startup and stops with a clear message if either is missing.

---

## How to trigger it

Just type the customer name. The skill detects the trigger:

```
"generate the one pager for Enel"
"one pager SAP for LATAM Airlines"
"build an account brief for Pemex"
"genera el onepager de YPF"
"arma el brief de cuenta de Bancolombia"
"cria o onepager da Petrobras"
```

**Output language** adapts to the language of your message. You can switch at any time:
> *"switch to English"* / *"cámbialo a español"* / *"em português"*

---

## Output

A single HTML file — `[AccountName]_OnePager_SAP.html` — saved to your working directory. Ready to open in a browser and print (Ctrl+P / ⌘P → A4 landscape, 100% scale, no additional margins).

---

## How to install

**From Joule Desktop:**
Extensions → Skills → "+" → Install from file → select the `.zip`

**From command line:**
```bash
npx skills add <your-github-username>/va-account-onepager
```

---

## Files

```
va-account-onepager/
├── SKILL.md                        # Workflow instructions
├── references/
│   ├── design-rules.md             # CSS spec, page structure, content rules
│   └── one360-nav.md               # ONE360 datablock navigation guide
└── assets/
    └── README.md                   # This file
```

---

## Author

Gastón Bodasiuk — Value Advisory LAC · SAP  
Built from a real customer engagement (O&G · Argentina · Dec 2026)  
v1.1.0
