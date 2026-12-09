# Ferretería Norte — catálogo demostrativo

Catálogo web de una ferretería ficticia de una sola sucursal en **Santo Domingo, República Dominicana**. Muestra **15 artículos** en **6 departamentos**, cada uno con **código de producto**, **precio en DOP con ITBIS incluido** y una ficha con especificaciones. El buscador filtra las tarjetas por nombre, código o categoría y resalta las coincidencias.

Abre `index.html` directamente en el navegador. No necesita servidor ni compilación.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `index.html` | Página completa: HTML estático, CSS y JavaScript en un solo archivo. |
| `img/*.jpg` | 15 fotografías normalizadas a 720 px de lado mayor (unos 715 KB en total). |
| `img/credits.json` | Título, autor, licencia y página de origen de cada foto. |
| `tests/behavior.mjs` | 47 pruebas de comportamiento con Chrome real. |
| `tests/shots.mjs` | Capturas por sección y del diálogo para revisión visual. |
| `package.json` | Atajos `npm test` y `npm run qa`. |

## Buscador

- **Sin acentos y sin mayúsculas:** `extension` encuentra “Extensión”, `plomeria` encuentra “Plomería”.
- **Varias palabras con Y lógica:** `cinta teflon` solo deja los artículos que cumplen ambas.
- **Campos indexados:** nombre, código, departamento, palabras clave, presentación y precio.
- **Resaltado:** las coincidencias se marcan con `<mark>` en el nombre y en el código. El resaltado conserva la tilde original.
- **Chips de departamento:** se combinan con el texto buscado (categoría **y** consulta).
- **Estado accesible:** el contador usa `role="status"`, anuncia resultados y el estado vacío ofrece reiniciar.
- **URL compartible:** `?q=taladro&cat=herramientas` restaura búsqueda y categoría al cargar.
- **Atajos:** `/` enfoca el buscador; `Escape` limpia la consulta cuando el campo tiene texto.
- **Sin JavaScript:** las 15 tarjetas, códigos y precios siguen visibles; solo se pierden filtros y ficha.

La búsqueda se hace en memoria sobre 15 artículos, sin peticiones de red ni backend.

## Cómo editar el catálogo

Cada producto es un `<button class="card">` dentro de su sección. Los datos viven en atributos `data-*`:

```html
<button class="card" type="button" data-open
  data-code="FER-1001" data-cat="herramientas" data-name="Martillo de uña 16 oz"
  data-price="$289" data-unit="pieza" data-unit-long="Precio por pieza"
  data-keywords="martillo carpintero clavar extraer uña"
  data-img="img/martillo.jpg" data-img-w="720" data-img-h="540"
  data-img-alt="Martillo de uña con cabeza de acero y mango bicolor"
  data-desc="…"
  data-specs='[["Peso","16 oz (454 g)"],["Mango","Fibra de vidrio"]]'>
```

`data-specs` es JSON y va entre comillas simples porque contiene comillas dobles. Al añadir o quitar productos hay que actualizar también:

1. `data-total` y el contador visible de la sección.
2. El número del chip del departamento.
3. Los totales del encabezado (15 artículos) y el estado inicial (`15 artículos`).
4. La lista de créditos del pie si se usa una foto nueva.

## Diseño

- Paleta de papel cálido, tinta y óxido (`#b23a0b`), con cuadrícula de plano en el encabezado.
- Tipografía **Archivo** para títulos y texto, **JetBrains Mono** para códigos y cifras.
- Tarjetas con imagen 4:3, código en cápsula y precio destacado; el pie de cada tarjeta alinea precios entre filas.
- Ficha en `<dialog>` nativo con imagen, descripción, tabla de especificaciones y llamada telefónica.
- Un solo tema claro, contraste AA verificado, foco visible, enlace para saltar al catálogo y respeto a `prefers-reduced-motion`.
- En móvil la búsqueda queda fija arriba; los chips pasan debajo y se acomodan en varias líneas.

## Pruebas

```powershell
cd C:\Users\Saitama\proyectos\ferreteria
npm install
npm test
```

Última ejecución: **47/47 pruebas correctas** en Chrome. Incluyen una comprobación de localización: `lang="es-DO"`, sin el país ni la moneda ni el impuesto anteriores, con «ITBIS», «DOP», «República Dominicana» y teléfono `+1 809`. Cubren datos visibles, carga de imágenes, búsqueda con y sin acentos, código, varias palabras, chips, estado vacío, URL, ficha, foco, atajo `/`, 320 px y errores de consola. Una prueba abre las 15 fichas y comprueba que el diálogo inicia en `scrollTop: 0` y que la foto se muestra completa con `object-fit: contain`, sin recortes ni desbordes.

Para regenerar las capturas:

```powershell
node tests/shots.mjs index.html .qa\shots
```

La QA objetiva del entorno (contraste, desborde, recorte, tamaños y animaciones) se ejecuta con:

```powershell
npm run qa
```

Última ejecución: sin hallazgos en 1440×900 y 390×844. La revisión con el VLM local no fue posible: `qwen2.5vl:3b` devolvió `prediction aborted, token repeat limit reached` incluso con una sola foto pequeña.

## Límites honestos

- **Es una demostración:** la sucursal, la dirección, el teléfono, los precios y las existencias son ficticios.
- **No hay carrito, pagos, inventario ni backend.** “Apartar por teléfono” es un enlace `tel:`; no reserva nada de verdad.
- **Fotos de referencia:** provienen de Wikimedia Commons y conservan sus licencias (CC0, CC BY y CC BY-SA). Los créditos están en el pie y en `img/credits.json`. Algunas pueden no coincidir con el modelo exacto del mostrador.
- **Dependencia de red:** las fuentes se cargan de Google Fonts. Sin internet se usa la fuente del sistema y el diseño sigue funcionando.
- **Sin generación de imágenes:** no se instaló ningún modelo de difusión; las fotos son reales y licenciadas.
- **URL en `file://`:** algunos navegadores bloquean `history.replaceState` en archivos locales. El filtrado funciona igual, pero el estado no se refleja en la barra de direcciones. Para probarlo, sirve la carpeta con `python -m http.server 8080` y abre `http://localhost:8080`.

## Créditos

Las 15 fotografías, con autor, licencia y enlace a su página de Commons, están listadas en el pie de la página y en `img/credits.json`. Los textos, precios y el nombre “Ferretería Norte” son inventados para esta demostración.

