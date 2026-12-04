---
name: indice
description: "Índice de los 46 formularios de Proceso civil: demandas, contestaciones, audiencia previa y vista — Demandas y solicitudes y Contestaciones y oposiciones. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Proceso civil: demandas, contestaciones, audiencia previa y vista — Demandas y solicitudes y Contestaciones y oposiciones: índice de formularios

> Plugin `formularios-proceso-civil` · 46 formularios · normativa revisada el 25-11-2026.

## Qué es

Para el núcleo del pleito civil: demandas y contestaciones en el juicio ordinario y el verbal, reconvención, excepciones procesales, declinatoria, audiencia previa, vista y conclusiones. La prueba y los escritos de trámite tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-proceso-civil:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-proceso-civil-tramite-1`: Escritos de trámite I
- `formularios-proceso-civil-tramite-2`: Escritos de trámite II
- `formularios-proceso-civil-comunicaciones-y-actas`: Comunicaciones y cartas y Actas, estatutos y escrituras

### Demandas, peticiones y solicitudes iniciales (18)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0862 | Demanda de juicio ordinario por intromisión ilegítima en el derecho al honor | `demanda-juicio-ordinario-intromision-ilegitima-derecho-civ-0862` |
| CIV-0863 | Demanda de juicio ordinario para reivindicar un título nobiliario | `demanda-juicio-ordinario-reivindicar-titulo-nobiliario-civ-0863` |
| CIV-0864 | Demanda de juicio verbal para rectificar hechos difundidos en un medio de comunicación | `demanda-juicio-verbal-rectificar-hechos-difundidos-civ-0864` |
| CIV-0865 | Demanda de juicio verbal para reivindicar la devolución de un bien mueble (ordenador personal) | `demanda-juicio-verbal-reivindicar-devolucion-bien-civ-0865` |
| CIV-0875 | Demanda de juicio verbal para reclamar los gastos del sepelio | `demanda-juicio-verbal-reclamar-gastos-sepelio-civ-0875` |
| CIV-0923 | Demanda de juicio verbal de rectificación de hechos con domicilios para notificaciones | `demanda-juicio-verbal-rectificacion-hechos-domicilios-civ-0923` |
| CIV-0950 | Demanda de juicio ordinario de tutela del derecho fundamental al secreto de las comunicaciones | `demanda-juicio-ordinario-tutela-derecho-fundamental-civ-0950` |
| CIV-0992 | Demanda con acumulación de acciones | `demanda-acumulacion-acciones-civ-0992` |
| CIV-1002 | Demanda general de juicio verbal por razón de la cuantía | `demanda-general-juicio-verbal-razon-cuantia-civ-1002` |
| CIV-1007 | Demanda de declaración de error judicial (art. 293 LOPJ) | `demanda-declaracion-error-judicial-art-293-lopj-civ-1007` |
| CIV-1019 | Demanda de juicio ordinario con acumulación subjetiva de acciones por daños de circulación | `demanda-juicio-ordinario-acumulacion-subjetiva-civ-1019` |
| CIV-1020 | Demanda de juicio verbal de desahucio por falta de pago con acumulación de reclamación de cantidades | `demanda-juicio-verbal-desahucio-falta-pago-acumulacion-civ-1020` |
| CIV-1021 | Demanda de juicio ordinario que acumula reclamación de cantidad y de daños y perjuicios | `demanda-juicio-ordinario-acumula-reclamacion-cantidad-civ-1021` |
| CIV-1042 | Demanda de juicio ordinario con acumulación de pretensiones incompatibles | `demanda-juicio-ordinario-acumulacion-pretensiones-civ-1042` |
| CIV-1105 | Demanda del procurador contra su poderdante para reclamar provisión de fondos | `demanda-procurador-contra-poderdante-reclamar-civ-1105` |
| CIV-1121 | Demanda genérica de juicio ordinario | `demanda-generica-juicio-ordinario-civ-1121` |
| CIV-2689 | Demanda de jura de cuentas del procurador contra su poderdante | `demanda-jura-cuentas-procurador-contra-poderdante-civ-2689` |
| CIV-2768 | Demanda civil con petición de emplazamiento del demandado que reside en el extranjero | `demanda-civil-peticion-emplazamiento-demandado-reside-civ-2768` |
### Contestaciones, oposiciones y alegaciones (28)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0872 | Alegaciones frente a la solicitud de complemento de una resolución procesal | `alegaciones-frente-solicitud-complemento-resolucion-civ-0872` |
| CIV-0882 | Contestación a la demanda alegando litispendencia internacional (artículo 29 Bruselas I bis) | `contestacion-demanda-alegando-litispendencia-civ-0882` |
| CIV-0904 | Oposición a la acumulación de procesos ante el mismo tribunal | `oposicion-acumulacion-procesos-ante-mismo-tribunal-civ-0904` |
| CIV-0905 | Oposición a la acumulación de procesos que se tramitan ante tribunales distintos | `oposicion-acumulacion-procesos-tramitan-ante-civ-0905` |
| CIV-0928 | Contestación a la cuestión incidental de previo pronunciamiento por falta de capacidad del actor | `contestacion-cuestion-incidental-previo-civ-0928` |
| CIV-0948 | Contestación a la demanda de juicio ordinario con oposición por disconformidad en los hechos | `contestacion-demanda-juicio-ordinario-oposicion-civ-0948` |
| CIV-0949 | Contestación a la demanda ordinaria conforme en los hechos y opuesta en los fundamentos de derecho | `contestacion-demanda-ordinaria-conforme-hechos-opuesta-civ-0949` |
| CIV-0964 | Oposición del demandante a la excepción de litispendencia o cosa juzgada, con resolución y protesta | `oposicion-demandante-excepcion-litispendencia-cosa-civ-0964` |
| CIV-0967 | Oposición del demandante a la excepción de falta de litisconsorcio pasivo necesario | `oposicion-demandante-excepcion-falta-litisconsorcio-civ-0967` |
| CIV-0969 | Alegación en la audiencia previa de falta de capacidad del actor por carecer de personalidad | `alegacion-audiencia-previa-falta-capacidad-actor-civ-0969` |
| CIV-0970 | Alegaciones complementarias del demandante en la audiencia previa, oposición y resolución | `alegaciones-complementarias-demandante-audiencia-civ-0970` |
| CIV-0977 | Alegación del demandante de un hecho de nueva noticia en la audiencia previa, y oposición | `alegacion-demandante-hecho-nueva-noticia-audiencia-civ-0977` |
| CIV-0985 | Contestación a la reconvención formulada por quien no es demandante, oponiendo falta de legitimación | `contestacion-reconvencion-formulada-quien-no-es-civ-0985` |
| CIV-0986 | Contestación del demandante a la reconvención oponiendo excepciones procesales | `contestacion-demandante-reconvencion-oponiendo-civ-0986` |
| CIV-0987 | Contestación del demandante a la reconvención oponiendo excepciones de fondo | `contestacion-demandante-reconvencion-oponiendo-civ-0987` |
| CIV-0991 | Contestación del demandante a la declinatoria aportando documentos | `contestacion-demandante-declinatoria-aportando-civ-0991` |
| CIV-1026 | Oposición del demandado al desistimiento por incomparecencia de los sucesores del actor fallecido | `oposicion-demandado-desistimiento-incomparecencia-civ-1026` |
| CIV-1028 | Oposición de los coejecutados a que el deudor solidario suceda como ejecutante en el proceso | `oposicion-coejecutados-deudor-solidario-suceda-como-civ-1028` |
| CIV-1046 | Oposición a la causa de recusación del LAJ propuesta por la parte contraria | `oposicion-causa-recusacion-laj-propuesta-parte-civ-1046` |
| CIV-1075 | Oposición del demandado al desistimiento con petición de costas, antes de contestar a la demanda | `oposicion-demandado-desistimiento-peticion-costas-civ-1075` |
| CIV-1114 | Contestación a la demanda con oposición a la acumulación de acciones hecha en la ampliación | `contestacion-demanda-oposicion-acumulacion-acciones-civ-1114` |
| CIV-1126 | Alegaciones de la contraparte sobre una sentencia aportada tras las conclusiones (art. 271.2 LEC) | `alegaciones-contraparte-sobre-sentencia-aportada-tras-civ-1126` |
| CIV-1133 | Contestación a la demanda con oposición a la acumulación de acciones planteada en la propia demanda | `contestacion-demanda-oposicion-acumulacion-acciones-civ-1133` |
| CIV-1137 | Contestación a la demanda alegando compensación de deudas en una compraventa de mercancías | `contestacion-demanda-alegando-compensacion-deudas-civ-1137` |
| CIV-2709 | Contestación del demandante a la reconvención en proceso de separación, nulidad o divorcio | `contestacion-demandante-reconvencion-proceso-civ-2709` |
| CIV-2764 | Contestación a la demanda con reconvención en un pleito de tráfico | `contestacion-demanda-reconvencion-pleito-trafico-civ-2764` |
| CIV-2769 | Oposición a la declinatoria por falta de jurisdicción basada en la inmunidad de jurisdicción | `oposicion-declinatoria-falta-jurisdiccion-basada-civ-2769` |
| CIV-2770 | Contestación a la demanda que plantea la excepción de conexidad del Reglamento Bruselas I bis | `contestacion-demanda-plantea-excepcion-conexidad-civ-2770` |
