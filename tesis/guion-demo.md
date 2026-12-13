# Guion del video demo

**Sistema de Inducción y Capacitación RRHH**
Duración: 6:59 · Sin audio, con subtítulos

## Acto 1 · Así lo usa tu cliente

| Tiempo | Se ve | Digo |
|---|---|---|
| 0:00 – 0:20 | Título del acto 1, inicio de sesión y menú | Primero, el sistema desde el punto de vista de Recursos Humanos. El personal inicia sesión con su cuenta y, desde el menú, cada colaborador ve sus evaluaciones, capacitaciones, plazas, su onboarding y su ficha. |
| 0:20 – 0:44 | Programas de evaluación y editor | Recursos Humanos administra las inducciones, los cursos y las pruebas de postulación. En el editor se arman las secciones, el material de apoyo y los exámenes, con nota mínima y número de intentos. |
| 0:44 – 0:57 | Centro de recursos y capacitaciones externas | El centro de recursos guarda los archivos para reutilizarlos en varios programas, y aquí también se registran las capacitaciones externas con su constancia. |
| 0:57 – 1:28 | Asignación y revisión de evaluaciones | Las evaluaciones se asignan por empleado, por grupo o a postulantes, con fecha límite. Así cada inducción deja evidencia, y Recursos Humanos revisa los intentos, las notas y las respuestas. |
| 1:28 – 1:58 | Profesores y solicitudes de capacitación | Recursos Humanos nombra profesores con permisos temporales sobre los programas. Las solicitudes de capacitación llegan con su justificación y se aprueban o rechazan desde aquí. |
| 1:58 – 2:31 | Compromisos, control y calendario | Cuando la empresa paga una capacitación, se genera el acuerdo de compromiso. En el control de capacitaciones, cada área registra su detección de necesidades (DNC) y el calendario muestra lo programado. |
| 2:31 – 2:43 | Reportería de capacitación | La reportería resume el cumplimiento, los costos y la eficacia de las capacitaciones, sin que Recursos Humanos tenga que armar matrices a mano. |
| 2:43 – 3:16 | Portal público | Recursos Humanos publica vacantes de empleo, prácticas y pasantías. En el portal público, cualquier persona se postula en línea y recibe un código para dar seguimiento a su solicitud. |
| 3:16 – 4:04 | Proceso del candidato | Las postulaciones llegan al módulo de reclutamiento. Recursos Humanos avanza al candidato por cada etapa hasta la contratación, y el postulante consulta su estado y sus documentos en el portal. |
| 4:04 – 4:38 | Entrevistas y solicitudes de empleo | Recursos Humanos llena la ficha de evaluación de cada entrevista con puntaje y recomendación, y también recibe las solicitudes de empleo completas de los candidatos. |
| 4:38 – 5:20 | Pasantías y prácticas | Recursos Humanos revisa los documentos de cada estudiante. El estudiante ve en el portal qué documentos le faltan, y cada uno se aprueba o se devuelve. |
| 5:20 – 6:01 | Banco de CV y reportería de reclutamiento | El banco de CV busca perfiles por carrera, experiencia y ubicación, y la reportería de reclutamiento reúne plazas, expedientes e indicadores para tomar decisiones. |
| 6:01 – 6:33 | Certificaciones | Certificaciones es el módulo que desarrollé desde cero: plan por área, aprobación de solicitudes y evaluación de eficacia a los 30, 60 y 90 días. |

## Acto 2 · Por dentro

| Tiempo | Se ve | Digo |
|---|---|---|
| 6:33 – 6:44 | Título del acto 2 y GitHub Actions con ramas y commits | Ahora, cómo está construido por dentro. El código está en GitHub, con una rama por módulo, y cada push dispara el pipeline en GitHub Actions, con más de 500 ejecuciones. |
| 6:44 – 6:47 | Terminal con la bitácora del servidor NestJS | El servidor registra en su bitácora cada inicio de sesión, cada sesión creada y cada petición a la API, con su tiempo de respuesta. |
| 6:47 – 6:51 | Intento de inicio de sesión rechazado (401) | En seguridad, un intento de inicio de sesión con credenciales inválidas es rechazado con un error 401 y queda registrado en la bitácora. |
| 6:51 – 6:59 | Petición a la API rechazada por validación (400) | La API valida cada petición: una DNC enviada sin necesidades se rechaza con un error 400 y el error queda guardado en la bitácora. |
