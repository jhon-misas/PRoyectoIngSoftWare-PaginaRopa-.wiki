# Requerimientos No Funcionales

## Seguridad (Prioridad 1)

| Seguridad | Requerimiento |
|-----------|---------------|
|           | El sitio debe tener un protocolo HTTPS para evitar que atacantes intercepten la información. |
|           | Para los datos de pago debe tener una certificación PCI DSS, un estándar de seguridad para el manejo de tarjetas de crédito. |
|           | Al ingresar la contraseña debe pasar por un proceso de "hashing" usando algoritmos potentes como bcrypt. |

## Rendimiento (Prioridad 2)

| Rendimiento| Requerimiento |
|------------|---------------|
|            | El sitio web debe tardar menos de 3 segundos en cargar para evitar que el cliente abandone la página. |
|            | La página web debe soportar por lo menos 300-500 usuarios concurrentes sin sufrir ningún tipo de afectación. |
|            | Las imágenes de los productos deben estar optimizadas en formato WebP, puesto que ofrece una compresión un 25-35% superior al JPEG con la misma calidad. |
|            | Las imágenes deben pesar entre 100 KB y 200 KB. |
|            | Los iconos de la página no deben superar los 10 KB - 20 KB. |
|            | El pago debe completarse en menos de 3 segundos. |

## Disponibilidad (Prioridad 3)

| Disponibilidad | Requerimiento |
|----------------|---------------|
|                | El sitio debe estar disponible el 99.5% del tiempo. |
|                | En caso de fallo, el tiempo de recuperación no debe superar 2 horas. |
|                | La infraestructura debe responder en milisegundos, asegurando que la tienda esté accesible las 24 horas del día, los 7 días de la semana. |

## Usabilidad y Accesibilidad (Prioridad 4)

| Usabilidad y Accesibilidad| Requerimiento |
|---------------------------|---------------|
|            | El diseño debe verse bien en móvil, tablet y escritorio. |
|            | El usuario debe poder llegar a cualquier producto en máximo 2 clics. |
|            | Un usuario nuevo debe poder completar una compra sin asistencia por la facilidad y accesibilidad de la página. |

## Escalabilidad (Prioridad 5)

| Escalabilidad  | Requerimiento |
|----------------|---------------|
|                | El sistema debe permitir el crecimiento en el catálogo de productos de 500 a 2.000. |

## Mantenibilidad (Prioridad 6)

| Mantenibilidad | Requerimiento |
|----------------|---------------|
|                | Tiempo máximo para corregir un bug crítico: 24 horas. |

## Compatibilidad (Prioridad 7)

| Compatibilidad | Requerimiento |
|---------------------|---------------|
|                | El sitio web debe tener compatibilidad con los navegadores principales (Chrome, Safari, Edge y Firefox). |
|                | El sitio debe ser compatible con iOS y Android. |
