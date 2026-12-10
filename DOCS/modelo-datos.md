# Diseño de base de datos – Sistema de pedidos de pizzería

## 1. Dominio elegido

Sistema de pedidos online para una pizzería, que permite a usuarios registrados consultar el catálogo de pizzas y realizar pedidos para retirar por el local. Los pagos se realizan en efectivo al momento del retiro.

## 2. Modelo de datos

La base de datos se llama `pizzeria` y está compuesta por cuatro colecciones:

- `users`: almacena los usuarios registrados y sus roles.
- `categorias`: almacena las categorías de pizzas.
- `productos`: almacena las pizzas disponibles en el catálogo.
- `pedidos`: almacena los pedidos realizados por los clientes.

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

### Colección `categorias`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador de la categoría |
| `nombre` | String | Nombre de la categoría |
| `descripcion` | String | Descripción |
| `activa` | Boolean | Indica si está habilitada |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

### Colección `productos`

| Campo | Tipo | Descripción |
|---|---|---|
| `_id` | ObjectId | Identificador del producto |
| `nombre` | String | Nombre de la pizza |
| `descripcion` | String | Descripción |
| `ingredientes` | Array de String | Ingredientes de la pizza |
| `categoriaId` | ObjectId | Referencia a `categorias` |
| `tamanios` | Array de objetos | Tamaños y precios disponibles |
| `imagen` | String | Imagen del producto (opcional) |
| `disponible` | Boolean | Indica si se puede comprar |
| `createdAt` | Date | Fecha de creación |
| `updatedAt` | Date | Fecha de última modificación |

Cada objeto de `tamanios` contiene:

- `nombre`: String. Puede ser `Mediana` o `Grande`.
- `precio`: Number. Precio correspondiente al tamaño.

### Colección `pedidos`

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

- `productoId`: ObjectId. Referencia al producto original en `productos`.
- `nombre`: String. Nombre de la pizza al momento de la compra.
- `tamanio`: String. Tamaño seleccionado.
- `cantidad`: Number. Cantidad solicitada.
- `precioUnitario`: Number. Precio al momento de la compra.
- `subtotal`: Number. Resultado de precio por cantidad.

Cada objeto dentro de `historialEstados` contiene:

- `estado`: String. Estado al que pasó el pedido.
- `fecha`: Date. Fecha del cambio.
- `actualizadoPor`: ObjectId. Referencia al administrador de `users` que realizó el cambio. Es `null` en el estado inicial (`pendiente`), porque lo genera el cliente al crear el pedido.

Los estados posibles de un pedido son: `pendiente`, `confirmado`, `en_preparacion`, `listo_para_retirar`, `retirado` y `cancelado`.

Los estados del pago son `pendiente` y `pagado`.

## 3. Relaciones entre colecciones

### Categorías y productos – relación 1:N

Una categoría puede contener varios productos, pero cada producto pertenece a una categoría.

La relación se establece mediante el campo `categoriaId` de la colección `productos`, que referencia al `_id` de `categorias`.

### Usuarios y pedidos – relación 1:N

Un usuario puede realizar varios pedidos, pero cada pedido pertenece a un único usuario.

La relación se establece mediante el campo `usuarioId` de la colección `pedidos`, que referencia al `_id` de `users`.

### Productos y pedidos – relación N:M

Un pedido puede incluir varios productos y un mismo producto puede aparecer en diferentes pedidos.

Esta relación se representa mediante el array `productos` embebido en `pedidos`. Cada elemento conserva el `productoId`, que referencia al `_id` de `productos`.

### Administradores e historial de estados – relación 1:N

Un administrador puede registrar muchos cambios de estado, y cada cambio lo registra un único administrador.

La relación se establece mediante el campo `historialEstados.actualizadoPor` de la colección `pedidos`, que referencia al `_id` de un usuario con rol `admin`.

## 4. Justificación de datos embebidos y referenciados

