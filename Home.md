# Hackathon 2025 Fullstack — Odoo + IA: Gestión y priorización de solicitudes

Hello! welcome to Hackathon-2025 Fullstack!

Ñeri here presentando el reto de esta ocasión!

Te lo podemos resumir de esta manera:

Construir una solución que ayude a un equipo a gestionar y priorizar solicitudes internas (tickets, ideas o tareas), con integración a Odoo y un módulo de IA básico para clasificar o recomendar. El objetivo es entregar una demo funcional al final del día, con enfoque en claridad, calidad técnica y valor práctico.

Contenido

- Índice
- Cómo empezar
- Requisitos mínimos
- Cronograma
- Evaluación
- Navegación

Índice

- Reto: [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto)
- Requisitos: [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos)
- Módulo Odoo: [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo)
- Componente IA: [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia)
- API (opcional): [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api)
- Cronograma: [cronograma.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/cronograma)
- Evaluación: [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion)
- Criterios de evaluación: [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion)
- Guía de demo: [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo)
- Guía de instalación: [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion)
- Dataset mínimo: [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset)
- Estructura de repositorio: [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio)
- Entrega: [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega)
- Preguntas frecuentes: [faq.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/faq)
- Recursos: [recursos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/recursos)

Cómo empezar

1. Lee el [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto) para entender objetivos y alcance.
2. Revisa los [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos) y confirma los criterios de aceptación.
3. Prepara tu entorno siguiendo la [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion).
4. Importa o genera el dataset de ejemplo descrito en [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset).
5. Diseña la estructura del módulo conforme a [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio) y [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo).
6. Implementa la integración de IA según [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia). Si expones API, consulta [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api).
7. Verifica el cumplimiento con [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion) y prepara tu pitch con [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo).
8. Antes de entregar, revisa [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega) y resuelve dudas en [faq.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/faq).

Requisitos mínimos

- Módulo Odoo:
  - Modelo support.ticket con campos de título, descripción, estado y prioridad.
  - Vistas de lista y formulario con filtros.
  - Una acción automatizada o botón que cambie estados.
- Componente de IA sencillo:
  - Clasificación de prioridad en alta, media o baja a partir del texto, o
  - Recomendador simple de asignatario por palabras clave.
  - Se permiten modelos preentrenados o reglas; lo importante es integrarlo.
- Exposición backend/API (opcional, suma puntos):
  - Endpoint REST o GraphQL para registrar tickets y devolver clasificación automática.
- Demo funcional al final del día:
  - Presentación en vivo de 5 a 7 minutos por equipo o participante.


Evaluación

- Funcionalidad básica (30 pts): Módulo instalable que registra y lista tickets.
- Integración de IA (20 pts): Algoritmo funcionando y claridad sobre su aplicación.
- Calidad técnica (20 pts): Código limpio, organizado y comentado; estructura mínima de pruebas.
- Presentación y demo (20 pts): Claridad en qué, cómo y por qué; demo fluida.
- Creatividad extra (10 pts): Innovación, UI y características adicionales.

Navegación

- Inicio: [Home.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/Home)
- Reto: [reto.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/reto)
- Requisitos: [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos)
- Módulo Odoo: [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo)
- Componente IA: [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia)
- API: [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api)
- Cronograma: [cronograma.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/cronograma)
- Evaluación: [evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/evaluacion)
- Criterios de evaluación: [criterios-evaluacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/criterios-evaluacion)
- Guía de demo: [guia-demo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-demo)
- Guía de instalación: [guia-instalacion.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/guia-instalacion)
- Dataset: [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset)
- Estructura de repositorio: [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio)
- Entrega: [entrega.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/entrega)
- Preguntas frecuentes: [faq.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/faq)
- Recursos: [recursos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/recursos)