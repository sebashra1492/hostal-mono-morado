# Historias de usuario — HostalMonoMorado

Sistema web para la gestión de reservas, productos y cuentas de un hostal.
Basado en `Caso.md`.

**Convención MoSCoW:** `Must` (imprescindible), `Should` (importante), `Could` (deseable), `Won't` (fuera de alcance de esta entrega).

## Resumen

| ID | Rol | Historia | Prioridad |
|----|-----|----------|-----------|
| HU-01 | Cliente | Consultar disponibilidad | Must |
| HU-02 | Cliente | Registrarse e iniciar sesión | Must |
| HU-03 | Cliente | Reservar y pagar depósito | Must |
| HU-04 | Cliente | Solicitar extensión y consumos extra | Should |
| HU-05 | Recepcionista | Registrar check-in y check-out | Must |
| HU-06 | Recepcionista | Crear reservas y asignar habitación/cama | Must |
| HU-07 | Recepcionista | Registrar consumos y pagos | Must |
| HU-08 | Administrador | Gestionar tarifas, inventario, ventas y reportes | Should |

---

## HU-01 — Consultar disponibilidad

**Prioridad:** Must

**Como** cliente
**quiero** consultar las habitaciones y camas disponibles para un rango de fechas
**para** saber si hay cupo antes de registrarme y reservar.

**Cubre:** necesidad 1.

### Criterios de aceptación

- **Dado** que el cliente ingresa una fecha de entrada y una de salida válidas,
  **cuando** consulta la disponibilidad,
  **entonces** el sistema muestra las habitaciones/camas libres con su precio para ese rango.
- **Dado** que la fecha de salida es anterior o igual a la de entrada,
  **cuando** consulta,
  **entonces** el sistema muestra un mensaje de error comprensible en español y no realiza la consulta.
- **Dado** que no hay cupo para el rango solicitado,
  **cuando** consulta,
  **entonces** el sistema informa «No hay disponibilidad para las fechas seleccionadas» y sugiere probar otras fechas.
- **Dado** que el cliente consulta sin haber iniciado sesión,
  **cuando** visualiza los resultados,
  **entonces** la consulta es posible, pero reservar exige iniciar sesión.
- La pantalla es usable desde celular y computador.

---

## HU-02 — Registrarse e iniciar sesión

**Prioridad:** Must

**Como** cliente
**quiero** registrarme con mis datos y entrar con correo y contraseña
**para** reservar y consultar el estado de mis reservas y cuentas.

**Cubre:** necesidad 1. Campos del caso: nombre, documento, tipo de documento, nacionalidad, teléfono, correo, contraseña.

### Criterios de aceptación

- **Dado** que el cliente completa el formulario con datos válidos,
  **cuando** envía el registro,
  **entonces** el sistema crea la cuenta y le permite iniciar sesión.
- **Dado** que el correo ya está registrado,
  **cuando** intenta registrarse,
  **entonces** el sistema muestra «Este correo ya está registrado» y no crea la cuenta.
- **Dado** que falta un campo obligatorio o el formato es inválido (correo, teléfono),
  **cuando** envía el formulario,
  **entonces** el sistema señala el campo con `<label>` y un mensaje de error claro en español.
- **Dado** que el cliente ingresa credenciales correctas,
  **cuando** inicia sesión,
  **entonces** accede a su panel de reservas.
- **Dado** que el cliente ingresa credenciales incorrectas,
  **cuando** inicia sesión,
  **entonces** ve «Correo o contraseña incorrectos» sin revelar cuál dato falló.
- El formulario es corto, con etiquetas visibles y usable en celular.

---

## HU-03 — Reservar y pagar depósito

**Prioridad:** Must

**Como** cliente
**quiero** reservar una habitación/cama y registrar el pago del depósito
**para** asegurar mi estadía sin llamadas ni mensajes de WhatsApp.

**Cubre:** necesidad 1. Campos del caso: `idReserva`, `fechaReserva`, `checkIn`, `checkOut`, `estado`, `canalOrigen`, `totalMonto`, `deposito`, método y tipo de pago, `transaccionReferencia`, `estadoPago`.

