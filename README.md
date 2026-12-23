# Casa Potto: tienda en línea

Página web de Casa Potto con carrito de compras. El cliente agrega productos al cesto, elige la sucursal y envía el pedido por WhatsApp.

## Cambiar productos y precios

Todo sale del archivo **`productos.xlsx`**:

1. Descarga `productos.xlsx` (ábrelo y pulsa el botón de descarga).
2. Edítalo en Excel. En la hoja **Instrucciones** se explica cada columna.
3. En GitHub pulsa **Add file > Upload files**, arrastra el archivo con el mismo nombre y pulsa **Commit changes**.
4. En 1 o 2 minutos la página muestra los cambios.

- Para ocultar un producto agotado, pon **No** en la columna *Activo*.
- Para agregar un producto, añade una fila con un **ID** nuevo.
- Para poner una foto, súbela a la carpeta `fotos` y escribe su nombre en la columna *Foto*.

## Archivos

- `index.html`: la página.
- `productos.xlsx`: catálogo y precios.
- `fotos/`: fotos de productos.
- `js/xlsx.mini.min.js`: librería SheetJS (Apache 2.0) que lee el Excel en el navegador.
