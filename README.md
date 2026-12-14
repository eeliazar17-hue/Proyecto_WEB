# Deakachi

Proyecto de HTML y CSS. Es la web de una tienda de ropa ancha que se llama Deakachi. En la web se pueden ver las prendas con su tipo, su precio y la valoración de los clientes, y también hacer pedidos.

Está hecha solo con HTML y CSS, sin JavaScript ni librerías.

## Páginas

- **Inicio** (`index.html`): un carrusel con algunas prendas, qué es la tienda, cómo hacer un pedido, lo más vendido y un vídeo corto sobre cómo llevar ropa ancha.
- **Catálogo** (`paginas/Catalogo.html`): las 37 prendas en tarjetas, separadas en camisetas, sudaderas y pantalones. Hay 2 destacadas y todas tienen botón de comprar.
- **Sudadera Stellar** (`paginas/Sudadera.html`): ficha de la primera prenda destacada, con tabla de tallas, vídeo y enlaces.
- **Jeans baggy** (`paginas/Vaqueros.html`): ficha de la segunda prenda destacada.
- **Comprar** (`paginas/comprar/`): una página por prenda. Al darle a "Comprar" en una tarjeta, la prenda ya sale puesta con su foto y su precio, y solo hay que elegir la talla y rellenar los datos.
- **Hacer un pedido** (`paginas/Pedido.html`): formulario general donde se elige la prenda de una lista.
- **Contacto** (`paginas/Contacto.html`): formulario con validación.
- **Mensaje enviado** y **Pedido recibido** (`paginas/Gracias.html` y `paginas/PedidoRecibido.html`): salen después de enviar cada formulario.

## Formularios

Los formularios de contacto y de pedido mandan lo que escribe el cliente al correo de la tienda con [FormSubmit](https://formsubmit.co/). Solo hay que poner su dirección en el `action` del formulario, así que sigue siendo HTML.

- La primera vez que se envía un formulario, FormSubmit manda un correo para activarlo. Hasta que no se activa no llega nada.
- No funcionan abriendo el archivo desde el ordenador, solo con la web subida.
- En las páginas de comprar se puede pagar con tarjeta o PayPal: el botón "Pagar ahora" lleva a la página segura de PayPal con la prenda, la talla, la cantidad y el precio ya puestos. Al terminar vuelve a `paginas/PagoHecho.html`. La tarjeta se escribe en PayPal, nunca en esta web.
- Si el cliente elige contra reembolso, el pedido llega por FormSubmit y paga al repartidor.
- En el pedido solo salen las tallas de la prenda elegida (XS-XL para camisetas y sudaderas, 36-44 para pantalones). Lo hace el CSS con `:has()`.

## Carpetas

- `css/` la hoja de estilos
- `img/` el logo y las fotos del carrusel (en `img/carrusel/`)
- `paginas/` todas las páginas menos el inicio

## Elementos originales

- Carrusel en la portada hecho solo con CSS: cada foto tiene un radio escondido y con `:checked` se coloca la elegida en el centro y las demás a los lados, más pequeñas. Se mueve con las flechas, con los puntos o pinchando en una foto.
- Barra azul arriba del todo con los envíos y las devoluciones.
- Menú desplegable "Destacados" hecho solo con CSS (`:hover`).
- La cabecera se queda fija arriba al bajar (`position: sticky`).
- Tallas que cambian según la prenda que eliges en el pedido (`:has()`).
- Etiquetas en las tarjetas: Nuevo, Oferta (con el precio de antes tachado) y Destacado.
- Valoraciones con estrellas.
- Botón "Comprar" en todas las prendas, siempre abajo de la tarjeta aunque el nombre ocupe más.
- Botones para saltar a cada categoría del catálogo.
- Botón redondo para volver arriba.
- En los formularios sale un mensaje en rojo o en verde según si está todo bien o no, y el botón de enviar se pone gris si falta algo.
- Las filas de las tablas cambian de color al pasar el ratón.
- Transiciones suaves: las cajas del inicio y el botón de volver arriba suben un poco, los botones cambian de color poco a poco y las fotos del carrusel se deslizan al cambiar.

## Ver la web

https://eeliazar17-hue.github.io/Proyecto_WEB/
