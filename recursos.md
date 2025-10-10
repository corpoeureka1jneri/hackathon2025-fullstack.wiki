# Recursos — Documentación sugerida y ejemplos de integración

Resumen

Esta página reúne recursos externos recomendados para acelerar el desarrollo del módulo Odoo, el componente de IA y la preparación de la demo. Se listan referencias por tema de forma descriptiva, sin incluir enlaces directos ni código, para orientar la búsqueda y el estudio durante el hackathon.

Contenido

- Odoo: conceptos y documentación clave
- Odoo: vistas, acciones y seguridad
- Odoo: datos, pruebas y buenas prácticas
- IA: enfoques simples y modelos preentrenados
- IA: NLP en español y explicabilidad básica
- Integración: puntos de contacto Odoo ↔ IA
- API: diseño de contratos y buenas prácticas
- Demo y presentación
- Ética, datos y consideraciones de calidad
- Navegación

Odoo: conceptos y documentación clave

- Fundamentos de Odoo y su arquitectura modular.
- ORM de Odoo: definición de modelos, campos y reglas a nivel conceptual.
- Ciclo de vida de registros: creación, escritura, validaciones y restricciones.
- Menús, acciones y vistas: cómo se conectan a los modelos (enfoque conceptual).

Odoo: vistas, acciones y seguridad

- Vistas de lista y formulario: organización de campos, secciones y controles básicos.
- Filtros y búsquedas: dominios, filtros por estado y prioridad a nivel conceptual.
- Acciones y botones: definición de acciones que cambian estados y su reflejo en vistas.
- Seguridad: reglas de acceso por grupos y permisos de lectura/escritura a alto nivel.

Odoo: datos, pruebas y buenas prácticas

- Carga de datos iniciales: cómo preparar información mínima para pruebas.
- Estructura de pruebas conceptuales: casos para modelo, vistas y flujos de estado.
- Buenas prácticas: consistencia de nombres, claridad en estados y validaciones esenciales.
- Internacionalización mínima: etiquetas y estados en varios idiomas cuando corresponda.

IA: enfoques simples y modelos preentrenados

- Clasificación basada en reglas: diccionarios de palabras clave para prioridad o asignación.
- Uso de modelos preentrenados ligeros: clasificación de textos o embeddings con decisiones sencillas.
- Mapeos entre textos y etiquetas de salida (alta, media, baja) definidos de manera transparente.
- Selección de umbrales y criterios para decisiones reproducibles.

IA: NLP en español y explicabilidad básica

- Normalización de texto en español: manejo de mayúsculas, acentos, stopwords y lematización conceptual.
- Identificación de keywords de urgencia, impacto y área de negocio (producción, pagos, acceso, contabilidad).
- Explicabilidad: registrar breve justificación de la decisión (palabra clave o categoría dominante).
- Métricas mínimas orientativas: cobertura de decisiones y tasa de aceptación de sugerencias.

Integración: puntos de contacto Odoo ↔ IA

- Activación de IA al crear o editar un ticket, o mediante un control explícito.
- Persistencia de resultados: prioridad calculada, asignatario sugerido, explicación y fuente de la decisión.
- Auditoría conceptual: registro del momento de la decisión y del método utilizado.
- Modo degradado: reglas simples cuando un modelo externo no esté disponible.

API: diseño de contratos y buenas prácticas

- Contratos de entrada para creación de tickets: campos mínimos y opcionales.
- Respuestas con resultado de IA: prioridad/recomendación y explicación breve.
- Filtros usuales en los listados: estado, prioridad y búsqueda por texto.
- Manejo de errores: mensajes claros, validación de campos y respuestas consistentes.

Demo y presentación

- Estructura de pitch breve: problema, propuesta, demo, resultados y cierre.
- Selección de casos del dataset: ejemplos que muestren distintas prioridades y estados.
- Guion cronometrado: evitar desvíos y preparar un plan alterno para imprevistos.
- Evidencias clave: ejecución de IA, cambio de estado, filtros y estabilidad del flujo.

Ética, datos y consideraciones de calidad

- Datos de ejemplo no sensibles: evitar información personal o datos reales de clientes.
- Transparencia: explicar cómo decide la IA y permitir corrección manual.
- Sesgos en reglas: revisar palabras clave y ajustar el diccionario con ejemplos del dataset.
- Calidad percibida: priorizar claridad de la solución y consistencia de resultados sobre complejidad.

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