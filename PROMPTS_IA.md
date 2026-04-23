# Prompts de IA — Proceso de Análisis
**HelixCore · Reto Técnico BI Analyst - Sales**

Este documento muestra los prompts reales usados con Claude durante el desarrollo. El objetivo es transparencia total sobre cómo se usó IA — no para generar respuestas automáticas, sino para estructurar el pensamiento y acelerar la ejecución.

---

## PROMPT 1 — Contexto y plan de trabajo

**Objetivo:** Establecer el marco antes de ver un solo dato.

```
Contexto: Estoy participando en un proceso de selección para el rol de
Business Intelligence Analyst - Sales. Me acaban de enviar un reto técnico
con deadline de 2 días.

Quiero que actúes como un mentor experto en BI, Sales Analytics y RevOps.
NO me des la razón automáticamente — si algo que propongo no es lo más
impactante o correcto, dímelo.

Quiero trabajar esto en fases sin saltarnos pasos:
FASE 1 — Entender el reto: explícame SaaS, B2B/SMB, funnel comercial,
contactabilidad, RevOps, win rate, SQL, PQL.
FASE 2 — Explorar los datos: qué tablas, cómo se conectan, qué granularidad.
FASE 3 — Definir la narrativa: las 2-3 preguntas que un director de Sales
usaría para tomar una decisión concreta.
FASE 4 — Análisis en Python paso a paso.
FASE 5 — Diseño del dashboard en palabras antes de código.
FASE 6 — Construcción del entregable.
FASE 7 — README y guión del video.

Restricciones:
- No avancemos sin que yo entienda y apruebe la fase anterior
- Si propongo algo que no agrega valor real, fréname
- Quiero poder explicar cada decisión en el video con convicción propia
```

**Por qué funciona:** Las restricciones explícitas ("fréname", "no me des la razón") evitan que la IA sea complaciente. El resultado fue un análisis cuestionado en cada paso, no confirmado.

---

## PROMPT 2 — Exploración inicial del dataset

**Objetivo:** Mapear las 11 tablas antes de analizar nada.

```
Tengo un ZIP con los archivos CSV del dataset de HelixCore.
Antes de analizar nada, quiero entender qué hay.

Por favor:
1. Abre cada archivo: filas, columnas, rango de fechas,
   valores únicos clave, nulos importantes
2. Identifica cómo se conectan las tablas (llaves de unión)
3. Qué preguntas de negocio puede responder cada tabla
4. Señala anomalías: datos sintéticos, períodos raros, flags especiales
```

**Lo que reveló:** Tres cosas críticas antes de analizar: fechas futuras en el dataset (sintético), experimento de descuentos en marzo que contamina comparaciones, y la existencia de un A/B/C test de onboarding que nadie mencionó explícitamente.

---

## PROMPT 3 — Análisis del funnel

**Objetivo:** Dónde se rompe la conversión y qué leads convierten.

```
Análisis 1: rotura del funnel y calidad de leads.

1. Drop-off exacto por cada transición de etapa
2. Conversión (lead → Closed Won) por canal × segmento
3. PQL score por buckets: 0-25, 26-50, 51-75, 76-100
4. Señales de producto vs conversión: facturas, usuarios, banco
5. Razones de pérdida cruzadas por segmento

Para cada resultado: dime si tiene suficiente muestra para ser
defendible ante un director. Si no, dímelo antes de que lo use.
```

**Hallazgo clave:** El PQL score solo discrimina en el cuartil superior (76-100). Los tres rangos inferiores tienen diferencias estadísticamente insignificantes — algo que un análisis superficial habría ignorado.

---

## PROMPT 4 — Análisis de contactabilidad

**Objetivo:** ¿Se pierden leads por ser malos, o por ser mal contactados?

```
Análisis 2: contactabilidad.

1. Conexión dentro vs fuera del horario laboral del lead
   (usar business_hours_start_local y business_hours_end_local)
2. Llamadas agendadas (scheduled_flag=1) vs en frío
3. Velocidad de primer contacto: impacto en conversión por bucket
4. Performance bot Periskope-A vs B
5. Leads que nunca conectaron: perfil por canal y segmento

Antes de los resultados: ¿hay algún sesgo de selección
que deba considerar en alguno de estos análisis?
```

**Hallazgo inesperado:** La velocidad de contacto mostró un patrón contraintuitivo — contactar entre 24-72h convertía ligeramente mejor que en la primera hora. Causa: el canal Outbound es más rápido pero convierte menos, confundiendo la métrica.

---

## PROMPT 5 — Construcción del dashboard

**Objetivo:** HTML con estilo específico basado en referencia real.

```
Construye el dashboard HTML con estas especificaciones:

DISEÑO: Estilo Latinometrics — minimalista editorial.
- Fondo blanco puro #ffffff
- Tipografía Inter weight 300-500
- Sin cards, sin sombras, sin backgrounds en secciones
- Separadores con líneas finas #e8e8e8
- Un solo color de acento: azul #1a5c96
- Rojo #c0392b solo para roturas y alertas
- Verde #1a7a4a solo para señales positivas
- Barras con mínimo 40% opacidad — #ddd y #eee prohibidos
- Textos informativos nunca por debajo de #666

REGLA PRINCIPAL: cada sección tiene su hallazgo accionable
documentado debajo del gráfico. No gráficos solos.
```

**Iteraciones:** 3 versiones. Primera: genérica visualmente (fondo oscuro). Segunda: bajo contraste en barras claras sobre blanco. Tercera: paleta y contraste corregidos con regla explícita de mínimos.

---

*Prompts ejecutados en Claude (Anthropic) · claude.ai*
