# HelixCore — Sales & RevOps Intelligence
**Reto Técnico · Business Intelligence Analyst - Sales**

---

## El problema que resuelve este análisis

El equipo de Sales y RevOps de HelixCore tenía la sensación de que se estaban perdiendo oportunidades, pero nadie sabía exactamente dónde ni por qué.

Este análisis responde tres preguntas concretas:

1. ¿En qué etapa del funnel se rompe la conversión y qué leads realmente convierten?
2. ¿Se están perdiendo leads por contactarlos mal, no por falta de interés?
3. ¿El comportamiento en el producto predice quién va a comprar?

---

## Entregables

| Archivo | Descripción |
|---|---|
| `helixcore_dashboard.html` | Dashboard interactivo — abrir en cualquier navegador |
| `HelixCore_Analisis_Comercial.ipynb` | Notebook de Colab con análisis completo en Python |
| `README.md` | Este documento |

---

## Cómo usar el dashboard

1. Descargar `helixcore_dashboard.html`
2. Abrir en cualquier navegador moderno (Chrome, Safari, Firefox)
3. No requiere servidor ni conexión a internet

## Cómo usar el notebook

1. Ir a [colab.research.google.com](https://colab.research.google.com)
2. **File → Upload notebook** → subir el `.ipynb`
3. Subir los 11 CSVs del dataset con el ícono de carpeta → *Upload to session storage*
4. **Runtime → Run all**

---

## Estructura del análisis

### Análisis 1 — Rotura del Funnel y Calidad de Leads
- Drop-off por etapa: dos roturas concentran la pérdida (Qualified→SQL: −38.1%, Proposal→Won: −56.3%)
- Conversión por canal × segmento: AccountantFirm convierte 3.3× más que SMB
- PQL score: solo el cuartil superior (≥76) tiene señal diferenciadora (9.7% vs 3.6%)
- Razones de pérdida: "No response" y "Too expensive" empatan como causa #1

### Análisis 2 — Contactabilidad y Eficiencia del Equipo
- Horario de llamadas: el 39% se hacen fuera del horario laboral del lead (−20pp de conexión)
- Llamadas agendadas vs en frío: 85.5% vs 52.7% — solo el 14.9% están agendadas
- Ventana óptima: 10–11am y 1–3pm hora local del lead
- Bot Periskope-A vs B: A convierte 40% más en todas las métricas
- Handoff bot→rep: 72 min promedio — oportunidad de reducir a <15 min

### Análisis 3 — Señales de Producto y Experimento de Onboarding
- Señales individuales: facturas ≥10 (9.6%) y usuarios invitados ≥4 (10.1%) son los mejores predictores
- Score combinado: 3 señales activas → 9.2% conversión (2.8× el promedio)
- 796 leads con 3 señales sin convertir → $172K MRR potencial
- Experimento de onboarding: AI Setup Assistant gana (7.0% vs 4.4% de Guided Onboarding)
- Paradoja de Guided: mayor onboarding completado (60.7%) pero menor conversión post-onboarding (4.7%)

---

## Principales hallazgos

> El problema de HelixCore no es falta de leads ni falta de actividad. Es eficiencia: el equipo trabaja el segmento equivocado, en el horario equivocado, sin usar las señales que el producto ya está enviando.

**Hallazgo clave 1:** AccountantFirm tiene 11.8% de conversión vs 3.6% de SMB — pero el 73% de los leads son SMB.

**Hallazgo clave 2:** Las llamadas agendadas conectan 1.6× más, pero solo el 14.9% lo están. Cambio de playbook, no de headcount.

**Hallazgo clave 3:** 796 leads con comportamiento de comprador activo sin trabajar. Lista accionable esta semana.

**Hallazgo extra** Se encontró un experimento A/B/C activo de onboarding en los datos. AI Setup Assistant supera a Guided Onboarding en conversión final (7.0% vs 4.4%), aunque Guided tiene mayor tasa de completado. El KPI correcto es conversión, no onboarding completado.

---

## Decisiones concretas

1. **Priorizar los 796 leads con 3 señales esta semana** — vista filtrada en CRM: PQL ≥76 + 3 señales activas
2. **Configurar dialer para respetar horario local del lead** — el campo ya existe en el CRM, es un cambio de configuración
3. **Cambiar playbook SDR: primero agendar, luego llamar** — WhatsApp/email antes de la llamada
4. **Escalar Periskope-A, descontinuar Periskope-B** — 40% más conversión, experimento con resultado claro
5. **Escalar AI Setup Assistant como variante principal de onboarding**
6. **Redirigir esfuerzo comercial hacia AccountantFirm** — Referral y Webinar como canales prioritarios

---

## Stack técnico

- **Python** — pandas, numpy, plotly (análisis y visualización en Colab)
- **HTML + CSS + Chart.js** — dashboard (sin dependencias de servidor)
- **Google Colab** — entorno de análisis reproducible
- **Claude (Anthropic)** — asistencia en análisis, estructura narrativa y construcción del dashboard

---

## Cómo se usó IA en el proceso

El proceso fue iterativo y transparente:

1. **Exploración inicial** — Claude analizó las 11 tablas y construyó el mapa de relaciones entre datos
2. **Definición de preguntas** — discusión estructurada para priorizar las 3 preguntas de mayor impacto vs las más técnicas
3. **Análisis en Python** — cada hallazgo se revisó y cuestionó antes de avanzar al siguiente
4. **Diseño del dashboard** — primero en palabras, luego en código. Iteración sobre feedback visual
5. **Narrativa** — Claude ayudó a convertir números en decisiones, no solo en gráficos

El notebook de Colab muestra exactamente el código que generó cada número del dashboard.

Ver detalle completo de prompts en [`PROMPTS_IA.md`](./PROMPTS_IA.md)

---

---

*Análisis desarrollado como parte del reto técnico para el rol de BI Analyst - Sales · Alegra*
