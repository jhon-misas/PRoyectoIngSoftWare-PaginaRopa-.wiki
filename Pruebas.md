## Pruebas del software

Se hicieron dos tipos de pruebas:

1. **Pruebas automáticas de la API:** 42 casos escritos con `node:test` (viene incluido en Node.js) en el archivo `tests/api.test.js`.
2. **Pruebas manuales de la interfaz:** 37 casos ejecutados en la página publicada (Render), en computador y en celular, con capturas como evidencia.

---

### 1. Pruebas automáticas

**Cómo se ejecutan** (desde la carpeta del proyecto, con la API encendida en otra terminal con `npm run dev`):

```bash
npm test
```

Para probar la página publicada se agrega en el `.env` `BASE_URL=https://wut-force-armour.onrender.com`. Las pruebas del administrador usan `TEST_ADMIN_CORREO` y `TEST_ADMIN_CONTRASENA` del `.env`.

| Grupo | Casos | Qué se comprueba |
| --- | --- | --- |
| 1. Salud de la API | 3 | La API responde, se conecta a la base de datos y una ruta inexistente da 404 |
| 2. Catálogo (HU013, HU002) | 5 | Lista con precio, tallas y colores; filtro por categoría; detalle; 404 para id inexistente o no numérico |
| 3. Registro (HU003) | 4 | Rechaza correo inválido y contraseña corta (400); registra (201); no repite correo (409) |
| 4. Inicio de sesión (HU004) | 3 | Rechaza contraseña incorrecta y correo inexistente (401); con datos correctos devuelve token y `esAdmin: false` |
| 5. Carrito (HU006, HU007) | 8 | Sin sesión o con token falso da 401; agrega con talla; envío de $15.000; total = subtotal + envío; cambia cantidad; rechaza cantidad 0; elimina |
| 6. Pago (HU012) | 3 | Sin sesión da 401; rechaza datos inválidos y no acepta datos de tarjeta escritos en la tienda (400) |
| 7. Seguridad del panel | 2 | Sin sesión da 401; con sesión de cliente da 403 |
| 8. Gestión de productos (administrador) | 7 | `esAdmin: true`; lista productos y categorías; rechaza precio 0; crea con tallas y colores; aparece en el catálogo público; edita precio y tallas; elimina |
| 9. Inicio de sesión con Google | 3 | Entrega el Client ID (o 503 si no está configurado); sin credencial da 400; credencial falsa da 401 y no entrega token |
| 10. Pasarela Wompi | 4 | Confirmar sin sesión da 401 y sin número de transacción da 400; una transacción inexistente no confirma nada (404); con el carrito vacío no se crea pedido |
| **Total** | **42** | |

**Resultado:**

