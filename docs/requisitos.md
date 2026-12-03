# Requisitos funcionales — HostalMonoMorado

Derivados de `docs/historias.md` (a su vez basados en `Caso.md`).
Cada requisito hereda la prioridad MoSCoW de su historia de origen: `Must`, `Should`, `Could`, `Won't`.

## Tabla de requisitos

| Código | Descripción | HU de origen | Prioridad |
|---|---|---|---|
| RF-01 | El sistema debe mostrar las habitaciones y camas disponibles, con su precio, para el rango de fechas consultado. | HU-01 | Must |
| RF-02 | El sistema debe validar que la fecha de salida sea posterior a la de entrada y, si no lo es, mostrar un mensaje de error en español sin ejecutar la consulta. | HU-01 | Must |
| RF-03 | El sistema debe informar «No hay disponibilidad para las fechas seleccionadas» y sugerir probar otras fechas cuando no exista cupo. | HU-01 | Must |
| RF-04 | El sistema debe permitir consultar disponibilidad sin iniciar sesión y exigir autenticación para reservar. | HU-01 | Must |
| RF-05 | El sistema debe registrar clientes con nombre, documento, tipo de documento, nacionalidad, teléfono, correo y contraseña, y permitirles iniciar sesión. | HU-02 | Must |
| RF-06 | El sistema debe impedir el registro cuando el correo ya existe y mostrar «Este correo ya está registrado». | HU-02 | Must |
| RF-07 | El sistema debe validar los campos obligatorios y los formatos de correo y teléfono, señalando cada campo con su `<label>` y un mensaje de error comprensible. | HU-02 | Must |
| RF-08 | El sistema debe autenticar al cliente con correo y contraseña y darle acceso a su panel de reservas. | HU-02 | Must |
| RF-09 | El sistema debe mostrar «Correo o contraseña incorrectos» sin revelar cuál de los dos datos falló. | HU-02 | Must |
| RF-10 | El sistema debe crear la reserva en estado **Reservada** y descontar la disponibilidad al confirmarla. | HU-03 | Must |
| RF-11 | El sistema debe registrar el depósito con método de pago, tipo de pago y referencia de la transacción, guardar `estadoPago` y mostrar el monto total y el saldo pendiente. | HU-03 | Must |
| RF-12 | El sistema debe bloquear la reserva doble del mismo cupo e informar «Esa habitación ya no está disponible». | HU-03 | Must |
| RF-13 | El sistema debe marcar `estadoPago` como pendiente cuando venza el plazo de pago y permitir al recepcionista cancelar la reserva. | HU-03 | Must |
| RF-14 | El sistema debe mostrar al cliente el código de su reserva y su estado al finalizar. | HU-03 | Must |
| RF-15 | El sistema debe permitir al cliente solicitar una extensión de estadía, verificar la disponibilidad y crear la solicitud en estado pendiente de aprobación del recepcionista. | HU-04 | Should |
| RF-16 | El sistema debe informar que la extensión no es posible y mostrar alternativas cuando no haya disponibilidad para las nuevas fechas. | HU-04 | Should |
| RF-17 | El sistema debe registrar la solicitud de producto como consumo pendiente y mostrarla en recepción. | HU-04 | Should |
| RF-18 | El sistema debe sumar el monto de la solicitud a la cuenta del cliente cuando el recepcionista la apruebe. | HU-04 | Should |
| RF-19 | El sistema debe registrar el check-in de una reserva en estado **Reservada**, cambiar su estado a **Check-in** y guardar la hora. | HU-05 | Must |
| RF-20 | El sistema debe registrar el check-out de una reserva en estado **Check-in**, cambiar su estado a **Check-out** y liberar la habitación o cama. | HU-05 | Must |
| RF-21 | El sistema debe permitir cancelar una reserva por no-show y liberar la disponibilidad asociada. | HU-05 | Must |
| RF-22 | El sistema debe advertir el saldo pendiente y exigir confirmación explícita al registrar un check-out con consumos o pagos pendientes. | HU-05 | Must |
| RF-23 | El sistema debe bloquear la repetición de acciones sobre reservas ya procesadas y mostrar un mensaje claro. | HU-05 | Must |
| RF-24 | El sistema debe mostrar al recepcionista el estado y el anticipo de pago de cada reserva. | HU-05 | Must |
| RF-25 | El sistema debe mostrar solo las habitaciones y camas disponibles para el rango de fechas al crear una reserva. | HU-06 | Must |
| RF-26 | El sistema debe actualizar `cantidadOcupada` y `cantidadDisponible` y bloquear el cupo al confirmar la reserva. | HU-06 | Must |
| RF-27 | El sistema debe garantizar que, ante dos asignaciones simultáneas del mismo cupo, solo una reserva se guarde y la otra reciba un aviso de cupo no disponible. | HU-06 | Must |
| RF-28 | El sistema debe registrar el canal de origen de la reserva (mostrador, teléfono, WhatsApp o web) en `canalOrigen`. | HU-06 | Must |
| RF-29 | El sistema debe restaurar automáticamente la disponibilidad al cancelar una reserva. | HU-06 | Must |
| RF-30 | El sistema debe registrar el consumo de un producto, sumar su monto a la cuenta del huésped y descontar `cantidadDisponible` del inventario. | HU-07 | Must |
| RF-31 | El sistema debe impedir registrar un consumo sin stock suficiente y mostrar «Stock insuficiente» con la cantidad disponible. | HU-07 | Must |
| RF-32 | El sistema debe generar una alerta visible para el administrador cuando el stock quede en o por debajo del `stockMinimo`. | HU-07 | Must |
| RF-33 | El sistema debe registrar pagos con método, tipo y referencia de la transacción, y actualizar `estadoPago` y el saldo de la cuenta. | HU-07 | Must |
| RF-34 | El sistema debe mostrar el detalle de consumos, pagos y saldo pendiente de la cuenta del huésped. | HU-07 | Must |
| RF-35 | El sistema debe registrar la fecha y el empleado responsable en cada consumo y pago, y mostrar una confirmación de la operación. | HU-07 | Must |
| RF-36 | El sistema debe permitir al administrador editar tarifas, aplicar la tarifa actualizada a las reservas nuevas y conservar el precio de las existentes. | HU-08 | Should |
| RF-37 | El sistema debe permitir agregar, editar y desactivar productos del inventario, validando los campos y reflejando los cambios en recepción. | HU-08 | Should |
| RF-38 | El sistema debe permitir consultar el historial de ventas con filtros por fecha, producto o tipo, mostrando totales y permitiendo exportar o imprimir el reporte. | HU-08 | Should |
| RF-39 | El sistema debe generar un reporte de migración con los datos consolidados de ocupación, ventas y consumos. | HU-08 | Should |
| RF-40 | El sistema debe bloquear el acceso a las funciones administrativas a los usuarios que no tengan rol de administrador, mostrando un mensaje de acceso no autorizado. | HU-08 | Should |
