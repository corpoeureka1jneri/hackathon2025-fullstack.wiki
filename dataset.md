# Dataset mínimo — Tickets de ejemplo para pruebas

Resumen

Este documento define un conjunto mínimo de datos para validar el flujo de captura, clasificación/priorización y triage en Odoo, incluyendo casos que activen el componente de IA (clasificador de prioridad o recomendador). Se describen campos, ejemplos conceptuales y cómo utilizarlos durante el hackathon y la demo.

Contenido

- Objetivo del dataset
- Estructura de campos
- Conjuntos de ejemplo sugeridos
- Criterios de cobertura
- Uso del dataset en pruebas
- Buenas prácticas para la demo
- Navegación

Objetivo del dataset

- Asegurar que el módulo Odoo y el componente de IA se puedan demostrar de extremo a extremo en pocos minutos.
- Proveer ejemplos representativos que activen reglas o modelos de IA de forma clara.
- Mantener un tamaño pequeño y estable para ensayos y presentación.

Estructura de campos

Campos mínimos para cada ticket

- título: texto breve que refleje la solicitud.
- descripción: texto con suficiente contexto para que la IA detecte urgencia o tema.
- estado: valores operativos como nuevo, en_progreso, resuelto, cancelado.
- prioridad: alta, media o baja.

Campos opcionales recomendados

- asignatario: usuario o rol sugerido para atender el ticket.
- etiquetas: palabras clave como urgente, producción, acceso, contabilidad.
- explicacion_ia: frase corta que indique por qué la IA decidió así.
- origen_ia: referencia al método (reglas, modelo preentrenado).

Conjuntos de ejemplo sugeridos

Nota: Los siguientes son lineamientos conceptuales. Adapte títulos y descripciones a su contexto, manteniendo las palabras clave para activar la IA.

1. Incidente crítico en producción
- Título sugerido: Error crítico en producción afecta pagos
- Descripción sugerida: Usuarios no pueden completar pagos desde hace 20 minutos. Impacto alto en ventas.
- Prioridad esperada: alta
- Estado inicial: nuevo
- Etiquetas: producción, pagos, urgente
- Claves para IA: crítico, producción, no pueden completar pagos, impacto alto

2. Solicitud de acceso
- Título sugerido: Acceso al módulo de facturación
- Descripción sugerida: Nuevo integrante requiere permisos de lectura en contabilidad para revisar facturas.
- Prioridad esperada: media
- Estado inicial: nuevo
- Etiquetas: acceso, contabilidad
- Claves para IA: acceso, permisos, contabilidad

3. Consulta funcional simple
- Título sugerido: Duda sobre filtros en vista de clientes
- Descripción sugerida: ¿Cómo filtrar clientes por país y fecha de registro?
- Prioridad esperada: baja
- Estado inicial: nuevo
- Etiquetas: soporte, consulta
- Claves para IA: duda, cómo filtrar, vista

4. Idea de mejora
- Título sugerido: Sugerencia: atajo para marcar tickets como resueltos
- Descripción sugerida: Facilitar cierre masivo con un botón en la vista de lista.
- Prioridad esperada: baja o media
- Estado inicial: nuevo
- Etiquetas: mejora, UX
- Claves para IA: sugerencia, mejora, botón, vista de lista

5. Incidente de infraestructura
- Título sugerido: Lentitud en base de datos
- Descripción sugerida: Consultas tardan más de lo normal en horas pico; afecta tiempos de respuesta.
- Prioridad esperada: media
- Estado inicial: nuevo
- Etiquetas: infraestructura, rendimiento
- Claves para IA: lentitud, base de datos, tiempos de respuesta

6. Bug funcional
- Título sugerido: Descuento no aplicado en pedidos
- Descripción sugerida: Al crear un pedido con cupón, el descuento no se refleja en el total.
- Prioridad esperada: media o alta según impacto
- Estado inicial: nuevo
- Etiquetas: bug, ventas
- Claves para IA: descuento, cupón, no se refleja

7. Solicitud de reporte
- Título sugerido: Reporte semanal de tickets por prioridad
- Descripción sugerida: Necesito un panel con conteo por prioridad y estado para el standup.
- Prioridad esperada: baja
- Estado inicial: nuevo
- Etiquetas: reporte, métricas
- Claves para IA: reporte, conteo, prioridad, estado

8. Caso para cancelación/duplicado
- Título sugerido: Ticket duplicado de pagos
- Descripción sugerida: Mismo problema ya registrado en otro ticket; cerrar este como duplicado.
- Prioridad esperada: n/a
- Estado inicial propuesto: cancelado
- Etiquetas: duplicado
- Claves para IA: duplicado, cerrar, mismo problema

9. Seguridad y permisos
- Título sugerido: Rol sin permisos para aprobar gastos
- Descripción sugerida: Un rol de gerente no puede aprobar gastos, pero debería poder.
- Prioridad esperada: media
- Estado inicial: nuevo
- Etiquetas: seguridad, permisos, gastos
- Claves para IA: aprobar, gastos, permisos

10. Atención al cliente externo
- Título sugerido: Cliente no recibe confirmación de pedido
- Descripción sugerida: El correo de confirmación no llega tras completar el pedido; revisar configuración.
- Prioridad esperada: media
- Estado inicial: nuevo
- Etiquetas: correo, confirmación, pedidos
- Claves para IA: confirmación, correo, no llega

Criterios de cobertura

- Prioridades: al menos un caso por alta, media y baja.
- Estados: incluir nuevo, en_progreso, resuelto, cancelado.
- Temáticas: mezcla de incidentes, solicitudes, dudas e ideas.
- Activadores de IA: presencia de palabras clave de urgencia, impacto, área y acción.
- Longitud: variación de textos cortos y detallados.
- Edge cases: un ticket con descripción mínima; uno con muchas etiquetas.

Uso del dataset en pruebas

- Validar creación de tickets: ingresar 3 a 5 ejemplos iniciales.
- Activar IA: comprobar prioridad o recomendación y revisar explicación.
- Filtrar: aplicar filtros por estado y prioridad; verificar resultados esperados.
- Cambiar estado: usar la acción/botón y corroborar que se refleje en vistas.
- Opcional API: referirse a [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api) para flujos conceptuales de creación y consulta.

Buenas prácticas para la demo

- Mantener el dataset pequeño, consistente y conocido por el equipo.
- Nombrar títulos de forma clara para facilitar la narración.
- Ensayar con los mismos ejemplos para reducir incertidumbre.
- Señalar explícitamente cómo la IA llegó a su decisión (explicacion_ia).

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