# Informe interno de accesibilidad — VET lens

**Fecha de revisión:** 16 de diciembre de 2026  
**Referencia:** WCAG 2.2 nivel AA

Este informe es documentación interna del proyecto. No forma parte de la declaración pública de accesibilidad.

## Alcance y método

Se ejecutó axe en 13 rutas públicas, a 320 y 1280 píxeles, en tema claro y oscuro: 52 combinaciones de ruta, ancho y tema. Se revisó también la navegación con teclado, el enlace para saltar al contenido, el menú móvil, su cierre con Escape y el retorno del foco al botón que lo abre.

La página `/accesibilidad` se comprobó con NVDA en Windows y Chromium. NVDA anunció el título, los encabezados, los enlaces WCAG/EN y el correo de contacto en orden. La comprobación de lector de pantalla fue parcial y no sustituye la evaluación completa de todos los flujos.

## Resultados de axe

En las combinaciones revisadas, axe solo informó la regla `color-contrast`. Reportó 46 resultados agregados en tema claro y 179 en tema oscuro. Los resultados pueden repetirse entre rutas y anchos, por lo que no representan elementos únicos ni criterios distintos.

Ejemplos medidos:

- Turquesa #008B8B sobre #E6F4F4: **3,67:1**.
- **Resuelto:** el texto del pie sobre blanco usa ahora el gris neutro #767676, con contraste **4,54:1**.
- Texto blanco en algunas insignias sobre verde #009800 y naranja #CC6600: **3,82:1** y **3,84:1**.
- En modo oscuro, #007575 sobre #192428: **2,87:1**; sobre #1D2B30: **2,63:1**.
- También se detectó texto de estado y texto blanco en botones sobre fondos oscuros o turquesa por debajo del mínimo aplicable.

Estos resultados incumplen el criterio de contraste mínimo de texto 1.4.3 de WCAG 2.2 AA. Se mantienen los colores corporativos, conforme a la indicación del proyecto.

## Otras comprobaciones

- No se detectó desbordamiento horizontal a 320 píxeles en las rutas revisadas.
- La navegación por teclado comprobada respondió correctamente.
- No se declara conformidad WCAG 2.2 AA hasta resolver las barreras de contraste y completar una evaluación manual de todos los criterios y flujos.
## Tipografía, reflujo y zonas pulsables

Comprobaciones complementarias:

- **Reflujo a 320 px:** en el barrido previo de rutas no se detectó desbordamiento horizontal.
- **Ampliación de texto al 200% (1.4.4):** se comprobó con zoom de Chrome en la página de inicio de VET lens. En la vista observada no se apreció pérdida de contenido ni desplazamiento horizontal. Esta comprobación puntual no cubre todas las rutas ni todos los controles; el criterio no queda confirmado para todo el sitio.
- **Espaciado del texto (1.4.12):** pendiente de prueba con los valores de usuario requeridos: interlineado 1,5; espacio entre párrafos 2 veces el tamaño de letra; espaciado entre letras 0,12 veces y entre palabras 0,16 veces el tamaño de letra. El CSS base usa interlineado 1,6 en el cuerpo y 1,7 en párrafos de contenido, pero esto por sí solo no confirma que la página soporte esos ajustes sin pérdida.
- **Tamaño mínimo de objetivo (2.5.8):** revisión por muestreo de CSS: el botón de menú es de 42 × 42 px, los enlaces sociales llegan a 26 × 26 px en reglas responsivas y los controles principales de formulario tienen altura mínima de 44–48 px. Los ejemplos revisados superan 24 × 24 CSS px; falta medir todos los objetivos interactivos y comprobar las excepciones de separación del criterio. Por tanto, el criterio queda pendiente de verificación completa.

WCAG 2.2 AA no establece un tamaño mínimo general de fuente ni exige 44 × 44 px para todos los objetivos; el mínimo de 2.5.8 es 24 × 24 CSS px, sujeto a excepciones. El tamaño 44 × 44 px corresponde al criterio AAA 2.5.5.
