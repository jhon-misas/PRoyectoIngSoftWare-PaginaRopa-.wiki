## Herramientas

El equipo utiliza **Git** para controlar las versiones del código y **GitHub** para alojar el repositorio y coordinar los cambios mediante ramas y Pull Requests.

## Estructura del repositorio

- `backend/`: servidor y lógica de la aplicación. Contiene el middleware de autenticación, las rutas para autenticación, carrito, pedidos y productos, los archivos SQL de la base de datos, `db.js`, `server.js` y su `README.md`.
- `frontend/`: interfaz de la tienda. Contiene los estilos CSS, imágenes y recursos gráficos, archivos JavaScript y páginas HTML para inicio, catálogo, producto, carrito, inicio de sesión, registro y pago. También incluye su `README.md`.
- `package.json` y `package-lock.json`: dependencias y configuración de scripts de Node.js.
- `.gitignore`: archivos y carpetas que Git debe ignorar.
- `.env.example`: guía con los nombres de las variables de entorno requeridas.
- `README.md`: documentación general del proyecto.

## Estrategia de ramas

Se trabaja con una rama estable, una rama de integración y ramas de funcionalidad:

```text
main → develop → feature/nombre
```

- `main`: contiene la versión estable que se entrega. Recibe cambios mediante Pull Requests desde `develop`.
- `develop`: rama donde se integran los cambios de las tareas antes de preparar la entrega.
- `feature/nombre`: rama de trabajo para desarrollar una funcionalidad o tarea.

## Nombres de ramas

Las ramas de funcionalidad usan el prefijo `feature/` y un nombre breve que describa la tarea. Por ejemplo: `feature/login`, `feature/catalogo` y `feature/carrito`.

## Convención de commits

Los mensajes de commit usan estos prefijos:

- `feat:` para una funcionalidad nueva. Ejemplo: `feat: agregar catálogo de productos`
- `fix:` para corregir un error. Ejemplo: `fix: corregir cálculo del total del carrito`
- `docs:` para cambios en la documentación. Ejemplo: `docs: actualizar instrucciones de instalación`

## Proceso de Pull Request

1. La persona asignada trabaja en una rama `feature/` para desarrollar su tarea.
2. Al terminar, crea un Pull Request para integrar el cambio en `develop`.
3. Cualquier integrante puede crear Pull Requests. Jhon Misas revisa y aprueba los Pull Requests antes de que se unan.
4. Cuando los cambios de `develop` están listos para la entrega, se crea un Pull Request de `develop` hacia `main`.
5. En la descripción del Pull Request se enlaza el issue relacionado con `Closes #número`. Por ejemplo: `Closes #12`.
6. El Pull Request se une después de la revisión y aprobación de Jhon Misas.

## Protección de ramas

La rama `main` recibe cambios mediante Pull Requests desde `develop`; no se incorporan cambios directamente en ella. Jhon Misas revisa y aprueba los Pull Requests antes de unirlos.

## Gestión de cambios

Las tareas se registran como Issues en GitHub y se asignan a una persona. El equipo las organiza en GitHub Projects dentro de un Sprint. Cada Pull Request debe relacionarse con el Issue correspondiente mediante `Closes #número`.

## Secretos y configuración

Las claves y credenciales se guardan como variables de entorno. El archivo `.env` contiene los valores locales y no debe subirse a GitHub. El archivo `.env.example` documenta los nombres de las variables necesarias sin incluir sus valores secretos. Para el despliegue, las variables se configuran en Render.

## Versiones

Al terminar el Segundo Avance, se crea y publica la etiqueta de versión antes de la hora límite interna:

```bash
git tag -a v0.5-avance2 -m "Segundo avance"
git push origin v0.5-avance2
```

## Responsables

| Persona | Integrante | Responsabilidad |
|---|---|---|
| Persona 1 | Jhon Misas | Revisar y aprobar los Pull Requests |
| Persona 2 | David Mahecha | Crear Pull Requests |
| Persona 3 | Catalina Troncoso | Crear Pull Requests |

## Cambios de la versión final

### Estructura del repositorio 

- `client/`: interfaz de la tienda en **React + Vite**. Contiene `src/paginas` (una página por pantalla), `src/componentes` (encabezado, tarjeta de producto, ruta protegida), `src/api.js` (comunicación con la API), `src/sesion.jsx` (sesión del usuario) y `public/images`.
- `backend/`: API en Express. Se agregaron `middleware/soloAdmin.js`, `routes/admin.js`, `cloudinary.js` y los scripts `sql/crear-bd.js` y `sql/crear-admin.js`.
- `tests/api.test.js`: pruebas automáticas de la API (`npm test`).
- La carpeta `frontend/` (HTML, CSS y JavaScript simples) se retiró al terminar la migración. Sigue disponible en el historial de Git, en los commits del segundo avance.

### Gestión del cambio: migración a frameworks

| Paso | Qué se hizo |
| --- | --- |
| Solicitud | El profesor pidió usar frameworks y un panel para que el administrador gestione productos sin tocar código |
| Análisis | Se decidió migrar solo el frontend a React y conservar Express, la base de datos y el contrato de la API |
| Registro | Milestone "Migración a frameworks y panel de administrador" con sus issues en el tablero |
| Implementación | Una rama `feature/*` por tarea, Pull Request hacia `develop` y revisión cruzada |
| Verificación | Pruebas manuales y automáticas (página [[Pruebas]]) |
| Liberación | Pull Request final de `develop` a `main`; Render despliega `main` |

### Líneas base (versiones)

| Versión | Contenido | Dónde |
| --- | --- | --- |
| v1.0 | Segundo avance: tienda en HTML, CSS y JS con Express y PostgreSQL | Merge del PR #36 a `main` |
| v2.0 | Entrega final: React, panel de administrador, Cloudinary, pruebas y documentación | Pull Request final a `main` y release `v2.0` |
