## Método de valoración

Cada riesgo se valora según su probabilidad y el impacto que tendría en el proyecto. La exposición se calcula multiplicando ambos valores. Los riesgos con mayor exposición se atienden primero.

- **Probabilidad:** posibilidad de que ocurra: Baja (1), Media (2) o Alta (3).
- **Impacto:** cuánto afectaría al proyecto: Bajo (1), Medio (2) o Alto (3).
- **Exposición:** probabilidad × impacto.
- **Estrategia:** evitar, mitigar, transferir o aceptar el riesgo.
- **Plan de respuesta:** acciones que realizará el equipo si el riesgo ocurre.

## Registro de riesgos

| N.º | Riesgo | Probabilidad | Impacto | Exposición | Estrategia y plan de respuesta | Estado |
|---|---|---|---|---:|---|---|
| 1 | El equipo tiene dudas al comenzar y no sabe por dónde iniciar. | Media (2) | Alto (3) | 6 | **Mitigar:** revisar los requisitos, dividir el trabajo en tareas pequeñas y aclarar quién se encarga de cada una. | Ocurrió. Al principio hubo confusión sobre cómo comenzar; luego el equipo aclaró el rumbo y logró avanzar. |
| 2 | Se presentan conflictos al integrar el código. | Media (2) | Medio (2) | 4 | **Mitigar:** trabajar en ramas por tarea, mantener los cambios acotados y revisar los Pull Requests antes de unirlos. | Ocurrió en pequeña escala. Los conflictos fueron menores y se resolvieron rápidamente. |
| 3 | Se intenta subir directamente una funcionalidad a `main`. | Media (2) | Medio (2) | 4 | **Mitigar:** explicar el flujo de ramas al equipo y recordar que los cambios llegan a `main` mediante Pull Requests desde `develop`. | Ocurrió. Algunos intentos de subir cambios directamente a `main` fueron bloqueados por la regla configurada. |
| 4 | Una persona tiene confusiones que frenan su tarea. | Media (2) | Medio (2) | 4 | **Mitigar:** conversar sobre la duda, aclarar los pasos y apoyar a la persona para que pueda continuar. | Ocurrió. El equipo resolvió rápidamente las dudas de una compañera y pudo avanzar. |
| 5 | Las imágenes no cargan en el sitio desplegado en Render. | Alta (3) | Medio (2) | 6 | **Mitigar:** revisar las rutas de las imágenes, comprobar que los archivos estén incluidos en el repositorio y probarlas desde el despliegue público. | Ocurrió. Las imágenes no cargan en Render; está pendiente corregir y verificar el problema. |
| 6 | El equipo depende de que estén listas las bases de la API y la base de datos para que los demás puedan trabajar. | Alta (3) | Alto (3) | 9 | **Mitigar:** definir pronto las rutas y estructuras de datos necesarias, compartirlas con el equipo y permitir el uso de datos de prueba mientras se completa la integración. | Ocurrió como dependencia de trabajo. Las bases de la API y la base de datos eran necesarias para que los demás pudieran avanzar. |
| 7 | No se termina la integración de la pasarela de pago. | Alta (3) | Alto (3) | 9 | **Mitigar:** priorizar la integración, definir qué parte debe quedar lista para la entrega y probar el flujo de pago antes del despliegue final. | Pendiente: falta integrar la pasarela de pago. |
| 8 | No se termina la autenticación de usuarios con Google. | Alta (3) | Alto (3) | 9 | **Mitigar:** definir el alcance de la autenticación, configurar las credenciales necesarias y probar el inicio de sesión antes de darlo por terminado. | Pendiente: falta integrar la autenticación con Google. |
| 9 | El sitio no queda protegido con HTTPS en el despliegue. | Media (2) | Alto (3) | 6 | **Mitigar:** revisar la configuración del dominio y del despliegue en Render y comprobar que el sitio use HTTPS antes de la entrega. | Pendiente de verificar. |
| 10 | Las opciones de administración de productos quedan incompletas. | Alta (3) | Medio (2) | 6 | **Mitigar:** priorizar las funciones administrativas y comprobar que permitan agregar, consultar, actualizar y eliminar productos. | Pendiente: faltan opciones del administrador para agregar, consultar, actualizar y eliminar productos. |

## Revisión al final del Sprint

Al finalizar el Sprint, el equipo actualizará los estados pendientes e indicará qué acciones tomó. También agregará cualquier riesgo nuevo que haya aparecido durante el trabajo.