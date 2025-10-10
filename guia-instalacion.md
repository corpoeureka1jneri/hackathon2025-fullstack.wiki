# Guía de instalación — Preparación de entorno Odoo y dataset

Resumen

Esta guía describe, a nivel conceptual, los pasos para disponer de un Odoo limpio, instalar el módulo del reto y cargar un dataset mínimo para la demo. No incluye comandos; utiliza listas y descripciones operativas.

Contenido

- Requisitos previos
- Preparación del entorno base
- Estructura y ubicación del módulo
- Instalación y activación del módulo
- Carga del dataset mínimo
- Verificación funcional rápida
- Mantenimiento y buenas prácticas
- Problemas comunes y solución conceptual
- Navegación

Requisitos previos

- Odoo limpio disponible en el equipo (versión reciente y estable).
- Base de datos PostgreSQL accesible y vacía para el evento.
- Usuario con permisos de instalación y administración en Odoo.
- Acceso a archivos del módulo (estructura descrita en [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio)).
- Dataset mínimo conceptual definido en [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset).

Preparación del entorno base

- Crear una base de datos dedicada para el hackathon desde el panel de administración de Odoo.
- Configurar idioma preferido y zona horaria para facilitar la demo.
- Habilitar modo desarrollador desde la interfaz de Odoo para acceder a menús técnicos cuando sea necesario.

Estructura y ubicación del módulo

- Asegurar que la carpeta del módulo contenga los elementos conceptuales descritos en [estructura-repositorio.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/estructura-repositorio): manifest, models, views, security, data, tests y recursos estáticos.
- Colocar la carpeta del módulo en un directorio que Odoo reconozca para cargar addons personalizados.
- Verificar que los nombres de modelo, menús y vistas sean consistentes con [modulo-odoo.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/modulo-odoo).

Instalación y activación del módulo

- Desde la interfaz de Odoo, navegar a la aplicación de Apps (Aplicaciones).
- Actualizar la lista de aplicaciones para que Odoo detecte el módulo.
- Localizar el módulo de tickets del hackathon y abrir su ficha.
- Revisar su descripción y dependencias conceptuales.
- Iniciar la instalación y esperar a que finalice sin errores.
- Confirmar que aparezcan menús y vistas relacionadas con support.ticket.

Carga del dataset mínimo

- Revisar los ejemplos y campos propuestos en [dataset.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/dataset).
- Preparar un conjunto pequeño de tickets de ejemplo que cubra:
  - Distintas prioridades (alta, media, baja).
  - Diferentes estados (nuevo, en_progreso, resuelto, cancelado).
  - Casos con palabras clave relevantes para la IA.
- Cargar los registros de forma manual desde las vistas de Odoo o mediante mecanismos de importación propios de la interfaz.
- Verificar que los registros se muestren correctamente en las vistas de lista y formulario.

Verificación funcional rápida

- Crear un ticket nuevo con título y descripción representativos.
- Activar el componente de IA según lo definido en [componente-ia.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/componente-ia) (al crear, al editar o mediante un botón).
- Confirmar que la prioridad o recomendación aparezca y se persista.
- Aplicar filtros por estado y prioridad; comprobar resultados.
- Ejecutar la acción o botón de cambio de estado; verificar el cambio.
- Si se definió API, validar conceptualmente los flujos de creación y consulta según [api.md](https://github.com/corpoeureka1jneri/hackathon2025-fullstack/wiki/api).

Mantenimiento y buenas prácticas

- Mantener un conjunto de datos de ejemplo breve y estable para la demo.
- Documentar cualquier ajuste en campos, estados o filtros en este wiki.
- Alinear nombres de estados y prioridades entre el módulo y la documentación.
- Registrar hallazgos y mejoras deseadas para la sección de creatividad extra.

Problemas comunes y solución conceptual

- El módulo no aparece en Apps:
  - Actualizar la lista de aplicaciones y verificar la ubicación del módulo.
  - Confirmar consistencia del manifest y la estructura del módulo.
- Error al instalar:
  - Revisar dependencias conceptuales y nombres de modelos/vistas.
  - Asegurar que no existan conflictos de nombres o referencias faltantes.
- La IA no produce salida:
  - Usar reglas simples como plan B.
  - Confirmar que el texto de entrada tenga palabras clave suficientes.
- Filtros no muestran resultados:
  - Validar que los campos estado y prioridad estén correctamente establecidos en los registros.
  - Revisar que las vistas incluyan columnas y dominios adecuados.
- Demora en la demo:
  - Ensayar con antelación y reducir el dataset a ejemplos críticos.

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