Se utilizaron referencias para relacionar entidades que tienen existencia independiente y pueden participar en múltiples operaciones.

- **Categorías y productos:** se utiliza una referencia porque una misma categoría agrupa muchos productos y se administra de forma independiente. Si cambia el nombre o la descripción de una categoría, se actualiza en un solo documento y no en cada producto.
- **Usuarios y pedidos:** se utiliza una referencia porque un usuario puede realizar muchos pedidos. No es conveniente duplicar los datos personales del usuario en cada pedido.
- **Administradores en el historial:** se guarda solo el `_id` del administrador para saber quién hizo cada cambio sin duplicar sus datos.

Se utilizaron documentos embebidos para datos que pertenecen a una entidad y normalmente se consultan junto con ella.

- **Tamaños dentro de productos:** los tamaños y precios pertenecen a cada pizza y no necesitan administrarse como una colección independiente.
- **Productos dentro de pedidos:** se guarda una copia del nombre, tamaño y precio al momento de realizar la compra. Esto permite conservar la información histórica aunque posteriormente cambien los precios del catálogo.
- **Historial de estados dentro de pedidos:** se almacena junto al pedido porque permite consultar todos sus cambios de estado en un mismo documento.

## 5. Índices propuestos

Se proponen los siguientes índices para mejorar las consultas más frecuentes:

| Colección | Índice | Finalidad |
|---|---|---|
| `users` | `email` (único) | Evitar registros con correos duplicados y facilitar el inicio de sesión |
| `categorias` | `nombre` (único) | Evitar categorías repetidas |
| `productos` | `categoriaId` | Buscar pizzas por categoría |
| `productos` | `disponible` | Consultar productos habilitados para la venta |
| `pedidos` | `usuarioId` | Consultar los pedidos de un cliente |
| `pedidos` | `estado` | Filtrar pedidos según su estado |
| `pedidos` | `createdAt` | Ordenar pedidos por fecha |

También se pueden implementar índices compuestos en `pedidos`: `{ usuarioId, createdAt }` para consultar los pedidos de un usuario ordenados por fecha, y `{ estado, createdAt }` para filtrar los pedidos por estado y fecha.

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

Los documentos están escritos en formato MongoDB Extended JSON: los identificadores se expresan como `{ "$oid": "..." }` (tipo ObjectId) y las fechas como `{ "$date": "..." }` (tipo Date). Así se pueden importar directamente con `mongoimport --jsonArray` conservando los tipos.

Las referencias son consistentes entre colecciones:

- Usuarios: `...0001` es el administrador; `...0002` y `...0003` son clientes.
- Cada `categoriaId` de `productos` existe en `categorias`.
- Cada `usuarioId` y `productoId` de `pedidos` existe en `users` y `productos`.
- Cada `actualizadoPor` del historial corresponde al administrador.
- Los precios, subtotales y totales de los pedidos coinciden con los precios del catálogo.

Los mismos documentos están también en archivos separados dentro de esta carpeta: `users.json`, `categorias.json`, `productos.json` y `pedidos.json`.

### `users`

```json
[
  {
    "_id": { "$oid": "6750a1000000000000000001" },
    "nombre": "Nicolas",
    "apellido": "Corcos",
    "email": "admin@pizzeria.com",
    "password": "$2b$10$hashDeEjemploAdmin0000000000000000000000000000000000",
    "telefono": "1168569021",
    "rol": "admin",
    "activo": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750a1000000000000000002" },
    "nombre": "Juan",
    "apellido": "Perez",
    "email": "juan@pizzeria.com",
    "password": "$2b$10$hashDeEjemploJuan00000000000000000000000000000000000",
    "telefono": "1168569022",
    "rol": "cliente",
    "activo": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750a1000000000000000003" },
    "nombre": "Maria",
    "apellido": "Gomez",
    "email": "maria@pizzeria.com",
    "password": "$2b$10$hashDeEjemploMaria0000000000000000000000000000000000",
    "telefono": "1168569023",
    "rol": "cliente",
    "activo": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  }
]
```