| Ejecución | Fecha | Dónde | Pasaron | Fallaron | Omitidas |
| --- | --- | --- | --- | --- | --- |
| 1 | __/11/2026 | Local (http://localhost:3000) | __ | __ | __ |
| 2 | __/11/2026 | Render (https://wut-force-armour.onrender.com) | __ | __ | __ |

![Resultado de npm test](PEGAR-AQUÍ-LA-CAPTURA-DE-LA-TERMINAL)

---

### 2. Pruebas manuales

Hechas en **https://wut-force-armour.onrender.com**. **PC** = Chrome en computador. **Cel** = navegador del celular con datos móviles.


| ID | HU | Caso | Pasos | Resultado esperado | PC | Cel | Evidencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PM-01 | HU008 | Página principal | Abrir la dirección pública | Se ve el encabezado con el lobo, la franja de envío gratis, la portada con el logo WUT y el botón CATÁLOGO | | | [Ver](#pm-01) |
| PM-02 | HU009 | Menú de colecciones | Clic en ☰ | Se abre el panel con MUJER, HOMBRE y ACCESORIOS; la X lo cierra | | | |
| PM-03 | HU010 | Navegar por categoría | Menú → Conjuntos | El título dice CONJUNTOS y solo salen conjuntos | | | |
| PM-04 | HU013 | Catálogo completo | Clic en CATÁLOGO | Se ven todos los productos con foto, nombre, colores, precio y tallas | | | |
| PM-05 | HU013 | Producto agotado | Ver un producto sin stock en el catálogo | Muestra AGOTADO | | | |
| PM-06 | HU002 | Detalle de producto | Clic en un producto | Foto grande, nombre, precio, descripción, material, disponibilidad y selector de talla | | | |
| PM-07 | HU002 | Producto inexistente | Abrir /producto/99999 | Mensaje "Producto no encontrado" y enlace al catálogo | | | |
| PM-08 | HU003 | Registro con contraseña corta | Crear cuenta con contraseña de 5 caracteres | Mensaje de mínimo 8 caracteres; no se crea la cuenta | | | |
| PM-09 | HU003 | Registro correcto | Crear cuenta con datos válidos | Lleva a iniciar sesión con el aviso "Cuenta creada" | | | |
| PM-10 | HU003 | Correo repetido | Registrar otra vez el mismo correo | Mensaje "Correo ya registrado" | | | |
| PM-11 | HU004 | Login incorrecto | Entrar con contraseña equivocada | Mensaje "Datos incorrectos" | | | |
| PM-12 | HU004 | Login correcto | Entrar con la cuenta creada | Vuelve a la tienda; el menú dice "Hola, nombre" y "Cerrar sesión" | | | |
| PM-13 | HU004 | Sesión al recargar | Recargar con F5 | La sesión sigue abierta | | | |
| PM-14 | HU006 | Agregar sin sesión | Cerrar sesión → producto → Agregar | Manda a iniciar sesión y, al entrar, vuelve al mismo producto | | | |
| PM-15 | HU006 | Agregar al carrito | Elegir talla → AGREGAR AL CARRITO | Mensaje "Agregado al carrito" con enlace | | | |
| PM-16 | HU007 | Ver carrito | Ícono del carrito | Productos con foto, talla, precio, subtotal, envío $15.000 y total | | | |
| PM-17 | HU007 | Cambiar cantidad | Botones + y − | Cambian la cantidad y el total; − no baja de 1 | | | |
| PM-18 | HU007 | Eliminar del carrito | Botón Eliminar | Se quita el producto; vacío muestra "Tu carrito está vacío" | | | |
| PM-19 | HU012 | Pago con datos inválidos | Dirección corta o tarjeta de 5 dígitos | No deja pagar o muestra "Datos inválidos" | | | |
| PM-20 | HU012 | Pago con PSE | Elegir PSE | No pide datos de tarjeta | | | |
| PM-21 | HU012 | Pago correcto | Tarjeta 4111111111111111, 12/28, 123 | "¡PEDIDO CONFIRMADO!" con número de pedido; el carrito queda vacío | | | |
| PM-22 | — | Botón de WhatsApp | Clic en el botón verde | Abre WhatsApp con el número de la tienda | | | |
| PM-23 | Admin | Login del administrador | Entrar con el correo del administrador | Lleva al panel de productos | | | |
| PM-24 | Admin | Cliente intenta entrar al panel | Con sesión de cliente, escribir /admin | Lo devuelve al inicio | | | |
| PM-25 | Admin | Crear producto con foto | + NUEVO PRODUCTO → datos → foto → Guardar | "Producto creado"; aparece en el catálogo con su foto | | | |
| PM-26 | Admin | Validación del formulario | Guardar con precio 0 | Mensaje de error; no se guarda | | | |
| PM-27 | Admin | Editar precio y stock | Editar → cambiar → Guardar | "Cambios guardados"; el catálogo muestra el precio nuevo | | | |
| PM-28 | Admin | Ocultar producto | Desmarcar "Disponible" | El catálogo lo muestra AGOTADO y no se puede comprar | | | |
| PM-29 | Admin | Eliminar producto | Eliminar → confirmar | Desaparece del panel y del catálogo | | | |
| PM-30 | RNF | Diseño adaptable | Recorrer la tienda en el celular | Todo se lee y se usa sin zoom; el menú lateral funciona | | | |
| PM-31 | Google | Entrar con Google (cuenta nueva) | Login → Continuar con Google → elegir una cuenta que nunca se ha registrado | Entra a la tienda y el encabezado dice "Hola, <nombre de Google>" | | | |
| PM-32 | Google | Entrar con Google (cuenta existente) | Con un correo ya registrado en la tienda: Continuar con Google | Entra a la MISMA cuenta (el carrito anterior sigue ahí) | | | |
| PM-33 | Google | Administrador con Google | Continuar con Google con el correo del administrador | Lleva al panel de administrador | | | |
| PM-34 | Pago | Pago aprobado con Wompi | Carrito → Pagar → Pago en línea → tarjeta de prueba 4242 4242 4242 4242 | Vuelve a la tienda con "¡PAGO APROBADO!", número de pedido y el carrito queda vacío | | | |
| PM-35 | Pago | Pago rechazado con Wompi | Igual, con la tarjeta de prueba 4111 1111 1111 1111 | "PAGO RECHAZADO"; los productos siguen en el carrito | | | |
| PM-36 | Pago | Pago con Nequi de prueba | Pago en línea → Nequi → número 3991111111 | "¡PAGO APROBADO!" | | | |
| PM-37 | Pago | Contra entrega | Pagar → Contra entrega | "¡PEDIDO CONFIRMADO!" sin pasar por Wompi; el carrito queda vacío | | | |

Resultado: ✅ pasó · ❌ falló (explicar en la columna Evidencia y en "Errores encontrados").

### Evidencias PC 
#### PM-01
Página principal

<img width="700" alt="PM-01" src="https://github.com/user-attachments/assets/8c2499e7-c5dd-4264-a560-0eae7b6c4c13" />

### PM-02 
Menú de colecciones 

<img width="700" alt="PM-02" src="https://github.com/user-attachments/assets/5b112629-fdfb-40b3-810b-956989886a28" />








**Errores encontrados y corregidos:**

| ID | Error | Corrección | Pull Request |
| --- | --- | --- | --- |
| | | | |

**Resumen:** __ de 37 casos pasaron en PC y __ de 37 en celular.
