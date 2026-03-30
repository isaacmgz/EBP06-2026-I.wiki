# Modelo conceptual (Dominio)

## Entidades

- Usuario
- Sesión
- TokenRecuperación
- Categoría
- Transacción
- Presupuesto

## Descripción general

El sistema se centra en el usuario como entidad principal, quien puede autenticarse, registrar ingresos y definir presupuestos mensuales.

Las transacciones representan movimientos financieros (en este sprint solo ingresos).

Las categorías permitirán clasificar las transacciones (aunque su uso será limitado en este sprint).

Los presupuestos permiten planificar el uso del dinero en un periodo mensual.

## Estado actual

Entidad | Descripción | Atributos principales
-- | -- | --
Usuario | Persona que usa el sistema para autenticarse y gestionar su información financiera. | id_usuario, nombres, apellidos, correo, contraseña_hash, estado, fecha_registro
Sesión | Registro de acceso del usuario al sistema. | id_sesion, token, fecha_inicio, fecha_cierre, estado
TokenRecuperacion | Código o enlace temporal para recuperación de contraseña. | id_token, codigo, fecha_generacion, fecha_expiracion, usado
Categoría | Clasificación usada para organizar ingresos y gastos. | id_categoria, nombre, tipo_categoria, descripcion, estado
Transacción | Movimiento financiero registrado por el usuario. | id_transaccion, fecha, monto, descripcion, tipo_transaccion, estado
Presupuesto | Monto planificado para controlar el gasto en un periodo. | id_presupuesto, mes, año, monto_planeado, monto_ejecutado, estado