### `categorias`

```json
[
  {
    "_id": { "$oid": "6750c2000000000000000001" },
    "nombre": "Clásicas",
    "descripcion": "Pizzas tradicionales",
    "activa": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750c2000000000000000002" },
    "nombre": "Especiales",
    "descripcion": "Pizzas con ingredientes y combinaciones únicas",
    "activa": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750c2000000000000000003" },
    "nombre": "Veganas",
    "descripcion": "Pizzas elaboradas con ingredientes de origen vegetal",
    "activa": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  }
]
```

### `productos`

```json
[
  {
    "_id": { "$oid": "6750d3000000000000000001" },
    "nombre": "Muzzarella",
    "descripcion": "Pizza clásica con salsa de tomate, mozzarella y aceitunas",
    "ingredientes": ["Salsa de tomate", "Mozzarella", "Aceitunas", "Orégano"],
    "categoriaId": { "$oid": "6750c2000000000000000001" },
    "tamanios": [
      { "nombre": "Mediana", "precio": 12000 },
      { "nombre": "Grande", "precio": 16000 }
    ],
    "disponible": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750d3000000000000000002" },
    "nombre": "Napolitana",
    "descripcion": "Pizza con mozzarella, tomate en rodajas y ajo",
    "ingredientes": ["Salsa de tomate", "Mozzarella", "Tomate", "Ajo", "Orégano"],
    "categoriaId": { "$oid": "6750c2000000000000000001" },
    "tamanios": [
      { "nombre": "Mediana", "precio": 13500 },
      { "nombre": "Grande", "precio": 18000 }
    ],
    "disponible": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750d3000000000000000003" },
    "nombre": "Jamón y Morrón",
    "descripcion": "Pizza con mozzarella, jamón cocido y morrón asado",
    "ingredientes": ["Salsa de tomate", "Mozzarella", "Jamón", "Morrón", "Orégano"],
    "categoriaId": { "$oid": "6750c2000000000000000001" },
    "tamanios": [
      { "nombre": "Mediana", "precio": 13500 },
      { "nombre": "Grande", "precio": 18000 }
    ],
    "disponible": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750d3000000000000000004" },
    "nombre": "Pizza 2 quesos",
    "descripcion": "Pizza de mozzarella, roquefort, nueces y miel",
    "ingredientes": ["Salsa de tomate", "Mozzarella", "Roquefort", "Nueces", "Miel", "Orégano"],
    "categoriaId": { "$oid": "6750c2000000000000000002" },
    "tamanios": [
      { "nombre": "Mediana", "precio": 13500 },
      { "nombre": "Grande", "precio": 18000 }
    ],
    "disponible": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750d3000000000000000005" },
    "nombre": "Vegetales asados",
    "descripcion": "Pizza vegana con queso vegetal, berenjena, zucchini y morrón asados",
    "ingredientes": ["Salsa de tomate", "Queso vegetal", "Berenjena", "Zucchini", "Morrón", "Orégano"],
    "categoriaId": { "$oid": "6750c2000000000000000003" },
    "tamanios": [
      { "nombre": "Mediana", "precio": 14000 },
      { "nombre": "Grande", "precio": 19000 }
    ],
    "disponible": true,
    "createdAt": { "$date": "2026-12-07T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-07T10:00:00.000Z" }
  }
]
```

### `pedidos`

