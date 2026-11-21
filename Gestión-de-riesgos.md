## Método de valoración

Cada riesgo se evalúa según la posibilidad de que ocurra y el impacto que tendría en el proyecto. La exposición se obtiene cruzando ambas categorías en la matriz de riesgos. Los riesgos con exposición **Alta** o **Muy alta** deben atenderse primero.

## Registro de riesgos

| N.º | Riesgo | Probabilidad | Impacto si ocurre | Exposición | Estrategia y plan de respuesta | Estado |
|---|---|---|---|---|---|---|
| 1 | El equipo tiene dudas al comenzar y no sabe por dónde iniciar. | Posible | Moderado | Medio | **Mitigar:** revisar los requisitos, dividir el trabajo en tareas pequeñas y aclarar quién se encarga de cada una. | Ocurrió. Al principio hubo confusión sobre cómo comenzar; luego el equipo aclaró el rumbo y logró avanzar. |
| 2 | Se presentan conflictos al integrar el código. | Posible | Menor | Bajo | **Mitigar:** trabajar en ramas por tarea, mantener pequeños los Pull Requests y revisar los cambios antes de unirlos. | Ocurrió en pequeña escala. Los conflictos fueron menores y se resolvieron rápidamente. |
| 3 | Se intenta subir directamente una funcionalidad a `main`. | Posible | Moderado | Medio | **Mitigar:** recordar al equipo que los cambios llegan a `main` mediante Pull Requests desde `develop`. | Ocurrió. Algunos intentos de subir cambios directamente a `main` fueron bloqueados por la regla configurada. |
| 4 | Una persona tiene confusiones que frenan su tarea. | Posible | Menor | Medio | **Mitigar:** aclarar las dudas y apoyar a la persona para que pueda continuar. | Ocurrió. El equipo resolvió rápidamente las dudas de una compañera y pudo avanzar. |
| 5 | Las imágenes no cargan en el sitio desplegado en Render. | Muy probable | Moderado | Alto | **Mitigar:** revisar las rutas de las imágenes, comprobar que los archivos estén incluidos en el repositorio y probarlas desde el sitio desplegado. | Ocurrió. Las imágenes no cargan en Render; está pendiente corregir y verificar el problema. |
| 6 | El equipo depende de que estén listas las bases de la API y la base de datos para que los demás puedan trabajar. | Muy probable | Mayor | Muy alto | **Mitigar:** acordar pronto las rutas de la API y la estructura de datos, compartirlas con el equipo y usar datos de prueba mientras se completa la integración. | Ocurrió como dependencia de trabajo. Las bases de la API y la base de datos eran necesarias para que los demás pudieran avanzar. |
| 7 | No se termina la integración de la pasarela de pago. | Muy probable | Mayor | Muy alto | **Mitigar:** priorizar la integración, definir qué debe quedar listo para la entrega y probar el flujo de pago. | Pendiente: falta integrar la pasarela de pago. |
| 8 | No se termina la autenticación de usuarios con Google. | Muy probable | Moderado | Alto | **Mitigar:** definir el alcance de la autenticación, configurar las credenciales necesarias y probar el inicio de sesión. | Pendiente: falta integrar la autenticación con Google. |
| 9 | Las opciones de administración de productos quedan incompletas. | Muy probable | Moderado | Alto | **Mitigar:** priorizar las funciones administrativas y comprobar que permitan agregar, consultar, actualizar y eliminar productos. | Pendiente: faltan opciones del administrador para agregar, consultar, actualizar y eliminar productos. |
| R+1 | La migración a React rompe funciones que ya servían | Media | Alto | Mitigar: el frontend viejo se mantuvo hasta terminar, y se repitió la lista de pruebas del segundo avance | Ocurrió parcialmente (se perdió el diseño); se corrigió restaurando el diseño original |
| R+2 | Poca experiencia del equipo con React | Alta | Medio | Mitigar: guía paso a paso con código base y revisión cruzada de cada Pull Request | Controlado |
| R+3 | Filtración de claves (`.env`, Cloudinary, JWT) | Baja | Alto | Evitar: `.env` en `.gitignore`, claves solo en Render → Environment, nada secreto dentro de `client` | No ocurrió |
| R+4 | Se agota el plan gratis de Cloudinary o de Neon | Baja | Medio | Aceptar y vigilar: fotos reducidas a 1200 px; revisar el uso en los dashboards | No ocurrió |
| R+5 | Acceso no autorizado al panel de administrador | Baja | Alto | Evitar: cada ruta `/api/admin` revisa el rol en la base de datos (403 si no es administrador); probado con pruebas automáticas | Controlado (pruebas 7.1 y 7.2) |
| R+6 | El servicio gratis de Render está dormido durante la presentación | Alta | Bajo | Mitigar: abrir la página 5 minutos antes de presentar | Controlado |
| R+7 | Commits después de la hora de entrega (nota 0.0) | Media | Muy alto | Evitar: hora límite interna el domingo a las 18:00 para código y a las 21:00 para la wiki | Controlado |
| R+8 | Un integrante no termina sus tareas a tiempo | Media | Alto | Mitigar: plan por días con reemplazos definidos para cada tarea | Ocurrió en la migración; se reasignaron tareas |


## Revisión al final del Sprint

Al finalizar el Sprint, el equipo actualizará los estados pendientes e indicará qué acciones tomó. También agregará a la tabla cualquier riesgo nuevo que aparezca durante el trabajo.