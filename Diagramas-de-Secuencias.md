[Gestionar Inventario](sequenceDiagram
    actor Admin as Administrador
    participant UI as Interfaz
    participant Prod as Producto
    participant DB as BaseDatos

    Admin->>UI: agregarProducto(foto, nombre, descripcion, precio, talla)
    UI->>Prod: crearProducto(datos)
    Prod->>DB: guardarProducto(producto)
    DB-->>Prod: productoGuardado
    Prod-->>UI: productoCreado
    UI-->>Admin: productoAgregadoExitosamente

    Admin->>UI: editarProducto(idProducto, datos)
    UI->>Prod: actualizarProducto(idProducto, datos)
    Prod->>DB: guardarCambios(idProducto, datos)
    DB-->>Prod: cambiosGuardados
    Prod-->>UI: productoActualizado
    UI-->>Admin: productoEditadoExitosamente

    Admin->>UI: actualizarDisponibilidad(idProducto, cantidad)
    UI->>Prod: actualizarStock(idProducto, cantidad)
    Prod->>Prod: estaAgotado()
    alt cantidad == 0
        Prod->>Prod: cambiarDisponibilidad(false)
    else cantidad > 0
        Prod->>Prod: cambiarDisponibilidad(true)
    end
    Prod->>DB: guardarDisponibilidad(idProducto, disponible)
    DB-->>Prod: disponibilidadGuardada
    Prod-->>UI: disponibilidadActualizada
    UI-->>Admin: stockActualizado)

