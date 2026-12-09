[README (1).md](https://github.com/user-attachments/files/36070629/README.1.md)

# NA-BI · Pedidos Digitales

Aplicación web de pedidos para **NA-BI Restaurante Coreano**, un restaurante de demostración ubicado en Huánuco, Perú. El cliente revisa el menú, arma su pedido y genera un resumen con un mensaje listo para enviar por WhatsApp. La empresa, por su parte, entra con una clave a un panel donde gestiona pedidos, productos y ajustes.

Todo el proyecto vive en un único archivo `index.html`, sin dependencias de instalación ni servidor, de modo que basta con abrirlo en el navegador para verlo funcionando.

> **Aviso:** es una demostración. Los productos, precios, teléfonos y pedidos son ficticios, no se procesan pagos y no se envía ningún pedido a sistemas externos.

## Vista general

La interfaz sigue un estilo inspirado en el papel hanji, con fondo crema y acentos en rojo gochujang, y respeta automáticamente el modo claro u oscuro del dispositivo. Se adapta a pantallas de teléfono, que es donde la mayoría de los clientes harán su pedido, y también funciona bien en computadora.

## Funcionalidades

### Para el cliente

El menú está organizado en cuatro categorías: comida coreana, corn dogs, bebidas y postres, y se puede filtrar con un toque. Cada plato muestra su foto, descripción, precio y disponibilidad. Los corn dogs permiten elegir relleno y cobertura, y algunas opciones suman un costo adicional que se refleja de inmediato en el precio unitario.

Al agregar productos aparece una barra inferior con el resumen del pedido. Desde allí se abre el carrito, donde se ajustan las cantidades y se ingresan los datos del cliente: nombre, celular peruano de nueve dígitos, modalidad (recojo en local o entrega a domicilio) y forma de pago. El total se calcula solo, aplicando el descuento y el costo de envío según los ajustes vigentes.

Si el cliente elige pagar con Yape, la app muestra el número, el titular y el código QR configurados, y solicita el código de operación del comprobante. Al confirmar, se registra el pedido con un código correlativo (por ejemplo `NB-0001`) y se ofrece un botón que prepara el mensaje en WhatsApp. Nada se envía hasta que la persona abre WhatsApp y lo confirma.

### Para la empresa

Se accede desde el botón **Acceso empresa** o directamente con la dirección `index.html#admin`. El panel tiene tres secciones:

| Sección | Qué permite hacer |
|---|---|
| Pedidos | Ver el historial con estadísticas (cantidad de pedidos, importe acumulado y total entregado), cambiar el estado entre Pendiente, En preparación y Entregado, confirmar pagos de Yape, abrir el detalle, preparar el mensaje de confirmación por WhatsApp y eliminar pedidos. |
| Productos | Agregar, editar y eliminar productos, marcarlos como disponibles o agotados, y subir una foto real o indicar la ruta de una imagen. |
| Ajustes | Definir el costo de envío, el porcentaje y el monto mínimo del descuento, el número de WhatsApp, la clave del panel, y los datos de Yape (número, titular y código QR). También permite cargar tres pedidos de ejemplo o restablecer todos los datos de demostración. |

## Cómo usarlo

No hace falta instalar nada. Descarga o clona el repositorio y abre el archivo en el navegador:

```bash
git clone https://github.com/<tu-usuario>/<tu-repositorio>.git
cd <tu-repositorio>
```

Después abre `index.html` con doble clic, o sírvelo con cualquier servidor estático si prefieres:

```bash
python3 -m http.server 8000
```

y entra a `http://localhost:8000`.

### Publicarlo con GitHub Pages

Como es un sitio estático, puedes publicarlo gratis. En tu repositorio ve a **Settings**, luego a **Pages**, elige la rama principal como origen y guarda. En unos minutos GitHub te dará una dirección pública donde la app estará disponible.

## Valores iniciales de demostración

| Ajuste | Valor |
|---|---|
| Clave del panel | `1234` |
| Costo de envío | S/ 5.00 |
| Descuento | 10 % en pedidos desde S/ 80.00 |
| WhatsApp | `51999000111` |
| Yape | `999000111` (NA-BI Restaurante, demo) |

Todos estos valores se pueden cambiar desde la sección **Ajustes** del panel. Antes de usar la app con un negocio real, conviene cambiar la clave y los números de contacto.

## Estructura del proyecto

```
.
├── index.html      # Aplicación completa (HTML, CSS y JavaScript)
├── fotos/          # Opcional: fotos de los productos en formato .jpg
└── README.md
```

Las fotos del menú ya vienen incrustadas dentro de `index.html`, por lo que la app se ve completa aunque la carpeta `fotos/` no exista. Si deseas reemplazarlas por tus propias imágenes, puedes subirlas desde el panel o colocar archivos `.jpg` en `fotos/` con los nombres que usa la app, como `bibimbap.jpg`, `tteokbokki.jpg` o `corndog.jpg`.

## Tecnologías

La aplicación está hecha con HTML, CSS y JavaScript puro, sin frameworks ni librerías externas. Lo único que se carga desde internet son las tipografías **Black Han Sans** y **Noto Sans KR** de Google Fonts, y la app mantiene una alternativa del sistema si no se pueden descargar. Los datos se guardan con `localStorage` bajo la clave `nabi-v2`.

## Limitaciones conocidas

Los datos se almacenan únicamente en el navegador donde se usa la app. Esto significa que un pedido hecho desde el teléfono de un cliente no llega al panel de la empresa en otro dispositivo, y que borrar los datos del navegador elimina los pedidos registrados. Para un uso real haría falta un servidor y una base de datos.

La clave del panel solo oculta la sección de administración y no constituye seguridad real, porque vive en el mismo navegador y puede consultarse desde las herramientas de desarrollo. Del mismo modo, la confirmación de pagos de Yape es manual: la app guarda el código de operación, pero la empresa debe verificarlo por su cuenta.

## Posibles mejoras

Un siguiente paso natural sería conectar la app a un servicio de respaldo, por ejemplo una base de datos en la nube, para que los pedidos lleguen en tiempo real al panel de la empresa. También se podría agregar autenticación real, notificaciones por pedido nuevo y un historial de ventas exportable.

## Licencia

Define aquí la licencia que prefieras para tu proyecto, por ejemplo MIT. Si aún no has elegido una, GitHub te permite agregarla desde el botón **Add file** al crear un archivo llamado `LICENSE`.
