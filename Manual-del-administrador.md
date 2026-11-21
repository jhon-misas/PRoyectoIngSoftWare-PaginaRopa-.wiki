## Manual del administrador

Guía para quien administra la tienda. **No hace falta saber programar**: todo se hace desde la página.

**Dirección:** https://wut-force-armour.onrender.com
**Usuario administrador:** el correo y la contraseña se entregan por separado (no se publican aquí).

---

### 1. Entrar al panel

1. Abrir la tienda y tocar el ícono de persona (arriba a la derecha).
2. Escribir el correo y la contraseña del administrador → **ENTRAR**.
3. Se abre directamente el panel **Productos**.
4. Para volver al panel después: menú ☰ (arriba a la izquierda) → **Administrar productos**.

<img width="732" height="674" alt="manual-1-login png" src="https://github.com/user-attachments/assets/cebeb2d2-7050-4aab-b5da-a84ce4fa018f" />


### 2. Ver y buscar productos

La tabla muestra foto, nombre, categoría, precio, stock y estado de cada producto, con los más nuevos arriba. El cuadro **Buscar por nombre** filtra mientras se escribe.

<img width="731" height="669" alt="manual-2-lista png" src="https://github.com/user-attachments/assets/91d17a8c-3e67-4728-8d16-388d5c6a9ea5" />


### 3. Crear un producto

1. **+ NUEVO PRODUCTO**.
2. Llenar **Nombre**, **Precio en pesos** (sin puntos: `80000`) y **Cantidad en stock**. Son obligatorios.
3. Opcional: descripción, categoría, género y material.
4. **Tallas:** escribirlas separadas por comas, por ejemplo `S, M, L`.
5. **Colores:** **+ Agregar color**, elegir el color en el cuadro y escribir su nombre. **Quitar** borra un color.
6. **Foto:** **Elegir archivo** y seleccionar una imagen JPG, PNG o WEBP de máximo 5 MB. Se sube sola y aparece la vista previa.
7. **GUARDAR**. Vuelve a la lista con el aviso "Producto creado" y el producto ya está en el catálogo.

<img width="726" height="666" alt="manual-3-formulario png" src="https://github.com/user-attachments/assets/ed08a30e-cafb-4d90-a4e6-6d52bc8cf54b" />


### 4. Editar precio, stock, tallas o foto

**Editar** en la fila del producto → cambiar lo necesario → **GUARDAR**. Para cambiar la foto basta con elegir otra.

### 5. Ocultar un producto sin borrarlo

**Editar** → desmarcar **Disponible para la venta** → **GUARDAR**. En el catálogo aparece como AGOTADO y no se puede agregar al carrito. Para volver a venderlo, se marca otra vez.

### 6. Eliminar un producto

**Eliminar** → confirmar. Si el producto ya fue comprado alguna vez, no se borra (los pedidos lo necesitan): queda **No disponible** con stock 0, y la tienda lo avisa.

### 7. Preguntas frecuentes

| Problema | Qué hacer |
| --- | --- |
| "Datos incorrectos" al entrar | Revisar mayúsculas de la contraseña. Si se olvidó, el equipo técnico la cambia con `npm run crear-admin` |
| "La imagen pesa más de 5 MB" | Reducir la foto (por ejemplo, enviándola por WhatsApp y descargándola) y subirla de nuevo |
| "El precio debe ser un número entero mayor que 0" | Escribir el precio sin puntos ni signo $: `115000` |
| La página tarda en abrir | El servidor gratis se duerme; esperar un minuto y recargar |
