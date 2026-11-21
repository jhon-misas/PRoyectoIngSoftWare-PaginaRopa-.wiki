## Herramientas y tecnologías (versión final)

| Parte | Tecnología | Por qué |
|-------------|------------|---------|
| Frontend | React 19 + Vite + React Router | Componentes reutilizables, navegación sin recargar la página y un panel de administración. Fue el cambio pedido por el profesor: pasar de HTML, CSS y JavaScript simples a un framework |
| Backend | Node.js + Express 5 | Mismo lenguaje que el frontend (JavaScript en todo el proyecto), ligero y con mucha documentación |
| API | REST con JSON | Estándar simple para comunicar frontend y backend; se prueba con Thunder Client y con pruebas automáticas |
| Base de datos | PostgreSQL en Neon | Relacional, ideal para datos conectados (usuarios, productos, pedidos) y con transacciones para el pago |
| Seguridad | bcryptjs + JWT | Contraseñas cifradas y sesión con token; el rol de administrador se revisa en la base de datos |
| Imágenes | Cloudinary | El administrador sube fotos desde el panel sin copiar archivos ni hacer commits |
| Inicio de sesión | Google Identity Services + google-auth-library | Entrar con la cuenta de Google sin crear contraseña |
| Pagos | Mercado Pago Checkout Pro, credenciales de prueba | Pasarela de pagos: tarjeta, PSE y Efecty en la página de Mercado Pago |
| Despliegue | Render (un solo Web Service) | Publica la API y el frontend compilado en la misma dirección; se despliega solo desde GitHub |
| Pruebas | node:test (incluido en Node.js) | Pruebas automáticas de la API sin instalar librerías extra |
| Control de versiones | Git + GitHub | Ramas `main`, `develop` y `feature/*`, Pull Requests, issues, tablero y wiki |

**Cambio respecto a la primera versión de esta página:** se había planeado el frontend en Vercel y el backend en Render. Al final todo quedó en un solo servicio de Render, porque Express entrega también la aplicación de React. Así hay una sola dirección y no hay problemas de permisos (CORS) entre frontend y API.
