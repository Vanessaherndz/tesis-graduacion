| 0:00 – 0:03 | Título del acto 1 | Primero, el sistema desde el punto de vista de Recursos Humanos. |

| 0:03 – 0:22 | Inicio de sesión y menú | El personal de Recursos Humanos inicia sesión con su cuenta. Desde el menú, cada colaborador ve sus evaluaciones, capacitaciones, plazas disponibles, su onboarding y su ficha. |

| 0:22 – 0:48 | Programas de evaluación y editor | Recursos Humanos administra las inducciones, los cursos y las pruebas de postulación. En el editor se arman las secciones, el material de apoyo y los exámenes, con nota mínima y número de intentos. |

| 0:48 – 1:02 | Centro de recursos y capacitaciones externas | El centro de recursos guarda los archivos para reutilizarlos en varios programas. Aquí también se registran las capacitaciones externas con su constancia. |

| 1:02 – 1:35 | Asignación y revisión de evaluaciones | Las evaluaciones se asignan por empleado, por grupo o a postulantes, con fecha límite. Así cada inducción deja evidencia. Luego, Recursos Humanos revisa los intentos, las notas y las respuestas. |

| 1:35 – 2:07 | Profesores y solicitudes de capacitación | Recursos Humanos nombra profesores con permisos temporales. Las solicitudes de capacitación llegan con su justificación y se aprueban o rechazan desde aquí. |

| 2:07 – 2:43 | Compromisos, control y calendario | Cuando la empresa paga una capacitación, se genera el acuerdo de compromiso. En el control de capacitaciones, cada área registra su detección de necesidades (DNC) y el calendario muestra lo programado. |

| 2:43 – 2:56 | Reportería de capacitación | La reportería resume el cumplimiento, los costos y la eficacia de las capacitaciones, sin armar matrices a mano. |

| 2:56 – 3:31 | Portal público | Recursos Humanos publica vacantes de empleo, prácticas y pasantías. En el portal público, cualquier persona se postula en línea y recibe un código para dar seguimiento. |

| 3:31 – 4:23 | Proceso del candidato | Las postulaciones llegan al módulo de reclutamiento. Recursos Humanos avanza al candidato por cada etapa, hasta la contratación. El postulante consulta su estado con su código y ve en el portal los documentos que le piden. |

| 4:23 – 4:59 | Entrevistas y solicitudes de empleo | Recursos Humanos llena la ficha de evaluación de cada entrevista con puntaje y recomendación. También se reciben las solicitudes de empleo completas. |

| 4:59 – 5:44 | Pasantías y prácticas | Recursos Humanos revisa los documentos del estudiante. El estudiante ve en el portal qué le falta, y cada documento se aprueba o se devuelve. |

| 5:44 – 6:29 | Banco de CV y reportería de reclutamiento | El banco de CV busca perfiles por carrera, experiencia y ubicación. La reportería de reclutamiento reúne plazas, expedientes e indicadores. |

| 6:29 – 7:03 | Certificaciones | Certificaciones, el módulo que desarrollé desde cero: plan por área, aprobación de solicitudes y evaluación de eficacia a los 30, 60 y 90 días. |



\## Acto 2 · Por dentro



| Tiempo | Lo que se ve | Lo que se dice |

|---|---|---|

| 7:03 – 7:06 | Título del acto 2 | Ahora, cómo está construido el sistema por dentro. |

| 7:06 – 7:16 | GitHub Actions: ejecuciones del pipeline, ramas y commits | Código y entrega continua: el código está en GitHub, con una rama por módulo. Cada push dispara el pipeline en GitHub Actions, que ya suma más de 500 ejecuciones. |

| 7:16 – 7:20 | Terminal con la bitácora del servidor NestJS | Operación: el servidor registra en su bitácora cada inicio de sesión, cada sesión creada y cada petición a la API, con su tiempo de respuesta. |

| 7:20 – 7:25 | Intento de inicio de sesión rechazado (401) | Seguridad: un intento con credenciales inválidas es rechazado con un error 401 y queda registrado. |

| 7:25 – 7:34 | Petición a la API rechazada por validación (400) | Integración y API: la API valida cada petición; una DNC enviada sin necesidades se rechaza con un error 400 y queda en la bitácora de errores. |



