# Revisión del CV para Thoughtworks

Se prepararon `my_cv_es.tex` y `my_cv_en.tex` con el mismo contenido. La versión inglesa usa frases sencillas y conserva los términos técnicos. El archivo original `my_cv.tex` se mantiene intacto.

## Qué actualizar y por qué

| Parte | Cambio aplicado |
| --- | --- |
| Perfil | Sustituir «múltiples lenguajes y frameworks» y «aplicaciones funcionales y escalables» por experiencia concreta en desarrollo web y automatización. |
| Experiencia | Añadir Pinprexat, junio–octubre de 2026: recopilación de información de compras públicas, asistente documental y mejoras al sistema de un laboratorio. Mantener la descripción sin nombres de sistemas o clientes privados. |
| Software Evolutivo | Incluir las tecnologías del portafolio y resumir desarrollo, mantenimiento, integración y despliegue. Quitar «reforzando habilidades» y afirmaciones vagas sobre buenas prácticas. Usar solo 2026 por la discrepancia del mes inicial. |
| Proyectos | Priorizar ParrasHub por React y backend, y Sureño por Next.js y un flujo comercial concreto. Usar las descripciones y repositorios actuales del portafolio. Omitir fechas de versiones no confirmadas. |
| Cursos | Seleccionar React/TypeScript, Python y C#; enlazar las credenciales registradas. Reducir cursos de ciberseguridad e IA, menos relacionados con esta oferta. Un curso de Udemy sobre CompTIA no acredita la certificación oficial CompTIA. |
| Habilidades | Dar visibilidad a Java, Spring Boot y React, preferidos en la oferta, sin atribuir tareas o dominio no documentados. Integrar las habilidades en el cuerpo del CV y eliminar el salto de página forzado. |
| Presentación | Añadir GitHub y LinkedIn; retirar la foto para aprovechar el espacio. El diseño apunta a una página por idioma, pendiente de comprobar al compilar. |

«Asegurando integridad y disponibilidad» en ParrasHub promete un resultado que el CV original no demuestra. Las nuevas versiones describen funciones observables. Se eliminaron también listas genéricas de cualidades personales; la experiencia muestra mejor qué trabajo se realizó.

## Datos pendientes antes de enviar

- Confirmar el inicio de Software Evolutivo: el CV dice marzo y el portafolio abril de 2026. Por ahora figura únicamente el año.
- Precisar una tarea concreta de esa pasantía, especialmente si involucró Java, Spring Boot o React. La lista de tecnologías no demuestra una contribución particular.
- Confirmar si hubo pruebas automatizadas, TDD, SOLID, programación en pareja o entrega continua y en qué trabajo. La oferta los menciona; las fuentes revisadas no documentan su uso personal, por lo que no se añadieron.
- Confirmar el estado actual de los estudios y la disponibilidad para el inicio fijo del 11 de enero indicado en la oferta. El PDF no especifica el año de esa fecha en el texto extraído. No se inventó una fecha de graduación ni disponibilidad.
- Se conserva «Inglés: intermedio» del CV original. El nivel de redacción solicitado A2–B1 no equivale a una evaluación del idioma.
- Los enlaces se cotejaron con los datos locales; no se verificaron sus destinos en línea. Docker y AWS tienen enlaces a páginas de cursos, no a credenciales individuales; no se seleccionaron como certificados.

## Fuentes y validación

- `Associate (Graduate) Developer_Thoughtworks.pdf`, páginas 1–2: experiencia profesional menor a un año; preferencia por Java, Spring Boot y React; trabajo colaborativo, TDD, diseño orientado a objetos y entrega continua.
- `my_cv.tex`: contacto, educación y contenido original; referencia para conservar los datos personales y detectar redacción vaga.
- `src/i18n/es.ts`, `src/data/constants/experience.data.ts`: fechas, funciones y tecnologías de las pasantías.
- `src/i18n/es.ts`, `src/data/constants/projects.data.ts`: funciones y repositorios actuales de los proyectos.
- `src/data/constants/courses.data.ts`, `src/data/constants/contact-info.data.ts`: enlaces y fechas de cursos, GitHub y LinkedIn.
- `odd/tasks/pinprexat-experience-courses.md`: alcance aprobado de Pinprexat y confidencialidad. `odd/tasks/certifications-expogo-copy.md`: retiro previo del curso de concientización corporativa.

Se revisaron la correspondencia entre idiomas, los datos y la estructura básica de LaTeX. No hay compilador TeX disponible: quedan pendientes generar los PDF y comprobar visualmente paginación, cortes de texto y enlaces. Los archivos requieren XeLaTeX o LuaLaTeX y la fuente EB Garamond. El sitio web no se modificó.
