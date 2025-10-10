# API — Endpoints sugeridos y contratos descriptivos

Resumen

Esta guía opcional propone endpoints para exponer el backend del módulo de tickets, permitiendo registrar solicitudes y obtener una clasificación automática o recomendación. Se describen REST y una alternativa GraphQL a nivel conceptual, sin incluir código ni comandos.

Contenido

- Objetivos de la API
- Endpoints REST sugeridos
- Alternativa GraphQL (conceptual)
- Contratos de entrada y salida (descriptivos)
- Casos de uso típicos
- Seguridad y manejo de errores
- Criterios de aceptación
- Navegación

Objetivos de la API

- Permitir registrar tickets desde clientes externos y recibir una clasificación de prioridad o recomendación de asignatario.
- Consultar y filtrar tickets para integraciones ligeras o paneles.
- Activar bajo demanda la clasificación o recomendación sobre un ticket existente.
- Mantener simplicidad, claridad y trazabilidad para la demo.

Endpoints REST sugeridos

- Crear ticket con clasificación automática
  - Método: creación de un nuevo ticket con campos mínimos (título, descripción) y metadatos opcionales. El sistema ejecuta el componente de IA para asignar prioridad o recomendación. Responde con el registro creado y el resultado de IA, incluyendo una breve explicación.
- Listar y filtrar tickets
  - Método: consulta de tickets con filtros conceptuales por estado, prioridad y texto. Permite paginación sencilla y orden por fecha de creación o prioridad.
- Consultar detalle de ticket
  - Método: recuperación de un ticket por su identificador con todos los campos relevantes y, si existe, el resultado de IA asociado.
- Recalcular clasificación o recomendación
  - Método: acción sobre un ticket existente para ejecutar nuevamente el componente de IA (por ejemplo, tras editar la descripción). Devuelve el nuevo resultado y la explicación correspondiente.

Alternativa GraphQL (conceptual)

- Consulta de tickets
  - Permite solicitar campos específicos del ticket y filtrar por estado, prioridad y texto, optimizando el tamaño de respuesta.
- Mutación para crear ticket con IA
  - Crea un ticket y retorna los campos solicitados, incluyendo prioridad o recomendación y explicación.
- Mutación para reclasificar
  - Ejecuta el componente de IA sobre un ticket y devuelve los campos actualizados.

Contratos de entrada y salida (descriptivos)

- Entrada típica de creación de ticket
  - Campos mínimos: título, descripción.
  - Campos opcionales: etiquetas, asignatario deseado, estado inicial.
- Salida típica tras creación
  - Identificador del ticket, título, descripción, estado y prioridad.
  - Resultado de IA: prioridad calculada o asignatario sugerido.
  - Explicación breve: motivo o palabra clave principal, o descripción de la regla/modelo.
  - Metadatos: marca temporal de creación y fuente del resultado de IA.
- Consultas con filtros
  - Parámetros de filtro conceptuales: estado, prioridad, texto de búsqueda, paginación y orden.
  - Respuesta: lista de tickets con campos esenciales y totales para paginación.
- Reclasificación
  - Entrada: identificador del ticket y, opcionalmente, indicación del modo (clasificación de prioridad o recomendación).
  - Salida: resultado actualizado de IA y explicación, con confirmación de persistencia.

Casos de uso típicos

- Captura rápida desde un formulario externo: creación de ticket y prioridad automática para triage.
- Panel de soporte: listado con filtros por estado y prioridad para asignación.
- Botón de recalcular: tras editar un ticket, solicitar nueva recomendación y compararla con la anterior.
- Integración básica con otras herramientas: registrar tickets programáticamente y consultar su estado.

Seguridad y manejo de errores

- Autenticación y autorización conceptual: definir quién puede crear y leer tickets, y quién puede reclasificar.
- Validación de datos: título y descripción obligatorios; límites razonables de longitud y formatos.
- Errores comunes:
  - Datos faltantes o inválidos: respuesta con mensajes claros y campos problemáticos.
  - No encontrado: respuestas descriptivas cuando el ticket no existe.
  - Conflictos de estado: evitar reclasificar cuando no corresponde y explicarlo.
- Registro y trazabilidad: registrar la fuente de las llamadas, timestamp y resultado de IA para auditoría.

Criterios de aceptación

- [ ] Endpoint de creación que registre un ticket y devuelva clasificación o recomendación con explicación breve.
- [ ] Endpoint de listado con filtros por estado, prioridad y texto.
- [ ] Endpoint de detalle por identificador con campos esenciales y resultado de IA.
- [ ] Mecanismo para reclasificar un ticket existente y persistir el resultado.
- [ ] Documentación alineada con [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia) y [requisitos.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/requisitos).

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