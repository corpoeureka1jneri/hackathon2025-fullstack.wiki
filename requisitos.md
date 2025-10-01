# Requisitos — Mínimos, opcionales y criterios de aceptación

Resumen

Este documento establece los requisitos mínimos obligatorios, las extensiones opcionales y los criterios de aceptación para el hackathon Odoo + IA. Sirve como referencia para alinear expectativas, planificar el trabajo y verificar el cumplimiento antes de la demo y entrega.

Contenido

- Requisitos mínimos
- Requisitos opcionales (suma puntos)
- Criterios de aceptación (checklist)
- Supuestos y restricciones
- Trazabilidad con la evaluación
- Navegación

Requisitos mínimos

- Módulo Odoo:
  - Modelo support.ticket con campos: título, descripción, estado y prioridad.
  - Vistas de lista y formulario con filtros útiles para triage.
  - Una acción automatizada o botón que cambie estados de manera consistente.
- Componente de IA sencillo:
  - Clasificador de prioridad en alta, media o baja basado en el texto, o
  - Recomendador simple que sugiera asignatario por palabras clave.
  - Puede implementarse con reglas o modelos preentrenados; lo importante es integrarlo al flujo.
- Exposición backend/API (opcional, suma puntos):
  - Endpoint REST o GraphQL para registrar tickets y devolver clasificación o recomendación automática.
- Demo funcional al final del día:
  - Presentación en vivo de 5 a 7 minutos, que muestre el flujo de extremo a extremo.

Requisitos opcionales (suma puntos)

- Interfaz de usuario mejorada para priorización y edición rápida.
- Filtros y búsquedas avanzadas por estado, prioridad y palabras clave.
- Registro de auditoría básico de cambios de estado y prioridad.
- Asignación asistida por IA con explicación breve de la recomendación.
- Endpoint adicional para consulta de métricas simples de tickets (abiertos, por prioridad).
- Internacionalización mínima de etiquetas y estados dentro del módulo.
- Consideraciones de seguridad básicas en la API (validación de datos y respuestas claras de error).

Criterios de aceptación (checklist)

- [ ] Módulo Odoo instalable sin errores.
- [ ] Modelo support.ticket con los campos definidos visible en vistas de lista y formulario.
- [ ] Filtros funcionales por estado y prioridad.
- [ ] Acción o botón operativo que cambie estados y refleje el cambio en las vistas.
- [ ] Componente de IA integrado: clasificación de prioridad o recomendación de asignatario aplicable a uno o más tickets.
- [ ] Evidencia de ejecución de la IA en la demo (antes y después).
- [ ] Si se incluye API: registrar ticket y retornar clasificación o recomendación.
- [ ] Dataset mínimo cargado y utilizado en las pruebas.
- [ ] Narrativa de demo preparada con tiempos y flujo claro.

Supuestos y restricciones

- Se trabaja sobre un Odoo limpio con acceso a PostgreSQL.
- La documentación de este wiki no incluye bloques de código ni comandos; describe procedimientos y criterios de forma textual.
- Se permiten reglas heurísticas o modelos preentrenados; no se exige entrenamiento durante el evento.
- El tiempo total para el desarrollo es limitado; priorizar cumplimiento mínimo y claridad de demo.

Trazabilidad con la evaluación

- Funcionalidad básica (30 pts): Requisitos mínimos del módulo Odoo y manejo de tickets.
- Integración IA (20 pts): Componente funcionando y aplicable en flujo real.
- Calidad técnica (20 pts): Organización del módulo, legibilidad y comentarios esenciales; estructura mínima de pruebas.
- Presentación y demo (20 pts): Historia del problema, demostración fluida y conclusiones.
- Creatividad extra (10 pts): Opcionales implementados y mejoras de experiencia.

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