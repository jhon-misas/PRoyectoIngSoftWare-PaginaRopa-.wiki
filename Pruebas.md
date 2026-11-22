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
| 1 | __/11/2026 | Local (http://localhost:3000) | 35 | 0 | 7 |
| 2 | __/11/2026 | Render (https://wut-force-armour.onrender.com) | 38 | 0 | 4 |

![Resultado de npm test local:](<img width="953" height="561" alt="WhatsApp Image 2026-11-21 at 3 56 04 PM" src="https://github.com/user-attachments/assets/f7324d18-d29e-40ed-a045-d6fa0f9406fc" />)
![Resultado de npm test render:](<img width="937" height="578" alt="WhatsApp Image 2026-11-21 at 3 46 21 PM" src="https://github.com/user-attachments/assets/a78d69dc-d016-48d2-967e-7d8a9330f950" />)
---

### 2. Pruebas manuales

Hechas en **https://wut-force-armour.onrender.com**. **PC** = Chrome en computador. **Cel** = navegador del celular con datos móviles.


| ID | HU | Caso | Pasos | Resultado esperado | PC | Cel | Evidencia |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PM-01 | HU008 | Página principal | Abrir la dirección pública | Se ve el encabezado con el lobo, la franja de envío gratis, la portada con el logo WUT y el botón CATÁLOGO |Si |si | [Ver](#pm-01) |
| PM-02 | HU009 | Menú de colecciones | Clic en ☰ | Se abre el panel con MUJER, HOMBRE y ACCESORIOS; la X lo cierra |Si |si |[Ver](#pm-02) |
| PM-03 | HU010 | Navegar por categoría | Menú → Conjuntos | El título dice CONJUNTOS y solo salen conjuntos |Si | |[Ver](#pm-03) |
| PM-04 | HU013 | Catálogo completo | Clic en CATÁLOGO | Se ven todos los productos con foto, nombre, colores, precio y tallas |si |si |[Ver](#pm-04) |
| PM-05 | HU013 | Producto agotado | Ver un producto sin stock en el catálogo | Muestra AGOTADO |si |si |[Ver](#pm-05) |
| PM-06 | HU002 | Detalle de producto | Clic en un producto | Foto grande, nombre, precio, descripción, material, disponibilidad y selector de talla |si |si |[Ver](#pm-06) |
| PM-07 | HU002 | Producto inexistente | Abrir /producto/99999 | Mensaje "Producto no encontrado" y enlace al catálogo |si |si | [Ver](#pm-07)|
| PM-08 | HU003 | Registro con contraseña corta | Crear cuenta con contraseña de 5 caracteres | Mensaje de mínimo 8 caracteres; no se crea la cuenta |si |si |[Ver](#pm-08) |
| PM-09 | HU003 | Registro correcto | Crear cuenta con datos válidos | Lleva a iniciar sesión con el aviso "Cuenta creada" |si |si |[Ver](#pm-09) |
| PM-10 | HU003 | Correo repetido | Registrar otra vez el mismo correo | Mensaje "Correo ya registrado" |si |si |[Ver](#pm-010) |
| PM-11 | HU004 | Login incorrecto | Entrar con contraseña equivocada | Mensaje "Datos incorrectos" |si |si |[Ver](#pm-11) |
| PM-12 | HU004 | Login correcto | Entrar con la cuenta creada | Vuelve a la tienda; el menú dice "Hola, nombre" y "Cerrar sesión" |si |si |[Ver](#pm-12) |
| PM-13 | HU004 | Sesión al recargar | Recargar con F5 | La sesión sigue abierta |si |si |funciona |
| PM-14 | HU006 | Agregar sin sesión | Cerrar sesión → producto → Agregar | Manda a iniciar sesión y, al entrar, vuelve al mismo producto |si |si |funciona |
| PM-15 | HU006 | Agregar al carrito | Elegir talla → AGREGAR AL CARRITO | Mensaje "Agregado al carrito" con enlace |si |si |[Ver](#pm-15) |
| PM-16 | HU007 | Ver carrito | Ícono del carrito | Productos con foto, talla, precio, subtotal, envío $15.000 y total |si |si |[Ver](#pm-16) |
| PM-17 | HU007 | Cambiar cantidad | Botones + y − | Cambian la cantidad y el total; − no baja de 1 |si |si |[Ver](#pm-17) |
| PM-18 | HU007 | Eliminar del carrito | Botón Eliminar | Se quita el producto; vacío muestra "Tu carrito está vacío" |si |si |[Ver](#pm-18) |
| PM-19 | HU012 | Pago con datos inválidos | Dirección corta o tarjeta de 5 dígitos | No deja pagar o muestra "Datos inválidos" |si |si |[Ver](#pm-19) |
| PM-20 | HU012 | Pago con PSE | Elegir PSE | No pide datos de tarjeta |si |si |funciona |
| PM-21 | HU012 | Pago correcto | Tarjeta 4111111111111111, 12/28, 123 | "¡PEDIDO CONFIRMADO!" con número de pedido; el carrito queda vacío | si|si |[Ver](#pm-21) |
| PM-22 | — | Botón de WhatsApp | Clic en el botón verde | Abre WhatsApp con el número de la tienda |si |si |[Ver](#pm-22) |
| PM-23 | Admin | Login del administrador | Entrar con el correo del administrador | Lleva al panel de productos |si |si |[Ver](#pm-23) |
| PM-24 | Admin | Cliente intenta entrar al panel | Con sesión de cliente, escribir /admin | Lo devuelve al inicio |si |si |funciona |
| PM-25 | Admin | Crear producto con foto | + NUEVO PRODUCTO → datos → foto → Guardar | "Producto creado"; aparece en el catálogo con su foto |si |si |[Ver](#pm-25) |
| PM-26 | Admin | Validación del formulario | Guardar con precio 0 | Mensaje de error; no se guarda |si |si |[Ver](#pm-26) |
| PM-27 | Admin | Editar precio y stock | Editar → cambiar → Guardar | "Cambios guardados"; el catálogo muestra el precio nuevo |si |si |[Ver](#pm-27)|
| PM-28 | Admin | Ocultar producto | Desmarcar "Disponible" | El catálogo lo muestra AGOTADO y no se puede comprar |si |si |funciona |
| PM-29 | Admin | Eliminar producto | Eliminar → confirmar | Desaparece del panel y del catálogo |si |si |[Ver](#pm-29) |
| PM-30 | RNF | Diseño adaptable | Recorrer la tienda en el celular | Todo se lee y se usa sin zoom; el menú lateral funciona |si |si |funciona |
| PM-31 | Google | Entrar con Google (cuenta nueva) | Login → Continuar con Google → elegir una cuenta que nunca se ha registrado | Entra a la tienda y el encabezado dice "Hola, <nombre de Google>" |si  |si  |[Ver](#pm-31) |
| PM-32 | Google | Entrar con Google (cuenta existente) | Con un correo ya registrado en la tienda: Continuar con Google | Entra a la MISMA cuenta (el carrito anterior sigue ahí) |si |si |funciona |
| PM-33 | Google | Administrador con Google | Continuar con Google con el correo del administrador | Lleva al panel de administrador |si |si |funciona |
| PM-34 | Pago | Pago aprobado con Wompi | Carrito → Pagar → Pago en línea → tarjeta de prueba 4242 4242 4242 4242 | Vuelve a la tienda con "¡PAGO APROBADO!", número de pedido y el carrito queda vacío |si |si |[Ver](#pm-34) |
| PM-35 | Pago | Pago rechazado con Wompi | Igual, con la tarjeta de prueba 4111 1111 1111 1111 | "PAGO RECHAZADO"; los productos siguen en el carrito |si |si | funciona|
| PM-36 | Pago | Pago con Nequi de prueba | Pago en línea → Nequi → número 3991111111 | "¡PAGO APROBADO!" |si |si |funciona |
| PM-37 | Pago | Contra entrega | Pagar → Contra entrega | "¡PEDIDO CONFIRMADO!" sin pasar por Wompi; el carrito queda vacío |si |si |funciona |


### Evidencias PC 
#### PM-01
Página principal

<img width="700" alt="PM-01" src="https://github.com/user-attachments/assets/8c2499e7-c5dd-4264-a560-0eae7b6c4c13" />

### PM-02 
Menú de colecciones 

<img width="700" alt="PM-02" src="https://github.com/user-attachments/assets/5b112629-fdfb-40b3-810b-956989886a28" />

### PM-03
Navegar por categoría
<img width="700" alt="PM-03" src="https://github.com/user-attachments/assets/4bd7da6f-52bd-400a-9ad9-123a018ee462" />

### PM-04 
Catálogo completo
<img width="700" alt="PM-04" src="https://github.com/user-attachments/assets/8a9d0750-30bc-4df6-9b3a-f45403247892" />

### PM-05
Producto agotado
<img width="700" alt="PM-05" src="https://github.com/user-attachments/assets/583d3d79-8fb5-41f0-afbd-40bbdbad3326" />

### PM-06
Detalle de producto
<img width="700" alt="PM-06" src="https://github.com/user-attachments/assets/2de41684-9d2f-4b18-9015-70a9291a18ca" />

### PM-07
Producto inexistente
<img width="700" alt="PM-07" src="https://github.com/user-attachments/assets/8c56cd5b-a6fa-480c-a290-2ea55cda31d4" />

### PM-08 
Registro con contraseña corta
<img width="700" alt="PM-08" src="https://github.com/user-attachments/assets/aaa5a6b3-c6f2-4c9f-b9d8-57fe9d3eeb7a" />

### PM-09 
Registro correcto
<img width="700" alt="PM-09" src="https://github.com/user-attachments/assets/4f3db0eb-cc39-49fb-ba34-7df69f680cec" />

### PM-10
Correo repetido 
<img width="700" alt="PM-10" src="https://github.com/user-attachments/assets/186fef9a-4ddd-402e-b1fc-dfc789940e7f" />

### PM-11 
Login incorrecto
<img width="700" alt="PM-11" src="https://github.com/user-attachments/assets/b7503adb-b1d2-467e-a0ec-e33fbd4396c9" />

### PM-12
Login correcto
<img width="700" alt="PM-12"src="https://github.com/user-attachments/assets/73f1fb18-d309-4384-980d-4a0785bc2e96" />

### PM-15
Agregar al carrito
<img width="700" alt="PM-15" src="https://github.com/user-attachments/assets/6ce59a38-3425-44dc-a6ac-1edb8e9da942" />

### PM-16
Ver carrito 
<img width="700" alt="PM-16" src="https://github.com/user-attachments/assets/ffd7a328-6bed-494d-ae8e-4b0e915b8d25" />

### PM-18
Eliminar del carrito
<img width="700" alt="PM-18"  src="https://github.com/user-attachments/assets/7f286d3f-8346-4864-ac87-715fde9b16f7" />

### PM-19
Pago con datos inválidos
PENDIENTE

### PM-21
Pago correcto
<img width="700" alt="PM-21" src="https://github.com/user-attachments/assets/ff2771f2-a1ed-4706-9d9f-27a8d1aa986a" />


### PM-22
Botón de whatsapp
<img width="700" alt="PM-22" src="https://github.com/user-attachments/assets/c6f58d75-a8ea-4ad6-855b-4738c17aa85f" />

### PM-23
Admin
<img width="700" alt="PM-23" src="https://github.com/user-attachments/assets/327b9823-14fb-4d9c-85e1-d9e54a795409" />

### PM-25 
Admin
<img width="700" alt="PM-25" src="https://github.com/user-attachments/assets/ec7826be-fc10-4bc1-872f-16754a18dcfa" />

### PM-26
Validación del formulario
<img width="700" alt="PM-26"  src="https://github.com/user-attachments/assets/12040a74-2d24-4584-aac8-cf2c385f4fb9" />

### PM-27
Editar precio y stock
<img width="700" alt="PM-27"  src="https://github.com/user-attachments/assets/abe85d09-44db-443a-b191-96bc549875e4" />

### PM-29
Eliminar producto
<img width="700" alt="PM-28" src="https://github.com/user-attachments/assets/49ae7f5c-30a7-4db1-ac8c-0793449ec513" />

### PM-30
Diseño adaptable
<img width="700" alt="PM-29" src="https://github.com/user-attachments/assets/0c610a14-24ed-452d-9ccc-ee7b45d49ee0" />

### PM-31
Google
<img width="700" alt="PM-31" src="https://github.com/user-attachments/assets/aa884db5-1a54-493d-8e2c-8958e12b1553" />

### PM-34
Pago
<img width="700" alt="PM-34" src="https://github.com/user-attachments/assets/034e833a-6408-40a0-b3e0-a59f73c9f2bd" />







**Errores encontrados y corregidos:** NINGUN ERROR 

| ID | Error | Corrección | Pull Request |
| --- | --- | --- | --- |
| | | | |

**Resumen:** 37 de 37 casos pasaron en PC y 37 de 37 en celular.
