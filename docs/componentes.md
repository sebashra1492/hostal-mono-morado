# Componentes reutilizables del prototipo — HostalMonoMorado

Análisis de los 17 archivos de `prototipo/` (16 pantallas + `plantilla.html`).
Se documentan los patrones que aparecen en dos o más pantallas; los de una sola pantalla se listan al final.

**Convención:** «Todas» = las 17 pantallas del prototipo:
`acceso-denegado`, `admin`, `checkin`, `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `resultados`, `solicitud`, `tarifas` (todas `.html`).

## Componentes

| # | Componente | Elemento HTML semántico | Clase CSS | Pantallas donde aparece |
|---|---|---|---|---|
| 1 | Enlace de salto | `<a class="salto-contenido" href="#contenido">` | `.salto-contenido` | Todas (17) |
| 2 | Cabecera | `<header class="cabecera"><div class="contenedor cabecera-fila">` | `.cabecera`, `.cabecera-fila`, `.contenedor` | Todas (17) |
| 3 | Contenedor | `<div class="contenedor">` | `.contenedor` | Todas (17) |
| 4 | Marca | `<a class="marca">` + `<span class="marca-sub">` | `.marca`, `.marca-sub` | Todas (17) |
| 5 | Navegación por rol | `<nav class="nav-rol" aria-label="...">` | `.nav-rol` | Todas (17) |
| 6 | Migas | `<nav class="migas" aria-label="Ruta de navegación">` | `.migas` | Todas (17) |
| 7 | Título y subtítulo | `<h1 class="titulo">` + `<p class="subtitulo">` | `.titulo`, `.subtitulo` | Todas (17) |
| 8 | Pie | `<footer class="pie"><div class="contenedor">` | `.pie` | Todas (17) |
| 9 | Tarjeta | `<section>`, `<article>` o `<div>` con `class="tarjeta"` | `.tarjeta` | `acceso-denegado`, `admin`, `checkin`, `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `solicitud` (15) |
| 10 | Rejilla fluida | `<div class="rejilla">` | `.rejilla` | `admin`, `cuenta`, `inicio`, `inventario`, `nueva-reserva`, `panel-cliente`, `recepcion`, `registro`, `reportes`, `reserva` (10) |
| 11 | Rejilla de dos columnas | `<div class="rejilla-2">` | `.rejilla-2` | `checkin`, `cuenta`, `login`, `registro`, `reportes`, `reserva`, `solicitud` (7) |
| 12 | Métrica | `<div class="tarjeta"><p class="metrica-etiqueta"><p class="metrica"><p class="metrica-nota">` | `.metrica-etiqueta`, `.metrica`, `.metrica-nota` | `admin`, `cuenta`, `panel-cliente`, `recepcion`, `reportes` (5) |
| 13 | Encabezado de sección | `<div class="encabezado-seccion"><h2>...` | `.encabezado-seccion` | `admin`, `cuenta`, `inicio`, `inventario`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `registro`, `reportes`, `resultados`, `solicitud` (12) |
| 14 | Lista de datos | `<dl class="pila-pequena"><div class="linea-dato"><dt><dd>` | `.pila-pequena`, `.linea-dato` | `checkin`, `reportes`, `reserva` (3) |
| 15 | Barra de ocupación | `<div class="barra"><div class="barra-valor ancho-70">` | `.barra`, `.barra-valor`, `.ancho-70` | `admin`, `recepcion` (2) |
| 16 | Formulario | `<form class="formulario" action="..." method="get">` | `.formulario` | `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `solicitud`, `tarifas` (12) |
| 17 | Campo | `<div class="campo"><label for="...">` + `<input>/<select>/<textarea>` + `<p class="campo-ayuda">` | `.campo`, `.campo-ayuda` | `campo`: `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `solicitud` (11); `campo-ayuda`: `checkin`, `inicio`, `login`, `plantilla`, `registro`, `reserva` (6) |
| 18 | Grupo de campos | `<fieldset>` + `<legend>` | — (estilizados por selector de elemento) | `nueva-reserva`, `plantilla`, `registro`, `reserva` (4) |
| 19 | Acciones | `<div class="acciones">` | `.acciones` | `acceso-denegado`, `checkin`, `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `resultados`, `solicitud`, `tarifas` (16) |
| 20 | Botón | `<button class="boton">` o `<a class="boton">` | `.boton` y variantes | Todas (17) |
| 21 | Tabla | `<div class="tabla-scroll"><table class="tabla"><caption><thead><tbody>` | `.tabla-scroll`, `.tabla` | `admin`, `cuenta`, `inventario`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `reportes`, `resultados`, `solicitud`, `tarifas` (11) |
| 22 | Insignia de estado | `<span class="insignia insignia-...">` | `.insignia` y variantes | `admin`, `checkin`, `cuenta`, `inventario`, `panel-cliente`, `plantilla`, `recepcion`, `reserva`, `solicitud` (9) |
| 23 | Aviso | `<div class="aviso aviso-..."><p class="aviso-titulo">` | `.aviso`, `.aviso-info`, `.aviso-exito`, `.aviso-error`, `.aviso-titulo` | `acceso-denegado`, `admin`, `checkin`, `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `recepcion`, `registro`, `reserva`, `resultados`, `solicitud`, `tarifas` (15) |

