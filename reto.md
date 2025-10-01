# Reto — Gestión y priorización de solicitudes con Odoo + IA

Resumen

Construir una solución que ayude a un equipo a gestionar y priorizar solicitudes internas (tickets, ideas o tareas), con integración a Odoo y un módulo de IA básico para clasificar o recomendar. La solución debe enfocarse en entregar valor funcional en un día de trabajo, con una demo clara y sustentada.

Contenido

- Objetivo general
- Objetivos específicos
- Alcance
- Entregables de alto nivel
- Dependencias y supuestos
- Criterios de finalización
- Cronograma resumido
- Navegación

Objetivo general

Diseñar e implementar, en formato hackathon, un módulo de Odoo con un componente de IA que facilite la captura, clasificación y priorización de solicitudes internas, y que pueda demostrarse en 5 a 7 minutos.

Objetivos específicos

- Modelar tickets en Odoo con campos esenciales y estados operativos.
- Proveer vistas y filtros que permitan listar, revisar y actualizar tickets con rapidez.
- Integrar un componente de IA sencillo que clasifique prioridades o recomiende asignación.
- Opcional: exponer una API para registrar tickets y devolver clasificación automática.
- Preparar una demo corta, clara y orientada a resultados.

Alcance

- Módulo Odoo con el modelo support.ticket (título, descripción, estado, prioridad).
- Vistas de lista y formulario con filtros útiles para triage.
- Acción automatizada o botón que permita cambiar estados de forma consistente.
- Componente de IA básico: clasificador de prioridad (alta, media, baja) a partir del texto, o recomendador de asignatario por palabras clave. Se aceptan reglas o modelos preentrenados.
- Opcional: endpoint REST o GraphQL para crear tickets y retornar la clasificación/recomendación.
- Uso de un dataset mínimo para pruebas y validación.

Fuera de alcance

- Desarrollo de una solución de IA avanzada o de producción.
- Cobertura de procesos complejos fuera de gestión de solicitudes internas.
- Integraciones externas ajenas a Odoo distintas a las descritas como opcionales.

Entregables de alto nivel

- Módulo Odoo instalable que registre y liste tickets.
- Componente de IA integrado y demostrable en el flujo.
- Demo funcional de 5 a 7 minutos, con narrativa clara del problema y la solución.
- Documentación mínima en este wiki: ver [requisitos.md](requisitos.md), [modulo-odoo.md](modulo-odoo.md), [componente-ia.md](componente-ia.md), [dataset.md](dataset.md) y [entrega.md](entrega.md).
- Opcional: API documentada en [api.md](api.md).

Dependencias y supuestos

- Partir de un Odoo limpio, con acceso a base de datos PostgreSQL.
- Configurar el entorno siguiendo la [guia-instalacion.md](guia-instalacion.md).
- Estructurar el trabajo conforme a [estructura-repositorio.md](estructura-repositorio.md).
- Usar el dataset mínimo descrito en [dataset.md](dataset.md) para validar y demostrar.

Criterios de finalización

- Cumplimiento de requisitos mínimos descritos en [requisitos.md](requisitos.md).
- Evidencia de integración de IA funcionando y aplicada en el flujo.
- Calidad técnica suficiente: organización, claridad y comentarios esenciales.
- Preparación de pitch y demo según [guia-demo.md](guia-demo.md).
- Alineación con los criterios y niveles definidos en [criterios-evaluacion.md](criterios-evaluacion.md) y ponderaciones en [evaluacion.md](evaluacion.md).

Cronograma resumido

- Hora 0: Presentación, reglas y materiales base.
- Horas 1 a 6: Desarrollo libre con checkpoints propios.
- Hora 6 a 7: Ajustes finales y preparación de demo.
- Hora 7 a 8: Demo y pitch ante el jurado.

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