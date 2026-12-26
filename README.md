# SIS-ZAP — Sistema Integral de Gestión para Zapatería

Aplicación de escritorio desarrollada en **Java (Swing)** con **MySQL (JDBC)** para la gestión administrativa de una zapatería. Está diseñada con una arquitectura modular por capas que separa la lógica de negocio, el acceso a datos y la interfaz gráfica.

## Funcionalidades principales
- **Autenticación y roles:** Inicio de sesión con contraseñas cifradas mediante **BCrypt** y gestión de sesión.
- **Dashboard:** Resumen general con gráficas de barras integradas.
- **Productos e inventario:** Registro y control de calzado con indicadores visuales de stock.
- **Ventas:** Módulo de punto de venta y registro de detalles de compra.
- **Clientes y usuarios:** Administración de registros y cuentas de acceso.
- **Reportes:** Generación y visualización de información operativa.

## Estructura del proyecto
- `src/siszap/config/`: Configuración de conexión a MySQL.
- `src/siszap/modelo/`: Clases de entidad (Producto, Venta, DetalleVenta, Usuario, Empleado, Categoria, DatoGrafica).
- `src/siszap/datos/`: Capa DAO para consultas y operaciones en base de datos.
- `src/siszap/negocio/`: Servicios y lógica de negocio.
- `src/siszap/presentacion/`: Interfaces gráficas en Swing.
- `src/siszap/util/`: Utilidades de estilos, sesión y seguridad (BCrypt).

## Tecnologías utilizadas
- **Lenguaje:** Java (Swing)
- **Base de datos:** MySQL + JDBC (`mysql-connector-j-9.4.0.jar`)
- **IDE:** Apache NetBeans

## Autor
- Jaime Reynoso Torres
