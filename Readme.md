# BookingHub | CerquilloApp

[![SonarCloud Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=Wilmert12_ProyectoFinal_BookingHubBarberia_P4&metric=alert_status)](https://sonarcloud.io/project/overview?id=Wilmert12_ProyectoFinal_BookingHubBarberia_P4)

**BookingHub** es una plataforma para gestionar la operación de una barbería desde una API central y tres clientes: una aplicación web, un sistema de escritorio para el personal y una aplicación móvil Android. Los clientes comparten las citas y el catálogo cuando apuntan a la misma API y base de datos.

## Qué permite hacer

- Mantener el catálogo de servicios y productos, clientes, barberos, usuarios y horarios.
- Consultar disponibilidad y reservar citas con servicios, fecha y hora. La API vuelve a validar el horario y obtiene los precios y duraciones vigentes del catálogo.
- Consultar, reprogramar y cancelar citas de acuerdo con su estado y las reglas del negocio.
- Dar seguimiento a la agenda del barbero y actualizar el estado de las citas.
- Registrar pagos, calcular los importes del servicio y consultar ingresos y reportes.
- Exportar reportes de escritorio a libros de Excel (`.xlsx`).
- Aplicar ITBIS incluido en los precios y calcular la comisión configurada para los barberos.

## Aplicaciones

| Aplicación | Tecnología | Uso principal |
|---|---|---|
| **BookingHub.API** | ASP.NET Core, EF Core y SQL Server | API HTTP, autenticación, reglas de negocio y persistencia. |
| **BookingHub.Blazor** | Blazor WebAssembly | Catálogo, registro, reservas, consulta de citas, recuperación y pantallas de agenda. |
| **BookingHub.WinForms** | Windows Forms | Operación de recepción: agenda, caja, cobros, clientes, catálogo, personal, horarios y reportes. La interfaz se diseñó manualmente en el diseñador de Visual Studio (archivos `.Designer.cs`). |
| **CerquilloApp** | Kotlin, Jetpack Compose y Retrofit | Registro y reservas de clientes, consulta de citas y agenda del barbero. La app cifra la sesión y la caché local con Android Keystore. |

La documentación específica para configurar y probar Android está en [`src/BookingHub.Android/README.md`](src/BookingHub.Android/README.md).

## Arquitectura

La solución organiza el backend en capas:

- **Domain** contiene las entidades y conceptos centrales del negocio.
- **Application** contiene servicios, casos de uso, DTOs y la abstracción de persistencia que utiliza la aplicación. Todos los servicios de la capa de negocio implementan `aplicada1.IServiceResult` para estandarizar las respuestas.
- **Infrastructure** implementa la persistencia con EF Core y SQL Server, además de los scripts de base de datos.
- **API** compone las capas anteriores, expone los controladores y configura autenticación, CORS y documentación HTTP.
- **Blazor**, **WinForms** y **Android** son clientes que se comunican con la API.

La dirección de referencias entre proyectos evita que Application dependa directamente del proyecto Infrastructure. El contrato de persistencia de Application todavía utiliza tipos de EF Core; por ello, el desacoplamiento es a nivel de proyectos, no una separación completa del proveedor de base de datos.

## Estructura del repositorio

```text
src/
  BookingHub.API/             API ASP.NET Core y controladores
  BookingHub.Application/     Servicios, DTOs y casos de uso
  BookingHub.Blazor/           Cliente web Blazor
  BookingHub.Domain/           Entidades de dominio
  BookingHub.Infrastructure/   EF Core, SQL Server y scripts SQL
  BookingHub.WinForms/         Aplicación de escritorio
  BookingHub.Android/          Aplicación móvil Kotlin
tests/
  BookingHub.Application.UnitTests/
  BookingHub.API.IntegrationTests/
BookingHub.slnx
```

## Requisitos

- **.NET 10 SDK** para la API, Blazor, WinForms y las pruebas.
- **SQL Server** para ejecutar la API con una base persistente.
- **Windows** para ejecutar la aplicación WinForms.
- **Android Studio**, **JDK 21** y Android SDK para compilar o ejecutar CerquilloApp.

## Preparar la base de datos y la API

1. Crea en SQL Server una base de datos vacía llamada `BookingHubBarberia_BD_API`.
2. Ejecuta una sola vez [`Schema.sql`](src/BookingHub.Infrastructure/Database/Schema.sql) sobre esa base.
3. Si necesitas datos iniciales, ejecuta después [`DatosIniciales.sql`](src/BookingHub.Infrastructure/Database/DatosIniciales.sql).
4. Guarda la cadena de conexión y la clave de firma JWT en User Secrets; no las agregues a `appsettings.json` ni al repositorio:

```powershell
dotnet user-secrets set "ConnectionStrings:BookingHubConnection" "<cadena-de-conexion>" --project .\src\BookingHub.API\BookingHub.API.csproj
dotnet user-secrets set "Jwt:Clave" "<secreto-de-al-menos-32-bytes>" --project .\src\BookingHub.API\BookingHub.API.csproj
```

La clave JWT debe tener al menos 32 bytes UTF-8. Si no se configura, la API genera una clave temporal y las sesiones dejan de ser válidas al reiniciar. CORS permite por defecto los orígenes locales de desarrollo de Blazor; si usas otros, configúralos en `Cors:OrigenesPermitidos`.

`Schema.sql` crea el esquema completo para una base nueva. El script de migración en `src/BookingHub.Infrastructure/Database/Migraciones` es incremental y está dirigido a bases existentes; no ejecutes ambos flujos sobre la misma base sin revisar primero su estado.

## Compilar y probar

Desde la raíz del repositorio, en PowerShell:

```powershell
dotnet restore .\BookingHub.slnx
dotnet build .\BookingHub.slnx --configuration Release --no-restore
dotnet test .\BookingHub.slnx --configuration Release --no-build
```

Las pruebas unitarias de Application usan SQLite en memoria para comprobar servicios y reglas de negocio. La prueba de integración inicia la API con `WebApplicationFactory` y verifica por HTTP el acceso no autorizado y el ciclo de reservar, consultar y cancelar una cita. No requiere una instancia local de SQL Server.

En la última ejecución de la solución se aprobaron **74 casos de prueba**: 73 unitarios y 1 de integración HTTP. La cantidad no mide por sí sola la cobertura; la integración automatizada está concentrada actualmente en el flujo de citas.

## Ejecutar en desarrollo

Inicia la API con el perfil HTTPS para que Blazor y WinForms puedan conectarse a `https://localhost:7109`:

```powershell
dotnet run --project .\src\BookingHub.API\BookingHub.API.csproj --launch-profile https
```

La API también escucha en `http://localhost:5058`. La documentación interactiva está en [`https://localhost:7109/scalar`](https://localhost:7109/scalar).

En otra terminal, inicia Blazor:

```powershell
dotnet run --project .\src\BookingHub.Blazor\BookingHub.Blazor.csproj --launch-profile http
```

Blazor queda disponible en `http://localhost:5200`. En el entorno de desarrollo, el cliente apunta a la API HTTPS local. Con el perfil de desarrollo activo, WinForms también usa `https://localhost:7109`:

```powershell
dotnet run --project .\src\BookingHub.WinForms\BookingHub.WinForms.csproj
```

Android usa por defecto la API HTTPS configurada para el entorno publicado. Para usar una API local, establece `bookinghubApiBaseUrl` en el `local.properties` ignorado por Git o pasa `-PbookinghubApiBaseUrl=<URL>`. En un dispositivo físico, la API debe ser accesible desde la red del equipo; las instrucciones completas están en el README de Android.

## Compilar Android

En Windows:

```powershell
Set-Location .\src\BookingHub.Android
.\gradlew.bat --no-daemon :app:assembleDebug :app:assembleRelease
```

Los APK se generan bajo `app\build\outputs\apk\`. El workflow de Android valida las variantes Debug y Release; no publica la aplicación en Google Play ni despliega un APK.

## CI y calidad

- **Build solution** restaura, compila, ejecuta las pruebas .NET con cobertura y lanza el análisis de SonarCloud en cada push y pull request hacia `main`.
- **Android build** compila las variantes Android Debug y Release.
- La API y Blazor tienen workflows separados para despliegue en Azure, configurados mediante secretos de GitHub.
- SonarCloud analiza la calidad del código. Consulta el [panel del proyecto](https://sonarcloud.io/project/overview?id=Wilmert12_ProyectoFinal_BookingHubBarberia_P4) para ver el estado y las métricas actuales.

## Consideraciones de seguridad

- Mantén las cadenas de conexión y las claves fuera del repositorio; usa User Secrets localmente y secretos de GitHub en CI.
- Las sesiones del personal usan JWT. La aplicación Android protege localmente el token y su caché, pero el servidor sigue siendo la fuente oficial de las citas.
- La verificación de clientes para algunas operaciones se basa en el identificador de cliente y el teléfono enviado a la API. Es una comprobación básica, no sustituye una identidad autenticada fuerte para un despliegue con datos reales.
