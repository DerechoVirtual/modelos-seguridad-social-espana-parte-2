---
name: indice
description: "Índice de los 11 formularios (parte 2 de 2) de seguridad social y accidentes de trabajo (incapacidad permanente, accidente de trabajo, cese de actividad, jubilación, ingreso mínimo vital). Úsala cuando el usuario pida un escrito de esta materia y no esté claro qué formulario usar: elige la skill del formulario adecuado. Requiere Jurisprudenciator."
---

# Seguridad Social y accidentes de trabajo: índice de formularios (parte 2 de 2)

## Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

## Cómo elegir

Busca por tipo de documento y título. Cada formulario es una skill de este plugin (`/modelos-seguridad-social-espana-parte-2:<skill>`). Si dudas entre dos, elige el más reciente o el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md`.

**Este plugin es la parte 2 de 2** de «Incapacidad, jubilación y accidentes de trabajo · España». Aquí están: Recursos, Escritos y solicitudes, Documentos, certificados y modelos oficiales, Otros. Si el formulario que se necesita no aparece en este índice, está en otra parte: `modelos-seguridad-social-espana` (Cartas y comunicaciones a la plantilla, Demandas, papeletas y reclamaciones previas). En ese caso, dilo al usuario y pídele que active o instale esa parte; no improvises el escrito sin su formulario.

## Cómo usar el formulario elegido

Invoca su skill. Si esa skill no aparece en tu lista de skills disponibles (puede pasar cuando hay muchas skills instaladas), lee directamente su fichero `SKILL.md`: está en `skills/<skill>/SKILL.md` dentro de este plugin, en la carpeta hermana de la de esta skill `indice` (`../<skill>/SKILL.md`). Síguelo igual que si la hubieras invocado, con el «Texto del formulario» que lleva al final y el `marco.md` de esta skill `indice`.

## Recursos (2)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 166 | Suplicación para elevar la incapacidad permanente de parcial a total | 2021 | `suplicacion-elevar-incapacidad-permanente-parcial-total-166` |
| 167 | Suplicación para elevar la incapacidad permanente de total a absoluta | 2021 | `suplicacion-elevar-incapacidad-permanente-total-absoluta-167` |

## Escritos y solicitudes (3)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 15 | Pedir suspensión del contrato por incendios forestales | 2026 | `pedir-suspension-contrato-incendios-forestales-15` |
| 218 | Pedir cambio de puesto por embarazo o lactancia | 2019 | `pedir-cambio-puesto-embarazo-lactancia-218` |
| 384 | Certificación negativa de descubiertos de la subcontratista: solicitud a la Tesorería | 2003 | `certificacion-negativa-descubiertos-subcontratista-384` |

## Documentos, certificados y modelos oficiales (5)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 6 | Certificado del club deportivo sobre periodos de actividad como deportista profesional | 2026 | `certificado-club-deportivo-sobre-periodos-actividad-como-6` |
| 7 | Certificado de ministro de culto evangélico y tiempo de actividad en España | 2026 | `certificado-ministro-culto-evangelico-tiempo-actividad-7` |
| 8 | Certificado de la federación deportiva sobre periodos de actividad como deportista profesional | 2026 | `certificado-federacion-deportiva-sobre-periodos-8` |
| 256 | Convenios bilaterales de Seguridad Social de España con otros países | 2018 | `convenios-bilaterales-seguridad-social-espana-otros-256` |
| 355 | Aptitud tras el reconocimiento médico: declaración | 2013 | `aptitud-tras-reconocimiento-medico-declaracion-355` |

## Otros (1)

| Nº | Formulario | Año | Skill |
|---|---|---|---|
| 13 | Respuesta de la empresa a suspensión o permiso por fallecimiento en incendios forestales | 2026 | `respuesta-empresa-suspension-permiso-fallecimiento-13` |
