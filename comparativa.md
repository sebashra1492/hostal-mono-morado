# Comparativa: Penpot vs. Figma vs. prototipo HTML

Comparación aplicada a **Hostal Mono Morado**, que ya cuenta con 18 pantallas de baja fidelidad en `prototipo/`, construidas sobre `plantilla.html` y `styles.css` (solo HTML5, CSS3 y JavaScript puro, sin frameworks).

## 1. Comparación por criterios

| Criterio | Penpot | Figma | Prototipo HTML (`prototipo/`) |
|---|---|---|---|
| **Costo / licencia** | Gratis y open source (MPL-2.0); se puede autoalojar | Gratis en plan básico; pago por editor, Dev Mode y equipos grandes | Gratis: es código del propio proyecto |
| **Dónde corre** | Navegador; nube o servidor propio | Navegador y apps de escritorio; solo nube | Navegador local, sin dependencias |
| **Fidelidad** | Media-alta (diseño visual completo, sin código) | Alta (diseño visual, componentes, variables, auto-layout) | Baja por diseño: grises + morado, cajas, sin imágenes reales |
| **Curva de aprendizaje** | Media (similar a Figma, algo menos pulido) | Media; es el estándar del mercado | Baja si ya sabes HTML/CSS; nula para el cliente (solo navega) |
| **Colaboración** | Tiempo real, comentarios | Tiempo real, comentarios, ramas, bibliotecas | Solo vía Git o carpeta compartida; sin comentarios en el lienzo |
| **Interacción real** | Prototipo con enlaces entre frames (simulada) | Prototipo con enlaces, smart animate, overlays (simulada) | **Real**: enlaces, formularios, foco, responsive del navegador |
| **Responsive / móvil** | Frames por breakpoint, manual | Auto-layout y constraints, buena base | Se ve en el dispositivo de verdad al redimensionar |
| **Accesibilidad** | Limitada (hay que documentarla aparte) | Limitada (anotaciones y plugins) | **Nativa**: `header/nav/main/form/table`, `label`, `aria-*`, salto de contenido |
| **Encaje con las reglas del proyecto** | Ninguno: hay que traducir a HTML/CSS a mano | Ninguno: mismo problema + riesgo de que el dev copie medidas que no existen en `styles.css` | **Total**: usa `plantilla.html` y solo clases de `styles.css` |
| **Costo de mantenimiento** | Se desactualiza en cuanto cambia el código | Igual, y peor si hay varias versiones | Es la fuente de verdad; un cambio se ve al instante |
| **Validación con usuarios** | Buena para probar flujos y jerarquía visual | La mejor para test de usabilidad moderado | Buena para flujos y para detectar problemas de teclado/móvil |
| **Riesgo principal** | Duplicar el trabajo (diseño que nunca llega al código) | Ídem + dependencia de cuenta/nube y costo por editor | Que el cliente confunda "baja fidelidad" con "producto terminado" |

## 2. Ventajas, limitaciones y cuándo usar cada uno

| Herramienta | Ventajas | Limitaciones | Cuándo usarla en HostalMonoMorado |
|---|---|---|---|
| **Penpot** | Libre y autoalojable (bueno si el hostal no quiere datos en la nube); sintaxis CSS en el inspector; exporta SVG/CSS que se traduce fácil | Menos plugins y menos fluidez que Figma; prototipos menos ricos; hay que mantener el diseño sincronizado con el código | Para **explorar la identidad visual** (paleta, tipografía, componentes de tarjeta/tabla) antes de tocar `styles.css`, o si se exige software libre |
| **Figma** | Estándar de la industria; prototipos muy creíbles; bibliotecas y variables; fácil conseguir ayuda o plantillas | De pago al crecer el equipo; todo en la nube; tentación de usar frameworks/medidas que rompen la regla de "solo clases de `styles.css`" | Si el **cliente o el equipo ya vive en Figma** y hay que presentar pantallas de alta fidelidad o pedir aprobación formal antes de programar |
| **Prototipo HTML de baja fidelidad** | Es el entregable: sin paso de traducción; valida responsive, teclado y lector de pantalla de verdad; obliga a respetar `plantilla.html` y las variables de `:root`; barato de cambiar | Poca libertad estética (todo parece "wireframe"); el cliente puede no imaginar el resultado final; sin comentarios ni versiones visuales | **Por defecto en este proyecto**: para definir flujos (reserva, check-in, cuenta), validar navegación entre roles y congelar la estructura antes de estilizar |

## 3. Recomendación práctica

**Flujo híbrido, con el HTML como centro de gravedad:**

1. **Penpot o Figma solo para arrancar**: 4–6 pantallas de referencia (inicio, nueva reserva, check-in, cuenta) para acordar jerarquía y paleta. Nada más.
2. **Prototipo HTML para todo lo demás**: los flujos se prueban y se aprueban navegando `prototipo/`, que ya es responsive y accesible.
3. **Cerrar el diseño en `styles.css`**: cualquier decisión visual de Penpot/Figma se convierte en variables de `:root` y clases reutilizables, no en estilos sueltos por pantalla.

**Regla simple:** si la duda es "¿se ve bien?" → Penpot/Figma; si la duda es "¿funciona y se entiende?" → prototipo HTML. En este proyecto la segunda pregunta es la que manda.
