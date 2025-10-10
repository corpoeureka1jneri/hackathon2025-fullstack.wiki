# Guía de demo — Pitch de 5 a 7 minutos

Resumen

Esta guía propone una estructura concreta para presentar la solución en 5 a 7 minutos. Incluye un guion sugerido, mensajes clave, secuencia de pantallas y una verificación previa para asegurar una demo fluida y clara.

Contenido

- Objetivo de la demo
- Estructura recomendada del pitch
- Guion rápido sugerido
- Recorrido de la demo paso a paso
- Mensajes clave para el jurado
- Verificación previa (checklist)
- Plan B y manejo de imprevistos
- Navegación

Objetivo de la demo

Mostrar, de extremo a extremo, cómo la solución captura, clasifica y prioriza solicitudes internas, destacando el componente de IA y la claridad del flujo en Odoo, con foco en valor y ejecución dentro del tiempo del hackathon.

Estructura recomendada del pitch

- Introducción breve
  - Problema: exceso de solicitudes, necesidad de triage y priorización.
  - Propuesta: módulo de Odoo + IA que clasifica prioridad o recomienda asignatario.
- Arquitectura funcional de alto nivel
  - Módulo Odoo y punto de integración con IA.
  - Opcional: API para captura externa.
- Demo guiada
  - Creación de ticket, clasificación/recomendación automática y filtros.
  - Cambio de estado mediante acción o botón.
- Resultados y aprendizajes
  - Beneficios, cobertura del dataset y límites actuales.
- Cierre
  - Próximos pasos, mejoras opcionales y llamado a evaluación.

Guion rápido sugerido

- Minuto 0 a 1: Introducción y problema
  - Qué duele: priorizar y asignar con rapidez y criterio.
  - Qué hacemos: registrar tickets y priorizarlos automáticamente con IA.
- Minuto 1 a 2: Visión funcional
  - Modelo support.ticket con campos clave y vistas enfocadas en triage.
  - Componente IA que clasifica prioridad o recomienda asignatario.
- Minuto 2 a 5: Demo en vivo
  - Crear ticket con texto representativo del dataset.
  - Mostrar clasificación de prioridad o recomendación, con explicación breve.
  - Aplicar filtros por estado y prioridad.
  - Cambiar estado con la acción o el botón y ver el reflejo en la lista y el formulario.
  - Si aplica, mostrar la API a nivel conceptual usando [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api).
- Minuto 5 a 6: Evidencias y calidad
  - Referir a checklist de [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos) y [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion).
  - Mencionar calidad técnica y pruebas mínimas planeadas.
- Minuto 6 a 7: Cierre
  - Beneficios, aprendizajes, próximos pasos e ideas de mejora (creatividad extra).

Recorrido de la demo paso a paso

- Preparación
  - Abrir vistas de lista y formulario de tickets.
  - Cargar o tener a mano ejemplos del [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset).
- Ejecución
  - Crear un ticket con título y descripción representativos.
  - Mostrar resultado de IA (prioridad o asignatario sugerido) y la explicación breve.
  - Filtrar por prioridad y estado para evidenciar triage.
  - Cambiar estado con el mecanismo definido y comprobar en vistas.
  - Si corresponde, explicar cómo la API permitiría capturas externas.
- Cierre
  - Resumir valor y estado del proyecto; vincular con la rúbrica de [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion).

Mensajes clave para el jurado

- Valor: reducción de tiempo en triage y mejor visibilidad de prioridades.
- Claridad: activación de IA explícita y explicabilidad básica del resultado.
- Alcance: cumplimiento del mínimo con opcionales contemplados si hubo tiempo.
- Calidad: estructura ordenada y validaciones esenciales.

Verificación previa (checklist)

- [ ] Dataset mínimo listo con ejemplos claros.
- [ ] Creación de ticket y visualización en lista y formulario sin errores.
- [ ] IA operativa: prioridad o recomendación visible con explicación breve.
- [ ] Filtros por estado y prioridad funcionando.
- [ ] Acción/botón de cambio de estado funcional.
- [ ] Tiempo de demo ensayado y dentro de 5 a 7 minutos.
- [ ] Plan B para IA (reglas simples) en caso de latencia o fallos.
- [ ] Mensajes de error y validaciones entendibles.

Plan B y manejo de imprevistos

- Si el componente de IA tarda: usar reglas simples y explicar el enfoque.
- Si falla un filtro: mostrar alternativa manual y describir el ajuste planificado.
- Si un dato no aparece: cambiar de ejemplo del dataset y continuar el flujo.
- Mantener una narrativa clara: foco en el valor y en el cumplimiento del mínimo.

Navegación

- Inicio: [Home.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/Home)
- Reto: [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto)
- Requisitos: [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos)
- Módulo Odoo: [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo)
- Componente IA: [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia)
- API: [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api)
- Cronograma: [cronograma.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/cronograma)
- Evaluación: [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion)
- Criterios de evaluación: [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion)
- Guía de demo: [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo)
- Guía de instalación: [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion)
- Dataset: [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset)
- Estructura de repositorio: [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio)
- Entrega: [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega)
- Preguntas frecuentes: [faq.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/faq)
- Recursos: [recursos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/recursos)