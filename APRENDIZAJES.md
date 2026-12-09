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
