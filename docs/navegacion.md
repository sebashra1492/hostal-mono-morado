# Mapa de navegación — HostalMonoMorado

Derivado de `docs/requisitos.md`. Cada nodo corresponde a una pantalla del prototipo en `prototipo/`.

## Diagrama

```mermaid
flowchart TD
  subgraph Público
    N01["N01 · Inicio / Consultar disponibilidad"]
    N02["N02 · Resultados de disponibilidad"]
    N03["N03 · Registro de cliente"]
    N04["N04 · Inicio de sesión"]
  end

  subgraph Cliente
    N05["N05 · Panel del cliente / Mis reservas"]
    N06["N06 · Reservar y pagar depósito"]
    N07["N07 · Solicitar extensión o consumo"]
  end

  subgraph Recepción
    N08["N08 · Panel de recepción"]
    N09["N09 · Nueva reserva / asignar cupo"]
    N10["N10 · Detalle de reserva (check-in / check-out)"]
    N11["N11 · Cuenta del huésped (consumos y pagos)"]
  end

  subgraph Administración
    N12["N12 · Panel del administrador"]
    N13["N13 · Tarifas"]
    N14["N14 · Inventario y alertas de stock"]
    N15["N15 · Ventas y reporte de migración"]
  end

  N16["N16 · Acceso denegado"]

  N01 --> N02
  N02 --> N03
  N02 --> N06
  N01 --> N04
  N03 --> N04
  N04 --> N05
  N04 --> N08
  N04 --> N12
  N05 --> N06
  N05 --> N07
  N06 --> N05
  N07 --> N05
  N08 --> N09
  N08 --> N10
  N08 --> N11
  N09 --> N08
  N10 --> N11
  N11 --> N10
  N11 --> N08
  N12 --> N13
  N12 --> N14
  N12 --> N15
  N12 --> N08
  N13 --> N12
  N14 --> N12
  N15 --> N12
  N10 -. sin autorización .-> N16
  N12 -. sin autorización .-> N16
```

## Nodos y archivos

| Nodo | Pantalla | Archivo | Requisitos |
|---|---|---|---|
| N01 | Inicio y consulta de disponibilidad | `prototipo/inicio.html` | RF-01, RF-02, RF-03, RF-04 |
| N02 | Resultados de disponibilidad | `prototipo/resultados.html` | RF-01, RF-03, RF-04 |
| N03 | Registro de cliente | `prototipo/registro.html` | RF-05, RF-06, RF-07 |
| N04 | Inicio de sesión | `prototipo/login.html` | RF-08, RF-09 |
| N05 | Panel del cliente | `prototipo/panel-cliente.html` | RF-14, RF-15, RF-17 |
| N06 | Reservar y pagar depósito | `prototipo/reserva.html` | RF-10, RF-11, RF-12, RF-13, RF-14 |
| N07 | Solicitudes de extensión y consumo | `prototipo/solicitud.html` | RF-15, RF-16, RF-17, RF-18 |
| N08 | Panel de recepción | `prototipo/recepcion.html` | RF-19 a RF-25 |
| N09 | Nueva reserva y asignación | `prototipo/nueva-reserva.html` | RF-25, RF-26, RF-27, RF-28, RF-29 |
| N10 | Detalle de reserva | `prototipo/checkin.html` | RF-19 a RF-24 |
| N11 | Cuenta del huésped | `prototipo/cuenta.html` | RF-30 a RF-35 |
| N12 | Panel del administrador | `prototipo/admin.html` | RF-32, RF-36 a RF-40 |
| N13 | Tarifas | `prototipo/tarifas.html` | RF-36 |
| N14 | Inventario | `prototipo/inventario.html` | RF-32, RF-37 |
| N15 | Ventas y reportes | `prototipo/reportes.html` | RF-38, RF-39 |
| N16 | Acceso denegado | `prototipo/acceso-denegado.html` | RF-40 |

## Flujos principales

1. **Cliente:** N01 → N02 → N03 → N04 → N05 → N06 → N05; desde N05 también a N07.
2. **Recepción:** N04 → N08 → N09; N08 → N10 → N11 → N10/N08.
3. **Administración:** N04 → N12 → N13 / N14 / N15; N12 puede supervisar N08.
4. **Error de permisos:** N10 o N12 → N16.

## Notas del prototipo

- Todas las pantallas parten de `prototipo/plantilla.html` y usan solo clases de `prototipo/styles.css`.
- Escala de grises con variables en `:root`; no se usan frameworks, librerías ni estilos en línea.
- Los estados de reserva son: Registro previo → Reservada → Check-in → Check-out; una reserva puede cancelarse por no-show.
- Los formularios navegan a la pantalla siguiente mediante `action`; no hay backend.