## Variantes

### Botón

| Clase | Uso | Pantallas |
|---|---|---|
| `.boton` | Acción principal (fondo oscuro) | Todas (17) |
| `.boton-secundario` | Acción alternativa (fondo claro) | `acceso-denegado`, `admin`, `checkin`, `cuenta`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `plantilla`, `recepcion`, `registro`, `reportes`, `reserva`, `resultados`, `tarifas` (16) |
| `.boton-pequeno` | Acción dentro de tabla | `recepcion`, `resultados` (2) |
| `.boton-peligro` | Acción destructiva o de cancelación | `checkin` (1) |
| `.boton-bloque` | Botón de ancho completo | `login` (1) |

### Aviso

| Clase | Uso | Pantallas |
|---|---|---|
| `.aviso-info` | Información o regla del sistema | `acceso-denegado`, `admin`, `checkin`, `inicio`, `inventario`, `login`, `nueva-reserva`, `panel-cliente`, `recepcion`, `reserva`, `resultados`, `solicitud`, `tarifas` (13) |
| `.aviso-error` | Error de validación o de negocio | `acceso-denegado`, `checkin`, `cuenta`, `login`, `nueva-reserva`, `registro`, `reserva`, `resultados`, `solicitud` (9) |
| `.aviso-exito` | Confirmación de una operación | `inventario`, `solicitud`, `tarifas` (3) |

### Insignia de estado

| Clase | Uso | Pantallas |
|---|---|---|
| `.insignia-oscura` | Estado activo o aprobado | `cuenta`, `panel-cliente`, `recepcion`, `solicitud` (4) |
| `.insignia-clara` | Estado pendiente o informativo | `checkin`, `panel-cliente`, `recepcion`, `reserva`, `solicitud` (5) |
| `.insignia-borde` | Estado final, rechazado o alerta | `admin`, `inventario`, `panel-cliente`, `recepcion`, `solicitud` (5) |

## Patrones de una sola pantalla

No se consideran componentes reutilizables, pero están definidos en `styles.css`:

| Componente | Elemento HTML | Clase CSS | Pantalla |
|---|---|---|---|
| Marcador de imagen | `<div class="marcador" role="img" aria-label="...">` | `.marcador` | `inicio` |
| Línea de tiempo de estados | `<ol class="timeline"><li class="activo">` | `.timeline` | `checkin` |
| Lista de accesos | `<ul class="lista-limpia">` | `.lista-limpia` | `login` |

## Convenciones de uso

- Todas las pantallas siguen el orden: enlace de salto → `header.cabecera` → `nav.migas` → `h1.titulo` → contenido → `footer.pie`.
- El enlace activo de `.nav-rol` lleva `aria-current="page"`.
- Toda tarjeta con título usa `h2` o `h3`; los formularios agrupan campos con `fieldset` y `legend`.
- Cada campo tiene `<label for>` asociado; los formularios de demostración navegan con `action` y `method="get"`.
- Las tablas van siempre dentro de `.tabla-scroll` para permitir desplazamiento horizontal en celular.
- Los avisos usan `.aviso-titulo` para el encabezado y una variante (`info`, `exito`, `error`) para el tono.

## Clases definidas sin uso actual

`.pila`, `.texto-derecha`, `.texto-centro`, `.campo-error`, `.mensaje-error`.
Las dos últimas están previstas para estados de validación, pero el prototipo representa los errores con `.aviso-error`.
