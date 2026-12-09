# Aprendizajes · Rutas del Eje

**Aprendiz:** Mariana Serna Ocampo

## Issue #1 · G1 Guía de estilo

1. Definir los colores en `:root` permite ajustar la marca en un solo lugar. Por ejemplo, el verde del precio y de los filtros sale de `--eje-primario`.
2. «Ver rutas» es un botón `.btn-primary`. Su fondo sale de `--bs-btn-bg`, que en ese bloque apunta a `var(--eje-primario)`. El botón lee esa variable propia del componente.
3. Si Bootstrap se carga después de mi hoja, sus reglas de igual especificidad pueden reemplazar las mías. Dejé `estilos.css` al final para que prevalezcan las personalizaciones.

[Variables CSS de Bootstrap](https://getbootstrap.com/docs/5.3/customize/css-variables/) · [Variables de botones](https://getbootstrap.com/docs/5.3/components/buttons/#variables)
