# Proceso civil: demandas, contestaciones, audiencia previa y vista — Demandas y solicitudes y Contestaciones y oposiciones

> Plugin `formularios-proceso-civil` · **46 formularios** · normativa revisada el 25-11-2026 · requiere Jurisprudenciator

## Para qué sirve

Para el núcleo del pleito civil: demandas y contestaciones en el juicio ordinario y el verbal, reconvención, excepciones procesales, declinatoria, audiencia previa, vista y conclusiones. La prueba y los escritos de trámite tienen sus propios plugins.

Esta parte reúne: **Demandas y solicitudes y Contestaciones y oposiciones**.

Cada formulario es una skill: Claude lo rellena contigo paso a paso y te entrega el documento en Word, con las normas comprobadas en el BOE a través de Jurisprudenciator.

## Jurisprudenciator es imprescindible

El plugin trae el conector Jurisprudenciator y cada skill trabaja siempre con él. Antes de redactar, Claude comprueba que responde; si no está conectado, se para y no redacta nada. Todos los datos jurídicos del documento (artículos vigentes, sentencias con su ECLI, datos registrales) salen de Jurisprudenciator, nunca de memoria. Para conectarlo: https://jurisprudenciator.lexiaipro.org/instalacion (en Claude Code, con `/mcp`).

## Cómo se usa

1. Pide el documento con tus palabras; Claude elige el formulario.
2. Si no lo encuentra, usa el índice: `/formularios-proceso-civil:indice`.
3. Dale los datos del caso y resuelve las opciones que te plantee. Recibirás el borrador en Word y, en el chat, lo pendiente, las normas comprobadas y el plazo.

El resultado es un borrador para que lo revise un profesional antes de usarlo.

## Instalación

En Claude Code:

```
/plugin marketplace add DerechoVirtual/formularios-proceso-civil
/plugin install formularios-proceso-civil@formularios-proceso-civil
```

En Claude (web, escritorio o Cowork): **Personalizar → Plugins → Añadir marketplace** con `https://github.com/DerechoVirtual/formularios-proceso-civil`.

## Otras partes de esta colección

Los formularios de «Proceso civil: demandas, contestaciones, audiencia previa y vista» están repartidos en varios plugins. Instala los que necesites:

- [formularios-proceso-civil-tramite-1](https://github.com/DerechoVirtual/formularios-proceso-civil-tramite-1): Escritos de trámite I
- [formularios-proceso-civil-tramite-2](https://github.com/DerechoVirtual/formularios-proceso-civil-tramite-2): Escritos de trámite II
- [formularios-proceso-civil-comunicaciones-y-actas](https://github.com/DerechoVirtual/formularios-proceso-civil-comunicaciones-y-actas): Comunicaciones y cartas y Actas, estatutos y escrituras

## Formularios

Este plugin trae 46 formularios. La lista completa, con el código y el nombre de cada skill, está en el índice (`skills/indice/SKILL.md`), que también puedes invocar con `/formularios-proceso-civil:indice`.

## Privacidad y licencia

Ver `PRIVACY.md` y `LICENSE`.
