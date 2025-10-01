# Entrega — Lineamientos, formato y verificación previa

Resumen

Esta guía indica qué debe entregarse al cierre del hackathon, cómo organizarlo y qué verificar antes de enviar. El objetivo es asegurar una revisión ágil y una demo fluida ante el jurado.

Contenido

- Alcance de la entrega
- Qué enviar
- Formato y estructura esperada
- Criterios de verificación previa
- Proceso de revisión y evaluación
- Plazos y forma de presentación
- Checklist de entrega
- Navegación

Alcance de la entrega

- Cobertura mínima: módulo Odoo instalable con gestión de tickets, integración de IA sencilla y demo funcional.
- Opcional: exposición de API y extensiones creativas que sumen valor.
- Documentación centralizada en este wiki con enlaces de navegación consistentes.

Qué enviar

- Módulo Odoo del reto:
  - Carpeta del módulo con todos sus componentes conceptuales (manifest, models, views, security, data, etc.).
- Componente de IA:
  - Reglas o referencia de modelo preentrenado y documentación de decisión/explicabilidad.
- Dataset mínimo:
  - Ejemplos representativos usados en la demo y verificación.
- Documentación:
  - Enlace a este wiki con las páginas completas y navegación operativa.
- Evidencia de demo:
  - Breve descripción del guion, resultados clave y principales aprendizajes.
- Opcional (si aplica):
  - Descripción de endpoints de API conforme a [api.md](api.md).

Formato y estructura esperada

- Organización clara por carpetas: módulo, IA, dataset y documentación asociada.
- Nombres consistentes con lo descrito en [estructura-repositorio.md](estructura-repositorio.md) y [modulo-odoo.md](modulo-odoo.md).
- Archivo de notas de entrega (descriptivo) que apunte a:
  - Cómo instalar conceptualmente el módulo (referir a [guia-instalacion.md](guia-instalacion.md)).
  - Cómo ejecutar la demo (referir a [guia-demo.md](guia-demo.md)).
  - Qué casos del [dataset.md](dataset.md) se utilizaron.

Criterios de verificación previa

- Requisitos mínimos:
  - Modelo support.ticket con campos obligatorios, vistas lista/formulario, filtros, acción/botón de cambio de estado.
- IA integrada:
  - Clasificación de prioridad o recomendación de asignatario con explicación breve.
- Navegación del wiki:
  - Índice en [Home.md](Home.md) funcionando y enlaces de retorno desde cada página.
- Dataset:
  - Casos que cubran alta/media/baja y estados principales.
- Calidad técnica:
  - Estructura ordenada y validaciones esenciales.
- Demo:
  - Guion cronometrado 5 a 7 minutos, recorrido estable.
- Alinear con:
  - [requisitos.md](requisitos.md), [criterios-evaluacion.md](criterios-evaluacion.md) y [evaluacion.md](evaluacion.md).

Proceso de revisión y evaluación

- El jurado validará la entrega contra la rúbrica definida, observando la demo y contrastando con la documentación del wiki.
- Se privilegiará claridad, coherencia y funcionalidad demostrable.
- En caso de incluir opcionales, se considerará el aporte real de valor.

Plazos y forma de presentación

- Entrega al cierre de la ventana de desarrollo (antes de la franja de demo).
- Presentación durante la franja de demo y pitch, siguiendo [cronograma.md](cronograma.md).
- Asegurar disponibilidad del entorno y del dataset para la demostración.

Checklist de entrega

- [ ] Módulo Odoo instalable con modelo y vistas operativas.
- [ ] Filtros por estado y prioridad funcionando.
- [ ] Acción o botón de cambio de estado verificado.
- [ ] Componente de IA integrado con explicación breve.
- [ ] Dataset mínimo listo y probado.
- [ ] Documentación del wiki completa y navegable desde [Home.md](Home.md).
- [ ] Guion de demo listo, ensayado y en tiempo.
- [ ] Opcionales documentados (API, métricas, etc.), si aplica.

Navegación

- Inicio: [Home.md](Home.md)
- Reto: [reto.md](reto.md)
- Requisitos: [requisitos.md](requisitos.md)
- Módulo Odoo: [modulo-odoo.md](modulo-odoo.md)
- Componente IA: [componente-ia.md](componente-ia.md)
- API: [api.md](api.md)
- Cronograma: [cronograma.md](cronograma.md)
- Evaluación: [evaluacion.md](evaluacion.md)
- Criterios de evaluación: [criterios-evaluacion.md](criterios-evaluacion.md)
- Guía de demo: [guia-demo.md](guia-demo.md)
- Guía de instalación: [guia-instalacion.md](guia-instalacion.md)
- Dataset: [dataset.md](dataset.md)
- Estructura de repositorio: [estructura-repositorio.md](estructura-repositorio.md)
- Entrega: [entrega.md](entrega.md)
- Preguntas frecuentes: [faq.md](faq.md)
- Recursos: [recursos.md](recursos.md)