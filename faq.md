# Preguntas frecuentes — Instalación, IA, alcance y tiempos

Resumen

Este documento responde dudas recurrentes sobre el hackathon Odoo + IA: instalación, alcance del reto, componente de IA, tiempos, demo, dataset, API opcional y problemas comunes. Ayuda a desbloquear al equipo con respuestas breves y orientadas a la ejecución.

Contenido

- Instalación y entorno
- Alcance del reto
- Componente de IA
- Dataset mínimo
- API (opcional)
- Cronograma y demo
- Calidad y evaluación
- Problemas comunes
- Navegación

Instalación y entorno

- ¿Qué versión de Odoo se espera?
  - Una versión reciente y estable. No se exige una específica, pero debe ser consistente con la demo.
- ¿Se puede trabajar con una base de datos existente?
  - Se recomienda una base nueva, dedicada al evento, para evitar conflictos.
- ¿Dónde están los pasos de instalación?
  - En la [guia-instalacion.md](guia-instalacion.md), con indicaciones conceptuales y sin comandos.
- ¿Necesito acceso a internet para la IA?
  - Solo si tu enfoque de IA depende de recursos externos. Considera un modo degradado o reglas locales.

Alcance del reto

- ¿Cuál es el objetivo principal?
  - Gestionar y priorizar solicitudes internas con un módulo Odoo y un componente de IA básico, ver [reto.md](reto.md).
- ¿Qué es obligatorio?
  - Modelo support.ticket, vistas lista/formulario con filtros, acción/botón de cambio de estado y un componente de IA sencillo que se integre al flujo, ver [requisitos.md](requisitos.md).
- ¿Qué está fuera de alcance?
  - Soluciones de IA complejas de producción e integraciones externas no contempladas.

Componente de IA

- ¿La IA debe ser un modelo entrenado?
  - No. Puede ser un clasificador basado en reglas o un modelo preentrenado. Lo importante es integrarlo de forma clara, ver [componente-ia.md](componente-ia.md).
- ¿Qué produce la IA?
  - Priorización (alta, media, baja) o recomendación de asignatario. Se sugiere una explicación breve de la decisión.
- ¿Cuándo se ejecuta?
  - Al crear o editar el ticket, o mediante un botón explícito.

Dataset mínimo

- ¿Qué datos necesito?
  - Un conjunto pequeño que cubra prioridades y estados principales, con palabras clave para activar la IA, ver [dataset.md](dataset.md).
- ¿Cómo se carga?
  - Manualmente desde Odoo o con mecanismos de importación de la interfaz. Mantén pocos ejemplos estables para la demo.

API (opcional)

- ¿Es obligatorio exponer API?
  - No. Suma puntos. Puedes seguir los contratos conceptuales descritos en [api.md](api.md).

Cronograma y demo

- ¿Cómo está organizado el tiempo?
  - Ver [cronograma.md](cronograma.md): desarrollo, preparación y franja de demo y pitch.
- ¿Cuánto dura la demo?
  - Entre 5 y 7 minutos. Usa la estructura de [guia-demo.md](guia-demo.md).

Calidad y evaluación

- ¿Cómo se evaluará el proyecto?
  - Según [evaluacion.md](evaluacion.md) y el detalle de [criterios-evaluacion.md](criterios-evaluacion.md): funcionalidad, IA, calidad técnica, presentación y creatividad.
- ¿Se exigen pruebas?
  - Se espera una estructura mínima y verificación de flujos críticos. Prioriza claridad y estabilidad.

Problemas comunes

- El módulo no aparece en Apps
  - Actualiza la lista de aplicaciones y verifica estructura y metadatos del módulo, ver [modulo-odoo.md](modulo-odoo.md) y [guia-instalacion.md](guia-instalacion.md).
- Error al instalar
  - Revisa dependencias conceptuales, nombres coherentes de modelos y vistas y evita conflictos.
- La IA no produce salida
  - Activa un plan B basado en reglas simples y confirma que el texto tenga palabras clave útiles.
- Filtros sin resultados
  - Comprueba que estado y prioridad estén establecidos y que las vistas tengan columnas y dominios adecuados.
- Falta de tiempo para demo
  - Reduce el alcance a lo mínimo funcional y ensaya con el dataset corto.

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