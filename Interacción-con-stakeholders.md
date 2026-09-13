# Interacción con Stakeholders

## Validación de requerimientos

Los requerimientos del proyecto fueron validados a través de la interacción directa con el dueño de la tienda (WUT FORCE ARMOUR) y las reseñas que ha tenido de clientes potenciales. A partir de las observaciones y comentarios recibidos, se realizaron ajustes a los requerimientos para alinearlos con las necesidades reales del negocio.

### Observaciones de los clientes

| # | Observación del stakeholder | Requerimiento afectado | Ajuste realizado |
|---|-----------------------------|------------------------|------------------|
| 1 | Los clientes manifestaron que querían ver las tallas y colores disponibles antes de abrir cada producto. | HU-013 (Resultado de búsqueda) | Se agregó que cada producto muestre tallas y opciones de color directamente en la tarjeta del catálogo. |
| 2 | El dueño indicó que la tienda debía percibirse sobria y elegante, con una identidad de marca fuerte. | HU-008 (Diseño en blanco y negro) | Se definió un diseño exclusivo en blanco, negro y beige, con fondo oscuro y texto claro. |
| 3 | Los clientes pidieron poder guardar productos para compararlos o comprarlos después. | HU-011 (Sección de productos favoritos) | Se agregó la lista de favoritos accesible desde el icono junto al carrito. |
| 4 | El dueño solicitó que los pagos se procesaran con métodos locales y de forma segura. | HU-014 (Pago con Wompi) | Se integró la pasarela de pagos Wompi, que opera en COP y cumple con PCI DSS. |
| 5 | Los clientes expresaron que abandonaban la página si tardaba mucho en cargar. | Requerimiento no funcional (Rendimiento) | Se definió un tiempo de carga máximo de 3 segundos y uso de imágenes WebP optimizadas (100-200 KB). |
| 6 | El dueño requirió poder gestionar el inventario sin depender de un desarrollador. | HU-001 (Gestionar inventario) | Se definió un panel de administración donde el dueño puede agregar, editar y actualizar la disponibilidad de productos. |
| 7 | Los clientes pidieron poder llegar a cualquier producto rápidamente desde el menú. | HU-010 (Menú y navegación) | Se organizó el menú por géneros y categorías (Mujer, Hombre, Accesorios) con máximo 2 clics a cualquier producto. |
| 8 | El dueño solicitó un canal de contacto directo para atención al cliente. | HU-009 (Página principal) | Se agregó un botón flotante de WhatsApp en la esquina inferior derecha. |

### Proceso de validación

1. **Recolección de observaciones:** se recopilaron comentarios del dueño de la tienda y de clientes potenciales mediante entrevistas y revisión de los diseños de referencia.
2. **Análisis:** cada observación se relacionó con un requerimiento funcional o no funcional existente.
3. **Ajuste de requerimientos:** se modificaron o agregaron requerimientos para atender las observaciones.
4. **Revisión final:** los ajustes fueron confirmados con el dueño de la tienda antes de cerrar la lista de requerimientos.
