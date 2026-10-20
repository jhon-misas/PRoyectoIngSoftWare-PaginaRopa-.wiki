# Gestión de configuración (SCM)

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
- `chore:` para tareas de mantenimiento. Ejemplo: `chore: actualizar dependencias`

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