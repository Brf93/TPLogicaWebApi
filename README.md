# Farmacia · TP de Programación II

Sistema de gestión para una farmacia: alta y modificación de medicamentos, clientes, empleados y ventas con factura en PDF. Tiene una API REST en C# con .NET 8 y un front en HTML, CSS y JavaScript que la misma API sirve.

Es el trabajo práctico integrador de **Programación II** de la Tecnicatura Universitaria en Programación (UTN FRC), de noviembre de 2025. La consigna pedía un backend y un frontend que usaran la base de datos diseñada en **Bases de Datos I** con el mismo grupo. Esa base era muy grande, así que armamos una versión más chica, enfocada en el ABM de medicamentos y la venta. La materia antes se llamaba Programación Lógica, y de ahí viene el nombre del proyecto.

## Qué hace

- **Inicio de sesión con JWT y roles.** Las contraseñas se guardan con hash BCrypt. El token dura 8 horas y lleva el id del empleado, su email y su rol.
  - El **administrador** puede dar de alta y modificar productos, clientes y empleados.
  - El **vendedor** puede consultar y vender.
- **Productos:** listado, búsqueda por nombre comercial o principio activo, filtro de stock, alta y modificación. El nombre comercial es único, y la API devuelve un mensaje claro si se repite.
- **Clientes:** listado de los activos, búsqueda por nombre o por DNI, alta y modificación.
- **Empleados:** listado, búsqueda por DNI o por nombre, alta y modificación. El front muestra quién inició la sesión.
- **Ventas:**
  - registro de la factura con su detalle, dentro de una transacción;
  - validación del stock de cada producto antes de descontarlo; si algo falla, no se guarda nada;
  - consulta de la última factura emitida;
  - **descarga de la factura en PDF**, generada con QuestPDF.
- **Front:** página de inicio, login, panel, alta y modificación de productos con validaciones y buscador, y registro de ventas con filtro de clientes.

## Tecnologías

| Capa | Herramientas |
|---|---|
| API | C#, .NET 8, ASP.NET Core Web API, Swagger |
| Datos | Entity Framework Core 9, SQL Server |
| Seguridad | JWT Bearer, BCrypt.Net |
| PDF | QuestPDF |
| Front | HTML, CSS, JavaScript (sin frameworks) |

## Estructura

```
Controllers/            Auth, Productos, Clientes, Empleados, Facturas
DATA/
  Models/               Entidades y contexto de Entity Framework (FarmaciaTPLogica1Context)
  DTOs/                 Objetos de entrada y salida de cada recurso
  Repositories/         Acceso a datos (interfaces e implementaciones)
  Services/             Lógica de negocio (interfaces e implementaciones)
Utils/
  FacturaPdfGenerator.cs  Armado del PDF de la factura
wwwroot/                Front: index.html, pages/, js/, styles/, assets/
TPLOGICA_Farmaciasql.sql  Script de la base de datos con datos de prueba
DER.png                 Diagrama entidad-relación
Credenciales.txt        Usuarios de prueba para iniciar sesión
```

La API sigue el esquema controlador → servicio → repositorio, con inyección de dependencias configurada en `Program.cs`.

## Base de datos

Son 9 tablas: `Productos`, `Clientes`, `Empleados`, `Facturas`, `detalleFacturas`, `Usuarios`, `Credenciales`, `Roles` y `Autenticacion`. El diagrama está en [`DER.png`](DER.png).

![Diagrama entidad-relación](DER.png)

## Cómo correrlo

Necesitás el [SDK de .NET 8](https://dotnet.microsoft.com/download) y SQL Server (sirve SQL Server Express).

1. Ejecutá `TPLOGICA_Farmaciasql.sql` en SQL Server. Crea la base `FarmaciaTPLogica1` con datos de prueba.
2. En `appsettings.json`:
   - Ajustá `ConnectionStrings:DefaultConnection` a tu servidor. Con autenticación de Windows podés usar la línea comentada, que lleva `Integrated Security=True`.
   - Reemplazá `Jwt:Key` por una clave propia de al menos 32 caracteres.
3. Levantá la API:
   ```bash
   dotnet run --launch-profile https
   ```
4. Abrí <https://localhost:7143>. La API sirve el front desde `wwwroot`. En modo desarrollo, Swagger está en <https://localhost:7143/swagger>.
5. Iniciá sesión con alguno de los usuarios de [`Credenciales.txt`](Credenciales.txt). Son ficticios: hay vendedores y administradores.

## Endpoints

Todos van bajo `/api` y, salvo `auth`, piden un token.

| Recurso | Endpoints | Rol |
|---|---|---|
| Auth | `POST auth/login`, `POST auth/register` | Público |
| Productos | `GET productos`, `GET productos/{id}`, `GET productos/buscar?nombre=` | Administrador o vendedor |
| | `POST productos`, `PUT productos/{id}` | Administrador |
| Clientes | `GET clientes`, `GET clientes/Estado`, `GET clientes/buscar/{nombre}`, `GET clientes/{dni}` | Administrador o vendedor |
| | `POST clientes`, `PUT clientes/{id}` | Administrador |
| Empleados | `GET empleados/id/{id}` | Administrador o vendedor |
| | `GET empleados`, `GET empleados/Estado`, `GET empleados/DNI/{dni}`, `GET empleados/Nombre/{nombre}`, `POST empleados`, `PUT empleados/{id}` | Administrador |
| Facturas | `GET facturas/{id}`, `GET facturas/all`, `GET facturas/ultima`, `POST facturas`, `GET facturas/{id}/pdf` | Administrador o vendedor |

## Limitaciones conocidas

Es un trabajo práctico, no un producto en producción:

- `POST auth/register` no pide autenticación.
- CORS solo admite el origen de Live Server (`localhost:5500`), que usamos mientras desarrollábamos el front por separado.
- La configuración está pensada para correr en una máquina local.

## Autores

Trabajo en partes iguales entre:

- **Joaquín Zambrano**: estructura de la API, y DTOs, repositorios, servicios y controladores de clientes, empleados, facturas y usuarios.
- **Franco** ([Brf93](https://github.com/Brf93)):
  - filtros de búsqueda;
  - JWT con autorización por rol;
  - emisión de la factura y su PDF;
  - validaciones;
  - todo el front, y su integración con la API.

  Algunas de estas cosas no las pedía la consigna, pero quise que estuvieran.
