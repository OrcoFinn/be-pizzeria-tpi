# Diseño de base de datos – Sistema de pedidos de pizzería

## 1. Dominio elegido

Sistema de pedidos online para una pizzería, que permite a usuarios registrados consultar el catálogo de pizzas y realizar pedidos para retirar por el local. Los pagos se realizan en efectivo al momento del retiro.

## 2. Modelo de datos

La base de datos se llama `pizzeria` y está compuesta por cuatro colecciones:

- `users`: almacena los usuarios registrados y sus roles.
- `categories`: almacena las categorías de pizzas.
- `products`: almacena las pizzas disponibles en el catálogo.
- `orders`: almacena los pedidos realizados por los clientes.

### Diagrama de colecciones

![Diagrama de la base de datos](./diagrama.png)

### Colección `users`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador del usuario |
| `nombre` | String | Nombre |
| `apellido` | String | Apellido |
| `email` | String | Correo electrónico único |
| `password` | String | Contraseña almacenada como hash |
| `telefono` | String | Teléfono de contacto |
| `rol` | String | Rol: `cliente` o `admin` |
| `activo` | Boolean | Indica si el usuario está activo |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

### Colección `categories`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador de la categoría |
| `nombre` | String | Nombre de la categoría |
| `descripcion` | String | Descripción |
| `activa` | Boolean | Indica si está habilitada |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

### Colección `products`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador del producto |
| `nombre` | String | Nombre de la pizza |
| `descripcion` | String | Descripción |
| `ingredientes` | Array de String | Ingredientes de la pizza |
| `categoriaId` | ObjectId | Referencia a `categories` |
| `tamanios` | Array de objetos | Tamaños y precios disponibles |
| `imagen` | String | Imagen del producto (opcional) |
| `disponible` | Boolean | Indica si se puede comprar |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

Cada objeto de `tamanios` contiene:

- `nombre`: String. Puede ser `Mediana` o `Grande`.
- `precio`: Number. Precio correspondiente al tamaño.

### Colección `orders`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador del pedido |
| `usuarioId` | ObjectId | Referencia a `users` |
| `productos` | Array de objetos | Productos incluidos en el pedido |
| `total` | Number | Importe total |
| `estado` | String | Estado actual del pedido |
| `metodoPago` | String | Método de pago: `efectivo` |
| `estadoPago` | String | Estado del pago |
| `historialEstados` | Array de objetos | Historial de cambios de estado |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

Cada objeto dentro de `productos` contiene:

- `productoId`: ObjectId. Referencia al producto original.
- `nombre`: String. Nombre de la pizza al momento de la compra.
- `tamanio`: String. Tamaño seleccionado.
- `cantidad`: Number. Cantidad solicitada.
- `precioUnitario`: Number. Precio al momento de la compra.
- `subtotal`: Number. Resultado de precio por cantidad.

Cada objeto dentro de `historialEstados` contiene:

- `estado`: String. Estado al que pasó el pedido.
- `fecha`: Date. Fecha del cambio.
- `actualizadoPor`: ObjectId. Referencia al administrador que realizó el cambio. Puede ser `null` para el estado inicial.

Los estados posibles de un pedido son: `pendiente`, `confirmado`, `en_preparacion`, `listo_para_retirar`, `retirado` y `cancelado`.

Los estados del pago son `pendiente` y `pagado`.

## 3. Relaciones entre colecciones

### Usuarios y pedidos – relación 1:N

Un usuario puede realizar varios pedidos, pero cada pedido pertenece a un único usuario.

La relación se establece mediante el campo `usuarioId` de la colección `orders`, que referencia al `_id` de `users`.

### Categorías y productos – relación 1:N

Una categoría puede contener varios productos, pero cada producto pertenece a una categoría.

La relación se establece mediante el campo `categoriaId` de la colección `products`, que referencia al `_id` de `categories`.

### Productos y pedidos – relación N:M

Un pedido puede incluir varios productos y un mismo producto puede aparecer en diferentes pedidos.

Esta relación se representa mediante el array `productos` embebido en `orders`. Cada elemento conserva el `productoId` para identificar el producto original.

## 4. Justificación de datos embebidos y referenciados

Se utilizaron referencias para relacionar entidades que tienen existencia independiente y pueden participar en múltiples operaciones.

- **Users y Orders:** se utiliza una referencia porque un usuario puede realizar muchos pedidos. No es conveniente duplicar los datos personales del usuario en cada pedido.
- **Categories y Products:** se utiliza una referencia porque las categorías pueden agrupar muchos productos y administrarse independientemente.

Se utilizaron documentos embebidos para datos que pertenecen a una entidad y normalmente se consultan junto con ella.

- **Tamaños dentro de Products:** los tamaños y precios pertenecen a cada pizza y no necesitan administrarse como una colección independiente.
- **Productos dentro de Orders:** se guarda una copia del nombre, tamaño y precio al momento de realizar la compra. Esto permite conservar la información histórica aunque posteriormente cambien los precios del catálogo.
- **HistorialEstados dentro de Orders:** se almacena junto al pedido porque permite consultar todos sus cambios de estado en un mismo documento.

## 5. Índices propuestos

Se proponen los siguientes índices para mejorar las consultas más frecuentes:

| Colección | Índice | Finalidad |
|---|---|---|
| `users` | `email` (único) | Evitar registros con correos duplicados y facilitar el inicio de sesión |
| `products` | `categoriaId` | Buscar pizzas por categoría |
| `products` | `disponible` | Consultar productos habilitados para la venta |
| `orders` | `usuarioId` | Consultar los pedidos de un cliente |
| `orders` | `estado` | Filtrar pedidos según su estado |
| `orders` | `createdAt` | Ordenar pedidos por fecha |

También se pueden implementar índices compuestos en `orders` para consultar los pedidos de un usuario ordenados por fecha y para filtrar los pedidos por estado y fecha.

## 6. Reglas y validaciones del sistema

- El registro es obligatorio para realizar pedidos.
- El correo electrónico debe ser único.
- Las contraseñas deben almacenarse mediante un hash, nunca en texto plano.
- Los usuarios pueden tener los roles `cliente` o `admin`.
- Solo los administradores pueden gestionar el catálogo y actualizar los estados de los pedidos.
- No se pueden comprar productos que no estén disponibles.
- Los tamaños permitidos son únicamente `Mediana` y `Grande`.
- Las cantidades deben ser números enteros mayores que cero.
- Los precios no pueden ser negativos.
- El total del pedido debe calcularse y validarse desde el backend.
- El método de pago disponible es efectivo y se registra como pagado al recibir el dinero durante el retiro.
- Cada modificación del estado debe registrarse en el historial, indicando la fecha y el administrador responsable.

## 7. Documentos JSON de ejemplo

Se incluyen archivos JSON con documentos de ejemplo para cada colección:

- `users.json`
- `categories.json`
- `products.json`
- `orders.json`

Estos archivos representan datos de prueba para visualizar la estructura de los documentos y las referencias entre colecciones.

## 8. Consideraciones de implementación

La base de datos se implementará utilizando MongoDB y Mongoose, con un backend desarrollado en Node.js y Express.

Los identificadores de las referencias se manejarán como `ObjectId` y las fechas como `Date` en los modelos de Mongoose.

La validación de datos, los permisos según el rol del usuario y la gestión de los estados de los pedidos se realizarán desde el backend.