### Criterios de aceptación

- **Dado** que el cliente está autenticado y hay disponibilidad,
  **cuando** confirma la reserva,
  **entonces** el sistema la crea en estado **Reservada** y descuenta la disponibilidad.
- **Dado** que el cliente registra el depósito,
  **cuando** indica método de pago, tipo y referencia de la transacción,
  **entonces** el sistema guarda `estadoPago` y muestra el monto total y el saldo pendiente.
- **Dado** que el cliente intenta reservar dos veces el mismo cupo,
  **cuando** confirma la segunda reserva,
  **entonces** el sistema bloquea la reserva doble (overbooking) e informa «Esa habitación ya no está disponible».
- **Dado** que una reserva no se paga en el plazo definido,
  **cuando** vence el plazo,
  **entonces** el sistema marca `estadoPago` como pendiente y permite al recepcionista cancelarla.
- **Dado** que la reserva se completa,
  **cuando** finaliza,
  **entonces** el cliente puede ver su código de reserva y estado.

---

## HU-04 — Solicitar extensión de estadía y consumos extra

**Prioridad:** Should

**Como** cliente
**quiero** solicitar una extensión de mi estadía o un consumo extra desde el celular
**para** no tener que bajar a recepción ni escribir por WhatsApp.

**Cubre:** necesidades 1 y 2.

### Criterios de aceptación

- **Dado** que el cliente tiene una reserva activa,
  **cuando** solicita extender la salida a una fecha posterior,
  **entonces** el sistema verifica disponibilidad y crea la solicitud en estado pendiente de aprobación del recepcionista.
- **Dado** que no hay disponibilidad para la extensión,
  **cuando** la solicita,
  **entonces** el sistema informa que no es posible y muestra alternativas.
- **Dado** que el cliente se encuentra en el hostal,
  **cuando** solicita un producto,
  **entonces** la solicitud queda registrada como consumo pendiente y aparece en recepción.
- **Dado** que la solicitud fue aprobada,
  **cuando** el recepcionista la confirma,
  **entonces** el monto se suma a la cuenta del cliente.
- Los mensajes de confirmación y error son claros y en español.

---

## HU-05 — Registrar check-in y check-out

**Prioridad:** Must

**Como** recepcionista
**quiero** registrar el check-in y el check-out de una reserva
**para** controlar el estado real de cada huésped y evitar reservas dobles.

**Cubre:** necesidad 2. Estados del caso: Registro previo → Reservada → Check-in → Check-out (y Cancelada).

### Criterios de aceptación

- **Dado** que existe una reserva en estado **Reservada**,
  **cuando** el recepcionista registra el check-in,
  **entonces** el estado pasa a **Check-in** y se registra la hora.
- **Dado** que la reserva está en estado **Check-in**,
  **cuando** el recepcionista registra el check-out,
  **entonces** el estado pasa a **Check-out** y la habitación/cama vuelve a estar disponible.
- **Dado** que el huésped no llega en la fecha indicada,
  **cuando** el recepcionista marca la reserva,
  **entonces** puede cancelarla y la disponibilidad se libera.
- **Dado** que el recepcionista intenta hacer check-out con consumos o pagos pendientes,
  **cuando** confirma,
  **entonces** el sistema advierte el saldo y exige confirmación explícita.
- **Dado** que la reserva ya fue procesada,
  **cuando** se intenta repetir la acción,
  **entonces** el sistema la bloquea con un mensaje claro.
- El recepcionista puede ver el estado y anticipo de pago de cada reserva.

---

## HU-06 — Crear reservas y asignar habitación/cama

**Prioridad:** Must

**Como** recepcionista
**quiero** crear reservas y asignar habitación o cama desde el sistema
**para** atender clientes presenciales o telefónicos sin usar Excel.

