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
- Documentación mínima en este wiki: ver [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos), [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo), [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia), [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) y [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega).
- Opcional: API documentada en [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api).

Dependencias y supuestos

- Partir de un Odoo limpio, con acceso a base de datos PostgreSQL.
- Configurar el entorno siguiendo la [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion).
- Estructurar el trabajo conforme a [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio).
- Usar el dataset mínimo descrito en [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) para validar y demostrar.

Criterios de finalización

- Cumplimiento de requisitos mínimos descritos en [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos).
- Evidencia de integración de IA funcionando y aplicada en el flujo.
- Calidad técnica suficiente: organización, claridad y comentarios esenciales.
- Preparación de pitch y demo según [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo).
- Alineación con los criterios y niveles definidos en [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion) y ponderaciones en [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion).

Cronograma resumido

- Hora 0: Presentación, reglas y materiales base.
- Horas 1 a 6: Desarrollo libre con checkpoints propios.
- Hora 6 a 7: Ajustes finales y preparación de demo.
- Hora 7 a 8: Demo y pitch ante el jurado.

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