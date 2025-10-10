# Componente de IA — Clasificación de prioridad o recomendación de asignatario

Resumen

Este documento describe las opciones para implementar un componente de IA sencillo que clasifique la prioridad (alta, media, baja) a partir del texto del ticket o recomiende un asignatario basado en palabras clave. Se permite el uso de reglas o modelos preentrenados. Lo importante es integrarlo al flujo de Odoo de manera clara y demostrable.

Contenido

- Opciones de implementación
- Criterios de calidad
- Puntos de integración con Odoo
- Datos y características (features)
- Comportamiento y experiencia de usuario
- Métricas sugeridas
- Riesgos y mitigaciones
- Criterios de aceptación
- Navegación

Opciones de implementación

- Clasificador de prioridad:
  - Entrada: título y descripción del ticket.
  - Salida: prioridad alta, media o baja.
  - Alternativas: reglas por palabras clave, léxico de urgencia o modelo preentrenado ligero.
- Recomendador de asignatario:
  - Entrada: texto del ticket y, opcionalmente, etiquetas.
  - Salida: sugerencia de usuario o rol más adecuado.
  - Alternativas: mapeo de keywords a roles/equipos o uso de embeddings preexistentes.
- En ambos casos:
  - Debe existir un mecanismo de activación: al crear el ticket, al actualizar texto o mediante un botón explícito.
  - Registrar la decisión y, si es posible, una breve explicación (por ejemplo: palabra clave detectada o probabilidad estimada).

Criterios de calidad

- Claridad: la salida debe ser comprensible por el usuario (prioridad o recomendación explícita).
- Consistencia: mismo input produce misma salida; idempotencia en ejecuciones repetidas.
- Latencia: respuesta rápida que no afecte la usabilidad de formulario.
- Robustez: manejo de textos vacíos o muy cortos con un valor por defecto o un mensaje claro.
- Explicabilidad básica: breve justificación visible para auditoría y demo.
- Registro: guardar timestamp y fuente del resultado (reglas, modelo X).

Puntos de integración con Odoo

- Al crear ticket: calcular prioridad o sugerencia y almacenarla en el registro.
- Al editar descripción: opción de recalcular bajo demanda o automáticamente con control del usuario.
- Botón en formulario: ejecutar clasificación/recomendación y actualizar campos.
- Campos relacionados:
  - prioridad: persistir resultado del clasificador de prioridad.
  - asignatario_sugerido: campo opcional para recomendación.
  - explicacion_ia: texto corto que indique por qué se decidió.
  - origen_ia: identificador de la técnica (reglas, nombre de modelo).
- Auditoría:
  - Log conceptual del resultado y cambios de estado/priority.
  - Evitar sobrescritura silenciosa; notificar cambios al usuario.

Datos y características (features)

- Fuentes: título, descripción, etiquetas.
- Preprocesamiento conceptual: normalización básica, manejo de mayúsculas/minúsculas y eliminación de ruido.
- Idioma: considerar español; si el texto está en otro idioma, definir comportamiento por defecto.
- Mapeos de keywords: diccionario mínimo para urgencia, impacto o áreas (soporte, finanzas, TI).
- Dataset mínimo: ver [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset) para ejemplos conceptuales.

Comportamiento y experiencia de usuario

- Transparencia: mostrar la prioridad calculada o la recomendación con una breve explicación.
- Control: permitir aceptar o rechazar la sugerencia.
- Seguridad: evitar exposición de información sensible en mensajes.
- Estados: no cambiar estado automáticamente salvo que esté documentado y sea explícito para el usuario.

Métricas sugeridas

- Cobertura: porcentaje de tickets con decisión automática.
- Exactitud percibida: verificación manual durante la demo con ejemplos.
- Tiempo de respuesta: estimación de latencia visible en flujo.
- Tasa de aceptación: cuántas sugerencias son aceptadas por los usuarios.

Riesgos y mitigaciones

- Datos insuficientes: fallback a reglas simples y prioridad media por defecto.
- Sesgos en keywords: revisión rápida del diccionario y ejemplos en dataset.
- Sobreclasificación: permitir corrección manual sin fricción.
- Dependencia externa: si se usa modelo preentrenado, definir un modo degradado.

Criterios de aceptación

- [ ] Componente de IA implementado como clasificador de prioridad o recomendador de asignatario.
- [ ] Integración visible en Odoo con activación clara (creación, edición o botón).
- [ ] Resultado persistido en campos correspondientes y visible en vistas.
- [ ] Explicación breve registrada y mostrable en demo.
- [ ] Uso del dataset mínimo para pruebas y verificación.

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