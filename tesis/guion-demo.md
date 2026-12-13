# Guion del video demo

**Sistema de Inducción y Capacitación RRHH**
Duración: 6:59 · Sin audio, con subtítulos

## Acto 1 · Así lo usa tu cliente

| Tiempo | Se ve | Digo |
|---|---|---|
| 0:00 – 0:16 | Título del acto 1, inicio de sesión y menú | Primero, el sistema desde el punto de vista de Recursos Humanos. El personal inicia sesión con su cuenta y, desde el menú, cada colaborador ve sus evaluaciones, capacitaciones, plazas y su ficha. |
| 0:16 – 0:35 | Programas de evaluación y editor | Recursos Humanos administra las inducciones, los cursos y las pruebas de postulación. En el editor se arman las secciones, el material de apoyo y los exámenes, con nota mínima y número de intentos. |
| 0:35 – 0:45 | Centro de recursos y capacitaciones externas | El centro de recursos guarda los archivos para reutilizarlos en varios programas, y aquí se registran las capacitaciones externas. |
| 0:45 – 1:10 | Asignación y revisión de evaluaciones | Las evaluaciones se asignan por empleado, por grupo o a postulantes, con fecha límite. Así cada inducción deja evidencia, y Recursos Humanos revisa los intentos, las notas y las respuestas. |
| 1:10 – 1:33 | Profesores y solicitudes de capacitación | Recursos Humanos nombra profesores con permisos temporales sobre los programas. Las solicitudes de capacitación llegan con su justificación y se aprueban o rechazan desde aquí. |
| 1:33 – 2:00 | Compromisos, control y calendario | Cuando la empresa paga una capacitación, se genera el acuerdo de compromiso. En el control de capacitaciones, cada área registra su detección de necesidades (DNC) y el calendario muestra lo programado. |
| 2:00 – 2:09 | Reportería de capacitación | La reportería resume el cumplimiento, los costos y la eficacia de las capacitaciones, sin armar matrices a mano. |
| 2:09 – 2:35 | Portal público | Recursos Humanos publica vacantes de empleo, prácticas y pasantías. En el portal público, cualquier persona se postula en línea y recibe un código para dar seguimiento a su solicitud. |
| 2:35 – 3:13 | Proceso del candidato | Las postulaciones llegan al módulo de reclutamiento. Recursos Humanos avanza al candidato por cada etapa hasta la contratación, y el postulante consulta su estado y sus documentos en el portal. |
| 3:13 – 3:40 | Entrevistas y solicitudes de empleo | Recursos Humanos llena la ficha de evaluación de cada entrevista con puntaje y recomendación, y también recibe las solicitudes de empleo completas de los candidatos. |
| 3:40 – 4:13 | Pasantías y prácticas | Recursos Humanos revisa los documentos de cada estudiante. El estudiante ve en el portal qué documentos le faltan, y cada uno se aprueba o se devuelve. |
| 4:13 – 4:46 | Banco de CV y reportería de reclutamiento | El banco de CV busca perfiles por carrera, experiencia y ubicación, y la reportería de reclutamiento reúne plazas, expedientes e indicadores para tomar decisiones. |
| 4:46 – 5:11 | Certificaciones | Certificaciones es el módulo que desarrollé desde cero: plan por área, aprobación de solicitudes y evaluación de eficacia a los 30, 60 y 90 días. |

## Acto 2 · Por dentro

| Tiempo | Se ve | Digo |
|---|---|---|
| 5:11 – 5:29 | Título del acto 2 y diagrama de arquitectura | Ahora, cómo está construido por dentro. Esta es la arquitectura: la aplicación web, el portal público y la API en NestJS corren en contenedores Docker en el servidor de la empresa, con PostgreSQL, Nextcloud para archivos y respaldos diarios y antes de cada despliegue. |
| 5:29 – 5:37 | Ramas del repositorio en GitHub Desktop | El código está en un repositorio de GitHub con una rama por módulo, y cada rama se integra a main con merge cuando está lista. |
| 5:37 – 5:45 | Ejecuciones del pipeline en GitHub Actions | Integración y entrega continua: cada push a GitHub dispara automáticamente el pipeline en GitHub Actions, que ya suma más de 500 ejecuciones en verde. |
| 5:45 – 5:55 | Pruebas automáticas corriendo en la terminal | Las pruebas automáticas corren con Jest e incluyen los permisos por rol, el límite de intentos de inicio de sesión y las rutas seguras de archivos. |
| 5:55 – 6:04 | Resumen de las pruebas: 1,135 aprobadas | El resultado: 144 suites y 1,135 pruebas aprobadas, así que cada cambio se valida antes de llegar a producción. |
| 6:04 – 6:15 | Inicio de sesión rechazado por credenciales incorrectas | Seguridad ante fuerza bruta: las credenciales incorrectas se rechazan y, al tercer intento fallido, el sistema bloquea el acceso a esa cuenta. |
| 6:15 – 6:25 | Headers de seguridad de la API en las herramientas del navegador | Estos son los headers de seguridad de la API: X-RateLimit limita a 60 peticiones por minuto, CORS controla qué sitios pueden consultarla y todo pasa por Cloudflare. |
| 6:25 – 6:33 | Bitácora del servidor con el rechazo 401 | La bitácora del servidor registra cada inicio de sesión, cada petición a la API y cada intento rechazado con su error 401, para el monitoreo. |
| 6:33 – 6:41 | Petición a la API rechazada por validación (400) | La API valida cada petición: una DNC enviada sin necesidades se rechaza con un error 400 y queda en la bitácora de errores. |
| 6:41 – 6:51 | Portal público en su dominio, con «Aplicar con LinkedIn» | Integración y APIs: el portal público corre en su propio dominio y se conecta con LinkedIn para que el postulante traiga su nombre y correo. |
| 6:51 – 6:59 | Consulta con un código de seguimiento inválido | La API responde sin exponer datos: con un código de seguimiento inválido, el portal no muestra ninguna información del postulante. |
