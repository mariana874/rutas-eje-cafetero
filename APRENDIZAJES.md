# Aprendizajes · Rutas del Eje

**Aprendiz:** Mariana Serna Ocampo

## Issue #1 · G1 Guía de estilo

1. Definir los colores en `:root` permite ajustar la marca en un solo lugar. Por ejemplo, el verde del precio y de los filtros sale de `--eje-primario`.
2. «Ver rutas» es un botón `.btn-primary`. Su fondo sale de `--bs-btn-bg`, que en ese bloque apunta a `var(--eje-primario)`. El botón lee esa variable propia del componente.
3. Si Bootstrap se carga después de mi hoja, sus reglas de igual especificidad pueden reemplazar las mías. Dejé `estilos.css` al final para que prevalezcan las personalizaciones.

[Variables CSS de Bootstrap](https://getbootstrap.com/docs/5.3/customize/css-variables/) · [Variables de botones](https://getbootstrap.com/docs/5.3/components/buttons/#variables)

## Issue #2 · G2 Componentes

1. Bootstrap usa `data-bs-target="#menu"` para encontrar el elemento con `id="menu"` y alternar su estado al pulsar el botón.
2. El valor de `aria-expanded` pasa a `true` cuando el menú se abre y a `false` cuando se cierra. Así el lector de pantalla puede comunicar el estado del menú.
3. El texto visible puede ser «Café», pero el atributo debe ser `data-tipo="cafe"`: el filtro compara ese valor con el tipo guardado en los datos.

[Navbar de Bootstrap](https://getbootstrap.com/docs/5.3/components/navbar/#responsive-behaviors) · [MDN: aria-pressed](https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Attributes/aria-pressed)

## Issue #3 · G3 Datos → tarjetas

| Expresión | Predicción | Resultado |
|---|---|---|
| Multiplicar `[1, 2, 3]` por 10 con `map()` | `[10, 20, 30]` | `[10, 20, 30]` |
| Unir `['a', 'b', 'c']` con `join('')` | `abc` | `abc` |
| Unir las mismas letras con `join(' - ')` | `a - b - c` | `a - b - c` |
| Obtener los nombres con `rutas.map((r) => r.nombre).length` | `11` | `11` |

Si asigno el arreglo de tarjetas directamente a `innerHTML`, se convierte en texto con comas. `join('')` pega las tarjetas sin separadores. Las comillas invertidas permiten escribir la plantilla en varias líneas y `${ruta.nombre}` inserta el nombre de la ruta en su lugar.

[MDN: map()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/map) · [MDN: join()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/join)

## Issue #4 · G4 Filtros y eventos

1. El filtro de café devuelve dos rutas y el arreglo original conserva sus once elementos. `filter()` crea un arreglo con las coincidencias.
2. Al pulsar Cultura, el evento `click` guarda `cultura` en `estado.tipo` y actualiza el estado de los botones. Luego `aplicarFiltros()` llama a `filtrarPorTipo()`, combina el resultado con la búsqueda y pasa la lista a `pintarRutas()`.
3. El evento `input` actualiza la lista mientras escribo. En un campo de texto, `change` normalmente se dispara al confirmar la edición, por ejemplo al salir del campo con Tab.

[MDN: filter()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) · [MDN: input](https://developer.mozilla.org/es/docs/Web/API/Element/input_event)

## Reto · Ordenar rutas

1. Copio el arreglo con `[...lista]` antes de ordenar porque `sort()` cambia el orden del arreglo que recibe. La prueba de inmutabilidad guarda los identificadores, llama a la función y comprueba que el arreglo original siga en el mismo orden.
2. En `a.precio - b.precio`, un resultado negativo deja a `a` primero, cero indica un empate y un resultado positivo deja a `b` primero.
3. La prueba de precios comprueba que las rutas gratuitas queden al inicio y que cada precio sea igual o mayor que el anterior. Fallaría si se invierte la resta del comparador.

[MDN: sort()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) · [MDN: localeCompare()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/String/localeCompare)