```json
[
  {
    "_id": { "$oid": "6750e4000000000000000001" },
    "usuarioId": { "$oid": "6750a1000000000000000002" },
    "productos": [
      {
        "productoId": { "$oid": "6750d3000000000000000001" },
        "nombre": "Muzzarella",
        "tamanio": "Grande",
        "cantidad": 2,
        "precioUnitario": 16000,
        "subtotal": 32000
      },
      {
        "productoId": { "$oid": "6750d3000000000000000002" },
        "nombre": "Napolitana",
        "tamanio": "Mediana",
        "cantidad": 1,
        "precioUnitario": 13500,
        "subtotal": 13500
      }
    ],
    "total": 45500,
    "estado": "en_preparacion",
    "metodoPago": "efectivo",
    "estadoPago": "pendiente",
    "historialEstados": [
      {
        "estado": "pendiente",
        "fecha": { "$date": "2026-12-08T10:00:00.000Z" },
        "actualizadoPor": null
      },
      {
        "estado": "confirmado",
        "fecha": { "$date": "2026-12-08T10:05:00.000Z" },
        "actualizadoPor": { "$oid": "6750a1000000000000000001" }
      },
      {
        "estado": "en_preparacion",
        "fecha": { "$date": "2026-12-08T10:10:00.000Z" },
        "actualizadoPor": { "$oid": "6750a1000000000000000001" }
      }
    ],
    "createdAt": { "$date": "2026-12-08T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-08T10:10:00.000Z" }
  },
  {
    "_id": { "$oid": "6750e4000000000000000002" },
    "usuarioId": { "$oid": "6750a1000000000000000003" },
    "productos": [
      {
        "productoId": { "$oid": "6750d3000000000000000001" },
        "nombre": "Muzzarella",
        "tamanio": "Mediana",
        "cantidad": 1,
        "precioUnitario": 12000,
        "subtotal": 12000
      }
    ],
    "total": 12000,
    "estado": "pendiente",
    "metodoPago": "efectivo",
    "estadoPago": "pendiente",
    "historialEstados": [
      {
        "estado": "pendiente",
        "fecha": { "$date": "2026-12-08T11:00:00.000Z" },
        "actualizadoPor": null
      }
    ],
    "createdAt": { "$date": "2026-12-08T11:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-08T11:00:00.000Z" }
  },
  {
    "_id": { "$oid": "6750e4000000000000000003" },
    "usuarioId": { "$oid": "6750a1000000000000000002" },
    "productos": [
      {
        "productoId": { "$oid": "6750d3000000000000000002" },
        "nombre": "Napolitana",
        "tamanio": "Grande",
        "cantidad": 2,
        "precioUnitario": 18000,
        "subtotal": 36000
      }
    ],
    "total": 36000,
    "estado": "listo_para_retirar",
    "metodoPago": "efectivo",
    "estadoPago": "pendiente",
    "historialEstados": [
      {
        "estado": "pendiente",
        "fecha": { "$date": "2026-12-08T12:00:00.000Z" },
        "actualizadoPor": null
      },
      {
        "estado": "confirmado",
        "fecha": { "$date": "2026-12-08T12:05:00.000Z" },
        "actualizadoPor": { "$oid": "6750a1000000000000000001" }
      },
      {
        "estado": "en_preparacion",
        "fecha": { "$date": "2026-12-08T12:15:00.000Z" },
        "actualizadoPor": { "$oid": "6750a1000000000000000001" }
      },
      {
        "estado": "listo_para_retirar",
        "fecha": { "$date": "2026-12-08T12:30:00.000Z" },
        "actualizadoPor": { "$oid": "6750a1000000000000000001" }
      }
    ],
    "createdAt": { "$date": "2026-12-08T12:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-08T12:30:00.000Z" }
  }
]
```

## 8. Consideraciones de implementación

La base de datos se implementará utilizando MongoDB y Mongoose, con un backend desarrollado en Node.js y Express.

Los identificadores y las referencias se manejarán como `ObjectId` (`Schema.Types.ObjectId` con `ref` a la colección correspondiente) y las fechas como `Date`. Los campos `createdAt` y `updatedAt` se generarán con la opción `timestamps: true` de Mongoose.

La validación de datos, los permisos según el rol del usuario y la gestión de los estados de los pedidos se realizarán desde el backend.
