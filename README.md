# Pastelería: sistema de gestión (C# / .NET)

Sistema de escritorio para una pastelería con **arquitectura en capas**: clientes, productos, ingredientes, trabajadores y pedidos.

## Tecnologías

- C# / .NET Framework
- SQL Server (ADO.NET)
- Visual Studio (solución `RestauranteRM.sln`)

## Arquitectura

**Arquitectura en N capas.** Cada capa solo conoce a la de abajo: la interfaz llama a Negocios, Negocios llama a Datos, y Datos es la única que habla con SQL Server. Las **Entidades** son objetos simples que viajan entre capas.

```
Interfaz (WinForms) ──▶ CapaDeNegocios ──▶ CapaDeDatos ──▶ SQL Server
          └────────────── Entidades (compartidas) ──────────────┘
```

Con esta separación, las reglas del negocio (por ejemplo, numerar los pedidos o no aceptar una fecha de entrega en el pasado) viven en una sola capa y no dependen de la interfaz ni del motor de base de datos.

```
Pasteleria/
├── Entidades/        # Clases del dominio
├── CapaDeDatos/      # Acceso a datos: una clase Da* por entidad + ConexionSQL
└── CapaDeNegocios/   # Reglas de negocio: una clase *CN por entidad
```

| Entidad | Capa de datos | Capa de negocios |
|---|---|---|
| Cliente | `DaCliente` | `ClienteCN` |
| Producto | `DaProducto` | `ProductoCN` |
| Ingredientes | `DaIngredientes` | `IngredientesCN` |
| Trabajador | `DaTrabajador` | `TrabajadorCN` |
| Pedido | `DaPedido` | `PedidoCN`: asigna el número de pedido, valida la fecha de entrega y guarda el pedido (con ubicación en mapa si la tiene) dentro de un `TransactionScope` |

La cadena de conexión se lee de `app.config` con el nombre `RestauranteRM`.

## Estado

> **Repositorio incompleto.** Solo están las capas de datos y de negocios. Faltan el proyecto de la interfaz (`Pasteleria.csproj`), el proyecto `Entidades.csproj` y el script de la base de datos, así que la solución no compila. El código sirve como referencia de la arquitectura en capas.
