## Arquitectura del software

La tienda es una **aplicación web de una sola página (SPA)** con un **backend REST**, desplegada como **un solo servicio en Render**. Usa cuatro servicios externos en la nube: **Neon** (PostgreSQL) para los datos, **Cloudinary** para las fotos, **Google Identity Services** para iniciar sesión con Google y **Mercado Pago** como pasarela de pagos (credenciales de prueba).

<img width="3022" height="2470" alt="arquitectura" src="https://github.com/user-attachments/assets/3012b129-a292-4316-b2bb-60362924d4fe" />


<details>
<summary>Mismo diagrama en Mermaid (código fuente)</summary>

```mermaid
flowchart TB
    C["Cliente<br/>navegador en PC o celular"]
    A["Administrador<br/>navegador"]

    subgraph RENDER["Render · Web Service Node.js"]
        direction TB
        SPA["<b>Frontend · React + Vite + React Router</b><br/>Inicio · Catálogo · Detalle · Registro · Login (correo o Google) · Carrito · Pago · Resultado del pago<br/>Panel de administrador: lista, crear y editar productos<br/><i>se sirve compilado desde client/dist</i>"]
        API["<b>Backend · Node.js + Express · API REST /api</b><br/>/auth · /productos · /carrito · /pedidos · /admin<br/>Seguridad: bcryptjs (contraseñas) · JWT (sesión) · soloAdmin (rol)"]
        SPA -- "fetch JSON con token Bearer<br/>FormData para fotos" --> API
    end

    DB[("<b>PostgreSQL en Neon</b><br/>usuarios · administradores · categorías<br/>productos · tallas · colores<br/>carritos · pedidos · pagos · envíos")]
    CLD["<b>Cloudinary</b><br/>almacenamiento de imágenes"]
    GH["<b>GitHub</b><br/>código + wiki"]
    GOO["<b>Google Identity Services</b><br/>inicio de sesión con Google"]
    WOM["<b>Mercado Pago</b> (pruebas)<br/>pasarela de pagos · Checkout Pro"]

    C -- "HTTPS" --> SPA
    A -- "HTTPS" --> SPA
    API -- "consultas SQL (pg)" --> DB
    API -- "sube fotos (multer + SDK)" --> CLD
    C -. "descarga fotos por URL pública" .-> CLD
    C -- "elige su cuenta de Google" --> GOO
    API -- "verifica el token de Google" --> GOO
    C -- "paga en Checkout Pro" --> WOM
    API -- "crea la preferencia y consulta el pago" --> WOM
    GH -- "despliegue automático<br/>npm install && npm run build" --> RENDER
```
</details>

### Componentes

| Capa | Tecnología | Responsabilidad | Archivos principales |
| --- | --- | --- | --- |
| Presentación | React 19 + React Router | Páginas de la tienda y del panel; guarda la sesión del usuario | `client/src/paginas/*`, `client/src/componentes/*`, `client/src/sesion.jsx` |
| Comunicación | `fetch` + JSON | Una sola función, `llamarApi`, agrega el token y convierte los errores en mensajes | `client/src/api.js` |
| API | Express 5 | Rutas REST, validaciones, reglas de negocio (envío fijo de $15.000, stock, tallas) | `backend/routes/*` |
| Seguridad | bcryptjs, JWT | Contraseñas cifradas; token de 2 horas; `verificarToken` y `soloAdmin` protegen rutas | `backend/middleware/*` |
| Datos | PostgreSQL (Neon) + `pg` | 15 tablas; el pago usa una transacción (`BEGIN`/`COMMIT`/`ROLLBACK`) | `backend/db.js`, `backend/sql/*` |
| Archivos | Cloudinary + multer | Recibe la foto en memoria (máx. 5 MB), la sube y guarda solo la URL | `backend/cloudinary.js`, `backend/routes/admin.js` |
| Inicio con Google | Google Identity Services + `google-auth-library` | El navegador recibe una credencial firmada por Google; la API la verifica (firma, vencimiento, Client ID) y entrega el mismo JWT del login normal | `client/src/componentes/BotonGoogle.jsx`, `backend/routes/auth.js` |
| Pagos | Mercado Pago Checkout Pro | La API crea la preferencia con el Access Token, la persona paga en Mercado Pago y al volver la API consulta el estado real del pago | `backend/routes/pedidos.js`, `client/src/paginas/Pago.jsx`, `client/src/paginas/PagoResultado.jsx` |
| Despliegue | Render | Construye React y enciende Express; una sola dirección pública | `package.json` (scripts `build` y `start`) |

### Rutas de la API