**Cubre:** necesidades 3 y 5. Campos del caso: `idDisponibilidad`, `idHabitacion`, `cantidadTotal`, `cantidadOcupada`, `cantidadDisponible`, `precioEfectivo`, `estadoBloqueo`.

### Criterios de aceptación

- **Dado** que el recepcionista registra una reserva,
  **cuando** selecciona fechas y huésped,
  **entonces** el sistema muestra solo habitaciones/camas disponibles para ese rango.
- **Dado** que se confirma la reserva,
  **cuando** se asigna una habitación/cama,
  **entonces** el sistema actualiza `cantidadOcupada` y `cantidadDisponible` y bloquea el cupo.
- **Dado** que dos recepcionistas intentan asignar el mismo cupo al mismo tiempo,
  **cuando** confirman,
  **entonces** solo una reserva se guarda y la otra recibe un aviso de cupo no disponible.
- **Dado** que el cliente tiene canal de origen (mostrador, teléfono, WhatsApp, web),
  **cuando** se crea la reserva,
  **entonces** el canal queda registrado en `canalOrigen`.
- **Dado** que el recepcionista cancela una reserva,
  **cuando** se procesa la cancelación,
  **entonces** la disponibilidad se restaura automáticamente.

---

## HU-07 — Registrar consumos y pagos

**Prioridad:** Must

**Como** recepcionista
**quiero** registrar consumos y pagos de los huéspedes
**para** mantener la cuenta exacta y que el inventario se descuente solo.

**Cubre:** necesidades 2 y 4. Campos del caso: `idProducto`, `cantidadDisponible`, `stockMinimo`, `precioVenta`, `precioCosto`, `estadoPago`, `transaccionReferencia`.

### Criterios de aceptación

- **Dado** que el huésped consume un producto,
  **cuando** el recepcionista registra el consumo,
  **entonces** el monto se suma a su cuenta y la `cantidadDisponible` del inventario disminuye.
- **Dado** que el producto no tiene stock suficiente,
  **cuando** se intenta registrar el consumo,
  **entonces** el sistema lo impide y muestra «Stock insuficiente» con la cantidad disponible.
- **Dado** que el stock queda en o por debajo del `stockMinimo`,
  **cuando** se actualiza el inventario,
  **entonces** el sistema genera una alerta visible para el administrador.
- **Dado** que el recepcionista registra un pago,
  **cuando** indica método, tipo y referencia,
  **entonces** el sistema actualiza `estadoPago` y el saldo de la cuenta del huésped.
- **Dado** que la cuenta tiene consumos sin pagar,
  **cuando** el recepcionista consulta la cuenta,
  **entonces** ve el detalle de consumos, pagos y saldo pendiente.
- Toda operación muestra confirmación y queda registrada con fecha y empleado responsable.

---

## HU-08 — Gestionar tarifas, inventario, ventas y reportes

**Prioridad:** Should

**Como** administrador
**quiero** gestionar tarifas e inventario y consultar ventas y reportes
**para** tomar decisiones con información organizada y reportar a migración.

**Cubre:** necesidades 6 y 7.

### Criterios de aceptación

- **Dado** que el administrador edita el precio de una habitación,
  **cuando** guarda el cambio,
  **entonces** las nuevas reservas usan la tarifa actualizada y las existentes conservan su precio.
- **Dado** que el administrador gestiona el inventario,
  **cuando** agrega, edita o desactiva un producto,
  **entonces** el sistema valida los campos y refleja el cambio en recepción.
- **Dado** que el administrador consulta el historial de ventas,
  **cuando** filtra por fecha, producto o tipo,
  **entonces** ve el detalle con totales y puede exportar/imprimir el reporte.
- **Dado** que el administrador genera un reporte de migración,
  **cuando** lo solicita,
  **entonces** obtiene los datos consolidados de ocupación, ventas y consumos en un formato legible.
- **Dado** que un usuario no es administrador,
  **cuando** intenta acceder a estas funciones,
  **entonces** el sistema lo bloquea con un mensaje de acceso no autorizado.
- Las pantallas de administración son responsivas y usan solo las clases de `styles.css`.
