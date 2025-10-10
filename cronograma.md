# Cronograma — Fases y checklist por bloque horario

Resumen

Este documento describe el plan horario del hackathon, con metas por fase y una lista de verificación por bloque. El objetivo es facilitar la ejecución y asegurar una demo lista al final del día.

Contenido

- Vista general
- Fases detalladas
- Checklist por hora
- Roles y coordinación
- Riesgos de agenda y mitigación
- Navegación

Vista general

- Hora 0: Presentación, reglas, repositorio base (Odoo limpio, dataset mínimo e instrucciones).
- Horas 1 a 6: Desarrollo libre con objetivos acotados por hora.
- Hora 6 a 7: Preparación de la demo (guion, datos y flujo).
- Hora 7 a 8: Demo y pitch.

Fases detalladas

Fase 0 — Kickoff (Hora 0)

- Objetivos:
  - Entender el [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto) y los [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos).
  - Validar alcance y entregables de alto nivel según [Home.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/Home).
  - Alinear expectativas del equipo y roles.
- Actividades sugeridas:
  - Confirmar entorno siguiendo la [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion).
  - Revisar el [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) y planear datos de prueba.
- Criterios de salida:
  - Decide enfoque de IA (clasificador de prioridad o recomendador).
  - Boceto de estructura según [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio).

Fase 1 — Modelado y vistas (Hora 1 a 2)

- Objetivos:
  - Modelo support.ticket con campos mínimos y vistas lista/formulario.
- Actividades sugeridas:
  - Definir estados y filtros, ver [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo).
- Criterios de salida:
  - Ticket visible y editable; filtros por estado y prioridad funcionales.

Fase 2 — Acción de estado y flujo (Hora 2 a 3)

- Objetivos:
  - Acción o botón para cambiar estados y reflejar el cambio en vistas.
- Actividades sugeridas:
  - Definir transiciones mínimas y validaciones.
- Criterios de salida:
  - Cambio de estado verificable en lista y formulario.

Fase 3 — Componente de IA (Hora 3 a 4)

- Objetivos:
  - Integrar IA básica: clasificador de prioridad o recomendador.
- Actividades sugeridas:
  - Conectar el resultado al ticket con explicación breve, ver [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia).
- Criterios de salida:
  - Resultado persistido y visible; activación clara.

Fase 4 — API opcional y pulido (Hora 4 a 5)

- Objetivos:
  - Exponer endpoint de creación y listado; reclasificación opcional.
- Actividades sugeridas:
  - Alinear contratos con [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api).
- Criterios de salida:
  - Peticiones conceptualmente cubiertas y documentadas.

Fase 5 — Datos, pruebas y estabilización (Hora 5 a 6)

- Objetivos:
  - Cargar dataset mínimo, probar flujos y ajustar UX.
- Actividades sugeridas:
  - Ejecutar checklist de [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos) y [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion).
- Criterios de salida:
  - Flujo extremo a extremo listo para demo.

Fase 6 — Preparación de demo (Hora 6 a 7)

- Objetivos:
  - Preparar narrativa, guion y recorrido, ver [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo).
- Actividades sugeridas:
  - Ensayar con tiempo y validar datos de ejemplo.
- Criterios de salida:
  - Demo cronometrada de 5 a 7 minutos sin dependencias frágiles.

Fase 7 — Demo y pitch (Hora 7 a 8)

- Objetivos:
  - Presentar resultados, aprendizajes e impacto.
- Actividades sugeridas:
  - Seguir estructura recomendada, ver [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo).
- Criterios de salida:
  - Mensaje claro, demo fluida y cierre con próximos pasos.

Checklist por hora

Hora 1

- [ ] Modelo y vistas básicas listas.
- [ ] Filtros por estado y prioridad operativos.

Hora 2

- [ ] Acción/botón de cambio de estado funcionando.
- [ ] Validaciones esenciales de campos.

Hora 3

- [ ] IA integrada con activación definida.
- [ ] Resultado persistido y explicación breve.

Hora 4

- [ ] API conceptual documentada para creación y listado.
- [ ] Recalcular clasificación/recomendación cubierto.

Hora 5

- [ ] Dataset mínimo cargado y casos de prueba listos.
- [ ] Checklist de requisitos y criterios revisado.

Hora 6

- [ ] Guion de demo preparado y ensayado.
- [ ] Flujos críticos verificados.

Hora 7 a 8

- [ ] Demo ejecutada según plan.
- [ ] Preguntas y conclusiones listas.

Roles y coordinación

- Equipo pequeño: dividir en Odoo (modelo/vistas), IA (lógica/explicabilidad) y demo (narrativa/datos).
- Trabajo individual: priorizar el mínimo funcional, luego IA y, por último, opcionales.
- Sincronización: checkpoints breves cada hora para ajustar alcance.

Riesgos de agenda y mitigación

- Montaje de entorno lento: preparar instalación temprano usando la [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion).
- IA demasiado ambiciosa: empezar con reglas simples; agregar mejoras si queda tiempo.
- Faltan datos: construir ejemplos del [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) desde el inicio.
- Falta de tiempo para demo: bloquear 45 minutos para preparar y ensayar.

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