| Método y ruta | Sesión | Qué hace |
| --- | --- | --- |
| `GET /api/salud`, `GET /api/salud/bd` | No | Comprueban la API y la conexión a la base de datos |
| `POST /api/auth/registro` | No | Crea un cliente (correo único, contraseña de 8+ caracteres) |
| `POST /api/auth/login` | No | Devuelve el token y `esAdmin` |
| `GET /api/auth/google/config` | No | Entrega el Client ID público de Google (503 si no está configurado) |
| `POST /api/auth/google` | No | Verifica la credencial de Google; crea la cuenta si no existe y devuelve el token |
| `GET /api/productos`, `GET /api/productos/:id` | No | Catálogo (filtro `?categoria=`) y detalle |
| `GET /api/carrito`, `POST/PUT/DELETE /api/carrito/items` | Cliente | Ver y modificar el carrito |
| `POST /api/pedidos` | Cliente | Crea pedido, pago y envío. Con `mercadopago` queda `pendiente_pago` y devuelve el enlace a Checkout Pro; con `contraentrega` queda confirmado |
| `GET /api/pedidos/mercadopago/confirmar?pago=` | Cliente | Consulta el pago en Mercado Pago, comprueba referencia y monto, y marca el pedido como `confirmado` o `pago_rechazado` |
| `GET/POST/PUT/DELETE /api/admin/productos` | Administrador | Gestión del catálogo |
| `POST /api/admin/imagenes` | Administrador | Sube una foto a Cloudinary |

### Flujo de una compra

```mermaid
sequenceDiagram
    actor Cliente
    participant React as Frontend (React)
    participant API as API (Express)
    participant BD as PostgreSQL (Neon)
    participant MP as Mercado Pago
    Cliente->>React: Inicia sesión
    React->>API: POST /api/auth/login
    API->>BD: buscar usuario y comparar contraseña (bcrypt)
    API-->>React: token JWT + usuario
    Cliente->>React: Agrega un producto con talla
    React->>API: POST /api/carrito/items (Bearer token)
    API->>BD: validar talla y guardar ítem
    API-->>React: carrito con subtotal, envío y total
    Cliente->>React: Paga (pago en línea)
    React->>API: POST /api/pedidos (Bearer token, metodoPago mercadopago)
    API->>BD: BEGIN · pedido pendiente_pago · ítems · pago con referencia · envío · COMMIT
    API->>MP: POST /checkout/preferences (Access Token)
    MP-->>API: init_point
    API-->>React: enlace a Checkout Pro
    React->>MP: redirige a Mercado Pago
    Cliente->>MP: paga con tarjeta, PSE o Efecty
    MP-->>React: vuelve a /pago/resultado?payment_id=...
    React->>API: GET /api/pedidos/mercadopago/confirmar?pago=...
    API->>MP: GET /v1/payments/:id
    MP-->>API: estado, referencia y monto
    API->>BD: pedido confirmado (o pago_rechazado) · vaciar carrito si se aprobó
    API-->>React: resultado del pago
```

### Flujo del administrador al crear un producto

```mermaid
sequenceDiagram
    actor Admin as Administrador
    participant React as Panel (React)
    participant API as API (Express)
    participant CLD as Cloudinary
    participant BD as PostgreSQL (Neon)
    Admin->>React: Elige una foto
    React->>API: POST /api/admin/imagenes (FormData)
    API->>API: verificarToken + soloAdmin
    API->>CLD: subir imagen
    CLD-->>API: URL pública
    API-->>React: { url }
    Admin->>React: Llena el formulario y guarda
    React->>API: POST /api/admin/productos
    API->>BD: BEGIN · producto · tallas · colores · COMMIT
    API-->>React: 201 Producto creado
```

### Decisiones de arquitectura

| Decisión | Motivo |
| --- | --- |
| Migrar el frontend a React | Pedido del profesor: usar frameworks y que el administrador gestione productos sin modificar código |
| Mantener Express en el backend | Ya es un framework; las rutas del segundo avance se conservaron sin cambios |
| Un solo servicio en Render | Una sola dirección, sin problemas de CORS y un solo despliegue |
| Fotos en Cloudinary | Render borra los archivos subidos en cada despliegue; Cloudinary los guarda de forma permanente |
| Login con Google verificado en el servidor | El correo que manda el navegador no es confiable; solo se acepta una credencial firmada por Google para nuestro Client ID |
| Mercado Pago con Checkout Pro | Los datos de tarjeta se escriben en la página de Mercado Pago, nunca en la tienda; el Access Token solo existe en el servidor. Se usan credenciales de prueba: no se cobra dinero real |
| Rol de administrador revisado en la base de datos | Si se le quita el permiso a alguien, deja de funcionar de inmediato, sin esperar a que venza el token |