Caso de estudio: HostalMonoMorado
Contexto
Hostal Mono Morado es un hostal de estadía para extranjeros ubicado en un barrio residencial. Trabajan cinco personas: un administrador, 3 recepcionistas.
Hoy el hostal registra todo en Excel y en mensajes de WhatsApp. Esto genera problemas frecuentes:
•	Se pierden reservas y se generan overbookings (Reservas dobles).
•	imprecisión en el conteo de consumos dentro del hostal.
•	No es visible el estado de las cuentas y reservaciones.
•	La administradora no tiene información organizada del inventario de productos, información de los huéspedes, habitaciones/camas disponibles.

El hostal necesita un sistema web que su personal use desde el computador de recepción y desde el celular de cada usuario/huésped.
Usuarios del sistema
Recepcionistas: Realiza check-in y check-out al cliente, reservaciones, extensiones de estadía, registra consumos y pagos.
Clientes: Se registra, reserva, solicita extensiones de estadía o consumos extra.
Administrador: Gestiona inventarios, tarifas, registro de ventas, reportes Migración.

Los clientes usan el sistema para consultar disponibilidad, registrarse, reservar; el recepcionista gestiona check-in, check-out.
Información que maneja el Hostal
•	Cliente: id huésped, nombre, documento, tipo documento, nacionalidad, teléfono, correo, contraseña, Metodopago, tipoMetodoPago, transaccionReferencia, estadoPago.
•	Reservas: idReserva, fechaReserva, checkIn, checkOut, estado, canalOrigen, totalMonto, deposito, idDisponibilidad, idHabitacion, cantidadTotal, cantidadOcupada, cantidadDisponible, precioEfectivo, estadoBloqueo.
•	Inventario: idProducto, nombre, categoría, cantidadDisponible, stockMinimo, precioCosto, precioVenta, proveedor.
•	Administrador/Recepcionista: id empleado, nombre completo, usuario, documento, teléfono, rol, turno, contraseña.

Estados de una Reserva: 
Registro previo→Reservada → Check-in →Check-out. Una reservación también puede cancelarse si no llega en la fecha indicada.

Necesidades del Hostal
1.	El usuario consulta disponibilidad, se registra e ingresa al sistema con correo y contraseña, para reservar.
2.	El recepcionista registra check-in, check-out, consumos, pagos.
3.	El recepcionista crea reservas y asigna habitaciones/camas.
4.	Al registrar un consumo se descuenta del inventario.
5.	Al registrar una reserva nueva se descuenta de la disponibilidad.
6.	El administrador gestiona tarifas, inventarios, reportes a migración.
7.	El administrador consulta el historial de ventas.

Restricciones
•	Interfaz completamente en español.
•	Debe funcionar bien en computador y en celular.
•	Debe ser fácil de usar para personas que no son expertas en tecnología: botones claros, mensajes de error comprensibles y formularios cortos.
