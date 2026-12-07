# Entrega final paso a paso: el código exacto de cada commit

Esta guía arma la entrega final del Innovation Hub **commit por commit**, en el mismo orden de los laboratorios del curso:

```
EF Lab 1 (montaje) → EF Lab 2 (registrar) → EF Lab 3 (listar) → EF Lab 4 (modificar y eliminar)
                → API de la Veterinaria (Program.cs, controladores, CORS, Parte C token, Parte D permisos)
                → Guía de migración del Maratón (formato de error, mismas rutas, mismo cliente)
```

Cada commit tiene la misma estructura:
- **Laboratorio de referencia:** qué ejercicio del curso tiene el mismo patrón resuelto.
- **Qué vas a hacer y por qué.**
- **Los comandos** para Windows (PowerShell) y, cuando cambian, para Mac.
- **Los archivos**, completos. Crea cada uno con ese contenido exacto, o reemplázalo si ya existe.
- **Cómo comprobarlo** antes de hacer el commit.
- **El commit**, con tus trailers `Seccion:` y `Cambio:`.

> **Comprobado:** cada uno de los commits 2 al 12 se compiló por separado, uno después del otro, con `dotnet build`: 0 errores y 0 advertencias en todos. El resultado final es idéntico al proyecto que se probó contra SQL Server: los JSON de `docs/rutas.md` salen idénticos y pasan 61 de 61 pruebas de la colección en las rutas migradas.

---

## Antes de empezar

| | Windows (nativo) | Mac |
|---|---|---|
| .NET | SDK 10 (`dotnet --version` → 10.x) | SDK 10 |
| SQL Server | SQL Server 2022 Express o Developer, o LocalDB. El servidor suele ser `localhost\SQLEXPRESS` | Docker Desktop. El contenedor se crea en el commit 3 |
| Herramientas | VS Code con las extensiones **REST Client** y **SQL Server (mssql)**, como en los laboratorios. SSMS es opcional | VS Code con **REST Client** y **SQL Server (mssql)** |

En la raíz de tu repo, partiendo de `main` actualizado:

```powershell
git switch main
git pull
git switch -c avance-3
```

La rama se llama `avance-3` y **no** `entrega-3` a propósito. `entrega-3` va a ser la etiqueta. Si la rama y la etiqueta tienen el mismo nombre, `git push origin entrega-3` falla con *src refspec entrega-3 matches more than one*.

**Dos terminales.** Trabaja con dos terminales abiertas todo el tiempo:
- **Terminal del servidor**, en `servidor-net`: ahí van `dotnet`, `sqlcmd` y `dotnet user-secrets`.
- **Terminal de la raíz**, en la raíz del repo: ahí van **todos** los `git add` y `git commit`. Las rutas de los `git add` (`servidor-net/...`) son relativas a la raíz. Desde `servidor-net` fallarían con *pathspec did not match*.

**El historial tiene que verse progresivo** (consigna, sección 10). Haz **cada commit cuando termines su paso**, nunca todos juntos al final, sin aplastarlos (*squash*) ni cambiarles la fecha. Al final de cada día, sube la rama con `git push -u origin avance-3`. Los commits siguen el plan de cinco días de la consigna:

| Día de la consigna | Commits | Qué queda funcionando |
|---|---|---|
| Día 1 · Tablas, entidades y DbContext | 1 a 6 | La base cargada y los catálogos respondiendo desde SQL Server |
| Día 2 · Autenticación | 7 y 8 | El formato de error, el registro, el login, el logout y `/auth/me` |
| Día 3 · CRUD A con `.http` | 9 y 10 | Las iniciativas completas |
| Día 4 · CRUD B y las rutas GET que faltan | 11 | Las solicitudes completas |
| Día 5 · Revisión del contrato, README y respuestas | 12, 13 y el cierre | La documentación y la prueba con el cliente React |

---

## Commit 1 · Renombrar el servidor Express a `servidor-js`

**Referencia:** la consigna, sección 9 (estructura del repositorio). Los dos servidores conviven, porque la pregunta 5 los compara.

**Qué haces:** `git mv` conserva el historial de los archivos. Antes de ejecutarlo, **detén `npm run dev`** y cierra cualquier terminal o editor que tenga abierta la carpeta `servidor`. En Windows, `git mv` falla si un proceso la tiene abierta.

```powershell
git mv servidor servidor-js
```

Después cambia las referencias a la carpeta vieja. Para encontrarlas: `git grep -n "servidor/"`.
- En `.gitignore`: `servidor/logs/` → `servidor-js/logs/`.
- En `docs/rutas.md` y `docs/seguridad.md`: las rutas `servidor/src/...` → `servidor-js/src/...`.
- `docs/modelo-datos.md` y `README.md` se reemplazan en el commit 13, ya corregidos.

**Comprobar:** `cd servidor-js` y `npm run dev` siguen funcionando. El `.env` no está versionado, así que **muévelo a mano** de `servidor/.env` a `servidor-js/.env`, si todavía quedó en la carpeta vieja.

```powershell
# En la terminal de la raíz del repo
git add .gitignore docs/rutas.md docs/seguridad.md
git commit -m "Renombrar el servidor Express a servidor-js" --trailer "Seccion: Estructura" --trailer "Cambio: La consigna pide servidor-js y servidor-net en el mismo repositorio"
```

---

## Commit 2 · Crear el proyecto `servidor-net`

**Referencia:** EF Lab 1 (*Configuración y montaje*): crear el proyecto, instalar los paquetes y preparar User Secrets.

**Qué haces:** creas un proyecto web vacío de .NET 10, le agregas EF Core para SQL Server y JwtBearer (las mismas versiones de la Veterinaria) y lo dejas en el puerto **5080**, como los laboratorios.

En la raíz del repo:

```powershell
dotnet new web -n InnovationHubApi -o servidor-net --framework net10.0
cd servidor-net
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 10.0.10
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.10
dotnet add package System.Security.Cryptography.Pkcs --version 10.0.15
```

- `System.Security.Cryptography.Pkcs` lo trae SQL Server con una versión que tiene una vulnerabilidad conocida. Fijar la `10.0.15` deja la compilación sin advertencias.
- Si `dotnet new` creó `InnovationHubApi.http`, bórralo: las pruebas van en archivos propios.

Después crea las carpetas de la consigna:

```powershell
mkdir Controllers, Modelos, Datos, Dtos, Servicios, sql
```

En Mac: `mkdir Controllers Modelos Datos Dtos Servicios sql`.

Git no guarda carpetas vacías, así que estas carpetas aparecen en el repo a medida que reciben archivos, entre los commits 3 y 6. Eso es normal.

**Los archivos** (reemplaza los que creó `dotnet new`). El `.csproj` trae `UserSecretsId`, que es lo mismo que hace `dotnet user-secrets init`. `Program.cs` queda por ahora como lo dejó la plantilla.

#### `servidor-net/InnovationHubApi.csproj` · nuevo · 17 líneas

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UserSecretsId>innovation-hub-api</UserSecretsId>
    <RootNamespace>InnovationHubApi</RootNamespace>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="10.0.10" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.10" />
    <PackageReference Include="System.Security.Cryptography.Pkcs" Version="10.0.15" />
  </ItemGroup>

</Project>
```

#### `servidor-net/Properties/launchSettings.json` · nuevo · 14 líneas

```json
{
  "$schema": "https://json.schemastore.org/launchsettings.json",
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": false,
      "applicationUrl": "http://localhost:5080",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

#### `servidor-net/.gitignore` · nuevo · 4 líneas

```gitignore
bin/
obj/
*.user
.vs/
```

#### `servidor-net/appsettings.json` · nuevo · 10 líneas

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "OrigenCliente": "http://localhost:5173"
}
```

#### `servidor-net/appsettings.Development.json` · nuevo · 8 líneas

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

#### `servidor-net/Program.cs` · nuevo · 6 líneas

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => "Hello World!");

app.Run();
```


**Comprobar:** `dotnet build` termina con `0 Warning(s)` y `0 Error(s)`, y `dotnet run` dice `Now listening on: http://localhost:5080`.

```powershell
cd ..
git add servidor-net
git commit -m "Crear el proyecto servidor-net con su configuración" --trailer "Seccion: servidor-net" --trailer "Cambio: ASP.NET Core 10 con EF Core SqlServer y JwtBearer, puerto 5080 y User Secrets"
```

---

## Commit 3 · Los scripts de la base de datos

**Referencia:** EF Lab 1 y la Veterinaria (`00-borrar.sql`, `01-crear.sql`, `02-datos.sql`). Implementa tu diseño de la Tarea 3 (`docs/modelo-datos.md`).

**Qué haces:** con tres scripts, cualquiera que clone el repo reconstruye la base desde cero:
- `01-crear.sql` crea las 14 tablas **por niveles**, para que una FK nunca apunte a una tabla que todavía no existe. Lleva PK, FK con su `ON DELETE`, `CHECK` de los enumerados (RN-04, RN-05), `UNIQUE` del correo (RN-01) y del proyecto por iniciativa (RN-18), y el **índice único filtrado** de RN-11.
- `02-datos.sql` carga los mismos datos Cenfotec del seed de Express, con los Id 1, 2, 3… En `ContrasenaHash` va el hash de `Prueba123!` en el formato de `PasswordHasher`, como el `05-usuario-prueba.sql` de la Veterinaria.

#### `servidor-net/sql/00-borrar.sql` · nuevo · 11 líneas

```sql
-- 00-borrar.sql · Borra la base InnovationHub para empezar de cero.
-- Ejecútelo antes de 01-crear.sql si la base ya existe. Cierra las conexiones abiertas.
USE master;
GO

IF DB_ID('InnovationHub') IS NOT NULL
BEGIN
    ALTER DATABASE InnovationHub SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
    DROP DATABASE InnovationHub;
END
GO
```

#### `servidor-net/sql/01-crear.sql` · nuevo · 214 líneas

```sql
-- 01-crear.sql · Crea la base InnovationHub y sus 14 tablas.
-- El diseño completo (tipos, reglas y qué pasa al borrar) está en docs/modelo-datos.md, sección «Tablas».
-- Las tablas se crean por niveles: una llave foránea solo puede apuntar a una tabla que ya existe.
-- Los valores de los enumerados quedan en inglés porque son los del contrato de la API.

CREATE DATABASE InnovationHub;
GO

USE InnovationHub;
GO

-- El índice único filtrado de Solicitudes exige QUOTED_IDENTIFIER ON (SSMS lo trae así; sqlcmd no).
SET QUOTED_IDENTIFIER ON;
SET ANSI_NULLS ON;
GO

-- ═══════════════════════════════════════════════════════════════════════
-- Nivel 1 · Tablas que no apuntan a ninguna otra
-- ═══════════════════════════════════════════════════════════════════════

CREATE TABLE Usuarios (
    Id                    INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Usuarios PRIMARY KEY,
    Nombre                NVARCHAR(60)  NOT NULL,
    PrimerApellido        NVARCHAR(60)  NOT NULL,
    SegundoApellido       NVARCHAR(60)  NULL,
    Correo                NVARCHAR(120) NOT NULL CONSTRAINT UQ_Usuarios_Correo UNIQUE,      -- RN-01
    ContrasenaHash        NVARCHAR(100) NOT NULL,                                           -- hash de PasswordHasher, nunca la contraseña
    TipoMiembro           NVARCHAR(10)  NOT NULL
        CONSTRAINT CK_Usuarios_TipoMiembro CHECK (TipoMiembro IN ('student', 'teacher', 'staff')),
    Carrera               NVARCHAR(60)  NOT NULL,
    Biografia             NVARCHAR(500) NULL,
    HorasDisponibles      TINYINT       NOT NULL CONSTRAINT DF_Usuarios_Horas DEFAULT 0
        CONSTRAINT CK_Usuarios_Horas CHECK (HorasDisponibles BETWEEN 0 AND 40),
    DetalleDisponibilidad NVARCHAR(100) NULL,
    PortafolioUrl         NVARCHAR(200) NULL,
    Estado                NVARCHAR(10)  NOT NULL CONSTRAINT DF_Usuarios_Estado DEFAULT 'active'
        CONSTRAINT CK_Usuarios_Estado CHECK (Estado IN ('active', 'inactive')),           -- RN-03
    TerminosAceptadosEn   DATETIME2     NULL,
    CreadoEn              DATETIME2     NOT NULL CONSTRAINT DF_Usuarios_CreadoEn DEFAULT SYSUTCDATETIME(),
    ActualizadoEn         DATETIME2     NOT NULL CONSTRAINT DF_Usuarios_ActualizadoEn DEFAULT SYSUTCDATETIME()
);

-- Catálogos: conservan el id de texto del contrato ('cat-educacion', 'comp-cloud', 'rol-frontend')
CREATE TABLE Categorias (
    Id     NVARCHAR(40) NOT NULL CONSTRAINT PK_Categorias PRIMARY KEY,
    Nombre NVARCHAR(60) NOT NULL CONSTRAINT UQ_Categorias_Nombre UNIQUE,
    Icono  NVARCHAR(40) NULL
);

CREATE TABLE Competencias (
    Id     NVARCHAR(40) NOT NULL CONSTRAINT PK_Competencias PRIMARY KEY,
    Nombre NVARCHAR(60) NOT NULL CONSTRAINT UQ_Competencias_Nombre UNIQUE,
    Area   NVARCHAR(60) NULL
);

CREATE TABLE Roles (
    Id     NVARCHAR(40) NOT NULL CONSTRAINT PK_Roles PRIMARY KEY,
    Nombre NVARCHAR(60) NOT NULL CONSTRAINT UQ_Roles_Nombre UNIQUE
);

-- Tokens cerrados con POST /auth/logout. Una tarea programada borra las filas vencidas.
CREATE TABLE TokensRevocados (
    Jti      UNIQUEIDENTIFIER NOT NULL CONSTRAINT PK_TokensRevocados PRIMARY KEY,
    ExpiraEn DATETIME2        NOT NULL
);
GO

-- ═══════════════════════════════════════════════════════════════════════
-- Nivel 2 · Apuntan a Usuarios, Categorias y Competencias
-- ═══════════════════════════════════════════════════════════════════════

-- Muchos a muchos usuario–competencia, con dato propio (Nivel)
CREATE TABLE UsuarioCompetencias (
    UsuarioId     INT          NOT NULL
        CONSTRAINT FK_UsuarioCompetencias_Usuarios REFERENCES Usuarios (Id) ON DELETE CASCADE,
    CompetenciaId NVARCHAR(40) NOT NULL
        CONSTRAINT FK_UsuarioCompetencias_Competencias REFERENCES Competencias (Id),   -- NO ACTION: se impide
    Nivel         NVARCHAR(15) NOT NULL
        CONSTRAINT CK_UsuarioCompetencias_Nivel CHECK (Nivel IN ('basic', 'intermediate', 'advanced')),
    CONSTRAINT PK_UsuarioCompetencias PRIMARY KEY (UsuarioId, CompetenciaId)
);

CREATE TABLE UsuarioIntereses (
    UsuarioId INT          NOT NULL
        CONSTRAINT FK_UsuarioIntereses_Usuarios REFERENCES Usuarios (Id) ON DELETE CASCADE,
    Interes   NVARCHAR(30) NOT NULL CONSTRAINT CK_UsuarioIntereses_Largo CHECK (LEN(Interes) >= 2),
    CONSTRAINT PK_UsuarioIntereses PRIMARY KEY (UsuarioId, Interes)
);

CREATE TABLE Iniciativas (
    Id                   INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Iniciativas PRIMARY KEY,
    Titulo               NVARCHAR(80)   NOT NULL CONSTRAINT CK_Iniciativas_Titulo CHECK (LEN(Titulo) >= 5),
    Tipo                 NVARCHAR(10)   NOT NULL
        CONSTRAINT CK_Iniciativas_Tipo CHECK (Tipo IN ('idea', 'need', 'challenge')),                       -- RN-04
    Resumen              NVARCHAR(160)  NOT NULL CONSTRAINT CK_Iniciativas_Resumen CHECK (LEN(Resumen) >= 10),
    Descripcion          NVARCHAR(2000) NOT NULL CONSTRAINT CK_Iniciativas_Descripcion CHECK (LEN(Descripcion) >= 20),
    Problema             NVARCHAR(1000) NOT NULL CONSTRAINT CK_Iniciativas_Problema CHECK (LEN(Problema) >= 10),
    Beneficiarios        NVARCHAR(500)  NOT NULL CONSTRAINT CK_Iniciativas_Beneficiarios CHECK (LEN(Beneficiarios) >= 5),
    CategoriaId          NVARCHAR(40)   NOT NULL
        CONSTRAINT FK_Iniciativas_Categorias REFERENCES Categorias (Id),                                     -- se impide
    IntegrantesEstimados TINYINT        NOT NULL
        CONSTRAINT CK_Iniciativas_Integrantes CHECK (IntegrantesEstimados BETWEEN 1 AND 20),
    Visibilidad          NVARCHAR(15)   NOT NULL
        CONSTRAINT CK_Iniciativas_Visibilidad CHECK (Visibilidad IN ('public', 'institutional', 'restricted', 'private')),  -- RN-05
    PropietarioId        INT            NOT NULL
        CONSTRAINT FK_Iniciativas_Usuarios REFERENCES Usuarios (Id),                                         -- RN-02, se impide
    Estado               NVARCHAR(10)   NOT NULL CONSTRAINT DF_Iniciativas_Estado DEFAULT 'published'
        CONSTRAINT CK_Iniciativas_Estado CHECK (Estado IN ('draft', 'published', 'forming', 'project', 'archived')),
    CreadoEn             DATETIME2      NOT NULL CONSTRAINT DF_Iniciativas_CreadoEn DEFAULT SYSUTCDATETIME(),
    ActualizadoEn        DATETIME2      NOT NULL CONSTRAINT DF_Iniciativas_ActualizadoEn DEFAULT SYSUTCDATETIME()
);

CREATE INDEX IX_Iniciativas_Estado_Tipo_Categoria ON Iniciativas (Estado, Tipo, CategoriaId);
CREATE INDEX IX_Iniciativas_Propietario ON Iniciativas (PropietarioId);
GO

-- ═══════════════════════════════════════════════════════════════════════
-- Nivel 3 · Apuntan a Iniciativas (y a Competencias, Usuarios o Roles)
-- ═══════════════════════════════════════════════════════════════════════

-- Muchos a muchos iniciativa–competencia, sin datos propios
CREATE TABLE IniciativaCompetencias (
    IniciativaId  INT          NOT NULL
        CONSTRAINT FK_IniciativaCompetencias_Iniciativas REFERENCES Iniciativas (Id) ON DELETE CASCADE,
    CompetenciaId NVARCHAR(40) NOT NULL
        CONSTRAINT FK_IniciativaCompetencias_Competencias REFERENCES Competencias (Id),                       -- se impide
    CONSTRAINT PK_IniciativaCompetencias PRIMARY KEY (IniciativaId, CompetenciaId)
);
CREATE INDEX IX_IniciativaCompetencias_Competencia ON IniciativaCompetencias (CompetenciaId);

CREATE TABLE IniciativaEtiquetas (
    IniciativaId INT          NOT NULL
        CONSTRAINT FK_IniciativaEtiquetas_Iniciativas REFERENCES Iniciativas (Id) ON DELETE CASCADE,
    Etiqueta     NVARCHAR(30) NOT NULL CONSTRAINT CK_IniciativaEtiquetas_Largo CHECK (LEN(Etiqueta) >= 2),
    CONSTRAINT PK_IniciativaEtiquetas PRIMARY KEY (IniciativaId, Etiqueta)
);

-- Muchos a muchos iniciativa–usuario (el equipo), con datos propios: rol y fecha.
-- El propietario NO se guarda aquí (RN-16). La llave compuesta impide entrar dos veces (RN-15).
CREATE TABLE IniciativaMiembros (
    IniciativaId INT          NOT NULL
        CONSTRAINT FK_IniciativaMiembros_Iniciativas REFERENCES Iniciativas (Id),     -- se impide: con equipo se archiva (RN-09)
    UsuarioId    INT          NOT NULL
        CONSTRAINT FK_IniciativaMiembros_Usuarios REFERENCES Usuarios (Id),           -- se impide
    RolId        NVARCHAR(40) NOT NULL
        CONSTRAINT FK_IniciativaMiembros_Roles REFERENCES Roles (Id),                 -- se impide
    FechaIngreso DATETIME2    NOT NULL CONSTRAINT DF_IniciativaMiembros_Fecha DEFAULT SYSUTCDATETIME(),
    CONSTRAINT PK_IniciativaMiembros PRIMARY KEY (IniciativaId, UsuarioId)
);
CREATE INDEX IX_IniciativaMiembros_Usuario ON IniciativaMiembros (UsuarioId);
GO

-- ═══════════════════════════════════════════════════════════════════════
-- Nivel 4 · Solicitudes y Proyectos
-- ═══════════════════════════════════════════════════════════════════════

CREATE TABLE Solicitudes (
    Id                    INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Solicitudes PRIMARY KEY,
    IniciativaId          INT           NOT NULL
        CONSTRAINT FK_Solicitudes_Iniciativas REFERENCES Iniciativas (Id),            -- se impide (RN-09)
    UsuarioId             INT           NOT NULL
        CONSTRAINT FK_Solicitudes_Usuarios REFERENCES Usuarios (Id),                  -- se impide
    Mensaje               NVARCHAR(300) NOT NULL CONSTRAINT CK_Solicitudes_Mensaje CHECK (LEN(Mensaje) >= 15),
    CompetenciaOfrecidaId NVARCHAR(40)  NOT NULL
        CONSTRAINT FK_Solicitudes_Competencias REFERENCES Competencias (Id),          -- se impide
    RolId                 NVARCHAR(40)  NOT NULL
        CONSTRAINT FK_Solicitudes_Roles REFERENCES Roles (Id),                        -- se impide
    Disponibilidad        NVARCHAR(20)  NOT NULL,
    Estado                NVARCHAR(10)  NOT NULL CONSTRAINT DF_Solicitudes_Estado DEFAULT 'pending'
        CONSTRAINT CK_Solicitudes_Estado CHECK (Estado IN ('pending', 'accepted', 'rejected', 'cancelled')),
    ComentarioDecision    NVARCHAR(300) NULL,
    DecididaEn            DATETIME2     NULL,
    CreadoEn              DATETIME2     NOT NULL CONSTRAINT DF_Solicitudes_CreadoEn DEFAULT SYSUTCDATETIME(),
    ActualizadoEn         DATETIME2     NOT NULL CONSTRAINT DF_Solicitudes_ActualizadoEn DEFAULT SYSUTCDATETIME(),
    -- Tiene fecha de decisión si y solo si fue aceptada o rechazada
    CONSTRAINT CK_Solicitudes_Decision CHECK (
        (Estado IN ('accepted', 'rejected') AND DecididaEn IS NOT NULL)
        OR (Estado IN ('pending', 'cancelled') AND DecididaEn IS NULL))
);

-- RN-11: una sola solicitud pendiente por usuario e iniciativa (sí puede volver a pedir tras un rechazo)
CREATE UNIQUE INDEX UX_Solicitudes_PendienteUnica ON Solicitudes (IniciativaId, UsuarioId) WHERE Estado = 'pending';
CREATE INDEX IX_Solicitudes_Usuario_Creado ON Solicitudes (UsuarioId, CreadoEn DESC);

CREATE TABLE Proyectos (
    Id               INT IDENTITY(1,1) NOT NULL CONSTRAINT PK_Proyectos PRIMARY KEY,
    IniciativaId     INT            NOT NULL
        CONSTRAINT FK_Proyectos_Iniciativas REFERENCES Iniciativas (Id)               -- se impide (RN-19)
        CONSTRAINT UQ_Proyectos_Iniciativa UNIQUE,                                    -- RN-18
    Nombre           NVARCHAR(80)   NOT NULL CONSTRAINT CK_Proyectos_Nombre CHECK (LEN(Nombre) >= 5),
    Objetivo         NVARCHAR(300)  NOT NULL CONSTRAINT CK_Proyectos_Objetivo CHECK (LEN(Objetivo) >= 10),
    Descripcion      NVARCHAR(2000) NOT NULL CONSTRAINT CK_Proyectos_Descripcion CHECK (LEN(Descripcion) >= 20),
    FechaInicio      DATE           NOT NULL,
    FechaFinEstimada DATE           NULL,
    RepositorioUrl   NVARCHAR(200)  NULL,
    Estado           NVARCHAR(15)   NOT NULL CONSTRAINT DF_Proyectos_Estado DEFAULT 'planning'
        CONSTRAINT CK_Proyectos_Estado CHECK (Estado IN ('planning', 'in_progress', 'paused', 'finished', 'archived')),
    CreadoEn         DATETIME2      NOT NULL CONSTRAINT DF_Proyectos_CreadoEn DEFAULT SYSUTCDATETIME(),
    ActualizadoEn    DATETIME2      NOT NULL CONSTRAINT DF_Proyectos_ActualizadoEn DEFAULT SYSUTCDATETIME(),
    CONSTRAINT CK_Proyectos_Fechas CHECK (FechaFinEstimada IS NULL OR FechaFinEstimada >= FechaInicio)
);
GO

-- ═══════════════════════════════════════════════════════════════════════
-- Nivel 5 · Apunta a Proyectos
-- ═══════════════════════════════════════════════════════════════════════

CREATE TABLE ProyectoTecnologias (
    ProyectoId INT          NOT NULL
        CONSTRAINT FK_ProyectoTecnologias_Proyectos REFERENCES Proyectos (Id) ON DELETE CASCADE,
    Tecnologia NVARCHAR(40) NOT NULL,
    CONSTRAINT PK_ProyectoTecnologias PRIMARY KEY (ProyectoId, Tecnologia)
);
GO
```

#### `servidor-net/sql/02-datos.sql` · nuevo · 180 líneas

```sql
-- 02-datos.sql · Los datos de prueba: los mismos del servidor Express (servidor-js/src/seed/datos).
-- Ejecútelo después de 01-crear.sql. Se cargan en el orden de los niveles del 01.
-- Los Id se fijan con IDENTITY_INSERT (1, 2, 3…): son los de la tabla de equivalencias de docs/modelo-datos.md.
-- La contraseña de los cuatro usuarios es Prueba123!. ContrasenaHash es su hash en el formato de PasswordHasher.
USE InnovationHub;
GO

-- El índice único filtrado de Solicitudes exige QUOTED_IDENTIFIER ON (SSMS lo trae así; sqlcmd no).
SET QUOTED_IDENTIFIER ON;
SET ANSI_NULLS ON;
GO

-- ── Nivel 1 ─────────────────────────────────────────────
SET IDENTITY_INSERT Usuarios ON;
INSERT INTO Usuarios (Id, Nombre, PrimerApellido, SegundoApellido, Correo, ContrasenaHash, TipoMiembro, Carrera, Biografia,
    HorasDisponibles, DetalleDisponibilidad, PortafolioUrl, Estado, TerminosAceptadosEn, CreadoEn, ActualizadoEn) VALUES
    (1, N'Leonardo', N'Brenes', N'Arias', N'leonardo.brenes@ucenfotec.ac.cr', 'AQAAAAIAAYagAAAAEBUaojuttG5qfvkZGOeLQmcxNsxxrob64SprGvnbf5ykmJt7JV0e8f7da43a5wIfkg==', N'student', N'Ingeniería del Software', N'Cuarto cuatrimestre. Me interesa el desarrollo web y armar comunidades técnicas en Cenfotec.', 6, N'tardes y fines de semana', N'https://github.com/leonardobrenes', N'active', '2026-09-01 14:00:00.000', '2026-09-01 14:00:00.000', '2026-09-20 14:00:00.000'),
    (2, N'Donatello', N'Quirós', NULL, N'donatello.quiros@ucenfotec.ac.cr', 'AQAAAAIAAYagAAAAEBUaojuttG5qfvkZGOeLQmcxNsxxrob64SprGvnbf5ykmJt7JV0e8f7da43a5wIfkg==', N'teacher', N'Ciberseguridad', N'Docente de redes y seguridad. Busco proyectos aplicados para mis cursos.', 4, N'martes y jueves', NULL, N'active', '2026-09-01 14:00:00.000', '2026-09-01 14:00:00.000', '2026-09-01 14:00:00.000'),
    (3, N'Rafael', N'Montero', N'Chaves', N'rafael.montero@ucenfotec.ac.cr', 'AQAAAAIAAYagAAAAEBUaojuttG5qfvkZGOeLQmcxNsxxrob64SprGvnbf5ykmJt7JV0e8f7da43a5wIfkg==', N'student', N'Ingeniería en Ciberseguridad', N'Coordino el grupo estudiantil de seguridad informática.', 3, N'mañanas', NULL, N'active', '2026-09-02 14:00:00.000', '2026-09-02 14:00:00.000', '2026-09-02 14:00:00.000'),
    (4, N'Miguel', N'Solano', NULL, N'miguel.solano@ucenfotec.ac.cr', 'AQAAAAIAAYagAAAAEBUaojuttG5qfvkZGOeLQmcxNsxxrob64SprGvnbf5ykmJt7JV0e8f7da43a5wIfkg==', N'staff', N'Tecnologías de Información', NULL, 0, NULL, N'https://github.com/miguelsolano', N'active', '2026-09-03 14:00:00.000', '2026-09-03 14:00:00.000', '2026-09-03 14:00:00.000');
SET IDENTITY_INSERT Usuarios OFF;

INSERT INTO Categorias (Id, Nombre, Icono) VALUES
    (N'cat-software', N'Desarrollo de software', N'bi-code-slash'),
    (N'cat-ciberseguridad', N'Ciberseguridad', N'bi-shield-lock'),
    (N'cat-sistemas', N'Sistemas e infraestructura', N'bi-hdd-network'),
    (N'cat-diseno', N'Diseño y experiencia digital', N'bi-palette'),
    (N'cat-educacion', N'Educación y mentorías', N'bi-mortarboard'),
    (N'cat-emprendimiento', N'Emprendimiento tecnológico', N'bi-rocket-takeoff'),
    (N'cat-impacto-social', N'Impacto social', N'bi-people'),
    (N'cat-otro', N'Otro', N'bi-three-dots');

INSERT INTO Competencias (Id, Nombre, Area) VALUES
    (N'comp-desarrollo-web', N'Desarrollo web (JavaScript y React)', N'Desarrollo'),
    (N'comp-diseno-ux', N'Diseño UX/UI', N'Diseño'),
    (N'comp-diseno-grafico', N'Diseño gráfico y multimedia', N'Diseño'),
    (N'comp-analisis-datos', N'Análisis de datos', N'Datos'),
    (N'comp-gestion-agil', N'Gestión ágil (Scrum)', N'Gestión'),
    (N'comp-redes', N'Redes y sistemas operativos', N'Infraestructura'),
    (N'comp-cloud', N'Cloud y DevOps', N'Infraestructura'),
    (N'comp-ciberseguridad', N'Ciberseguridad y hacking ético', N'Seguridad');

INSERT INTO Roles (Id, Nombre) VALUES
    (N'rol-frontend', N'Desarrollo frontend'),
    (N'rol-backend', N'Desarrollo backend'),
    (N'rol-ux', N'Diseño UX/UI'),
    (N'rol-datos', N'Análisis de datos'),
    (N'rol-coordinacion', N'Scrum Master / coordinación'),
    (N'rol-comunicacion', N'Documentación y difusión'),
    (N'rol-investigacion', N'Investigación'),
    (N'rol-infraestructura', N'Infraestructura y seguridad');
GO

-- ── Nivel 2 ─────────────────────────────────────────────
-- Qué competencias tiene cada usuario
INSERT INTO UsuarioCompetencias (UsuarioId, CompetenciaId, Nivel) VALUES
    (1, N'comp-desarrollo-web', N'advanced'),
    (1, N'comp-gestion-agil', N'intermediate'),
    (2, N'comp-analisis-datos', N'advanced'),
    (2, N'comp-redes', N'advanced'),
    (3, N'comp-gestion-agil', N'intermediate'),
    (3, N'comp-ciberseguridad', N'advanced'),
    (3, N'comp-analisis-datos', N'basic'),
    (4, N'comp-cloud', N'advanced'),
    (4, N'comp-diseno-ux', N'basic');

INSERT INTO UsuarioIntereses (UsuarioId, Interes) VALUES
    (1, N'software'),
    (1, N'mentorías'),
    (2, N'redes'),
    (2, N'monitoreo'),
    (3, N'hacking ético'),
    (3, N'certificaciones'),
    (4, N'infraestructura');

SET IDENTITY_INSERT Iniciativas ON;
INSERT INTO Iniciativas (Id, Titulo, Tipo, Resumen, Descripcion, Problema, Beneficiarios, CategoriaId,
    IntegrantesEstimados, Visibilidad, PropietarioId, Estado, CreadoEn, ActualizadoEn) VALUES
    (1, N'Plataforma de mentorías de programación', N'idea', N'Conectar estudiantes avanzados de software con quienes empiezan a programar.', N'Hoy las mentorías se coordinan por chat y dependen de conocidos. Proponemos una plataforma para publicar horarios, emparejar mentores por tecnología y registrar las sesiones.', N'Los estudiantes de primer ingreso no saben a quién pedir ayuda fuera de clase.', N'Estudiantes de primer ingreso de las carreras de software.', N'cat-educacion', 4, N'public', 1, N'forming', '2026-09-08 15:00:00.000', '2026-09-20 15:00:00.000'),
    (2, N'Monitoreo de la red de los laboratorios', N'challenge', N'Tablero en tiempo real del tráfico y la disponibilidad de la red de los laboratorios.', N'Cuando la red de un laboratorio se satura o se cae, el área de TI se entera por los estudiantes. Se busca un sistema de monitoreo con alertas tempranas.', N'Caídas y saturación de la red sin datos para prevenirlas.', N'Estudiantes, docentes y el área de TI.', N'cat-sistemas', 3, N'public', 2, N'project', '2026-08-30 15:00:00.000', '2026-09-20 15:00:00.000'),
    (3, N'Grupos de estudio para certificaciones de seguridad', N'need', N'Preparación entre pares para Security+, CCNA y CEH.', N'Muchos estudiantes quieren certificarse, pero estudian solos y abandonan. Se busca organizar grupos semanales con simulacros y laboratorios prácticos.', N'Baja tasa de aprobación de certificaciones por falta de acompañamiento.', N'Estudiantes de Ciberseguridad y de Redes.', N'cat-ciberseguridad', 5, N'institutional', 3, N'published', '2026-09-10 15:00:00.000', '2026-09-10 15:00:00.000'),
    (4, N'Galería web de proyectos de graduación', N'idea', N'Un sitio para mostrar los proyectos finales de todas las carreras de Cenfotec.', N'Los proyectos de graduación se presentan una vez y se pierden. Proponemos una galería pública con capturas, video y enlace al repositorio de cada proyecto.', N'El trabajo de los estudiantes no queda visible para empresas ni para nuevas generaciones.', N'Estudiantes que buscan empleo y futuros estudiantes.', N'cat-diseno', 3, N'public', 1, N'published', '2026-09-14 15:00:00.000', '2026-09-14 15:00:00.000'),
    (5, N'Reducir el tiempo de atención de la mesa de ayuda', N'challenge', N'Optimizar el proceso de tiquetes de soporte técnico del campus.', N'El tiempo promedio de resolución de un tiquete supera las 48 horas. Se busca analizar los tiquetes históricos para clasificar y priorizar mejor.', N'Insatisfacción de estudiantes y docentes por demoras en soporte técnico.', N'Personal administrativo, docentes y estudiantes.', N'cat-sistemas', 2, N'restricted', 4, N'published', '2026-09-12 15:00:00.000', '2026-09-18 15:00:00.000'),
    (6, N'Laboratorio de práctica en la nube', N'need', N'Un entorno compartido en la nube para practicar DevOps sin costo.', N'Los cursos de infraestructura necesitan servidores para practicar despliegues, pero cada estudiante paga su propia cuenta. Se busca un laboratorio común con cuotas y plantillas listas.', N'Practicar en la nube es caro y cada curso arma su entorno desde cero.', N'Estudiantes de Sistemas, Redes y Desarrollo de Software.', N'cat-sistemas', 6, N'public', 2, N'forming', '2026-09-05 15:00:00.000', '2026-09-13 15:00:00.000'),
    (7, N'Gestor de contraseñas para el grupo de investigación', N'idea', N'Herramienta privada para compartir credenciales del laboratorio de forma segura.', N'Las credenciales de los equipos del laboratorio se comparten por chat. Se propone un gestor cifrado con permisos por persona y registro de accesos.', N'Credenciales compartidas sin control ni trazabilidad.', N'Integrantes del grupo de investigación en seguridad.', N'cat-ciberseguridad', 3, N'private', 3, N'forming', '2026-09-16 15:00:00.000', '2026-09-19 15:00:00.000'),
    (8, N'CTF interuniversitario de ciberseguridad', N'challenge', N'Organizar una competencia Capture the Flag abierta a otras universidades.', N'Los estudiantes practican retos de seguridad por su cuenta. Se busca organizar un CTF anual con retos propios, tabla de posiciones e identidad visual del evento.', N'No hay un espacio para que los estudiantes midan sus habilidades de seguridad con otras universidades.', N'Estudiantes de Ciberseguridad y comunidad técnica universitaria.', N'cat-ciberseguridad', 4, N'public', 4, N'published', '2026-09-21 15:00:00.000', '2026-09-21 15:00:00.000');
SET IDENTITY_INSERT Iniciativas OFF;
GO

-- ── Nivel 3 ─────────────────────────────────────────────
-- Qué competencias requiere cada iniciativa
INSERT INTO IniciativaCompetencias (IniciativaId, CompetenciaId) VALUES
    (1, N'comp-desarrollo-web'),
    (1, N'comp-diseno-ux'),
    (1, N'comp-gestion-agil'),
    (2, N'comp-analisis-datos'),
    (2, N'comp-redes'),
    (2, N'comp-desarrollo-web'),
    (3, N'comp-gestion-agil'),
    (3, N'comp-ciberseguridad'),
    (4, N'comp-desarrollo-web'),
    (4, N'comp-diseno-grafico'),
    (5, N'comp-analisis-datos'),
    (6, N'comp-gestion-agil'),
    (6, N'comp-cloud'),
    (7, N'comp-diseno-ux'),
    (7, N'comp-desarrollo-web'),
    (8, N'comp-ciberseguridad'),
    (8, N'comp-diseno-grafico'),
    (8, N'comp-gestion-agil');

INSERT INTO IniciativaEtiquetas (IniciativaId, Etiqueta) VALUES
    (1, N'mentorías'),
    (1, N'programación'),
    (2, N'redes'),
    (2, N'monitoreo'),
    (3, N'certificaciones'),
    (3, N'tutorías'),
    (4, N'portafolio'),
    (4, N'graduación'),
    (5, N'soporte'),
    (5, N'procesos'),
    (6, N'cloud'),
    (6, N'devops'),
    (7, N'seguridad'),
    (7, N'contraseñas'),
    (8, N'ctf'),
    (8, N'competencia'),
    (8, N'evento');

-- Quién está en cada equipo (el propietario no va aquí: cuenta solo, RN-16)
INSERT INTO IniciativaMiembros (IniciativaId, UsuarioId, RolId, FechaIngreso) VALUES
    (1, 2, N'rol-backend', '2026-09-12 15:00:00.000'),
    (2, 1, N'rol-frontend', '2026-09-11 15:00:00.000'),
    (2, 3, N'rol-datos', '2026-09-11 15:00:00.000'),
    (6, 4, N'rol-infraestructura', '2026-09-13 15:00:00.000'),
    (7, 1, N'rol-frontend', '2026-09-17 15:00:00.000');
GO

-- ── Nivel 4 ─────────────────────────────────────────────
SET IDENTITY_INSERT Solicitudes ON;
INSERT INTO Solicitudes (Id, IniciativaId, UsuarioId, Mensaje, CompetenciaOfrecidaId, RolId, Disponibilidad, Estado,
    ComentarioDecision, DecididaEn, CreadoEn, ActualizadoEn) VALUES
    (1, 2, 3, N'Puedo analizar los registros de tráfico y detectar patrones de saturación.', N'comp-analisis-datos', N'rol-datos', N'6 h/semana', N'accepted', N'Bienvenido al equipo.', '2026-09-11 15:00:00.000', '2026-09-10 15:00:00.000', '2026-09-11 15:00:00.000'),
    (2, 6, 4, N'Administro servidores del campus y puedo preparar las plantillas de despliegue.', N'comp-cloud', N'rol-infraestructura', N'4 h/semana', N'accepted', NULL, '2026-09-13 15:00:00.000', '2026-09-12 15:00:00.000', '2026-09-13 15:00:00.000'),
    (3, 1, 3, N'Me gustaría coordinar los sprints y la asignación de mentores.', N'comp-gestion-agil', N'rol-coordinacion', N'3 h/semana', N'pending', NULL, NULL, '2026-09-16 15:00:00.000', '2026-09-16 15:00:00.000'),
    (4, 2, 1, N'Puedo construir el tablero web con React.', N'comp-desarrollo-web', N'rol-frontend', N'5 h/semana', N'accepted', NULL, '2026-09-11 15:00:00.000', '2026-09-10 16:00:00.000', '2026-09-11 15:00:00.000'),
    (5, 6, 3, N'Quisiera coordinar el uso del laboratorio entre los cursos.', N'comp-gestion-agil', N'rol-coordinacion', N'3 h/semana', N'rejected', N'Por ahora ya cubrimos la coordinación.', '2026-09-15 15:00:00.000', '2026-09-14 15:00:00.000', '2026-09-15 15:00:00.000');
SET IDENTITY_INSERT Solicitudes OFF;

SET IDENTITY_INSERT Proyectos ON;
INSERT INTO Proyectos (Id, IniciativaId, Nombre, Objetivo, Descripcion, FechaInicio, FechaFinEstimada, RepositorioUrl, Estado,
    CreadoEn, ActualizadoEn) VALUES
    (1, 2, N'Monitoreo de la red de los laboratorios', N'Detectar caídas y saturación de la red de los laboratorios en menos de 5 minutos.', N'Agentes ligeros en cada laboratorio, tablero web en tiempo real y alertas por correo cuando un enlace se satura o se cae.', '2026-09-20', '2026-12-15', N'https://github.com/twbs/bootstrap', N'in_progress', '2026-09-20 15:00:00.000', '2026-09-20 15:00:00.000');
SET IDENTITY_INSERT Proyectos OFF;
GO

-- ── Nivel 5 ─────────────────────────────────────────────
INSERT INTO ProyectoTecnologias (ProyectoId, Tecnologia) VALUES
    (1, N'Node.js'),
    (1, N'Prometheus'),
    (1, N'Grafana');
GO

-- Verificación rápida (Paso 6 del plan de migración): filas esperadas
SELECT 'Usuarios' AS Tabla, COUNT(*) AS Filas FROM Usuarios UNION ALL
SELECT 'Categorias', COUNT(*) FROM Categorias UNION ALL
SELECT 'Competencias', COUNT(*) FROM Competencias UNION ALL
SELECT 'Roles', COUNT(*) FROM Roles UNION ALL
SELECT 'UsuarioCompetencias', COUNT(*) FROM UsuarioCompetencias UNION ALL
SELECT 'UsuarioIntereses', COUNT(*) FROM UsuarioIntereses UNION ALL
SELECT 'Iniciativas', COUNT(*) FROM Iniciativas UNION ALL
SELECT 'IniciativaCompetencias', COUNT(*) FROM IniciativaCompetencias UNION ALL
SELECT 'IniciativaEtiquetas', COUNT(*) FROM IniciativaEtiquetas UNION ALL
SELECT 'IniciativaMiembros', COUNT(*) FROM IniciativaMiembros UNION ALL
SELECT 'Solicitudes', COUNT(*) FROM Solicitudes UNION ALL
SELECT 'Proyectos', COUNT(*) FROM Proyectos UNION ALL
SELECT 'ProyectoTecnologias', COUNT(*) FROM ProyectoTecnologias;
-- Esperado: 4 · 8 · 8 · 8 · 9 · 7 · 8 · 18 · 17 · 5 · 5 · 1 · 3
GO
```


**Ejecutarlos, en orden:**

En **Windows**, desde `servidor-net`. `-E` usa tu usuario de Windows; `-f 65001` lee los archivos en UTF-8 para que las tildes queden bien:

```powershell
foreach ($f in '00-borrar', '01-crear', '02-datos') { sqlcmd -S localhost\SQLEXPRESS -E -f 65001 -i "sql\$f.sql" }
```

En **Mac**:
- **Si ya tienes el contenedor `sqlserver` de los laboratorios**, no crees otro: ejecuta `docker start sqlserver` y usa su contraseña. Uno nuevo en el mismo puerto falla con *port is already allocated*.
- **Si no lo tienes**, créalo una sola vez, igual que en EF Lab 1. En una Mac con chip Apple, activa antes en Docker Desktop *Settings → General → Use Rosetta for x86_64/amd64 emulation*. Después basta con `docker start sqlserver`.

```bash
docker run -d --name sqlserver --platform linux/amd64 -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=<una contraseña fuerte>' -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

Y desde `servidor-net`:

```bash
for f in 00-borrar 01-crear 02-datos; do docker cp sql/$f.sql sqlserver:/tmp/; docker exec sqlserver /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P '<tu contraseña>' -f 65001 -i /tmp/$f.sql; done
```

En VS Code (extensión *SQL Server (mssql)*) o SSMS: abre cada archivo y ejecútalo, en el mismo orden.

**Comprobar:** el último `SELECT` de `02-datos.sql` muestra **4 · 8 · 8 · 8 · 9 · 7 · 8 · 18 · 17 · 5 · 5 · 1 · 3** filas. Prueba también que la base rechace lo que debe, por ejemplo una segunda solicitud pendiente de Rafael en la iniciativa 1:

```sql
USE InnovationHub;
SET QUOTED_IDENTIFIER ON;  -- sqlcmd lo trae apagado y sin él el INSERT falla con el error 1934
INSERT INTO Solicitudes (IniciativaId, UsuarioId, Mensaje, CompetenciaOfrecidaId, RolId, Disponibilidad)
VALUES (1, 3, N'Quiero coordinar los sprints del equipo.', 'comp-gestion-agil', 'rol-coordinacion', N'3 h/semana');
-- Esperado: error 2601 (el índice único filtrado de RN-11)
```

```powershell
# En la terminal de la raíz del repo
git add servidor-net/sql
git commit -m "Agregar los scripts SQL de la base y los datos de prueba" --trailer "Seccion: Base de datos" --trailer "Cambio: 14 tablas con PK, FK, CHECK, UNIQUE e índice filtrado; datos Cenfotec con el hash de Prueba123!"
```

---

## Commit 4 · Las entidades (una clase por tabla)

**Referencia:** EF Lab 1 (*escribir las entidades*): una clase por tabla, propiedades con los mismos nombres de las columnas, `string?` donde la columna acepta `NULL` y propiedades de navegación para las relaciones.

**Qué haces:** 13 clases en `Modelos/`. La tabla `IniciativaCompetencias` **no lleva clase**, porque solo guarda las dos llaves. EF la maneja con las listas `Iniciativa.Competencias` y `Competencia.Iniciativas` (*skip navigations*), igual que los géneros favoritos del Maratón. `IniciativaMiembro` y `UsuarioCompetencia` **sí** llevan clase, porque guardan datos propios (rol y fecha; nivel).

#### `servidor-net/Modelos/Usuario.cs` · nuevo · 29 líneas

```csharp
// Modelos/Usuario.cs · Un usuario: una fila de la tabla Usuarios
namespace InnovationHubApi.Modelos;

public class Usuario
{
    public int Id { get; set; }                                   // llave primaria
    public string Nombre { get; set; } = "";
    public string PrimerApellido { get; set; } = "";
    public string? SegundoApellido { get; set; }                  // acepta NULL
    public string Correo { get; set; } = "";                      // UNIQUE (RN-01)
    public string ContrasenaHash { get; set; } = "";              // el hash, nunca la contraseña
    public string TipoMiembro { get; set; } = "";                 // student · teacher · staff
    public string Carrera { get; set; } = "";
    public string? Biografia { get; set; }
    public byte HorasDisponibles { get; set; }                    // TINYINT
    public string? DetalleDisponibilidad { get; set; }
    public string? PortafolioUrl { get; set; }
    public string Estado { get; set; } = "active";                // active · inactive (RN-03)
    public DateTime? TerminosAceptadosEn { get; set; }
    public DateTime CreadoEn { get; set; }
    public DateTime ActualizadoEn { get; set; }

    // Navegaciones
    public List<UsuarioCompetencia> Competencias { get; set; } = new List<UsuarioCompetencia>();
    public List<UsuarioInteres> Intereses { get; set; } = new List<UsuarioInteres>();
    public List<Iniciativa> IniciativasPropias { get; set; } = new List<Iniciativa>();     // las que es propietario
    public List<IniciativaMiembro> Membresias { get; set; } = new List<IniciativaMiembro>(); // los equipos donde está
    public List<Solicitud> Solicitudes { get; set; } = new List<Solicitud>();               // las que envió
}
```

#### `servidor-net/Modelos/Categoria.cs` · nuevo · 11 líneas

```csharp
// Modelos/Categoria.cs · Una categoría del catálogo (Id de texto: 'cat-educacion')
namespace InnovationHubApi.Modelos;

public class Categoria
{
    public string Id { get; set; } = "";
    public string Nombre { get; set; } = "";
    public string? Icono { get; set; }

    public List<Iniciativa> Iniciativas { get; set; } = new List<Iniciativa>();
}
```

#### `servidor-net/Modelos/Competencia.cs` · nuevo · 12 líneas

```csharp
// Modelos/Competencia.cs · Una competencia del catálogo (Id de texto: 'comp-cloud')
namespace InnovationHubApi.Modelos;

public class Competencia
{
    public string Id { get; set; } = "";
    public string Nombre { get; set; } = "";
    public string? Area { get; set; }

    // Muchos a muchos sin datos propios: las iniciativas que la requieren (tabla IniciativaCompetencias)
    public List<Iniciativa> Iniciativas { get; set; } = new List<Iniciativa>();
}
```

#### `servidor-net/Modelos/Rol.cs` · nuevo · 8 líneas

```csharp
// Modelos/Rol.cs · Un rol del catálogo (Id de texto: 'rol-frontend')
namespace InnovationHubApi.Modelos;

public class Rol
{
    public string Id { get; set; } = "";
    public string Nombre { get; set; } = "";
}
```

#### `servidor-net/Modelos/TokenRevocado.cs` · nuevo · 8 líneas

```csharp
// Modelos/TokenRevocado.cs · Un token cerrado con POST /auth/logout
namespace InnovationHubApi.Modelos;

public class TokenRevocado
{
    public Guid Jti { get; set; }                                 // el identificador del JWT
    public DateTime ExpiraEn { get; set; }                        // cuándo vence el token
}
```

#### `servidor-net/Modelos/UsuarioCompetencia.cs` · nuevo · 13 líneas

```csharp
// Modelos/UsuarioCompetencia.cs · Tabla intermedia usuario–competencia, con dato propio (Nivel).
// Por ese dato propio es una entidad y no solo una lista de competencias.
namespace InnovationHubApi.Modelos;

public class UsuarioCompetencia
{
    public int UsuarioId { get; set; }                            // llave primaria compuesta + foránea
    public string CompetenciaId { get; set; } = "";               // llave primaria compuesta + foránea
    public string Nivel { get; set; } = "";                       // basic · intermediate · advanced

    public Usuario Usuario { get; set; } = null!;
    public Competencia Competencia { get; set; } = null!;
}
```

#### `servidor-net/Modelos/UsuarioInteres.cs` · nuevo · 10 líneas

```csharp
// Modelos/UsuarioInteres.cs · Un interés de un usuario (antes, un texto del arreglo users.interests)
namespace InnovationHubApi.Modelos;

public class UsuarioInteres
{
    public int UsuarioId { get; set; }
    public string Interes { get; set; } = "";

    public Usuario Usuario { get; set; } = null!;
}
```

#### `servidor-net/Modelos/Iniciativa.cs` · nuevo · 29 líneas

```csharp
// Modelos/Iniciativa.cs · Una iniciativa: una fila de la tabla Iniciativas
namespace InnovationHubApi.Modelos;

public class Iniciativa
{
    public int Id { get; set; }
    public string Titulo { get; set; } = "";
    public string Tipo { get; set; } = "";                        // idea · need · challenge (RN-04)
    public string Resumen { get; set; } = "";
    public string Descripcion { get; set; } = "";
    public string Problema { get; set; } = "";
    public string Beneficiarios { get; set; } = "";
    public string CategoriaId { get; set; } = "";                 // llave foránea → Categorias
    public byte IntegrantesEstimados { get; set; }                // TINYINT, incluye al propietario
    public string Visibilidad { get; set; } = "";                 // public · institutional · restricted · private
    public int PropietarioId { get; set; }                        // llave foránea → Usuarios (RN-02)
    public string Estado { get; set; } = "published";             // draft · published · forming · project · archived
    public DateTime CreadoEn { get; set; }
    public DateTime ActualizadoEn { get; set; }

    // Navegaciones
    public Categoria Categoria { get; set; } = null!;
    public Usuario Propietario { get; set; } = null!;
    public List<Competencia> Competencias { get; set; } = new List<Competencia>();          // muchos a muchos (skip navigation)
    public List<IniciativaEtiqueta> Etiquetas { get; set; } = new List<IniciativaEtiqueta>();
    public List<IniciativaMiembro> Miembros { get; set; } = new List<IniciativaMiembro>();  // el equipo, sin el propietario
    public List<Solicitud> Solicitudes { get; set; } = new List<Solicitud>();
    public Proyecto? Proyecto { get; set; }                                                  // 1 a 0..1 (RN-18)
}
```

#### `servidor-net/Modelos/IniciativaEtiqueta.cs` · nuevo · 10 líneas

```csharp
// Modelos/IniciativaEtiqueta.cs · Una etiqueta de una iniciativa (antes, un texto del arreglo tags)
namespace InnovationHubApi.Modelos;

public class IniciativaEtiqueta
{
    public int IniciativaId { get; set; }
    public string Etiqueta { get; set; } = "";

    public Iniciativa Iniciativa { get; set; } = null!;
}
```

#### `servidor-net/Modelos/IniciativaMiembro.cs` · nuevo · 15 líneas

```csharp
// Modelos/IniciativaMiembro.cs · Tabla intermedia iniciativa–usuario (el equipo), con datos propios:
// el rol y la fecha de ingreso. Por esos datos es una entidad y no una lista List<Usuario>.
namespace InnovationHubApi.Modelos;

public class IniciativaMiembro
{
    public int IniciativaId { get; set; }                         // llave primaria compuesta + foránea
    public int UsuarioId { get; set; }                            // llave primaria compuesta + foránea (RN-15)
    public string RolId { get; set; } = "";                       // llave foránea → Roles
    public DateTime FechaIngreso { get; set; }

    public Iniciativa Iniciativa { get; set; } = null!;
    public Usuario Usuario { get; set; } = null!;
    public Rol Rol { get; set; } = null!;
}
```

#### `servidor-net/Modelos/Solicitud.cs` · nuevo · 23 líneas

```csharp
// Modelos/Solicitud.cs · Una solicitud de participación: una fila de la tabla Solicitudes
namespace InnovationHubApi.Modelos;

public class Solicitud
{
    public int Id { get; set; }
    public int IniciativaId { get; set; }                         // llave foránea → Iniciativas
    public int UsuarioId { get; set; }                            // llave foránea → Usuarios (el solicitante)
    public string Mensaje { get; set; } = "";
    public string CompetenciaOfrecidaId { get; set; } = "";       // llave foránea → Competencias
    public string RolId { get; set; } = "";                       // llave foránea → Roles
    public string Disponibilidad { get; set; } = "";              // "3 h/semana"
    public string Estado { get; set; } = "pending";               // pending · accepted · rejected · cancelled
    public string? ComentarioDecision { get; set; }
    public DateTime? DecididaEn { get; set; }
    public DateTime CreadoEn { get; set; }
    public DateTime ActualizadoEn { get; set; }

    public Iniciativa Iniciativa { get; set; } = null!;
    public Usuario Usuario { get; set; } = null!;
    public Competencia CompetenciaOfrecida { get; set; } = null!;
    public Rol Rol { get; set; } = null!;
}
```

#### `servidor-net/Modelos/Proyecto.cs` · nuevo · 21 líneas

```csharp
// Modelos/Proyecto.cs · Un proyecto: una fila de la tabla Proyectos.
// Su CRUD no se migra en esta entrega, pero la tabla se usa para projectId y RN-09 / RN-19.
namespace InnovationHubApi.Modelos;

public class Proyecto
{
    public int Id { get; set; }
    public int IniciativaId { get; set; }                         // llave foránea UNIQUE → Iniciativas (RN-18)
    public string Nombre { get; set; } = "";
    public string Objetivo { get; set; } = "";
    public string Descripcion { get; set; } = "";
    public DateOnly FechaInicio { get; set; }                     // DATE
    public DateOnly? FechaFinEstimada { get; set; }
    public string? RepositorioUrl { get; set; }
    public string Estado { get; set; } = "planning";
    public DateTime CreadoEn { get; set; }
    public DateTime ActualizadoEn { get; set; }

    public Iniciativa Iniciativa { get; set; } = null!;
    public List<ProyectoTecnologia> Tecnologias { get; set; } = new List<ProyectoTecnologia>();
}
```

#### `servidor-net/Modelos/ProyectoTecnologia.cs` · nuevo · 10 líneas

```csharp
// Modelos/ProyectoTecnologia.cs · Una tecnología de un proyecto (antes, un texto del arreglo technologies)
namespace InnovationHubApi.Modelos;

public class ProyectoTecnologia
{
    public int ProyectoId { get; set; }
    public string Tecnologia { get; set; } = "";

    public Proyecto Proyecto { get; set; } = null!;
}
```


**Comprobar:** `dotnet build` termina con 0 errores.

```powershell
# En la terminal de la raíz del repo
git add servidor-net/Modelos
git commit -m "Agregar las entidades del modelo" --trailer "Seccion: Entity Framework" --trailer "Cambio: Una entidad por tabla con sus navegaciones; IniciativaCompetencias como skip navigation"
```

---

## Commit 5 · El DbContext

**Referencia:** EF Lab 1 (*el DbContext*) y el `MaratonContext` de la guía de migración, con `HasKey` compuestas, `HasOne`/`WithMany`, `OnDelete` y `UsingEntity`.

**Qué haces:** un `DbSet` por tabla. Describes las llaves compuestas, las relaciones con el **mismo** comportamiento al borrar que el script (`Restrict` = NO ACTION, `Cascade`) y la tabla intermedia `IniciativaCompetencias`. Además, las fechas `DATETIME2` se leen como UTC, para que el JSON salga con la `Z` final como pide el contrato. La base la crean los scripts: el contexto solo la describe.

#### `servidor-net/Datos/InnovationHubContext.cs` · nuevo · 155 líneas

```csharp
// Datos/InnovationHubContext.cs · La puerta de entrada a la base InnovationHub.
// La base la crean los scripts de sql/ (01-crear.sql). Este contexto solo describe esas tablas
// para que EF sepa cómo leerlas y escribirlas: no crea ni modifica la base.
using InnovationHubApi.Modelos;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Storage.ValueConversion;

namespace InnovationHubApi.Datos;

public class InnovationHubContext : DbContext
{
    public InnovationHubContext(DbContextOptions<InnovationHubContext> opciones) : base(opciones)
    {
    }

    // Un DbSet por tabla. IniciativaCompetencias no tiene DbSet propio: es una tabla intermedia
    // sin datos propios y EF la maneja por dentro con las listas Iniciativa.Competencias y Competencia.Iniciativas.
    public DbSet<Usuario> Usuarios => Set<Usuario>();
    public DbSet<Categoria> Categorias => Set<Categoria>();
    public DbSet<Competencia> Competencias => Set<Competencia>();
    public DbSet<Rol> Roles => Set<Rol>();
    public DbSet<TokenRevocado> TokensRevocados => Set<TokenRevocado>();
    public DbSet<UsuarioCompetencia> UsuarioCompetencias => Set<UsuarioCompetencia>();
    public DbSet<UsuarioInteres> UsuarioIntereses => Set<UsuarioInteres>();
    public DbSet<Iniciativa> Iniciativas => Set<Iniciativa>();
    public DbSet<IniciativaEtiqueta> IniciativaEtiquetas => Set<IniciativaEtiqueta>();
    public DbSet<IniciativaMiembro> IniciativaMiembros => Set<IniciativaMiembro>();
    public DbSet<Solicitud> Solicitudes => Set<Solicitud>();
    public DbSet<Proyecto> Proyectos => Set<Proyecto>();
    public DbSet<ProyectoTecnologia> ProyectoTecnologias => Set<ProyectoTecnologia>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // ── Nivel 1 ──────────────────────────────────────────
        modelBuilder.Entity<Usuario>(u =>
        {
            u.ToTable("Usuarios");
            u.HasIndex(x => x.Correo).IsUnique();                       // RN-01
        });
        modelBuilder.Entity<Categoria>().ToTable("Categorias");
        modelBuilder.Entity<Competencia>().ToTable("Competencias");
        modelBuilder.Entity<Rol>().ToTable("Roles");
        modelBuilder.Entity<TokenRevocado>(t =>
        {
            t.ToTable("TokensRevocados");
            t.HasKey(x => x.Jti);
        });

        // ── Nivel 2 ──────────────────────────────────────────
        modelBuilder.Entity<UsuarioCompetencia>(uc =>
        {
            uc.ToTable("UsuarioCompetencias");
            uc.HasKey(x => new { x.UsuarioId, x.CompetenciaId });       // llave compuesta: no se repite
            uc.HasOne(x => x.Usuario).WithMany(u => u.Competencias)
                .HasForeignKey(x => x.UsuarioId).OnDelete(DeleteBehavior.Cascade);
            uc.HasOne(x => x.Competencia).WithMany()
                .HasForeignKey(x => x.CompetenciaId).OnDelete(DeleteBehavior.Restrict);
        });

        modelBuilder.Entity<UsuarioInteres>(ui =>
        {
            ui.ToTable("UsuarioIntereses");
            ui.HasKey(x => new { x.UsuarioId, x.Interes });
            ui.HasOne(x => x.Usuario).WithMany(u => u.Intereses)
                .HasForeignKey(x => x.UsuarioId).OnDelete(DeleteBehavior.Cascade);
        });

        modelBuilder.Entity<Iniciativa>(i =>
        {
            i.ToTable("Iniciativas");
            i.HasOne(x => x.Categoria).WithMany(c => c.Iniciativas)
                .HasForeignKey(x => x.CategoriaId).OnDelete(DeleteBehavior.Restrict);
            i.HasOne(x => x.Propietario).WithMany(u => u.IniciativasPropias)
                .HasForeignKey(x => x.PropietarioId).OnDelete(DeleteBehavior.Restrict);

            // Muchos a muchos iniciativa–competencia por la tabla intermedia IniciativaCompetencias
            i.HasMany(x => x.Competencias).WithMany(c => c.Iniciativas)
                .UsingEntity<Dictionary<string, object>>(
                    "IniciativaCompetencias",
                    derecha => derecha.HasOne<Competencia>().WithMany()
                        .HasForeignKey("CompetenciaId").OnDelete(DeleteBehavior.Restrict),
                    izquierda => izquierda.HasOne<Iniciativa>().WithMany()
                        .HasForeignKey("IniciativaId").OnDelete(DeleteBehavior.Cascade),
                    tabla => tabla.HasKey("IniciativaId", "CompetenciaId"));
        });

        // ── Nivel 3 ──────────────────────────────────────────
        modelBuilder.Entity<IniciativaEtiqueta>(e =>
        {
            e.ToTable("IniciativaEtiquetas");
            e.HasKey(x => new { x.IniciativaId, x.Etiqueta });
            e.HasOne(x => x.Iniciativa).WithMany(i => i.Etiquetas)
                .HasForeignKey(x => x.IniciativaId).OnDelete(DeleteBehavior.Cascade);
        });

        modelBuilder.Entity<IniciativaMiembro>(m =>
        {
            m.ToTable("IniciativaMiembros");
            m.HasKey(x => new { x.IniciativaId, x.UsuarioId });          // RN-15: nadie entra dos veces
            m.HasOne(x => x.Iniciativa).WithMany(i => i.Miembros)
                .HasForeignKey(x => x.IniciativaId).OnDelete(DeleteBehavior.Restrict);
            m.HasOne(x => x.Usuario).WithMany(u => u.Membresias)
                .HasForeignKey(x => x.UsuarioId).OnDelete(DeleteBehavior.Restrict);
            m.HasOne(x => x.Rol).WithMany()
                .HasForeignKey(x => x.RolId).OnDelete(DeleteBehavior.Restrict);
        });

        // ── Nivel 4 ──────────────────────────────────────────
        modelBuilder.Entity<Solicitud>(s =>
        {
            s.ToTable("Solicitudes");
            s.HasOne(x => x.Iniciativa).WithMany(i => i.Solicitudes)
                .HasForeignKey(x => x.IniciativaId).OnDelete(DeleteBehavior.Restrict);
            s.HasOne(x => x.Usuario).WithMany(u => u.Solicitudes)
                .HasForeignKey(x => x.UsuarioId).OnDelete(DeleteBehavior.Restrict);
            s.HasOne(x => x.CompetenciaOfrecida).WithMany()
                .HasForeignKey(x => x.CompetenciaOfrecidaId).OnDelete(DeleteBehavior.Restrict);
            s.HasOne(x => x.Rol).WithMany()
                .HasForeignKey(x => x.RolId).OnDelete(DeleteBehavior.Restrict);
        });

        modelBuilder.Entity<Proyecto>(p =>
        {
            p.ToTable("Proyectos");
            p.HasOne(x => x.Iniciativa).WithOne(i => i.Proyecto)       // 1 a 0..1: IniciativaId UNIQUE (RN-18)
                .HasForeignKey<Proyecto>(x => x.IniciativaId).OnDelete(DeleteBehavior.Restrict);
        });

        // ── Nivel 5 ──────────────────────────────────────────
        modelBuilder.Entity<ProyectoTecnologia>(t =>
        {
            t.ToTable("ProyectoTecnologias");
            t.HasKey(x => new { x.ProyectoId, x.Tecnologia });
            t.HasOne(x => x.Proyecto).WithMany(p => p.Tecnologias)
                .HasForeignKey(x => x.ProyectoId).OnDelete(DeleteBehavior.Cascade);
        });

        // ── Fechas en UTC ────────────────────────────────────
        // DATETIME2 no guarda la zona horaria. Las fechas se guardan en UTC (SYSUTCDATETIME), así que al leerlas
        // se marcan como UTC; así el JSON sale con la Z final, como pide el contrato.
        ValueConverter<DateTime, DateTime> utc = new ValueConverter<DateTime, DateTime>(
            v => v.ToUniversalTime(), v => DateTime.SpecifyKind(v, DateTimeKind.Utc));
        ValueConverter<DateTime?, DateTime?> utcNulo = new ValueConverter<DateTime?, DateTime?>(
            v => v.HasValue ? v.Value.ToUniversalTime() : v,
            v => v.HasValue ? DateTime.SpecifyKind(v.Value, DateTimeKind.Utc) : v);
        foreach (var entidad in modelBuilder.Model.GetEntityTypes())
        {
            foreach (var propiedad in entidad.GetProperties())
            {
                if (propiedad.ClrType == typeof(DateTime)) propiedad.SetValueConverter(utc);
                else if (propiedad.ClrType == typeof(DateTime?)) propiedad.SetValueConverter(utcNulo);
            }
        }
    }
}
```


**Comprobar:** `dotnet build` termina con 0 errores.

```powershell
# En la terminal de la raíz del repo
git add servidor-net/Datos
git commit -m "Agregar el DbContext con las relaciones de la base" --trailer "Seccion: Entity Framework" --trailer "Cambio: Un DbSet por tabla, llaves compuestas, ON DELETE igual al script y fechas leídas en UTC"
```

---

## Commit 6 · Conectar a la base y los catálogos

**Referencia:** EF Lab 1 (*guardar la cadena en User Secrets y probar la conexión*), EF Lab 3 (*listar con Select a un DTO*) y el API de la Veterinaria (*Program.cs, el primer controlador y CORS*).

**Qué haces:**
1. Guardas la cadena de conexión en User Secrets. **Nunca** va en `appsettings.json`.
2. `Program.cs` registra el `DbContext`, el servicio y CORS para `http://localhost:5173`.
3. Escribes el primer CRUD de lectura: `GET /api/categories`, `/skills` y `/roles`, con los formularios de React. El controlador recibe el servicio por el constructor y el servicio hace `Select` a un record.

Desde `servidor-net`:

```powershell
# Windows
dotnet user-secrets set "ConnectionStrings:InnovationHub" "Server=localhost\SQLEXPRESS;Database=InnovationHub;Trusted_Connection=True;TrustServerCertificate=True"
```

```bash
# Mac
dotnet user-secrets set 'ConnectionStrings:InnovationHub' 'Server=localhost,1433;Database=InnovationHub;User Id=sa;Password=<tu contraseña>;TrustServerCertificate=True'
```

#### `servidor-net/Dtos/CatalogoDtos.cs` · nuevo · 7 líneas

```csharp
// Dtos/CatalogoDtos.cs · Lo que sale en GET /categories, /skills y /roles.
// Los nombres de las propiedades son los del contrato (en inglés); ASP.NET Core los escribe en camelCase.
namespace InnovationHubApi.Dtos;

public record CategoriaDto(string Id, string Name, string? Icon);     // { "id", "name", "icon" }
public record CompetenciaCatalogoDto(string Id, string Name, string? Area);
public record RolDto(string Id, string Name);
```

#### `servidor-net/Servicios/CatalogoServicio.cs` · nuevo · 41 líneas

```csharp
// Servicios/CatalogoServicio.cs · Antes: catalogos.repository.js + catalogos.controller.js
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using Microsoft.EntityFrameworkCore;

namespace InnovationHubApi.Servicios;

public class CatalogoServicio
{
    private InnovationHubContext contexto;

    public CatalogoServicio(InnovationHubContext contexto)
    {
        this.contexto = contexto;
    }

    // Los tres catálogos ordenados por nombre, como Express (sort({ name: 1 }))
    public async Task<List<CategoriaDto>> CategoriasAsync()
    {
        return await contexto.Categorias
            .OrderBy(c => c.Nombre)
            .Select(c => new CategoriaDto(c.Id, c.Nombre, c.Icono))
            .ToListAsync();
    }

    public async Task<List<CompetenciaCatalogoDto>> CompetenciasAsync()
    {
        return await contexto.Competencias
            .OrderBy(c => c.Nombre)
            .Select(c => new CompetenciaCatalogoDto(c.Id, c.Nombre, c.Area))
            .ToListAsync();
    }

    public async Task<List<RolDto>> RolesAsync()
    {
        return await contexto.Roles
            .OrderBy(r => r.Nombre)
            .Select(r => new RolDto(r.Id, r.Nombre))
            .ToListAsync();
    }
}
```

#### `servidor-net/Controllers/CatalogosController.cs` · nuevo · 39 líneas

```csharp
// Controllers/CatalogosController.cs · Antes: catalogos.routes.js. Rutas públicas.
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Mvc;

namespace InnovationHubApi.Controllers;

[ApiController]
[Route("api")]
public class CatalogosController : ControllerBase
{
    private CatalogoServicio servicio;

    public CatalogosController(CatalogoServicio servicio)
    {
        this.servicio = servicio;
    }

    // GET /api/categories
    [HttpGet("categories")]
    public async Task<ActionResult<List<CategoriaDto>>> Categorias()
    {
        return Ok(await servicio.CategoriasAsync());
    }

    // GET /api/skills
    [HttpGet("skills")]
    public async Task<ActionResult<List<CompetenciaCatalogoDto>>> Competencias()
    {
        return Ok(await servicio.CompetenciasAsync());
    }

    // GET /api/roles
    [HttpGet("roles")]
    public async Task<ActionResult<List<RolDto>>> Roles()
    {
        return Ok(await servicio.RolesAsync());
    }
}
```

#### `servidor-net/Program.cs` · reemplaza la versión anterior · 36 líneas

```csharp
// Program.cs · Arranca el servidor (antes: server.js + app.js del servidor Express).
// Día 1: base de datos, servicios, CORS y controladores. El token y el formato de error se agregan el día 2.
using InnovationHubApi.Datos;
using InnovationHubApi.Servicios;
using Microsoft.EntityFrameworkCore;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// 1. Los controladores (las rutas)
builder.Services.AddControllers();

// 2. La base de datos: la cadena sale de User Secrets (nunca del repositorio)
string cadena = builder.Configuration.GetConnectionString("InnovationHub")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:InnovationHub en User Secrets.");
builder.Services.AddDbContext<InnovationHubContext>(opciones => opciones.UseSqlServer(cadena));

// 3. Los servicios: ASP.NET Core los crea y se los entrega a los controladores por el constructor
builder.Services.AddScoped<CatalogoServicio>();

// 4. CORS explícito: solo el cliente React (antes: cors({ origin: CLIENT_ORIGIN }))
string origenCliente = builder.Configuration["OrigenCliente"] ?? "http://localhost:5173";
builder.Services.AddCors(opciones =>
{
    opciones.AddPolicy("Cliente", politica => politica
        .WithOrigins(origenCliente)
        .AllowAnyHeader()
        .AllowAnyMethod()
        .WithExposedHeaders("Location"));
});

WebApplication app = builder.Build();

app.UseCors("Cliente");
app.MapControllers();

app.Run();
```

#### `servidor-net/catalogos.http` · nuevo · 13 líneas

```http
# catalogos.http · Pruebas de los catálogos (extensión REST Client de VS Code)
# Con dotnet run en servidor-net. Son rutas públicas: no necesitan token.

@api = http://localhost:5080/api

### 1. Categorías  →  200, 8 categorías ordenadas por nombre
GET {{api}}/categories

### 2. Competencias  →  200, 8 competencias
GET {{api}}/skills

### 3. Roles  →  200, 8 roles
GET {{api}}/roles
```


**Comprobar:**
1. `dotnet run`.
2. En `catalogos.http`, envía las 3 peticiones: cada una responde **200** con 8 elementos.
3. Si `dotnet run` dice *Falta ConnectionStrings:InnovationHub*, revisa `dotnet user-secrets list`.

```powershell
# En la terminal de la raíz del repo
git add servidor-net/Program.cs servidor-net/Dtos servidor-net/Servicios servidor-net/Controllers servidor-net/catalogos.http
git commit -m "Conectar el servidor a la base y agregar los catálogos" --trailer "Seccion: Catálogos" --trailer "Cambio: Cadena en User Secrets, CORS para el cliente y GET /categories, /skills y /roles con Select a DTO"
```

---

## Commit 7 · El formato de error del contrato

**Referencia:** la guía de migración del Maratón, pasos 3 y 7 (`RespuestaError`, la clase `Errores`, `InvalidModelStateResponseFactory`, `UseExceptionHandler` y `MapFallback`). **Ojo:** tu contrato no usa el formato del Maratón. El tuyo es `{ "error": { "code", "message", "details": [ { "field", "message" } ] } }`, con `details` **siempre como arreglo**, y los mismos códigos y mensajes de `ErrorApi.js`.

**Qué haces:**
- Agregas los records del error y un `JsonConverter` para que las fechas salgan `2026-09-08T15:00:00.000Z`, igual que Express.
- `Program.cs` crece:
  - el JSON sin escapar las tildes;
  - un JSON roto da 400 «El cuerpo de la petición no es JSON válido.»;
  - una ruta o un verbo que no existen dan 404 `NOT_FOUND`;
  - un error inesperado da 500 `INTERNAL_ERROR`, sin trazas.

#### `servidor-net/Dtos/RespuestaError.cs` · nuevo · 52 líneas

```csharp
// Dtos/RespuestaError.cs · El formato de error del contrato (docs/api-contract.md, sección 1.3):
// { "error": { "code": "VALIDATION_ERROR", "message": "Hay datos inválidos.", "details": [ { "field", "message" } ] } }
// Antes: utils/ErrorApi.js + middleware/manejadorErrores.js del servidor Express.
namespace InnovationHubApi.Dtos;

public record DetalleCampo(string Field, string Message);                        // un mensaje por campo
public record CuerpoError(string Code, string Message, List<DetalleCampo> Details); // details siempre es un arreglo
public record RespuestaError(CuerpoError Error);                                 // la envoltura { "error": … }

// Los errores que se repiten, con los mismos códigos y mensajes de Express (ErrorApi.validacion, …)
public static class Errores
{
    public static RespuestaError Crear(string code, string message, List<DetalleCampo>? details = null)
    {
        return new RespuestaError(new CuerpoError(code, message, details ?? new List<DetalleCampo>()));
    }

    public static RespuestaError Validacion(List<DetalleCampo> details, string message = "Hay datos inválidos.")
    {
        return Crear("VALIDATION_ERROR", message, details);
    }

    public static RespuestaError NoAutenticado(string message = "Necesitás iniciar sesión.")
    {
        return Crear("UNAUTHORIZED", message);
    }

    public static RespuestaError CredencialesInvalidas()
    {
        return Crear("INVALID_CREDENTIALS", "Correo o contraseña incorrectos.");
    }

    public static RespuestaError Prohibido(string message = "No tenés permiso para realizar esta acción.")
    {
        return Crear("FORBIDDEN", message);
    }

    public static RespuestaError NoEncontrado(string message = "El recurso no existe.")
    {
        return Crear("NOT_FOUND", message);
    }

    public static RespuestaError Conflicto(string code, string message)
    {
        return Crear(code, message);
    }

    public static RespuestaError Interno()
    {
        return Crear("INTERNAL_ERROR", "Ocurrió un error inesperado.");
    }
}
```

#### `servidor-net/Dtos/FechaUtcConverter.cs` · nuevo · 20 líneas

```csharp
// Dtos/FechaUtcConverter.cs · Escribe las fechas como el contrato y como Express: 2026-09-08T15:00:00.000Z
// (ISO 8601 en UTC, siempre con milisegundos y la Z final).
using System.Globalization;
using System.Text.Json;
using System.Text.Json.Serialization;

namespace InnovationHubApi.Dtos;

public class FechaUtcConverter : JsonConverter<DateTime>
{
    public override DateTime Read(ref Utf8JsonReader reader, Type typeToConvert, JsonSerializerOptions options)
    {
        return reader.GetDateTime().ToUniversalTime();
    }

    public override void Write(Utf8JsonWriter writer, DateTime value, JsonSerializerOptions options)
    {
        writer.WriteStringValue(value.ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss.fff'Z'", CultureInfo.InvariantCulture));
    }
}
```

#### `servidor-net/Program.cs` · reemplaza la versión anterior · 110 líneas

```csharp
// Program.cs · Arranca el servidor. Antes: server.js + app.js + middleware/ del servidor Express.
// (Commit 7: JSON y formato de error. El token se agrega en el commit 8.)
using System.Text.Encodings.Web;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.EntityFrameworkCore;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// ── 1. Controladores y JSON ─────────────────────────────────────────────
// El JSON sale igual que en Express: camelCase (por defecto), tildes sin escapar y fechas …T15:00:00.000Z
builder.Services
    .AddControllers(opciones => opciones.AllowEmptyInputInBodyModelBinding = true)   // sin cuerpo = DTO null
    .AddJsonOptions(opciones =>
    {
        opciones.JsonSerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
        opciones.JsonSerializerOptions.Converters.Add(new FechaUtcConverter());
    })
    // Si ASP.NET Core no puede leer el cuerpo, responde con el formato del contrato (no con el suyo)
    .ConfigureApiBehaviorOptions(opciones =>
    {
        opciones.InvalidModelStateResponseFactory = contexto =>
        {
            List<DetalleCampo> detalles = new List<DetalleCampo>();
            foreach (KeyValuePair<string, ModelStateEntry> entrada in contexto.ModelState)
            {
                foreach (ModelError error in entrada.Value.Errors)
                {
                    // Un texto que no es JSON: lo mismo que el entity.parse.failed de Express
                    if (!error.ErrorMessage.StartsWith("The JSON value could not be converted"))
                    {
                        return new BadRequestObjectResult(
                            Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."));
                    }
                }
                // Un campo con un tipo que no corresponde, por ejemplo "estimatedMembers": "cuatro"
                string campo = entrada.Key.StartsWith("$.") ? entrada.Key.Substring(2) : entrada.Key;
                detalles.Add(new DetalleCampo(campo, "El valor no tiene el formato correcto."));
            }
            return new BadRequestObjectResult(Errores.Validacion(detalles));
        };
    });
// Las respuestas que se escriben fuera de los controladores (401, 404, 500) usan el mismo formato
builder.Services.ConfigureHttpJsonOptions(opciones =>
{
    opciones.SerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
    opciones.SerializerOptions.Converters.Add(new FechaUtcConverter());
});

// ── 2. Base de datos: la cadena sale de User Secrets (nunca del repositorio) ──
string cadena = builder.Configuration.GetConnectionString("InnovationHub")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:InnovationHub en User Secrets.");
builder.Services.AddDbContext<InnovationHubContext>(opciones => opciones.UseSqlServer(cadena));

// ── 3. Servicios: ASP.NET Core los crea y los entrega por el constructor ──
builder.Services.AddScoped<CatalogoServicio>();

// ── 4. CORS explícito: solo el cliente React (antes: cors({ origin: CLIENT_ORIGIN })) ──
string origenCliente = builder.Configuration["OrigenCliente"] ?? "http://localhost:5173";
builder.Services.AddCors(opciones =>
{
    opciones.AddPolicy("Cliente", politica => politica
        .WithOrigins(origenCliente)
        .AllowAnyHeader()
        .AllowAnyMethod()
        .WithExposedHeaders("Location"));
});

WebApplication app = builder.Build();

// ── 6. Cualquier error inesperado: 500 sin trazas ni errores de la base ──
app.UseExceptionHandler(manejador => manejador.Run(async contexto =>
{
    contexto.Response.StatusCode = 500;
    await contexto.Response.WriteAsJsonAsync(Errores.Interno());
}));

// Las respuestas de error que ASP.NET Core deja sin cuerpo (por ejemplo, un verbo que la ruta no tiene)
app.UseStatusCodePages(async contexto =>
{
    HttpResponse respuesta = contexto.HttpContext.Response;
    HttpRequest peticion = contexto.HttpContext.Request;
    RespuestaError cuerpo = respuesta.StatusCode switch
    {
        401 => Errores.NoAutenticado(),
        403 => Errores.Prohibido(),
        404 or 405 => Errores.NoEncontrado($"La ruta {peticion.Method} {peticion.Path}{peticion.QueryString} no existe."),
        415 => Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."),
        _ => Errores.Interno()
    };
    if (respuesta.StatusCode == 405) respuesta.StatusCode = 404;    // como Express: la ruta no existe
    if (respuesta.StatusCode == 415) respuesta.StatusCode = 400;
    await respuesta.WriteAsJsonAsync(cuerpo);
});

app.UseCors("Cliente");
app.MapControllers();

// ── 7. Una ruta que no existe: 404 con el formato del contrato (antes: noEncontrado.js) ──
app.MapFallback(async contexto =>
{
    contexto.Response.StatusCode = 404;
    await contexto.Response.WriteAsJsonAsync(
        Errores.NoEncontrado($"La ruta {contexto.Request.Method} {contexto.Request.Path}{contexto.Request.QueryString} no existe."));
});

app.Run();
```


**Comprobar:** `dotnet run` y, en la otra terminal, con `curl`. En PowerShell se escribe `curl.exe`, porque `curl` a secas es otro comando:

```powershell
curl.exe -i http://localhost:5080/api/no-existe
curl.exe -i -X DELETE http://localhost:5080/api/categories
```

- El primero responde 404 `{"error":{"code":"NOT_FOUND","message":"La ruta GET /api/no-existe no existe.","details":[]}}`.
- El segundo responde 404, en el mismo formato, porque ese verbo no existe en esa ruta.

En Mac es lo mismo con `curl -i`.

```powershell
# En la terminal de la raíz del repo
git add servidor-net/Dtos servidor-net/Program.cs
git commit -m "Agregar el formato de error del contrato y el JSON igual a Express" --trailer "Seccion: servidor-net" --trailer "Cambio: Errores con code, message y details; JSON inválido 400, ruta inexistente 404 y 500 sin trazas"
```

---

## Commit 8 · Registro, inicio y cierre de sesión con JWT

**Referencia:** el API de la Veterinaria, **Parte C**: `PasswordHasher`, el token firmado con `JsonWebTokenHandler`, `AddJwtBearer`, `[Authorize]` y la clave en User Secrets. Además, EF Lab 2 (*DTOs como records y validar antes de guardar*).

**Qué haces:**
- `Validacion.cs` trae las revisiones de `comunes.js`. `AuthServicio` valida igual que `auth.schemas.js`, con los mismos mensajes y en el mismo orden.
- Registras con `PasswordHasher`. El correo repetido da 409 `EMAIL_TAKEN`.
- El login devuelve `{ token, tokenType, expiresAt, user }`. El token lleva `sub`, el Id del usuario, y `jti`, un identificador para poder revocarlo.
- El logout guarda el `jti` en `TokensRevocados`. `GET /auth/me` devuelve `UserMe`.
- En `Program.cs` se agregan:
  - `AddJwtBearer` con `OnTokenValidated`, que rechaza los tokens revocados;
  - `OnChallenge`, que da el 401 **con cuerpo**, porque por defecto sale vacío;
  - el equivalente de `identificar` de Express: un token roto da 401 también en las rutas públicas.

La clave del token va en User Secrets, en los dos sistemas:

```powershell
dotnet user-secrets set "Jwt:Clave" "<una clave de al menos 32 caracteres>"
```

#### `servidor-net/Servicios/Validacion.cs` · nuevo · 104 líneas

```csharp
// Servicios/Validacion.cs · Las revisiones que comparten los servicios (antes: validators/comunes.js).
// Cada Revisar… devuelve el mensaje de error, o null si el valor está bien.
using System.Text.RegularExpressions;
using InnovationHubApi.Dtos;

namespace InnovationHubApi.Servicios;

public static class Validacion
{
    public const string Obligatorio = "Este campo es obligatorio.";
    public const string OpcionInvalida = "Elegí una opción válida.";

    private static readonly Regex RegexCorreo = new Regex(@"^[^\s@]+@[^\s@]+\.[^\s@]+$");

    // Texto obligatorio entre min y max caracteres, sin contar los espacios del inicio y del final
    public static string? RevisarLargo(string? valor, int min, int max)
    {
        if (valor == null) return Obligatorio;
        int largo = valor.Trim().Length;
        if (largo < min) return $"Debe tener al menos {min} caracteres.";
        if (largo > max) return $"No debe superar los {max} caracteres.";
        return null;
    }

    public static string? RevisarCorreo(string? valor)
    {
        if (valor == null) return Obligatorio;
        if (valor.Trim().Length > 120) return "No debe superar los 120 caracteres.";
        if (!RegexCorreo.IsMatch(valor.Trim())) return "Ingresá un correo válido.";
        return null;
    }

    // El correo se guarda y se busca siempre en minúsculas
    public static string LimpiarCorreo(string? valor)
    {
        return (valor ?? "").Trim().ToLowerInvariant();
    }

    public static string? Limpiar(string? valor)
    {
        return valor?.Trim();
    }

    // ── La dirección (?page=2&type=idea…): todo llega como texto ──

    // page ≥ 1 (1 por defecto); size ≥ 1 (12 por defecto, tope 50). Como revisarPaginacion de Express.
    public static (int Page, int Size) RevisarPaginacion(string? page, string? size, List<DetalleCampo> errores)
    {
        int pagina = 1, tamano = 12;
        if (page != null)
        {
            if (!int.TryParse(page, out pagina)) Agregar(errores, "page", "Debe ser un número entero.");
            else if (pagina < 1) Agregar(errores, "page", "Debe ser 1 o mayor.");
        }
        if (size != null)
        {
            if (!int.TryParse(size, out tamano)) Agregar(errores, "size", "Debe ser un número entero.");
            else if (tamano < 1) Agregar(errores, "size", "Debe ser 1 o mayor.");
        }
        return (pagina, Math.Min(tamano, 50));
    }

    // Filtro de texto opcional (?q=, ?skill=…): el texto limpio, o null
    public static string? RevisarFiltro(string? valor, string campo, int max, List<DetalleCampo> errores)
    {
        if (valor == null) return null;
        if (valor.Trim().Length > max)
        {
            Agregar(errores, campo, $"Debe ser un texto de hasta {max} caracteres.");
            return null;
        }
        return valor.Trim();
    }

    // Filtro opcional con valores fijos (?type=idea, ?status=pending…)
    public static string? RevisarOpcion(string? valor, string campo, List<string> opciones, List<DetalleCampo> errores)
    {
        if (valor == null) return null;
        if (!opciones.Contains(valor))
        {
            Agregar(errores, campo, OpcionInvalida);
            return null;
        }
        return valor;
    }

    // Un identificador numérico en la dirección (?owner=3, ?initiativeId=2)
    public static int? RevisarId(string? valor, string campo, List<DetalleCampo> errores)
    {
        if (valor == null) return null;
        if (!int.TryParse(valor, out int id) || id < 1)
        {
            Agregar(errores, campo, "Identificador inválido.");
            return null;
        }
        return id;
    }

    // Agrega un error a la lista solo si hay mensaje (mantiene el orden en que se revisó, como Express)
    public static void Agregar(List<DetalleCampo> errores, string campo, string? mensaje)
    {
        if (mensaje != null) errores.Add(new DetalleCampo(campo, mensaje));
    }
}
```

#### `servidor-net/Servicios/SesionExtensiones.cs` · nuevo · 26 líneas

```csharp
// Servicios/SesionExtensiones.cs · Lee del token quién hace la petición (antes: req.usuario y req.token).
using System.Security.Claims;

namespace InnovationHubApi.Servicios;

public static class SesionExtensiones
{
    // El Id del usuario sale del claim "sub" del token; null si no hay sesión
    public static int? IdUsuario(this ClaimsPrincipal usuario)
    {
        string? sub = usuario.FindFirst("sub")?.Value;
        return int.TryParse(sub, out int id) ? id : null;
    }

    // El identificador del token (jti) y su vencimiento (exp, en segundos desde 1970): los usa el logout
    public static Guid? IdToken(this ClaimsPrincipal usuario)
    {
        return Guid.TryParse(usuario.FindFirst("jti")?.Value, out Guid jti) ? jti : null;
    }

    public static DateTime VenceEn(this ClaimsPrincipal usuario)
    {
        long segundos = long.Parse(usuario.FindFirst("exp")?.Value ?? "0");
        return DateTimeOffset.FromUnixTimeSeconds(segundos).UtcDateTime;
    }
}
```

#### `servidor-net/Dtos/UsuarioDtos.cs` · nuevo · 25 líneas

```csharp
// Dtos/UsuarioDtos.cs · Las representaciones de un usuario del contrato (UserPublic y UserMe).
// Ninguna incluye la contraseña ni su hash.
namespace InnovationHubApi.Dtos;

public record CompetenciaUsuarioDto(string SkillId, string Name, string Level);     // { skillId, name, level }
public record DisponibilidadDto(int HoursPerWeek, string Detail);                  // { hoursPerWeek, detail }

// UserMe = UserPublic + email, status, createdAt, updatedAt (GET /auth/me, login y registro)
public record UsuarioPropioDto(
    string Id,
    string FirstName,
    string LastName,
    string? SecondLastName,
    string FullName,
    string MemberType,
    string Career,
    string Bio,
    List<CompetenciaUsuarioDto> Skills,
    List<string> Interests,
    DisponibilidadDto Availability,
    string? PortfolioUrl,
    string Email,
    string Status,
    DateTime CreatedAt,
    DateTime UpdatedAt);
```

#### `servidor-net/Dtos/AuthDtos.cs` · nuevo · 22 líneas

```csharp
// Dtos/AuthDtos.cs · Lo que entra y sale en /api/auth.
// Los campos de entrada son nullables (string?, bool?): pueden llegar vacíos y el servicio revisa cada uno,
// con un mensaje por campo, igual que auth.schemas.js en Express.
namespace InnovationHubApi.Dtos;

// Entrada: POST /api/auth/register
public record RegistroDto(
    string? FirstName,
    string? LastName,
    string? SecondLastName,
    string? Email,
    string? Password,
    string? ConfirmPassword,
    string? MemberType,
    string? Career,
    bool? AcceptTerms);

// Entrada: POST /api/auth/login
public record LoginDto(string? Email, string? Password);

// Salida: POST /api/auth/login → { token, tokenType, expiresAt, user }
public record SesionDto(string Token, string TokenType, DateTime ExpiresAt, UsuarioPropioDto User);
```

#### `servidor-net/Servicios/UsuarioServicio.cs` · nuevo · 46 líneas

```csharp
// Servicios/UsuarioServicio.cs · Antes: usuarios.service.js (perfilPropio) + serializarUsuarioPropio
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using Microsoft.EntityFrameworkCore;

namespace InnovationHubApi.Servicios;

public class UsuarioServicio
{
    private InnovationHubContext contexto;

    public UsuarioServicio(InnovationHubContext contexto)
    {
        this.contexto = contexto;
    }

    // UserMe de un usuario activo, o null si no existe o está inactivo.
    // Select a DTO: EF arma un solo SELECT con lo necesario y nunca trae ContrasenaHash.
    public async Task<UsuarioPropioDto?> PerfilPropioAsync(int id)
    {
        return await contexto.Usuarios
            .Where(u => u.Id == id && u.Estado == "active")
            .Select(u => new UsuarioPropioDto(
                u.Id.ToString(),
                u.Nombre,
                u.PrimerApellido,
                u.SegundoApellido,
                u.Nombre + " " + u.PrimerApellido + (u.SegundoApellido != null ? " " + u.SegundoApellido : ""),
                u.TipoMiembro,
                u.Carrera,
                u.Biografia ?? "",
                u.Competencias
                    .OrderBy(c => c.Competencia.Nombre)
                    .Select(c => new CompetenciaUsuarioDto(c.CompetenciaId, c.Competencia.Nombre, c.Nivel))
                    .ToList(),
                u.Intereses.OrderBy(i => i.Interes).Select(i => i.Interes).ToList(),
                new DisponibilidadDto(u.HorasDisponibles, u.DetalleDisponibilidad ?? ""),
                u.PortafolioUrl,
                u.Correo,
                u.Estado,
                u.CreadoEn,
                u.ActualizadoEn))
            .AsSplitQuery()
            .FirstOrDefaultAsync();
    }
}
```

#### `servidor-net/Servicios/AuthServicio.cs` · nuevo · 189 líneas

```csharp
// Servicios/AuthServicio.cs · Registro, inicio y cierre de sesión.
// Antes: validators/auth.schemas.js + services/auth.service.js + repositories/tokens.repository.js
using System.Security.Claims;
using System.Text;
using System.Text.RegularExpressions;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Modelos;
using Microsoft.AspNetCore.Identity;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace InnovationHubApi.Servicios;

public class AuthServicio
{
    public static readonly List<string> TiposMiembro = new List<string> { "student", "teacher", "staff" };

    private static readonly PasswordHasher<Usuario> hasher = new PasswordHasher<Usuario>();
    // Si el correo no existe se compara igual contra un hash falso, para que la respuesta tarde lo mismo
    // y no revele qué correos están registrados (igual que HASH_FALSO en Express).
    private static readonly string HashFalso = hasher.HashPassword(new Usuario(), "no-existe-este-usuario");

    private InnovationHubContext contexto;
    private IConfiguration configuracion;
    private UsuarioServicio usuarios;

    public AuthServicio(InnovationHubContext contexto, IConfiguration configuracion, UsuarioServicio usuarios)
    {
        this.contexto = contexto;
        this.configuracion = configuracion;
        this.usuarios = usuarios;
    }

    // ── REGISTRAR ────────────────────────────────────────────
    // Un mensaje por campo, en el mismo orden que cuerpoRegistro de Express. Lista vacía = todo bien.
    public List<DetalleCampo> ValidarRegistro(RegistroDto datos)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        Validacion.Agregar(errores, "firstName", Validacion.RevisarLargo(datos.FirstName, 2, 60));
        Validacion.Agregar(errores, "lastName", Validacion.RevisarLargo(datos.LastName, 2, 60));
        Validacion.Agregar(errores, "career", Validacion.RevisarLargo(datos.Career, 2, 60));
        if (datos.SecondLastName != null)                     // opcional: si viene, la misma regla
        {
            Validacion.Agregar(errores, "secondLastName", Validacion.RevisarLargo(datos.SecondLastName, 2, 60));
        }
        Validacion.Agregar(errores, "email", Validacion.RevisarCorreo(datos.Email));

        string? mensajeClave = RevisarClave(datos.Password);
        Validacion.Agregar(errores, "password", mensajeClave);
        if (datos.ConfirmPassword == null)
        {
            Validacion.Agregar(errores, "confirmPassword", Validacion.Obligatorio);
        }
        else if (mensajeClave == null && datos.ConfirmPassword != datos.Password)
        {
            Validacion.Agregar(errores, "confirmPassword", "Las contraseñas no coinciden.");
        }

        if (datos.MemberType == null || !TiposMiembro.Contains(datos.MemberType))
        {
            Validacion.Agregar(errores, "memberType", Validacion.OpcionInvalida);
        }
        if (datos.AcceptTerms != true)
        {
            Validacion.Agregar(errores, "acceptTerms", "Debés aceptar los términos de uso.");
        }
        return errores;
    }

    private static string? RevisarClave(string? clave)
    {
        if (clave == null) return Validacion.Obligatorio;
        if (clave.Length < 8) return "Debe tener al menos 8 caracteres.";
        if (clave.Length > 72) return "No debe superar los 72 caracteres.";
        if (!Regex.IsMatch(clave, "[A-Za-zÁÉÍÓÚáéíóúÑñ]")) return "Debe incluir al menos una letra.";
        if (!Regex.IsMatch(clave, @"\d")) return "Debe incluir al menos un número.";
        return null;
    }

    public async Task<bool> CorreoUsadoAsync(string? correo)
    {
        string limpio = Validacion.LimpiarCorreo(correo);
        return await contexto.Usuarios.AnyAsync(u => u.Correo == limpio);
    }

    // Se llama solo después de ValidarRegistro sin errores. Devuelve el Id nuevo,
    // o null si otra petición registró el mismo correo en ese instante (el UNIQUE de la base lo impide).
    public async Task<int?> RegistrarAsync(RegistroDto datos)
    {
        DateTime ahora = DateTime.UtcNow;
        Usuario nuevo = new Usuario
        {
            Nombre = datos.FirstName!.Trim(),
            PrimerApellido = datos.LastName!.Trim(),
            SegundoApellido = Validacion.Limpiar(datos.SecondLastName),
            Correo = Validacion.LimpiarCorreo(datos.Email),
            TipoMiembro = datos.MemberType!,
            Carrera = datos.Career!.Trim(),
            Estado = "active",
            TerminosAceptadosEn = ahora,
            CreadoEn = ahora,
            ActualizadoEn = ahora
        };
        nuevo.ContrasenaHash = hasher.HashPassword(nuevo, datos.Password!);   // se guarda el hash, no la contraseña
        contexto.Usuarios.Add(nuevo);
        try
        {
            await contexto.SaveChangesAsync();
        }
        catch (DbUpdateException ex) when (ex.InnerException is SqlException sql && (sql.Number == 2601 || sql.Number == 2627))
        {
            return null;
        }
        return nuevo.Id;
    }

    // ── INICIAR SESIÓN ───────────────────────────────────────
    public List<DetalleCampo> ValidarLogin(LoginDto datos)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        Validacion.Agregar(errores, "email", Validacion.RevisarCorreo(datos.Email));
        if (string.IsNullOrEmpty(datos.Password))
        {
            Validacion.Agregar(errores, "password", Validacion.Obligatorio);
        }
        return errores;
    }

    // El token y el usuario, o null si el correo o la contraseña no coinciden (o la cuenta está inactiva)
    public async Task<SesionDto?> IniciarSesionAsync(LoginDto datos)
    {
        string correo = Validacion.LimpiarCorreo(datos.Email);
        Usuario? usuario = await contexto.Usuarios.AsNoTracking().FirstOrDefaultAsync(u => u.Correo == correo);

        PasswordVerificationResult resultado = hasher.VerifyHashedPassword(
            usuario ?? new Usuario(), usuario?.ContrasenaHash ?? HashFalso, datos.Password!);
        if (usuario == null || resultado == PasswordVerificationResult.Failed || usuario.Estado != "active")
        {
            return null;
        }

        DateTime vence = DateTime.UtcNow.AddHours(configuracion.GetValue("Jwt:HorasDeValidez", 2));
        string token = CrearToken(usuario, vence);
        UsuarioPropioDto perfil = (await usuarios.PerfilPropioAsync(usuario.Id))!;
        return new SesionDto(token, "Bearer", vence, perfil);
    }

    // Arma y firma el token: sub = quién es, jti = identificador único del token (para poder revocarlo)
    private string CrearToken(Usuario usuario, DateTime vence)
    {
        string clave = configuracion["Jwt:Clave"]!;                 // Program.cs ya revisó que exista
        SymmetricSecurityKey llave = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(clave));
        SecurityTokenDescriptor descripcion = new SecurityTokenDescriptor
        {
            Subject = new ClaimsIdentity(new List<Claim>
            {
                new Claim("sub", usuario.Id.ToString()),
                new Claim("jti", Guid.NewGuid().ToString())
            }),
            Expires = vence,
            SigningCredentials = new SigningCredentials(llave, SecurityAlgorithms.HmacSha256)
        };
        return new JsonWebTokenHandler().CreateToken(descripcion);
    }

    // ── CERRAR SESIÓN ────────────────────────────────────────
    // Guarda el jti en TokensRevocados: desde ese momento el token ya no sirve, aunque no haya vencido
    public async Task CerrarSesionAsync(Guid jti, DateTime venceEn)
    {
        bool yaEsta = await contexto.TokensRevocados.AnyAsync(t => t.Jti == jti);
        if (!yaEsta)
        {
            contexto.TokensRevocados.Add(new TokenRevocado { Jti = jti, ExpiraEn = venceEn });
            await contexto.SaveChangesAsync();
        }
    }

    // La usa Program.cs al validar cada token: ¿fue cerrado o su usuario ya no está activo?
    public async Task<string?> RevisarTokenAsync(Guid? jti, int? idUsuario)
    {
        if (jti == null || idUsuario == null) return "INVALIDO";
        if (await contexto.TokensRevocados.AnyAsync(t => t.Jti == jti)) return "REVOCADO";
        if (!await contexto.Usuarios.AnyAsync(u => u.Id == idUsuario && u.Estado == "active")) return "INACTIVO";
        return null;
    }
}
```

#### `servidor-net/Controllers/AuthController.cs` · nuevo · 83 líneas

```csharp
// Controllers/AuthController.cs · Antes: routes/auth.routes.js + controllers/auth.controller.js
// El controlador no toca la base: llama al servicio y traduce el resultado al código del contrato.
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace InnovationHubApi.Controllers;

[ApiController]
[Route("api/auth")]
public class AuthController : ControllerBase
{
    private static readonly RegistroDto RegistroVacio = new RegistroDto(null, null, null, null, null, null, null, null, null);

    private AuthServicio servicio;
    private UsuarioServicio usuarios;

    public AuthController(AuthServicio servicio, UsuarioServicio usuarios)
    {
        this.servicio = servicio;
        this.usuarios = usuarios;
    }

    // POST /api/auth/register  →  201 UserMe + Location · 400 · 409 EMAIL_TAKEN
    [HttpPost("register")]
    public async Task<ActionResult<UsuarioPropioDto>> Registrar(RegistroDto? datos)
    {
        datos ??= RegistroVacio;                                           // sin cuerpo: un error por campo
        List<DetalleCampo> errores = servicio.ValidarRegistro(datos);
        if (errores.Count > 0)
        {
            return BadRequest(Errores.Validacion(errores));                           // 400
        }
        int? id = await servicio.CorreoUsadoAsync(datos.Email) ? null : await servicio.RegistrarAsync(datos);
        if (id == null)
        {
            return Conflict(Errores.Conflicto("EMAIL_TAKEN", "Ya existe una cuenta con ese correo."));   // 409
        }
        UsuarioPropioDto? perfil = await usuarios.PerfilPropioAsync(id.Value);
        return Created($"/api/users/{id}", perfil);                                   // 201 + Location
    }

    // POST /api/auth/login  →  200 { token, tokenType, expiresAt, user } · 400 · 401 INVALID_CREDENTIALS
    [HttpPost("login")]
    public async Task<ActionResult<SesionDto>> IniciarSesion(LoginDto? datos)
    {
        datos ??= new LoginDto(null, null);
        List<DetalleCampo> errores = servicio.ValidarLogin(datos);
        if (errores.Count > 0)
        {
            return BadRequest(Errores.Validacion(errores));                           // 400
        }
        SesionDto? sesion = await servicio.IniciarSesionAsync(datos);
        if (sesion == null)
        {
            return Unauthorized(Errores.CredencialesInvalidas());                     // 401
        }
        return Ok(sesion);                                                            // 200
    }

    // POST /api/auth/logout  →  204, el token queda revocado · 401
    [HttpPost("logout")]
    [Authorize]
    public async Task<ActionResult> CerrarSesion()
    {
        await servicio.CerrarSesionAsync(User.IdToken()!.Value, User.VenceEn());
        return NoContent();                                                           // 204
    }

    // GET /api/auth/me  →  200 UserMe · 401
    [HttpGet("me")]
    [Authorize]
    public async Task<ActionResult<UsuarioPropioDto>> Yo()
    {
        UsuarioPropioDto? perfil = await usuarios.PerfilPropioAsync(User.IdUsuario()!.Value);
        if (perfil == null)
        {
            return Unauthorized(Errores.NoAutenticado("La cuenta no existe o está inactiva."));
        }
        return Ok(perfil);
    }
}
```

#### `servidor-net/Program.cs` · reemplaza la versión anterior · 196 líneas

```csharp
// Program.cs · Arranca el servidor. Antes: server.js + app.js + middleware/ del servidor Express.
using System.Text;
using System.Text.Encodings.Web;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// ── 1. Controladores y JSON ─────────────────────────────────────────────
// El JSON sale igual que en Express: camelCase (por defecto), tildes sin escapar y fechas …T15:00:00.000Z
builder.Services
    .AddControllers(opciones => opciones.AllowEmptyInputInBodyModelBinding = true)   // sin cuerpo = DTO null
    .AddJsonOptions(opciones =>
    {
        opciones.JsonSerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
        opciones.JsonSerializerOptions.Converters.Add(new FechaUtcConverter());
    })
    // Si ASP.NET Core no puede leer el cuerpo, responde con el formato del contrato (no con el suyo)
    .ConfigureApiBehaviorOptions(opciones =>
    {
        opciones.InvalidModelStateResponseFactory = contexto =>
        {
            List<DetalleCampo> detalles = new List<DetalleCampo>();
            foreach (KeyValuePair<string, ModelStateEntry> entrada in contexto.ModelState)
            {
                foreach (ModelError error in entrada.Value.Errors)
                {
                    // Un texto que no es JSON: lo mismo que el entity.parse.failed de Express
                    if (!error.ErrorMessage.StartsWith("The JSON value could not be converted"))
                    {
                        return new BadRequestObjectResult(
                            Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."));
                    }
                }
                // Un campo con un tipo que no corresponde, por ejemplo "estimatedMembers": "cuatro"
                string campo = entrada.Key.StartsWith("$.") ? entrada.Key.Substring(2) : entrada.Key;
                detalles.Add(new DetalleCampo(campo, "El valor no tiene el formato correcto."));
            }
            return new BadRequestObjectResult(Errores.Validacion(detalles));
        };
    });
// Las respuestas que se escriben fuera de los controladores (401, 404, 500) usan el mismo formato
builder.Services.ConfigureHttpJsonOptions(opciones =>
{
    opciones.SerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
    opciones.SerializerOptions.Converters.Add(new FechaUtcConverter());
});

// ── 2. Base de datos: la cadena sale de User Secrets (nunca del repositorio) ──
string cadena = builder.Configuration.GetConnectionString("InnovationHub")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:InnovationHub en User Secrets.");
builder.Services.AddDbContext<InnovationHubContext>(opciones => opciones.UseSqlServer(cadena));

// ── 3. Servicios: ASP.NET Core los crea y los entrega por el constructor ──
builder.Services.AddScoped<CatalogoServicio>();
builder.Services.AddScoped<UsuarioServicio>();
builder.Services.AddScoped<AuthServicio>();

// ── 4. CORS explícito: solo el cliente React (antes: cors({ origin: CLIENT_ORIGIN })) ──
string origenCliente = builder.Configuration["OrigenCliente"] ?? "http://localhost:5173";
builder.Services.AddCors(opciones =>
{
    opciones.AddPolicy("Cliente", politica => politica
        .WithOrigins(origenCliente)
        .AllowAnyHeader()
        .AllowAnyMethod()
        .WithExposedHeaders("Location"));
});

// ── 5. El token (antes: middleware/autenticacion.js) ─────────────────────
string claveJwt = builder.Configuration["Jwt:Clave"]
    ?? throw new InvalidOperationException("Falta Jwt:Clave en User Secrets.");
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opciones =>
    {
        opciones.MapInboundClaims = false;            // conservar los nombres "sub", "jti" y "exp"
        opciones.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(claveJwt)),
            ValidAlgorithms = new[] { SecurityAlgorithms.HmacSha256 },
            ValidateLifetime = true,                  // rechazar tokens vencidos
            ClockSkew = TimeSpan.Zero,
            ValidateIssuer = false,
            ValidateAudience = false
        };
        opciones.Events = new JwtBearerEvents
        {
            // Firma y fecha bien: falta revisar que no se haya cerrado y que la cuenta siga activa
            OnTokenValidated = async contexto =>
            {
                AuthServicio auth = contexto.HttpContext.RequestServices.GetRequiredService<AuthServicio>();
                string? problema = await auth.RevisarTokenAsync(contexto.Principal!.IdToken(), contexto.Principal!.IdUsuario());
                if (problema != null)
                {
                    contexto.Fail(problema);
                }
            },
            // [Authorize] sin token: 401 con el formato del contrato (por defecto sale vacío)
            OnChallenge = async contexto =>
            {
                contexto.HandleResponse();
                contexto.Response.StatusCode = 401;
                await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado());
            }
        };
    });
builder.Services.AddAuthorization();

WebApplication app = builder.Build();

// ── 6. Cualquier error inesperado: 500 sin trazas ni errores de la base ──
app.UseExceptionHandler(manejador => manejador.Run(async contexto =>
{
    contexto.Response.StatusCode = 500;
    await contexto.Response.WriteAsJsonAsync(Errores.Interno());
}));

// Las respuestas de error que ASP.NET Core deja sin cuerpo (por ejemplo, un verbo que la ruta no tiene)
app.UseStatusCodePages(async contexto =>
{
    HttpResponse respuesta = contexto.HttpContext.Response;
    HttpRequest peticion = contexto.HttpContext.Request;
    RespuestaError cuerpo = respuesta.StatusCode switch
    {
        401 => Errores.NoAutenticado(),
        403 => Errores.Prohibido(),
        404 or 405 => Errores.NoEncontrado($"La ruta {peticion.Method} {peticion.Path}{peticion.QueryString} no existe."),
        415 => Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."),
        _ => Errores.Interno()
    };
    if (respuesta.StatusCode == 405) respuesta.StatusCode = 404;    // como Express: la ruta no existe
    if (respuesta.StatusCode == 415) respuesta.StatusCode = 400;
    await respuesta.WriteAsJsonAsync(cuerpo);
});

app.UseCors("Cliente");
app.UseAuthentication();

// Como identificar de Express: si llega un encabezado Authorization y el token no sirve, 401,
// también en las rutas públicas u opcionales (GET /initiatives). Sin encabezado se sigue como visitante.
app.Use(async (contexto, siguiente) =>
{
    string? encabezado = contexto.Request.Headers.Authorization;
    if (!string.IsNullOrEmpty(encabezado))
    {
        string[] partes = encabezado.Split(' ');
        string? mensaje = null;
        if (partes.Length != 2 || partes[0] != "Bearer" || partes[1] == "")
        {
            mensaje = "El encabezado debe tener la forma \"Authorization: Bearer <token>\".";
        }
        else
        {
            AuthenticateResult resultado = await contexto.AuthenticateAsync(JwtBearerDefaults.AuthenticationScheme);
            if (!resultado.Succeeded)
            {
                mensaje = resultado.Failure switch
                {
                    SecurityTokenExpiredException => "La sesión venció. Iniciá sesión de nuevo.",
                    { Message: "REVOCADO" } => "La sesión fue cerrada. Iniciá sesión de nuevo.",
                    { Message: "INACTIVO" } => "La cuenta no existe o está inactiva.",
                    _ => "El token no es válido."
                };
            }
        }
        if (mensaje != null)
        {
            contexto.Response.StatusCode = 401;
            await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado(mensaje));
            return;
        }
    }
    await siguiente();
});

app.UseAuthorization();
app.MapControllers();

// ── 7. Una ruta que no existe: 404 con el formato del contrato (antes: noEncontrado.js) ──
app.MapFallback(async contexto =>
{
    contexto.Response.StatusCode = 404;
    await contexto.Response.WriteAsJsonAsync(
        Errores.NoEncontrado($"La ruta {contexto.Request.Method} {contexto.Request.Path}{contexto.Request.QueryString} no existe."));
});

app.Run();
```

#### `servidor-net/appsettings.json` · reemplaza la versión anterior · 12 líneas

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "OrigenCliente": "http://localhost:5173",
  "Jwt": {
    "HorasDeValidez": 2
  }
}
```

#### `servidor-net/auth.http` · nuevo · 83 líneas

```http
# auth.http · Registro, inicio y cierre de sesión (extensión REST Client de VS Code)
# Con dotnet run en servidor-net y la base recién creada (00, 01 y 02).
# Envíe las peticiones en orden: la 1 guarda el token que usan las demás.

@api = http://localhost:5080/api

### 1. Login de Rafael  →  200 { token, tokenType: "Bearer", expiresAt, user }
# @name login
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "rafael.montero@ucenfotec.ac.cr", "password": "Prueba123!" }

###
@token = {{login.response.body.token}}

### 2. Quién soy  →  200 UserMe (con skills, interests y availability)
GET {{api}}/auth/me
Authorization: Bearer {{token}}

### 3. Contraseña incorrecta  →  401 INVALID_CREDENTIALS
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "rafael.montero@ucenfotec.ac.cr", "password": "Incorrecta1" }

### 4. Correo que no existe  →  el mismo 401 (no revela qué correos existen)
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "nadie@ucenfotec.ac.cr", "password": "Prueba123!" }

### 5. Login sin datos  →  400 VALIDATION_ERROR con email y password
POST {{api}}/auth/login
Content-Type: application/json

{}

### 6. JSON mal escrito  →  400 «El cuerpo de la petición no es JSON válido.»
POST {{api}}/auth/login
Content-Type: application/json

{ "email":

### 7. /auth/me sin token  →  401 UNAUTHORIZED «Necesitás iniciar sesión.»
GET {{api}}/auth/me

### 8. /auth/me con un token alterado  →  401 «El token no es válido.»
GET {{api}}/auth/me
Authorization: Bearer esto.no.es-un-jwt

### 9. Registro sin datos  →  400 con un mensaje por campo
POST {{api}}/auth/register
Content-Type: application/json

{}

### 10. Registro con un correo que ya existe  →  409 EMAIL_TAKEN
POST {{api}}/auth/register
Content-Type: application/json

{ "firstName": "Otra", "lastName": "Persona", "email": "leonardo.brenes@ucenfotec.ac.cr",
  "password": "Clave2026x", "confirmPassword": "Clave2026x", "memberType": "student",
  "career": "Diseño", "acceptTerms": true }

### 11. Registro correcto  →  201 UserMe + Location: /api/users/5
POST {{api}}/auth/register
Content-Type: application/json

{ "firstName": "Sofía", "lastName": "Rojas", "email": "sofia.rojas@ucenfotec.ac.cr",
  "password": "Clave2026x", "confirmPassword": "Clave2026x", "memberType": "student",
  "career": "Diseño", "acceptTerms": true }

### 12. Cerrar sesión  →  204
POST {{api}}/auth/logout
Authorization: Bearer {{token}}

### 13. El token cerrado ya no sirve  →  401 «La sesión fue cerrada. Iniciá sesión de nuevo.»
GET {{api}}/auth/me
Authorization: Bearer {{token}}

### 14. Una ruta que no existe  →  404 NOT_FOUND
GET {{api}}/no-existe
```


**Comprobar:**
1. `dotnet run`. En `auth.http`, envía las 14 peticiones en orden: login 200, contraseña mala 401, login vacío 400, JSON roto 400, `/auth/me` sin token 401 con cuerpo, registro vacío 400 con 8 campos, correo repetido 409, registro 201 con `Location`, logout 204 y, después, el token cerrado da 401.
2. **Desde React:** en `cliente/.env` pon `VITE_API_URL=http://localhost:5080/api` y reinicia `npm run dev`. `cliente/.env` no se versiona, así que no aparece en `git status`. Inicia sesión como `rafael.montero@ucenfotec.ac.cr` / `Prueba123!`, recarga la página y cierra sesión.
   - **Es normal** que, después del login, el catálogo muestre un error 404: `GET /initiatives` llega en el commit 10. Lo que se prueba aquí es que la sesión se mantiene al recargar y se cierra con logout.
   - **Después de registrarte**, el cliente abre «Editar perfil». Guardar ahí llama a `PUT /users/me`, que **no se migró** y responde 404. Para probar el registro, cancela esa pantalla y sigue.

Antes de repetir `auth.http`, vuelve a ejecutar los scripts `00`, `01` y `02`: la petición 11 crea a Sofía.

```powershell
# En la terminal de la raíz del repo
git add servidor-net
git commit -m "Agregar registro, login, logout y /auth/me con JWT" --trailer "Seccion: Autenticación" --trailer "Cambio: PasswordHasher, token con sub y jti, revocación en TokensRevocados y 401 con el formato del contrato"
```

---

## Commit 9 · El resultado de los servicios y las reglas de negocio

**Referencia:** el API de la Veterinaria, **Parte D** (`ResultadoOperacion`: `Hecho`, `NoExiste`, `SinPermiso`) y tu `reglas.js` del Avance 2.

**Qué haces:**
- `Resultado<T>` es la idea de `ResultadoOperacion`, con todos los casos del contrato. El servicio decide qué pasó; `Respuestas.Responder` traduce cada caso al código HTTP. Así los controladores **solo traducen**, como pide la rúbrica (criterio 3).
- `Reglas.cs` es `reglas.js` en C#: `NivelDeAcceso` (RN-20), `Integrantes` (RN-16) y `VerificarSolicitud`, con el orden del contrato.
- `PaginaDto` es la forma `{ items, page, size, totalItems, totalPages }`.

#### `servidor-net/Servicios/Resultado.cs` · nuevo · 35 líneas

```csharp
// Servicios/Resultado.cs · Lo que devuelve un servicio cuando la operación puede terminar de varias formas.
// Es la idea de ResultadoOperacion de la Veterinaria (Hecho, NoExiste, SinPermiso), con los casos del contrato.
// El servicio decide QUÉ pasó (y arma el error con el código y el mensaje del contrato);
// el controlador lo traduce al código HTTP (Controllers/Respuestas.cs).
using InnovationHubApi.Dtos;

namespace InnovationHubApi.Servicios;

public enum TipoResultado
{
    Hecho,          // 200 con el dato
    Creado,         // 201 con el dato
    SinContenido,   // 204
    Invalido,       // 400: datos inválidos
    NoAutenticado,  // 401: hace falta iniciar sesión
    SinPermiso,     // 403: hay sesión, pero no hay permiso
    NoExiste,       // 404: no existe o no es visible para quien pregunta
    Conflicto       // 409: el estado actual impide la operación
}

public record Resultado<T>(TipoResultado Tipo, T? Valor = default, RespuestaError? Error = null)
{
    public static Resultado<T> Hecho(T valor) => new Resultado<T>(TipoResultado.Hecho, valor);
    public static Resultado<T> Creado(T valor) => new Resultado<T>(TipoResultado.Creado, valor);
    public static Resultado<T> SinContenido() => new Resultado<T>(TipoResultado.SinContenido);
    public static Resultado<T> Invalido(List<DetalleCampo> detalles) => new Resultado<T>(TipoResultado.Invalido, default, Errores.Validacion(detalles));
    public static Resultado<T> NoAutenticado(string mensaje) => new Resultado<T>(TipoResultado.NoAutenticado, default, Errores.NoAutenticado(mensaje));
    public static Resultado<T> SinPermiso(string mensaje) => new Resultado<T>(TipoResultado.SinPermiso, default, Errores.Prohibido(mensaje));
    public static Resultado<T> NoExiste(string mensaje = "El recurso no existe.") => new Resultado<T>(TipoResultado.NoExiste, default, Errores.NoEncontrado(mensaje));
    public static Resultado<T> Conflicto(string codigo, string mensaje) => new Resultado<T>(TipoResultado.Conflicto, default, Errores.Conflicto(codigo, mensaje));

    // Para pasar un error de un tipo de resultado a otro (por ejemplo, de una revisión de permisos)
    public Resultado<TOtro> Como<TOtro>() => new Resultado<TOtro>(Tipo, default, Error);
    public bool EsError => Error != null;
}
```

#### `servidor-net/Controllers/Respuestas.cs` · nuevo · 24 líneas

```csharp
// Controllers/Respuestas.cs · Traduce el resultado de un servicio al código HTTP del contrato.
// Es lo único que hace el controlador con lo que devuelve el servicio.
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Mvc;

namespace InnovationHubApi.Controllers;

public static class Respuestas
{
    public static ActionResult Responder<T>(this ControllerBase controlador, Resultado<T> resultado, string? ubicacion = null)
    {
        return resultado.Tipo switch
        {
            TipoResultado.Hecho => controlador.Ok(resultado.Valor),                          // 200
            TipoResultado.Creado => controlador.Created(ubicacion, resultado.Valor),          // 201 + Location
            TipoResultado.SinContenido => controlador.NoContent(),                            // 204
            TipoResultado.Invalido => controlador.BadRequest(resultado.Error),                // 400
            TipoResultado.NoAutenticado => controlador.Unauthorized(resultado.Error),         // 401
            TipoResultado.SinPermiso => controlador.StatusCode(403, resultado.Error),         // 403
            TipoResultado.NoExiste => controlador.NotFound(resultado.Error),                  // 404
            _ => controlador.Conflict(resultado.Error)                                        // 409
        };
    }
}
```

#### `servidor-net/Servicios/Reglas.cs` · nuevo · 42 líneas

```csharp
// Servicios/Reglas.cs · Las reglas de negocio puras: no consultan la base ni saben de HTTP.
// Antes: services/reglas.js del servidor Express.
namespace InnovationHubApi.Servicios;

public static class Reglas
{
    public static readonly List<string> Tipos = new List<string> { "idea", "need", "challenge" };                          // RN-04
    public static readonly List<string> Visibilidades = new List<string> { "public", "institutional", "restricted", "private" }; // RN-05
    public static readonly List<string> EstadosIniciativa = new List<string> { "draft", "published", "forming", "project", "archived" };
    public static readonly List<string> EstadosSolicitud = new List<string> { "pending", "accepted", "rejected", "cancelled" };
    public static readonly List<string> EstadosQueReciben = new List<string> { "published", "forming" };

    // RN-16: el propietario cuenta como integrante sin solicitud
    public static int Integrantes(int miembros) => miembros + 1;
    public static int EspaciosDisponibles(int estimados, int miembros) => Math.Max(0, estimados - Integrantes(miembros));

    // RN-20 · Los cuatro niveles: "full" ve todo · "summary" solo el resumen · "login" debe iniciar sesión · "none" no existe para él
    public static string NivelDeAcceso(string visibilidad, bool esPropietarioOMiembro, bool haySesion)
    {
        if (esPropietarioOMiembro) return "full";
        return visibilidad switch
        {
            "public" => "full",
            "institutional" => haySesion ? "full" : "login",
            "restricted" => "summary",
            _ => "none"
        };
    }

    // Al solicitar, en orden fijo: primero quién es, luego el estado, luego el cupo y al final los duplicados.
    // Devuelve el código y el mensaje del 409, o null si se puede solicitar.
    public static (string Codigo, string Mensaje)? VerificarSolicitud(
        bool esPropietario, bool esMiembro, string estado, int estimados, int miembros, bool tienePendiente)
    {
        if (esPropietario) return ("SELF_REQUEST", "No podés solicitar participación en tu propia iniciativa.");          // RN-10
        if (esMiembro) return ("ALREADY_MEMBER", "Ya formás parte del equipo de esta iniciativa.");                       // RN-15
        if (!EstadosQueReciben.Contains(estado)) return ("INITIATIVE_CLOSED", "Esta iniciativa ya no recibe solicitudes.");
        if (EspaciosDisponibles(estimados, miembros) == 0) return ("NO_SPOTS", "La iniciativa ya completó los espacios previstos.");
        if (tienePendiente) return ("DUPLICATE_PENDING", "Ya tenés una solicitud pendiente para esta iniciativa.");      // RN-11
        return null;
    }
}
```

#### `servidor-net/Dtos/PaginaDto.cs` · nuevo · 4 líneas

```csharp
// Dtos/PaginaDto.cs · Una página de un listado: { items, page, size, totalItems, totalPages } (contrato, 1.2)
namespace InnovationHubApi.Dtos;

public record PaginaDto<T>(List<T> Items, int Page, int Size, int TotalItems, int TotalPages);
```


**Comprobar:** `dotnet build` termina con 0 errores. Estas piezas se usan en los commits 10 y 11.

```powershell
# En la terminal de la raíz del repo
git add servidor-net
git commit -m "Agregar el resultado de los servicios y las reglas de negocio" --trailer "Seccion: servidor-net" --trailer "Cambio: TipoResultado traducido a códigos HTTP; reglas.js en C# (visibilidad, integrantes y orden de las reglas)"
```

---

## Commit 10 · El CRUD de iniciativas (categoría A)

**Referencias, una por cada operación del servicio:**

| Operación | Laboratorio | Qué hace en `IniciativaServicio` |
|---|---|---|
| **Crear** | EF Lab 2 | `Validar`, y después `Add` + `SaveChangesAsync`. El dueño sale del token (RN-02) |
| **Listar y consultar** | EF Lab 3 + LINQ | `Select` a un record, filtros con `Where`, orden con lista blanca y **`Skip`/`Take` antes de `ToListAsync()`** |
| **Modificar y eliminar** | EF Lab 4 | `FindAsync`, cambiar y `SaveChangesAsync`. `Remove` solo si no tiene relaciones; si las tiene, se archiva (RN-08, RN-09) |
| **Permisos** | Veterinaria, Parte D | 403 si no eres el dueño (RN-06, RN-07). 404 o 401 según la visibilidad (RN-20) |

**Qué haces:** los DTO de entrada y de salida (`InitiativeSummary`, `InitiativeItem` e `InitiativeDetail` del contrato), el servicio y el controlador. El controlador valida la forma del cuerpo y convierte el `{id}`: si no es un número, responde **404**, como el `CastError` de Express. Después llama al servicio y responde con `this.Responder(...)`.

#### `servidor-net/Dtos/IniciativaDtos.cs` · nuevo · 54 líneas

```csharp
// Dtos/IniciativaDtos.cs · Lo que entra y sale en /api/initiatives.
// Los nombres son los del contrato (en inglés); ASP.NET Core los escribe en camelCase.
using System.Text.Json.Serialization;

namespace InnovationHubApi.Dtos;

// ── Entrada ──────────────────────────────────────────────────
// POST y PUT /initiatives: el mismo cuerpo. No trae ownerId, status ni members: no se pueden enviar.
public record GuardarIniciativaDto(
    string? Title,
    string? Type,
    string? Summary,
    string? Description,
    string? Problem,
    string? Beneficiaries,
    string? CategoryId,
    List<string>? RequiredSkillIds,
    int? EstimatedMembers,
    string? Visibility,
    List<string>? Tags);

// GET /initiatives?q=…&type=…: todo llega como texto de la dirección, y el servicio revisa cada valor
public record ConsultaIniciativasDto(
    string? Q, string? Type, string? Category, string? Skill, string? Status, string? HasSpots,
    string? Owner, string? Member, string? Page, string? Size, string? Sort);

// ── Partes de las respuestas ─────────────────────────────────
public record CompetenciaDto(string Id, string Name);                                   // { id, name }
public record PropietarioDto(string Id, string FullName);                               // owner
public record MiembroDto(string UserId, string FullName, string Career, RolDto Role, DateTime JoinedAt);
public record RelacionesDto(int Members, int Requests, bool HasProject);                // solo para el propietario

// ── Salida: las tres representaciones del contrato (sección 3) ──
// InitiativeSummary: lo único que ve quien tiene acceso "summary" (RN-20)
public record IniciativaResumenDto(
    string Id, string AccessLevel, string Title, string Type, string Summary,
    CategoriaDto? Category, List<CompetenciaDto> RequiredSkills, string Visibility);

// InitiativeItem: en los listados, con acceso "full"
public record IniciativaItemDto(
    string Id, string AccessLevel, string Title, string Type, string Summary,
    CategoriaDto? Category, List<CompetenciaDto> RequiredSkills, string Visibility,
    List<string> Tags, string Status, int EstimatedMembers, int MemberCount, int AvailableSpots,
    PropietarioDto Owner, string? ProjectId, DateTime CreatedAt, DateTime UpdatedAt,
    [property: JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)] RelacionesDto? Relations);

// InitiativeDetail: GET /initiatives/{id} con acceso "full"
public record IniciativaDetalleDto(
    string Id, string AccessLevel, string Title, string Type, string Summary,
    CategoriaDto? Category, List<CompetenciaDto> RequiredSkills, string Visibility,
    List<string> Tags, string Status, int EstimatedMembers, int MemberCount, int AvailableSpots,
    PropietarioDto Owner, string? ProjectId, DateTime CreatedAt, DateTime UpdatedAt,
    string Description, string Problem, string Beneficiaries, List<MiembroDto> Members,
    [property: JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)] RelacionesDto? Relations);
```

#### `servidor-net/Servicios/IniciativaServicio.cs` · nuevo · 403 líneas

```csharp
// Servicios/IniciativaServicio.cs · El CRUD de iniciativas (categoría A) y su equipo.
// Antes: validators/iniciativas.schemas.js + services/iniciativas.service.js
//        + repositories/iniciativas.repository.js + serializarIniciativa del servidor Express.
using System.Text.RegularExpressions;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Modelos;
using Microsoft.EntityFrameworkCore;

namespace InnovationHubApi.Servicios;

public class IniciativaServicio
{
    private static readonly Regex RegexEtiqueta = new Regex(@"^[\p{L}\p{N}][\p{L}\p{N}\- ]{1,29}$");
    private static readonly List<string> Ordenes = new List<string> { "createdAt", "updatedAt", "title" };

    private InnovationHubContext contexto;

    public IniciativaServicio(InnovationHubContext contexto)
    {
        this.contexto = contexto;
    }

    // ══ VALIDAR ═════════════════════════════════════════════════
    // El cuerpo de POST y PUT: un mensaje por campo, en el mismo orden que cuerpoIniciativa de Express
    public List<DetalleCampo> Validar(GuardarIniciativaDto d)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        Validacion.Agregar(errores, "title", Validacion.RevisarLargo(d.Title, 5, 80));
        Validacion.Agregar(errores, "summary", Validacion.RevisarLargo(d.Summary, 10, 160));
        Validacion.Agregar(errores, "description", Validacion.RevisarLargo(d.Description, 20, 2000));
        Validacion.Agregar(errores, "problem", Validacion.RevisarLargo(d.Problem, 10, 1000));
        Validacion.Agregar(errores, "beneficiaries", Validacion.RevisarLargo(d.Beneficiaries, 5, 500));

        if (d.Type == null || !Reglas.Tipos.Contains(d.Type)) Validacion.Agregar(errores, "type", Validacion.OpcionInvalida);
        if (d.Visibility == null || !Reglas.Visibilidades.Contains(d.Visibility)) Validacion.Agregar(errores, "visibility", Validacion.OpcionInvalida);
        if (string.IsNullOrEmpty(d.CategoryId)) Validacion.Agregar(errores, "categoryId", "Elegí una categoría.");

        List<string>? competencias = d.RequiredSkillIds;
        if (competencias == null || competencias.Count == 0) Validacion.Agregar(errores, "requiredSkillIds", "Agregá al menos 1.");
        else if (competencias.Count > 8) Validacion.Agregar(errores, "requiredSkillIds", "Podés agregar como máximo 8.");
        else if (competencias.Distinct().Count() != competencias.Count) Validacion.Agregar(errores, "requiredSkillIds", "No repitas competencias.");

        if (d.EstimatedMembers == null) Validacion.Agregar(errores, "estimatedMembers", Validacion.Obligatorio);
        else if (d.EstimatedMembers < 1 || d.EstimatedMembers > 20) Validacion.Agregar(errores, "estimatedMembers", "Debe estar entre 1 y 20.");

        List<string> etiquetas = d.Tags ?? new List<string>();                 // opcionales: sin tags, lista vacía
        if (etiquetas.Count > 5) Validacion.Agregar(errores, "tags", "Podés agregar como máximo 5.");
        else if (!etiquetas.All(e => e != null && RegexEtiqueta.IsMatch(e.Trim())))
            Validacion.Agregar(errores, "tags", "Usá letras, números, espacios o guiones (2 a 30 caracteres).");
        else if (etiquetas.Select(e => e.Trim()).Distinct().Count() != etiquetas.Count)
            Validacion.Agregar(errores, "tags", "No repitas etiquetas.");
        return errores;
    }

    // La categoría y las competencias tienen que existir en el catálogo (antes: validarReferencias)
    private async Task<List<DetalleCampo>> ValidarReferenciasAsync(GuardarIniciativaDto d)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        if (!await contexto.Categorias.AnyAsync(c => c.Id == d.CategoryId))
            Validacion.Agregar(errores, "categoryId", "La categoría no existe.");
        List<string> ids = d.RequiredSkillIds!;
        int existentes = await contexto.Competencias.CountAsync(c => ids.Contains(c.Id));
        if (existentes != ids.Count)
            Validacion.Agregar(errores, "requiredSkillIds", "Alguna competencia no existe.");
        return errores;
    }

    // ══ LISTAR ══════════════════════════════════════════════════
    public record ConsultaLimpia(int Page, int Size, string? Sort, string? Q, string? Type, string? Category, string? Skill,
        string? Status, string? HasSpots, string? Owner, int? OwnerId, string? Member);

    public (List<DetalleCampo> Errores, ConsultaLimpia Consulta) ValidarConsulta(ConsultaIniciativasDto q)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        (int page, int size) = Validacion.RevisarPaginacion(q.Page, q.Size, errores);
        string? texto = Validacion.RevisarFiltro(q.Q, "q", 100, errores);
        string? tipo = Validacion.RevisarOpcion(q.Type, "type", Reglas.Tipos, errores);
        string? categoria = Validacion.RevisarFiltro(q.Category, "category", 40, errores);
        string? competencia = Validacion.RevisarFiltro(q.Skill, "skill", 40, errores);
        string? estado = Validacion.RevisarOpcion(q.Status, "status", Reglas.EstadosIniciativa, errores);
        string? conCupo = Validacion.RevisarOpcion(q.HasSpots, "hasSpots", new List<string> { "true", "false" }, errores);
        string? miembro = Validacion.RevisarOpcion(q.Member, "member", new List<string> { "me" }, errores);
        int? propietarioId = null;
        if (q.Owner != null && q.Owner != "me") propietarioId = Validacion.RevisarId(q.Owner, "owner", errores);
        return (errores, new ConsultaLimpia(page, size, q.Sort, texto, tipo, categoria, competencia, estado, conCupo,
            q.Owner == "me" ? "me" : null, propietarioId, miembro));
    }

    // GET /initiatives · Los filtros, la visibilidad, el orden y la paginación se resuelven en la base
    public async Task<Resultado<PaginaDto<object>>> ListarAsync(ConsultaLimpia q, int? uid)
    {
        if ((q.Owner == "me" || q.Member == "me") && uid == null)
            return Resultado<PaginaDto<object>>.NoAutenticado("Necesitás iniciar sesión.");

        IQueryable<Iniciativa> consulta = contexto.Iniciativas.AsQueryable();

        // RN-20: las privadas solo las ven su propietario y su equipo
        consulta = uid == null
            ? consulta.Where(i => i.Visibilidad != "private")
            : consulta.Where(i => i.Visibilidad != "private" || i.PropietarioId == uid || i.Miembros.Any(m => m.UsuarioId == uid));

        if (q.Owner == "me") consulta = consulta.Where(i => i.PropietarioId == uid);
        else if (q.OwnerId != null) consulta = consulta.Where(i => i.PropietarioId == q.OwnerId);
        if (q.Member == "me") consulta = consulta.Where(i => i.Miembros.Any(m => m.UsuarioId == uid));
        // El listado general no muestra borradores ni archivadas, salvo que se filtre por estado o se pidan las propias
        if (q.Status != null) consulta = consulta.Where(i => i.Estado == q.Status);
        else if (q.Owner != "me" && q.Member != "me") consulta = consulta.Where(i => i.Estado != "draft" && i.Estado != "archived");
        if (q.Type != null) consulta = consulta.Where(i => i.Tipo == q.Type);
        if (q.Category != null) consulta = consulta.Where(i => i.CategoriaId == q.Category);
        if (q.Skill != null) consulta = consulta.Where(i => i.Competencias.Any(c => c.Id == q.Skill));
        if (q.HasSpots == "true") consulta = consulta.Where(i => i.IntegrantesEstimados > i.Miembros.Count() + 1);
        if (q.Q != null)
        {
            // Contains se traduce a LIKE '%texto%'; la intercalación de la base no distingue mayúsculas
            consulta = consulta.Where(i => i.Titulo.Contains(q.Q) || i.Resumen.Contains(q.Q)
                || i.Etiquetas.Any(e => e.Etiqueta.Contains(q.Q)));
        }

        int total = await consulta.CountAsync();

        // Orden con lista blanca (por defecto, las más nuevas primero) y el Id desempata: la página es estable
        string orden = q.Sort != null && Ordenes.Contains(q.Sort.TrimStart('-')) ? q.Sort : "-createdAt";
        bool descendente = orden.StartsWith('-');
        IOrderedQueryable<Iniciativa> ordenada = orden.TrimStart('-') switch
        {
            "title" => descendente ? consulta.OrderByDescending(i => i.Titulo) : consulta.OrderBy(i => i.Titulo),
            "updatedAt" => descendente ? consulta.OrderByDescending(i => i.ActualizadoEn) : consulta.OrderBy(i => i.ActualizadoEn),
            _ => descendente ? consulta.OrderByDescending(i => i.CreadoEn) : consulta.OrderBy(i => i.CreadoEn)
        };

        // Skip y Take antes de ToListAsync: la base devuelve solo esta página (OFFSET … FETCH NEXT …)
        List<FilaIniciativa> filas = await Filas(ordenada.ThenBy(i => i.Id).Skip((q.Page - 1) * q.Size).Take(q.Size), uid)
            .AsSplitQuery()
            .ToListAsync();

        List<object> items = filas.Select(f => Convertir(f, uid, null)).ToList();
        int paginas = Math.Max(1, (int)Math.Ceiling(total / (double)q.Size));
        return Resultado<PaginaDto<object>>.Hecho(new PaginaDto<object>(items, q.Page, q.Size, total, paginas));
    }

    // ══ CONSULTAR UNA ═══════════════════════════════════════════
    // GET /initiatives/{id} · InitiativeDetail o InitiativeSummary, según quién pregunta
    public async Task<Resultado<object>> ObtenerAsync(int id, int? uid)
    {
        Resultado<Acceso> acceso = await CargarVisibleAsync(id, uid);
        if (acceso.EsError) return acceso.Como<object>();
        return Resultado<object>.Hecho(await DetalleAsync(id, uid));
    }

    // ══ CREAR ═══════════════════════════════════════════════════
    // Se llama solo después de Validar sin errores
    public async Task<Resultado<object>> CrearAsync(GuardarIniciativaDto d, int uid)
    {
        List<DetalleCampo> referencias = await ValidarReferenciasAsync(d);
        if (referencias.Count > 0) return Resultado<object>.Invalido(referencias);

        DateTime ahora = DateTime.UtcNow;
        List<string> ids = d.RequiredSkillIds!;
        Iniciativa nueva = new Iniciativa
        {
            Titulo = d.Title!.Trim(),
            Tipo = d.Type!,
            Resumen = d.Summary!.Trim(),
            Descripcion = d.Description!.Trim(),
            Problema = d.Problem!.Trim(),
            Beneficiarios = d.Beneficiaries!.Trim(),
            CategoriaId = d.CategoryId!,
            IntegrantesEstimados = (byte)d.EstimatedMembers!.Value,
            Visibilidad = d.Visibility!,
            PropietarioId = uid,                      // RN-02: el propietario sale del token, nunca del cuerpo
            Estado = "published",
            CreadoEn = ahora,
            ActualizadoEn = ahora,
            Competencias = await contexto.Competencias.Where(c => ids.Contains(c.Id)).ToListAsync(),
            Etiquetas = (d.Tags ?? new List<string>()).Select(e => new IniciativaEtiqueta { Etiqueta = e.Trim() }).ToList()
        };
        contexto.Iniciativas.Add(nueva);               // EF inserta la fila y las de IniciativaCompetencias e IniciativaEtiquetas
        await contexto.SaveChangesAsync();
        return Resultado<object>.Creado(await DetalleAsync(nueva.Id, uid));
    }

    // ══ MODIFICAR ═══════════════════════════════════════════════
    // RN-06: solo el propietario. Traer con FindAsync, cambiar y guardar.
    public async Task<Resultado<object>> ModificarAsync(int id, GuardarIniciativaDto d, int uid)
    {
        Resultado<Acceso> acceso = await CargarPropiaAsync(id, uid);
        if (acceso.EsError) return acceso.Como<object>();
        Acceso a = acceso.Valor!;
        if (a.Estado == "archived")
            return Resultado<object>.Conflicto("ARCHIVED", "Una iniciativa archivada no se puede modificar.");
        if (d.EstimatedMembers < Reglas.Integrantes(a.Miembros))
            return Resultado<object>.Conflicto("PARTICIPANTS_BELOW_TEAM",
                $"El equipo ya tiene {Reglas.Integrantes(a.Miembros)} integrantes, incluido el propietario.");
        List<DetalleCampo> referencias = await ValidarReferenciasAsync(d);
        if (referencias.Count > 0) return Resultado<object>.Invalido(referencias);

        Iniciativa ini = (await contexto.Iniciativas.FindAsync(id))!;
        await contexto.Entry(ini).Collection(i => i.Competencias).LoadAsync();   // las listas que se reemplazan
        await contexto.Entry(ini).Collection(i => i.Etiquetas).LoadAsync();

        List<string> ids = d.RequiredSkillIds!;
        ini.Titulo = d.Title!.Trim();
        ini.Tipo = d.Type!;
        ini.Resumen = d.Summary!.Trim();
        ini.Descripcion = d.Description!.Trim();
        ini.Problema = d.Problem!.Trim();
        ini.Beneficiarios = d.Beneficiaries!.Trim();
        ini.CategoriaId = d.CategoryId!;
        ini.IntegrantesEstimados = (byte)d.EstimatedMembers!.Value;
        ini.Visibilidad = d.Visibility!;
        ini.ActualizadoEn = DateTime.UtcNow;
        ini.Competencias = await contexto.Competencias.Where(c => ids.Contains(c.Id)).ToListAsync();
        ini.Etiquetas.Clear();
        foreach (string e in d.Tags ?? new List<string>()) ini.Etiquetas.Add(new IniciativaEtiqueta { Etiqueta = e.Trim() });

        await contexto.SaveChangesAsync();             // EF compara con lo que trajo y genera solo los cambios
        return Resultado<object>.Hecho(await DetalleAsync(id, uid));
    }

    // ══ ELIMINAR O ARCHIVAR ═════════════════════════════════════
    // RN-07, RN-08 y RN-09: solo el propietario, y solo si no tiene equipo, solicitudes ni proyecto
    public async Task<Resultado<bool>> EliminarAsync(int id, int uid)
    {
        Resultado<Acceso> acceso = await CargarPropiaAsync(id, uid);
        if (acceso.EsError) return acceso.Como<bool>();
        Acceso a = acceso.Valor!;
        bool tieneSolicitudes = await contexto.Solicitudes.AnyAsync(s => s.IniciativaId == id);
        if (a.Miembros > 0 || tieneSolicitudes || a.ProyectoId != null)
            return Resultado<bool>.Conflicto("HAS_RELATED_DATA",
                "La iniciativa tiene equipo, solicitudes o proyecto: archivala en lugar de eliminarla.");

        Iniciativa ini = (await contexto.Iniciativas.FindAsync(id))!;
        contexto.Iniciativas.Remove(ini);              // ON DELETE CASCADE borra sus competencias y etiquetas
        await contexto.SaveChangesAsync();
        return Resultado<bool>.SinContenido();
    }

    public async Task<Resultado<object>> ArchivarAsync(int id, int uid)
    {
        Resultado<Acceso> acceso = await CargarPropiaAsync(id, uid);
        if (acceso.EsError) return acceso.Como<object>();
        if (acceso.Valor!.Estado == "archived")
            return Resultado<object>.Conflicto("ARCHIVED", "La iniciativa ya está archivada.");

        Iniciativa ini = (await contexto.Iniciativas.FindAsync(id))!;
        ini.Estado = "archived";                       // se conserva: RN-09 y RN-19
        ini.ActualizadoEn = DateTime.UtcNow;
        await contexto.SaveChangesAsync();
        return Resultado<object>.Hecho(await DetalleAsync(id, uid));
    }

    // ══ EQUIPO ══════════════════════════════════════════════════
    // GET /initiatives/{id}/members · solo con acceso "full"
    public async Task<Resultado<List<MiembroDto>>> MiembrosAsync(int id, int? uid)
    {
        Resultado<Acceso> acceso = await CargarVisibleAsync(id, uid);
        if (acceso.EsError) return acceso.Como<List<MiembroDto>>();
        if (acceso.Valor!.Nivel != "full")
            return Resultado<List<MiembroDto>>.SinPermiso("No tenés acceso al equipo de esta iniciativa.");
        return Resultado<List<MiembroDto>>.Hecho(await MiembrosDeAsync(id));
    }

    // DELETE /initiatives/{id}/members/{userId} · solo el propietario; el propietario no se retira
    public async Task<Resultado<bool>> RetirarMiembroAsync(int id, string userId, int uid)
    {
        Resultado<Acceso> acceso = await CargarPropiaAsync(id, uid);
        if (acceso.EsError) return acceso.Como<bool>();
        if (!int.TryParse(userId, out int miembroId)) return Resultado<bool>.NoExiste();
        if (miembroId == acceso.Valor!.PropietarioId)
            return Resultado<bool>.Conflicto("CANNOT_REMOVE_OWNER", "El propietario no puede retirarse del equipo.");

        IniciativaMiembro? miembro = await contexto.IniciativaMiembros.FindAsync(id, miembroId);
        if (miembro == null) return Resultado<bool>.NoExiste("Esa persona no es miembro del equipo.");
        contexto.IniciativaMiembros.Remove(miembro);
        Iniciativa ini = (await contexto.Iniciativas.FindAsync(id))!;
        ini.ActualizadoEn = DateTime.UtcNow;
        // Si el equipo queda vacío, la iniciativa vuelve de forming a published
        if (acceso.Valor.Miembros == 1 && ini.Estado == "forming") ini.Estado = "published";
        await contexto.SaveChangesAsync();
        return Resultado<bool>.SinContenido();
    }

    // ══ PERMISOS (antes: cargarVisible y cargarPropia) ══════════
    public record Acceso(int Id, string Visibilidad, int PropietarioId, string Estado, int IntegrantesEstimados,
        int Miembros, bool SoyMiembro, int? ProyectoId, string Nivel);

    // La iniciativa, si quien pregunta puede verla: 404 si no existe o es privada ajena, 401 si es institucional sin sesión
    public async Task<Resultado<Acceso>> CargarVisibleAsync(int id, int? uid)
    {
        var fila = await contexto.Iniciativas
            .Where(i => i.Id == id)
            .Select(i => new
            {
                i.Id, i.Visibilidad, i.PropietarioId, i.Estado, i.IntegrantesEstimados,
                Miembros = i.Miembros.Count(),
                SoyMiembro = uid != null && i.Miembros.Any(m => m.UsuarioId == uid),
                ProyectoId = i.Proyecto != null ? (int?)i.Proyecto.Id : null
            })
            .FirstOrDefaultAsync();
        if (fila == null) return Resultado<Acceso>.NoExiste("La iniciativa no existe.");

        string nivel = Reglas.NivelDeAcceso(fila.Visibilidad, fila.PropietarioId == uid || fila.SoyMiembro, uid != null);
        if (nivel == "none") return Resultado<Acceso>.NoExiste("La iniciativa no existe.");
        if (nivel == "login") return Resultado<Acceso>.NoAutenticado("Esta iniciativa es institucional: iniciá sesión para verla.");
        return Resultado<Acceso>.Hecho(new Acceso(fila.Id, fila.Visibilidad, fila.PropietarioId, fila.Estado,
            fila.IntegrantesEstimados, fila.Miembros, fila.SoyMiembro, fila.ProyectoId, nivel));
    }

    // RN-06 y RN-07: visible y, además, propia; si no, 403
    public async Task<Resultado<Acceso>> CargarPropiaAsync(int id, int uid)
    {
        Resultado<Acceso> acceso = await CargarVisibleAsync(id, uid);
        if (acceso.EsError) return acceso;
        if (acceso.Valor!.PropietarioId != uid)
            return Resultado<Acceso>.SinPermiso("Solo el propietario puede realizar esta acción.");
        return acceso;
    }

    // ══ LEER Y CONVERTIR A DTO (antes: serializarIniciativa) ════
    // Lo que se lee de cada iniciativa: solo las columnas que usa la respuesta, nunca el hash del propietario
    private record FilaIniciativa(
        int Id, string Titulo, string Tipo, string Resumen, string CategoriaId, string CategoriaNombre, string? CategoriaIcono,
        int IntegrantesEstimados, string Visibilidad, int PropietarioId, string PropietarioNombre, string Estado,
        DateTime CreadoEn, DateTime ActualizadoEn, List<CompetenciaDto> Competencias, List<string> Etiquetas,
        int CantidadMiembros, bool SoyMiembro, int? ProyectoId, int CantidadSolicitudes);

    private static IQueryable<FilaIniciativa> Filas(IQueryable<Iniciativa> consulta, int? uid)
    {
        return consulta.Select(i => new FilaIniciativa(
            i.Id, i.Titulo, i.Tipo, i.Resumen, i.CategoriaId, i.Categoria.Nombre, i.Categoria.Icono,
            i.IntegrantesEstimados, i.Visibilidad, i.PropietarioId,
            i.Propietario.Nombre + " " + i.Propietario.PrimerApellido
                + (i.Propietario.SegundoApellido != null ? " " + i.Propietario.SegundoApellido : ""),
            i.Estado, i.CreadoEn, i.ActualizadoEn,
            i.Competencias.OrderBy(c => c.Nombre).Select(c => new CompetenciaDto(c.Id, c.Nombre)).ToList(),
            i.Etiquetas.OrderBy(e => e.Etiqueta).Select(e => e.Etiqueta).ToList(),
            i.Miembros.Count(),
            uid != null && i.Miembros.Any(m => m.UsuarioId == uid),
            i.Proyecto != null ? (int?)i.Proyecto.Id : null,
            i.Solicitudes.Count()));
    }

    private record Textos(string Descripcion, string Problema, string Beneficiarios);

    private async Task<object> DetalleAsync(int id, int? uid)
    {
        FilaIniciativa fila = await Filas(contexto.Iniciativas.Where(i => i.Id == id), uid).AsSplitQuery().FirstAsync();
        bool completo = Reglas.NivelDeAcceso(fila.Visibilidad, fila.PropietarioId == uid || fila.SoyMiembro, uid != null) == "full";
        if (!completo) return Convertir(fila, uid, null);

        Textos textos = await contexto.Iniciativas
            .Where(i => i.Id == id)
            .Select(i => new Textos(i.Descripcion, i.Problema, i.Beneficiarios))
            .FirstAsync();
        return Convertir(fila, uid, (textos, await MiembrosDeAsync(id)));
    }

    private async Task<List<MiembroDto>> MiembrosDeAsync(int id)
    {
        return await contexto.IniciativaMiembros
            .Where(m => m.IniciativaId == id)
            .OrderBy(m => m.FechaIngreso).ThenBy(m => m.UsuarioId)
            .Select(m => new MiembroDto(
                m.UsuarioId.ToString(),
                m.Usuario.Nombre + " " + m.Usuario.PrimerApellido + (m.Usuario.SegundoApellido != null ? " " + m.Usuario.SegundoApellido : ""),
                m.Usuario.Carrera,
                new RolDto(m.Rol.Id, m.Rol.Nombre),
                m.FechaIngreso))
            .ToListAsync();
    }

    // La fila leída → InitiativeSummary, InitiativeItem o InitiativeDetail
    private static object Convertir(FilaIniciativa f, int? uid, (Textos Textos, List<MiembroDto> Miembros)? detalle)
    {
        bool esPropietario = uid == f.PropietarioId;
        string nivel = Reglas.NivelDeAcceso(f.Visibilidad, esPropietario || f.SoyMiembro, uid != null);
        string id = f.Id.ToString();
        CategoriaDto categoria = new CategoriaDto(f.CategoriaId, f.CategoriaNombre, f.CategoriaIcono);

        // RN-20: con acceso "summary" no sale nada más que el resumen
        if (nivel != "full")
            return new IniciativaResumenDto(id, "summary", f.Titulo, f.Tipo, f.Resumen, categoria, f.Competencias, f.Visibilidad);

        int integrantes = Reglas.Integrantes(f.CantidadMiembros);
        int espacios = Reglas.EspaciosDisponibles(f.IntegrantesEstimados, f.CantidadMiembros);
        PropietarioDto propietario = new PropietarioDto(f.PropietarioId.ToString(), f.PropietarioNombre);
        string? proyectoId = f.ProyectoId?.ToString();
        RelacionesDto? relaciones = esPropietario
            ? new RelacionesDto(f.CantidadMiembros, f.CantidadSolicitudes, f.ProyectoId != null)
            : null;                                    // solo el propietario las recibe

        if (detalle == null)
            return new IniciativaItemDto(id, "full", f.Titulo, f.Tipo, f.Resumen, categoria, f.Competencias, f.Visibilidad,
                f.Etiquetas, f.Estado, f.IntegrantesEstimados, integrantes, espacios, propietario, proyectoId,
                f.CreadoEn, f.ActualizadoEn, relaciones);

        return new IniciativaDetalleDto(id, "full", f.Titulo, f.Tipo, f.Resumen, categoria, f.Competencias, f.Visibilidad,
            f.Etiquetas, f.Estado, f.IntegrantesEstimados, integrantes, espacios, propietario, proyectoId,
            f.CreadoEn, f.ActualizadoEn, detalle.Value.Textos.Descripcion, detalle.Value.Textos.Problema,
            detalle.Value.Textos.Beneficiarios, detalle.Value.Miembros, relaciones);
    }
}
```

#### `servidor-net/Controllers/IniciativasController.cs` · nuevo · 105 líneas

```csharp
// Controllers/IniciativasController.cs · Antes: routes/iniciativas.routes.js + controllers/iniciativas.controller.js
// Recibe la petición, llama al servicio y traduce el resultado al código del contrato. No usa el DbContext.
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace InnovationHubApi.Controllers;

[ApiController]
[Route("api/initiatives")]
public class IniciativasController : ControllerBase
{
    private static readonly GuardarIniciativaDto Vacia = new GuardarIniciativaDto(null, null, null, null, null, null, null, null, null, null, null);

    private IniciativaServicio servicio;

    public IniciativasController(IniciativaServicio servicio)
    {
        this.servicio = servicio;
    }

    // GET /api/initiatives?q=&type=&category=&skill=&status=&hasSpots=&owner=&member=&page=&size=&sort=   (acceso opcional)
    [HttpGet]
    public async Task<ActionResult> Listar([FromQuery] ConsultaIniciativasDto consulta)
    {
        (List<DetalleCampo> errores, IniciativaServicio.ConsultaLimpia limpia) = servicio.ValidarConsulta(consulta);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));                       // 400
        return this.Responder(await servicio.ListarAsync(limpia, User.IdUsuario()));                  // 200 · 401
    }

    // GET /api/initiatives/5   (acceso opcional)
    [HttpGet("{id}")]
    public async Task<ActionResult> Obtener(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());               // 404, como el CastError de Express
        return this.Responder(await servicio.ObtenerAsync(numero, User.IdUsuario()));                 // 200 · 401 · 404
    }

    // POST /api/initiatives
    [HttpPost]
    [Authorize]
    public async Task<ActionResult> Crear(GuardarIniciativaDto? datos)
    {
        datos ??= Vacia;
        List<DetalleCampo> errores = servicio.Validar(datos);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));                       // 400
        Resultado<object> resultado = await servicio.CrearAsync(datos, User.IdUsuario()!.Value);
        return this.Responder(resultado, $"/api/initiatives/{IdDe(resultado.Valor)}");                // 201 + Location
    }

    // PUT /api/initiatives/5   (solo el propietario)
    [HttpPut("{id}")]
    [Authorize]
    public async Task<ActionResult> Modificar(string id, GuardarIniciativaDto? datos)
    {
        datos ??= Vacia;
        List<DetalleCampo> errores = servicio.Validar(datos);                                         // primero el cuerpo, como Express
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));                       // 400
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());               // 404
        return this.Responder(await servicio.ModificarAsync(numero, datos, User.IdUsuario()!.Value)); // 200 · 403 · 404 · 409
    }

    // DELETE /api/initiatives/5   (solo el propietario, y sin datos relacionados)
    [HttpDelete("{id}")]
    [Authorize]
    public async Task<ActionResult> Eliminar(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.EliminarAsync(numero, User.IdUsuario()!.Value));         // 204 · 403 · 404 · 409
    }

    // POST /api/initiatives/5/archive   (solo el propietario)
    [HttpPost("{id}/archive")]
    [Authorize]
    public async Task<ActionResult> Archivar(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.ArchivarAsync(numero, User.IdUsuario()!.Value));         // 200 · 403 · 404 · 409
    }

    // GET /api/initiatives/5/members   (acceso "full")
    [HttpGet("{id}/members")]
    public async Task<ActionResult> Miembros(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.MiembrosAsync(numero, User.IdUsuario()));                // 200 · 401 · 403 · 404
    }

    // DELETE /api/initiatives/5/members/3   (solo el propietario)
    [HttpDelete("{id}/members/{userId}")]
    [Authorize]
    public async Task<ActionResult> RetirarMiembro(string id, string userId)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.RetirarMiembroAsync(numero, userId, User.IdUsuario()!.Value)); // 204 · 403 · 404 · 409
    }

    private static string? IdDe(object? dto) => dto switch
    {
        IniciativaDetalleDto d => d.Id,
        IniciativaResumenDto r => r.Id,
        _ => null
    };
}
```

#### `servidor-net/Program.cs` · reemplaza la versión anterior · 197 líneas

```csharp
// Program.cs · Arranca el servidor. Antes: server.js + app.js + middleware/ del servidor Express.
using System.Text;
using System.Text.Encodings.Web;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// ── 1. Controladores y JSON ─────────────────────────────────────────────
// El JSON sale igual que en Express: camelCase (por defecto), tildes sin escapar y fechas …T15:00:00.000Z
builder.Services
    .AddControllers(opciones => opciones.AllowEmptyInputInBodyModelBinding = true)   // sin cuerpo = DTO null
    .AddJsonOptions(opciones =>
    {
        opciones.JsonSerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
        opciones.JsonSerializerOptions.Converters.Add(new FechaUtcConverter());
    })
    // Si ASP.NET Core no puede leer el cuerpo, responde con el formato del contrato (no con el suyo)
    .ConfigureApiBehaviorOptions(opciones =>
    {
        opciones.InvalidModelStateResponseFactory = contexto =>
        {
            List<DetalleCampo> detalles = new List<DetalleCampo>();
            foreach (KeyValuePair<string, ModelStateEntry> entrada in contexto.ModelState)
            {
                foreach (ModelError error in entrada.Value.Errors)
                {
                    // Un texto que no es JSON: lo mismo que el entity.parse.failed de Express
                    if (!error.ErrorMessage.StartsWith("The JSON value could not be converted"))
                    {
                        return new BadRequestObjectResult(
                            Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."));
                    }
                }
                // Un campo con un tipo que no corresponde, por ejemplo "estimatedMembers": "cuatro"
                string campo = entrada.Key.StartsWith("$.") ? entrada.Key.Substring(2) : entrada.Key;
                detalles.Add(new DetalleCampo(campo, "El valor no tiene el formato correcto."));
            }
            return new BadRequestObjectResult(Errores.Validacion(detalles));
        };
    });
// Las respuestas que se escriben fuera de los controladores (401, 404, 500) usan el mismo formato
builder.Services.ConfigureHttpJsonOptions(opciones =>
{
    opciones.SerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
    opciones.SerializerOptions.Converters.Add(new FechaUtcConverter());
});

// ── 2. Base de datos: la cadena sale de User Secrets (nunca del repositorio) ──
string cadena = builder.Configuration.GetConnectionString("InnovationHub")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:InnovationHub en User Secrets.");
builder.Services.AddDbContext<InnovationHubContext>(opciones => opciones.UseSqlServer(cadena));

// ── 3. Servicios: ASP.NET Core los crea y los entrega por el constructor ──
builder.Services.AddScoped<CatalogoServicio>();
builder.Services.AddScoped<UsuarioServicio>();
builder.Services.AddScoped<AuthServicio>();
builder.Services.AddScoped<IniciativaServicio>();

// ── 4. CORS explícito: solo el cliente React (antes: cors({ origin: CLIENT_ORIGIN })) ──
string origenCliente = builder.Configuration["OrigenCliente"] ?? "http://localhost:5173";
builder.Services.AddCors(opciones =>
{
    opciones.AddPolicy("Cliente", politica => politica
        .WithOrigins(origenCliente)
        .AllowAnyHeader()
        .AllowAnyMethod()
        .WithExposedHeaders("Location"));
});

// ── 5. El token (antes: middleware/autenticacion.js) ─────────────────────
string claveJwt = builder.Configuration["Jwt:Clave"]
    ?? throw new InvalidOperationException("Falta Jwt:Clave en User Secrets.");
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opciones =>
    {
        opciones.MapInboundClaims = false;            // conservar los nombres "sub", "jti" y "exp"
        opciones.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(claveJwt)),
            ValidAlgorithms = new[] { SecurityAlgorithms.HmacSha256 },
            ValidateLifetime = true,                  // rechazar tokens vencidos
            ClockSkew = TimeSpan.Zero,
            ValidateIssuer = false,
            ValidateAudience = false
        };
        opciones.Events = new JwtBearerEvents
        {
            // Firma y fecha bien: falta revisar que no se haya cerrado y que la cuenta siga activa
            OnTokenValidated = async contexto =>
            {
                AuthServicio auth = contexto.HttpContext.RequestServices.GetRequiredService<AuthServicio>();
                string? problema = await auth.RevisarTokenAsync(contexto.Principal!.IdToken(), contexto.Principal!.IdUsuario());
                if (problema != null)
                {
                    contexto.Fail(problema);
                }
            },
            // [Authorize] sin token: 401 con el formato del contrato (por defecto sale vacío)
            OnChallenge = async contexto =>
            {
                contexto.HandleResponse();
                contexto.Response.StatusCode = 401;
                await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado());
            }
        };
    });
builder.Services.AddAuthorization();

WebApplication app = builder.Build();

// ── 6. Cualquier error inesperado: 500 sin trazas ni errores de la base ──
app.UseExceptionHandler(manejador => manejador.Run(async contexto =>
{
    contexto.Response.StatusCode = 500;
    await contexto.Response.WriteAsJsonAsync(Errores.Interno());
}));

// Las respuestas de error que ASP.NET Core deja sin cuerpo (por ejemplo, un verbo que la ruta no tiene)
app.UseStatusCodePages(async contexto =>
{
    HttpResponse respuesta = contexto.HttpContext.Response;
    HttpRequest peticion = contexto.HttpContext.Request;
    RespuestaError cuerpo = respuesta.StatusCode switch
    {
        401 => Errores.NoAutenticado(),
        403 => Errores.Prohibido(),
        404 or 405 => Errores.NoEncontrado($"La ruta {peticion.Method} {peticion.Path}{peticion.QueryString} no existe."),
        415 => Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."),
        _ => Errores.Interno()
    };
    if (respuesta.StatusCode == 405) respuesta.StatusCode = 404;    // como Express: la ruta no existe
    if (respuesta.StatusCode == 415) respuesta.StatusCode = 400;
    await respuesta.WriteAsJsonAsync(cuerpo);
});

app.UseCors("Cliente");
app.UseAuthentication();

// Como identificar de Express: si llega un encabezado Authorization y el token no sirve, 401,
// también en las rutas públicas u opcionales (GET /initiatives). Sin encabezado se sigue como visitante.
app.Use(async (contexto, siguiente) =>
{
    string? encabezado = contexto.Request.Headers.Authorization;
    if (!string.IsNullOrEmpty(encabezado))
    {
        string[] partes = encabezado.Split(' ');
        string? mensaje = null;
        if (partes.Length != 2 || partes[0] != "Bearer" || partes[1] == "")
        {
            mensaje = "El encabezado debe tener la forma \"Authorization: Bearer <token>\".";
        }
        else
        {
            AuthenticateResult resultado = await contexto.AuthenticateAsync(JwtBearerDefaults.AuthenticationScheme);
            if (!resultado.Succeeded)
            {
                mensaje = resultado.Failure switch
                {
                    SecurityTokenExpiredException => "La sesión venció. Iniciá sesión de nuevo.",
                    { Message: "REVOCADO" } => "La sesión fue cerrada. Iniciá sesión de nuevo.",
                    { Message: "INACTIVO" } => "La cuenta no existe o está inactiva.",
                    _ => "El token no es válido."
                };
            }
        }
        if (mensaje != null)
        {
            contexto.Response.StatusCode = 401;
            await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado(mensaje));
            return;
        }
    }
    await siguiente();
});

app.UseAuthorization();
app.MapControllers();

// ── 7. Una ruta que no existe: 404 con el formato del contrato (antes: noEncontrado.js) ──
app.MapFallback(async contexto =>
{
    contexto.Response.StatusCode = 404;
    await contexto.Response.WriteAsJsonAsync(
        Errores.NoEncontrado($"La ruta {contexto.Request.Method} {contexto.Request.Path}{contexto.Request.QueryString} no existe."));
});

app.Run();
```

#### `servidor-net/iniciativas.http` · nuevo · 119 líneas

```http
# iniciativas.http · El CRUD de iniciativas (categoría A) y su equipo · extensión REST Client
# Con la base recién creada (00, 01 y 02). Envíe en orden: las primeras peticiones guardan los tokens.

@api = http://localhost:5080/api

### 0a. Token de Leonardo (dueño de la 1 y la 4)
# @name leo
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "leonardo.brenes@ucenfotec.ac.cr", "password": "Prueba123!" }

### 0b. Token de Rafael (dueño de la 3 y la 7)
# @name raf
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "rafael.montero@ucenfotec.ac.cr", "password": "Prueba123!" }

###
@leo = {{leo.response.body.token}}
@raf = {{raf.response.body.token}}

### 1. Catálogo de un visitante  →  200, sin la 7 (privada); la 5 sale como summary
GET {{api}}/initiatives?page=1&size=9

### 2. Filtros en la dirección  →  200: categoría, búsqueda, cupo y orden
GET {{api}}/initiatives?category=cat-sistemas&q=red&hasSpots=false&sort=title

### 3. Paginación inválida  →  400 con page y size
GET {{api}}/initiatives?page=0&size=x

### 4. Mis iniciativas sin sesión  →  401
GET {{api}}/initiatives?owner=me

### 5. Detalle público  →  200 InitiativeDetail (members, description…)
GET {{api}}/initiatives/1

### 6. Institucional sin sesión  →  401 (RN-20)
GET {{api}}/initiatives/3

### 7. Privada ajena  →  404 (RN-20: no se revela que existe)
GET {{api}}/initiatives/7
Authorization: Bearer {{leo}}

### 8. Id mal formado  →  404
GET {{api}}/initiatives/abc

### 9. Crear  →  201 + Location; el ownerId del cuerpo se ignora (RN-02)
POST {{api}}/initiatives
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "title": "Club de algoritmos", "type": "idea",
  "summary": "Practicar problemas de programación competitiva cada semana.",
  "description": "Sesiones semanales con problemas de distintas dificultades y revisión en grupo de las soluciones.",
  "problem": "No hay un espacio para practicar algoritmos fuera de clase.",
  "beneficiaries": "Estudiantes de software.", "categoryId": "cat-educacion",
  "requiredSkillIds": ["comp-desarrollo-web"], "estimatedMembers": 4, "visibility": "public",
  "tags": ["algoritmos"], "ownerId": "4" }

### 10. Crear con datos inválidos  →  400 con un mensaje por campo (RN-04, RN-05)
POST {{api}}/initiatives
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "title": "Hola", "type": "proyecto", "requiredSkillIds": [], "estimatedMembers": 30, "tags": ["a"] }

### 11. Modificar una ajena  →  403 (RN-06)
PUT {{api}}/initiatives/1
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "title": "Plataforma de mentorías", "type": "idea",
  "summary": "Conectar estudiantes avanzados con quienes empiezan.",
  "description": "Hoy las mentorías se coordinan por chat y dependen de conocidos.",
  "problem": "Los estudiantes nuevos no saben a quién pedir ayuda.",
  "beneficiaries": "Estudiantes de primer ingreso.", "categoryId": "cat-educacion",
  "requiredSkillIds": ["comp-desarrollo-web"], "estimatedMembers": 4, "visibility": "public", "tags": [] }

### 12. Modificar la propia, bajando el cupo por debajo del equipo  →  409 PARTICIPANTS_BELOW_TEAM
PUT {{api}}/initiatives/1
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "title": "Plataforma de mentorías", "type": "idea",
  "summary": "Conectar estudiantes avanzados con quienes empiezan.",
  "description": "Hoy las mentorías se coordinan por chat y dependen de conocidos.",
  "problem": "Los estudiantes nuevos no saben a quién pedir ayuda.",
  "beneficiaries": "Estudiantes de primer ingreso.", "categoryId": "cat-educacion",
  "requiredSkillIds": ["comp-desarrollo-web"], "estimatedMembers": 1, "visibility": "public", "tags": [] }

### 13. Eliminar una ajena  →  403 (RN-07)
DELETE {{api}}/initiatives/4
Authorization: Bearer {{raf}}

### 14. Eliminar la 4 (sin equipo, solicitudes ni proyecto)  →  204 (RN-08)
DELETE {{api}}/initiatives/4
Authorization: Bearer {{leo}}

### 15. Eliminar la 1 (tiene equipo y solicitudes)  →  409 HAS_RELATED_DATA (RN-09)
DELETE {{api}}/initiatives/1
Authorization: Bearer {{leo}}

### 16. El equipo de la 1  →  200 Member[]
GET {{api}}/initiatives/1/members
Authorization: Bearer {{leo}}

### 17. El propietario no se puede retirar  →  409 CANNOT_REMOVE_OWNER (RN-16)
DELETE {{api}}/initiatives/1/members/1
Authorization: Bearer {{leo}}

### 18. Archivar la 1  →  200 con status archived (RN-09)
POST {{api}}/initiatives/1/archive
Authorization: Bearer {{leo}}

### 19. Archivarla otra vez  →  409 ARCHIVED
POST {{api}}/initiatives/1/archive
Authorization: Bearer {{leo}}
```


**Comprobar:**
1. Recarga la base (`00`, `01` y `02`) y ejecuta `dotnet run`.
2. En `iniciativas.http`, envía las 19 peticiones en orden.
3. **Desde React:** el catálogo con filtros y paginación; el detalle de la 1, de la 3 sin sesión (401), de la 5 (solo resumen) y de la 7 como Donatello (no existe); crear, editar, eliminar la 4 y archivar la 1.

```powershell
# En la terminal de la raíz del repo
git add servidor-net
git commit -m "Agregar el CRUD de iniciativas con visibilidad y propiedad" --trailer "Seccion: Iniciativas" --trailer "Cambio: Listar con filtros y Skip/Take en la base, detalle por nivel de acceso, crear, modificar, eliminar o archivar y equipo"
```

---

## Commit 11 · El CRUD de solicitudes (categoría B)

**Referencias:** EF Lab 2 (crear), EF Lab 3 (listar), EF Lab 4 (modificar) y la Veterinaria, Parte D (403). Para aceptar se usa una **transacción**, el equivalente de la consulta 4 de tu `docs/consultas.sql`.

**Qué haces:**
- **Crear:** las reglas en el orden del contrato (`SELF_REQUEST` → `ALREADY_MEMBER` → `INITIATIVE_CLOSED` → `NO_SPOTS` → `DUPLICATE_PENDING`), y después la competencia ofrecida.
- **Listar:** `mine` y `received`, con filtros.
- **Consultar, modificar y cancelar:** consultar es solo para el solicitante o el dueño. Modificar y cancelar, solo mientras esté pendiente (RN-12, RN-13). Cancelar es el «eliminar» de este CRUD: la solicitud se conserva.
- **Decidir:** con `BeginTransactionAsync(IsolationLevel.Serializable)`. Un solo `SaveChangesAsync` cambia la solicitud, agrega al miembro y pasa la iniciativa a `forming`, y después se hace `CommitAsync` (RN-14).

#### `servidor-net/Dtos/SolicitudDtos.cs` · nuevo · 32 líneas

```csharp
// Dtos/SolicitudDtos.cs · Lo que entra y sale en las rutas de solicitudes.
namespace InnovationHubApi.Dtos;

// ── Entrada ──────────────────────────────────────────────────
// POST /initiatives/{id}/requests y PUT /requests/{id}: el mismo cuerpo
public record GuardarSolicitudDto(string? Message, string? OfferedSkillId, string? RoleId, string? Availability);

// POST /requests/{id}/decision
public record DecisionDto(string? Decision, string? Comment);

// GET /requests/mine y /requests/received: los filtros llegan como texto
public record ConsultaSolicitudesDto(
    string? Status, string? Skill, string? Role, string? From, string? To, string? InitiativeId,
    string? Page, string? Size, string? Sort);

// ── Salida: la representación Request del contrato ───────────
public record IniciativaRefDto(string Id, string Title);
public record SolicitanteDto(string Id, string FullName, string Career, List<CompetenciaUsuarioDto> Skills);
public record DecisionInfoDto(string? Comment, DateTime DecidedAt);

public record SolicitudDto(
    string Id,
    IniciativaRefDto Initiative,
    SolicitanteDto Applicant,
    string Message,
    CompetenciaDto OfferedSkill,
    RolDto Role,
    string Availability,
    string Status,
    DecisionInfoDto? Decision,      // null mientras está pendiente o si se canceló
    DateTime CreatedAt,
    DateTime UpdatedAt);
```

#### `servidor-net/Servicios/SolicitudServicio.cs` · nuevo · 322 líneas

```csharp
// Servicios/SolicitudServicio.cs · El CRUD de solicitudes de participación (categoría B).
// Antes: validators/solicitudes.schemas.js + services/solicitudes.service.js
//        + repositories/solicitudes.repository.js + serializarSolicitud del servidor Express.
using System.Data;
using System.Text.RegularExpressions;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Modelos;
using Microsoft.Data.SqlClient;
using Microsoft.EntityFrameworkCore;

namespace InnovationHubApi.Servicios;

public class SolicitudServicio
{
    private static readonly Regex RegexDisponibilidad = new Regex(@"^\d{1,2}\s?h\/semana$", RegexOptions.IgnoreCase);
    private static readonly Regex RegexFecha = new Regex(@"^\d{4}-\d{2}-\d{2}$");
    private static readonly List<string> Ordenes = new List<string> { "createdAt", "updatedAt" };

    private InnovationHubContext contexto;
    private IniciativaServicio iniciativas;

    public SolicitudServicio(InnovationHubContext contexto, IniciativaServicio iniciativas)
    {
        this.contexto = contexto;
        this.iniciativas = iniciativas;
    }

    // ══ VALIDAR ═════════════════════════════════════════════════
    // El cuerpo de crear y modificar: un mensaje por campo, como cuerpoSolicitud de Express
    public List<DetalleCampo> Validar(GuardarSolicitudDto d)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        Validacion.Agregar(errores, "message", Validacion.RevisarLargo(d.Message, 15, 300));
        if (string.IsNullOrEmpty(d.OfferedSkillId)) Validacion.Agregar(errores, "offeredSkillId", "Elegí una competencia.");
        if (string.IsNullOrEmpty(d.RoleId)) Validacion.Agregar(errores, "roleId", "Elegí un rol.");
        if (d.Availability == null) Validacion.Agregar(errores, "availability", Validacion.Obligatorio);
        else if (!RegexDisponibilidad.IsMatch(d.Availability.Trim()))
            Validacion.Agregar(errores, "availability", "Usá el formato \"N h/semana\", por ejemplo 4 h/semana.");
        return errores;
    }

    public List<DetalleCampo> ValidarDecision(DecisionDto d)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        if (d.Decision != "accepted" && d.Decision != "rejected")
            Validacion.Agregar(errores, "decision", "La decisión debe ser accepted o rejected.");
        if (d.Comment != null && d.Comment.Trim().Length > 300)
            Validacion.Agregar(errores, "comment", "No debe superar los 300 caracteres.");
        return errores;
    }

    // La competencia ofrecida debe estar en el perfil Y ser requerida por la iniciativa; el rol debe existir
    private async Task<List<DetalleCampo>> ValidarContenidoAsync(GuardarSolicitudDto d, int iniciativaId, int uid)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        bool ofrecible = await contexto.UsuarioCompetencias.AnyAsync(uc => uc.UsuarioId == uid && uc.CompetenciaId == d.OfferedSkillId
            && contexto.Iniciativas.Any(i => i.Id == iniciativaId && i.Competencias.Any(c => c.Id == d.OfferedSkillId)));
        if (!ofrecible)
            Validacion.Agregar(errores, "offeredSkillId", "Elegí una competencia que la iniciativa requiera y que tengas en tu perfil.");
        if (!await contexto.Roles.AnyAsync(r => r.Id == d.RoleId))
            Validacion.Agregar(errores, "roleId", "Elegí un rol válido.");
        return errores;
    }

    // ══ CREAR ═══════════════════════════════════════════════════
    // POST /initiatives/{id}/requests · las reglas en el orden del contrato, y después el contenido
    public async Task<Resultado<SolicitudDto>> CrearAsync(int iniciativaId, GuardarSolicitudDto d, int uid)
    {
        Resultado<IniciativaServicio.Acceso> acceso = await iniciativas.CargarVisibleAsync(iniciativaId, uid);
        if (acceso.EsError) return acceso.Como<SolicitudDto>();
        IniciativaServicio.Acceso a = acceso.Valor!;

        bool tienePendiente = await contexto.Solicitudes
            .AnyAsync(s => s.IniciativaId == iniciativaId && s.UsuarioId == uid && s.Estado == "pending");
        var regla = Reglas.VerificarSolicitud(a.PropietarioId == uid, a.SoyMiembro, a.Estado, a.IntegrantesEstimados, a.Miembros, tienePendiente);
        if (regla != null) return Resultado<SolicitudDto>.Conflicto(regla.Value.Codigo, regla.Value.Mensaje);

        List<DetalleCampo> errores = await ValidarContenidoAsync(d, iniciativaId, uid);
        if (errores.Count > 0) return Resultado<SolicitudDto>.Invalido(errores);

        DateTime ahora = DateTime.UtcNow;
        Solicitud nueva = new Solicitud
        {
            IniciativaId = iniciativaId,
            UsuarioId = uid,                           // el solicitante sale del token
            Mensaje = d.Message!.Trim(),
            CompetenciaOfrecidaId = d.OfferedSkillId!,
            RolId = d.RoleId!,
            Disponibilidad = d.Availability!.Trim(),
            Estado = "pending",
            CreadoEn = ahora,
            ActualizadoEn = ahora
        };
        contexto.Solicitudes.Add(nueva);
        try
        {
            await contexto.SaveChangesAsync();
        }
        catch (DbUpdateException ex) when (ex.InnerException is SqlException sql && (sql.Number == 2601 || sql.Number == 2627))
        {
            // Dos peticiones al mismo tiempo: el índice único filtrado de la base rechaza la segunda (RN-11)
            return Resultado<SolicitudDto>.Conflicto("DUPLICATE_PENDING", "Ya tenés una solicitud pendiente para esta iniciativa.");
        }
        return Resultado<SolicitudDto>.Creado((await LeerAsync(nueva.Id))!);
    }

    // ══ LISTAR ══════════════════════════════════════════════════
    public record ConsultaLimpia(int Page, int Size, string? Sort, string? Status, string? Skill, string? Role,
        DateTime? Desde, DateTime? Hasta, int? IniciativaId);

    public (List<DetalleCampo> Errores, ConsultaLimpia Consulta) ValidarConsulta(ConsultaSolicitudesDto q, bool recibidas)
    {
        List<DetalleCampo> errores = new List<DetalleCampo>();
        (int page, int size) = Validacion.RevisarPaginacion(q.Page, q.Size, errores);
        string? estado = Validacion.RevisarOpcion(q.Status, "status", Reglas.EstadosSolicitud, errores);
        if (!recibidas) return (errores, new ConsultaLimpia(page, size, q.Sort, estado, null, null, null, null, null));

        string? competencia = Validacion.RevisarFiltro(q.Skill, "skill", 40, errores);
        string? rol = Validacion.RevisarFiltro(q.Role, "role", 40, errores);
        DateTime? desde = RevisarFecha(q.From, "from", errores);
        DateTime? hasta = RevisarFecha(q.To, "to", errores);
        int? iniciativaId = Validacion.RevisarId(q.InitiativeId, "initiativeId", errores);
        if (desde != null && hasta != null && desde > hasta)
            Validacion.Agregar(errores, "from", "La fecha inicial no puede ser posterior a la final.");
        return (errores, new ConsultaLimpia(page, size, q.Sort, estado, competencia, rol, desde, hasta, iniciativaId));
    }

    private static DateTime? RevisarFecha(string? valor, string campo, List<DetalleCampo> errores)
    {
        if (valor == null) return null;
        if (!RegexFecha.IsMatch(valor) || !DateTime.TryParse(valor, out DateTime fecha))
        {
            Validacion.Agregar(errores, campo, "Usá el formato AAAA-MM-DD.");
            return null;
        }
        return DateTime.SpecifyKind(fecha, DateTimeKind.Utc);
    }

    // GET /requests/mine · las que envió quien pregunta
    public async Task<PaginaDto<SolicitudDto>> MiasAsync(ConsultaLimpia q, int uid)
    {
        IQueryable<Solicitud> consulta = contexto.Solicitudes.Where(s => s.UsuarioId == uid);
        if (q.Status != null) consulta = consulta.Where(s => s.Estado == q.Status);
        return await PaginarAsync(consulta, q);
    }

    // GET /requests/received · las de las iniciativas propias, con filtros
    public async Task<PaginaDto<SolicitudDto>> RecibidasAsync(ConsultaLimpia q, int uid)
    {
        IQueryable<Solicitud> consulta = contexto.Solicitudes.Where(s => s.Iniciativa.PropietarioId == uid);
        if (q.IniciativaId != null) consulta = consulta.Where(s => s.IniciativaId == q.IniciativaId);
        if (q.Status != null) consulta = consulta.Where(s => s.Estado == q.Status);
        if (q.Skill != null) consulta = consulta.Where(s => s.CompetenciaOfrecidaId == q.Skill);
        if (q.Role != null) consulta = consulta.Where(s => s.RolId == q.Role);
        if (q.Desde != null) consulta = consulta.Where(s => s.CreadoEn >= q.Desde);
        if (q.Hasta != null)
        {
            DateTime finDelDia = q.Hasta.Value.AddDays(1);
            consulta = consulta.Where(s => s.CreadoEn < finDelDia);
        }
        return await PaginarAsync(consulta, q);
    }

    // Cuenta, ordena (lista blanca, desempata por Id) y trae solo la página con Skip y Take
    private async Task<PaginaDto<SolicitudDto>> PaginarAsync(IQueryable<Solicitud> consulta, ConsultaLimpia q)
    {
        int total = await consulta.CountAsync();
        string orden = q.Sort != null && Ordenes.Contains(q.Sort.TrimStart('-')) ? q.Sort : "-createdAt";
        bool descendente = orden.StartsWith('-');
        IOrderedQueryable<Solicitud> ordenada = orden.TrimStart('-') == "updatedAt"
            ? (descendente ? consulta.OrderByDescending(s => s.ActualizadoEn) : consulta.OrderBy(s => s.ActualizadoEn))
            : (descendente ? consulta.OrderByDescending(s => s.CreadoEn) : consulta.OrderBy(s => s.CreadoEn));
        List<SolicitudDto> items = await AProyeccion(ordenada.ThenBy(s => s.Id).Skip((q.Page - 1) * q.Size).Take(q.Size))
            .AsSplitQuery()
            .ToListAsync();
        return new PaginaDto<SolicitudDto>(items, q.Page, q.Size, total, Math.Max(1, (int)Math.Ceiling(total / (double)q.Size)));
    }

    // ══ CONSULTAR UNA ═══════════════════════════════════════════
    // GET /requests/{id} · solo el solicitante o el propietario de la iniciativa
    public async Task<Resultado<SolicitudDto>> ObtenerAsync(int id, int uid)
    {
        Resultado<Partes> partes = await CargarAsync(id, uid);
        if (partes.EsError) return partes.Como<SolicitudDto>();
        if (!partes.Valor!.EsSolicitante && !partes.Valor.EsDueno)
            return Resultado<SolicitudDto>.SinPermiso("No tenés acceso a esta solicitud.");
        return Resultado<SolicitudDto>.Hecho((await LeerAsync(id))!);
    }

    // ══ MODIFICAR ═══════════════════════════════════════════════
    // PUT /requests/{id} · RN-12: solo el solicitante y solo mientras está pendiente
    public async Task<Resultado<SolicitudDto>> ModificarAsync(int id, GuardarSolicitudDto d, int uid)
    {
        Resultado<Partes> partes = await CargarPropiaPendienteAsync(id, uid, "Solo las solicitudes pendientes pueden modificarse.");
        if (partes.EsError) return partes.Como<SolicitudDto>();
        List<DetalleCampo> errores = await ValidarContenidoAsync(d, partes.Valor!.IniciativaId, uid);
        if (errores.Count > 0) return Resultado<SolicitudDto>.Invalido(errores);

        Solicitud solicitud = (await contexto.Solicitudes.FindAsync(id))!;     // traer, cambiar y guardar
        solicitud.Mensaje = d.Message!.Trim();
        solicitud.CompetenciaOfrecidaId = d.OfferedSkillId!;
        solicitud.RolId = d.RoleId!;
        solicitud.Disponibilidad = d.Availability!.Trim();
        solicitud.ActualizadoEn = DateTime.UtcNow;
        await contexto.SaveChangesAsync();
        return Resultado<SolicitudDto>.Hecho((await LeerAsync(id))!);
    }

    // ══ CANCELAR (el «eliminar» de este CRUD: la solicitud se conserva con estado cancelled) ══
    // POST /requests/{id}/cancel · RN-13: solo las pendientes
    public async Task<Resultado<SolicitudDto>> CancelarAsync(int id, int uid)
    {
        Resultado<Partes> partes = await CargarPropiaPendienteAsync(id, uid, "Solo las solicitudes pendientes pueden modificarse.");
        if (partes.EsError) return partes.Como<SolicitudDto>();
        Solicitud solicitud = (await contexto.Solicitudes.FindAsync(id))!;
        solicitud.Estado = "cancelled";
        solicitud.ActualizadoEn = DateTime.UtcNow;
        await contexto.SaveChangesAsync();
        return Resultado<SolicitudDto>.Hecho((await LeerAsync(id))!);
    }

    // ══ DECIDIR ═════════════════════════════════════════════════
    // POST /requests/{id}/decision · solo el propietario. RN-14: aceptar incorpora al equipo.
    // Son dos cambios (la solicitud y el equipo): van en UNA transacción. Si algo falla, no queda ninguno.
    // En MongoDB esto eran dos actualizaciones condicionales y una compensación manual (revertirAPendiente).
    public async Task<Resultado<SolicitudDto>> DecidirAsync(int id, DecisionDto d, int uid)
    {
        Resultado<Partes> partes = await CargarAsync(id, uid);
        if (partes.EsError) return partes.Como<SolicitudDto>();
        if (!partes.Valor!.EsDueno)
            return Resultado<SolicitudDto>.SinPermiso("Solo el propietario de la iniciativa puede resolver solicitudes.");

        // Serializable: dos aceptaciones al mismo tiempo no pueden pasar las dos el control de cupo
        await using var transaccion = await contexto.Database.BeginTransactionAsync(IsolationLevel.Serializable);

        Solicitud solicitud = (await contexto.Solicitudes.FindAsync(id))!;
        if (solicitud.Estado != "pending")
            return Resultado<SolicitudDto>.Conflicto("NOT_PENDING", "La solicitud ya fue resuelta o cancelada.");

        DateTime ahora = DateTime.UtcNow;
        solicitud.Estado = d.Decision!;
        solicitud.ComentarioDecision = string.IsNullOrWhiteSpace(d.Comment) ? null : d.Comment.Trim();
        solicitud.DecididaEn = ahora;
        solicitud.ActualizadoEn = ahora;

        if (d.Decision == "accepted")
        {
            Iniciativa ini = (await contexto.Iniciativas.FindAsync(solicitud.IniciativaId))!;
            int miembros = await contexto.IniciativaMiembros.CountAsync(m => m.IniciativaId == ini.Id);
            bool yaEsMiembro = await contexto.IniciativaMiembros.AnyAsync(m => m.IniciativaId == ini.Id && m.UsuarioId == solicitud.UsuarioId);
            if (!Reglas.EstadosQueReciben.Contains(ini.Estado))
                return Resultado<SolicitudDto>.Conflicto("INITIATIVE_CLOSED", "La iniciativa ya no recibe integrantes.");
            if (yaEsMiembro || Reglas.EspaciosDisponibles(ini.IntegrantesEstimados, miembros) == 0)
                return Resultado<SolicitudDto>.Conflicto("NO_SPOTS", "La iniciativa ya completó los espacios previstos.");

            contexto.IniciativaMiembros.Add(new IniciativaMiembro
            {
                IniciativaId = ini.Id,
                UsuarioId = solicitud.UsuarioId,
                RolId = solicitud.RolId,
                FechaIngreso = ahora
            });
            ini.Estado = "forming";
            ini.ActualizadoEn = ahora;
        }

        await contexto.SaveChangesAsync();             // un solo SaveChanges: UPDATE de la solicitud, INSERT del miembro, UPDATE de la iniciativa
        await transaccion.CommitAsync();               // si no se llega aquí, la transacción se deshace sola
        return Resultado<SolicitudDto>.Hecho((await LeerAsync(id))!);
    }

    // ══ PERMISOS (antes: cargar y cargarPropiaPendiente) ════════
    private record Partes(int IniciativaId, string Estado, bool EsSolicitante, bool EsDueno);

    private async Task<Resultado<Partes>> CargarAsync(int id, int uid)
    {
        Partes? partes = await contexto.Solicitudes
            .Where(s => s.Id == id)
            .Select(s => new Partes(s.IniciativaId, s.Estado, s.UsuarioId == uid, s.Iniciativa.PropietarioId == uid))
            .FirstOrDefaultAsync();
        return partes == null ? Resultado<Partes>.NoExiste("La solicitud no existe.") : Resultado<Partes>.Hecho(partes);
    }

    private async Task<Resultado<Partes>> CargarPropiaPendienteAsync(int id, int uid, string mensajeNoPendiente)
    {
        Resultado<Partes> partes = await CargarAsync(id, uid);
        if (partes.EsError) return partes;
        if (!partes.Valor!.EsSolicitante)
            return Resultado<Partes>.SinPermiso("Solo quien envió la solicitud puede modificarla.");
        if (partes.Valor.Estado != "pending")
            return Resultado<Partes>.Conflicto("NOT_PENDING", mensajeNoPendiente);
        return partes;
    }

    // ══ LEER Y CONVERTIR A DTO (antes: serializarSolicitud) ═════
    private static IQueryable<SolicitudDto> AProyeccion(IQueryable<Solicitud> consulta)
    {
        return consulta.Select(s => new SolicitudDto(
            s.Id.ToString(),
            new IniciativaRefDto(s.IniciativaId.ToString(), s.Iniciativa.Titulo),
            new SolicitanteDto(
                s.UsuarioId.ToString(),
                s.Usuario.Nombre + " " + s.Usuario.PrimerApellido + (s.Usuario.SegundoApellido != null ? " " + s.Usuario.SegundoApellido : ""),
                s.Usuario.Carrera,
                s.Usuario.Competencias.OrderBy(c => c.Competencia.Nombre)
                    .Select(c => new CompetenciaUsuarioDto(c.CompetenciaId, c.Competencia.Nombre, c.Nivel)).ToList()),
            s.Mensaje,
            new CompetenciaDto(s.CompetenciaOfrecidaId, s.CompetenciaOfrecida.Nombre),
            new RolDto(s.RolId, s.Rol.Nombre),
            s.Disponibilidad,
            s.Estado,
            s.DecididaEn != null ? new DecisionInfoDto(s.ComentarioDecision, s.DecididaEn.Value) : null,
            s.CreadoEn,
            s.ActualizadoEn));
    }

    private async Task<SolicitudDto?> LeerAsync(int id)
    {
        return await AProyeccion(contexto.Solicitudes.Where(s => s.Id == id)).AsSplitQuery().FirstOrDefaultAsync();
    }
}
```

#### `servidor-net/Controllers/SolicitudesController.cs` · nuevo · 91 líneas

```csharp
// Controllers/SolicitudesController.cs · Antes: routes/solicitudes.routes.js + controllers/solicitudes.controller.js
// Todo el recurso requiere sesión. No usa el DbContext: recibe el servicio por el constructor.
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;

namespace InnovationHubApi.Controllers;

[ApiController]
[Route("api/requests")]
[Authorize]
public class SolicitudesController : ControllerBase
{
    private static readonly GuardarSolicitudDto Vacia = new GuardarSolicitudDto(null, null, null, null);

    private SolicitudServicio servicio;

    public SolicitudesController(SolicitudServicio servicio)
    {
        this.servicio = servicio;
    }

    // POST /api/initiatives/5/requests   (la ruta cuelga de la iniciativa, como en el contrato)
    [HttpPost("/api/initiatives/{id}/requests")]
    public async Task<ActionResult> Crear(string id, GuardarSolicitudDto? datos)
    {
        datos ??= Vacia;
        List<DetalleCampo> errores = servicio.Validar(datos);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));                       // 400
        if (!int.TryParse(id, out int iniciativaId)) return NotFound(Errores.NoEncontrado());          // 404
        Resultado<SolicitudDto> resultado = await servicio.CrearAsync(iniciativaId, datos, User.IdUsuario()!.Value);
        return this.Responder(resultado, $"/api/requests/{resultado.Valor?.Id}");                      // 201 · 404 · 409 · 400
    }

    // GET /api/requests/mine?status=&page=&size=&sort=
    [HttpGet("mine")]
    public async Task<ActionResult> Mias([FromQuery] ConsultaSolicitudesDto consulta)
    {
        (List<DetalleCampo> errores, SolicitudServicio.ConsultaLimpia limpia) = servicio.ValidarConsulta(consulta, false);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));
        return Ok(await servicio.MiasAsync(limpia, User.IdUsuario()!.Value));
    }

    // GET /api/requests/received?initiativeId=&status=&skill=&role=&from=&to=&page=&size=&sort=
    [HttpGet("received")]
    public async Task<ActionResult> Recibidas([FromQuery] ConsultaSolicitudesDto consulta)
    {
        (List<DetalleCampo> errores, SolicitudServicio.ConsultaLimpia limpia) = servicio.ValidarConsulta(consulta, true);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));
        return Ok(await servicio.RecibidasAsync(limpia, User.IdUsuario()!.Value));
    }

    // GET /api/requests/3   (el solicitante o el propietario de la iniciativa)
    [HttpGet("{id}")]
    public async Task<ActionResult> Obtener(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.ObtenerAsync(numero, User.IdUsuario()!.Value));           // 200 · 403 · 404
    }

    // PUT /api/requests/3   (el solicitante, mientras esté pendiente)
    [HttpPut("{id}")]
    public async Task<ActionResult> Modificar(string id, GuardarSolicitudDto? datos)
    {
        datos ??= Vacia;
        List<DetalleCampo> errores = servicio.Validar(datos);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.ModificarAsync(numero, datos, User.IdUsuario()!.Value));  // 200 · 403 · 404 · 409
    }

    // POST /api/requests/3/cancel   (el solicitante, mientras esté pendiente)
    [HttpPost("{id}/cancel")]
    public async Task<ActionResult> Cancelar(string id)
    {
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.CancelarAsync(numero, User.IdUsuario()!.Value));          // 200 · 403 · 404 · 409
    }

    // POST /api/requests/3/decision   (el propietario de la iniciativa)
    [HttpPost("{id}/decision")]
    public async Task<ActionResult> Decidir(string id, DecisionDto? datos)
    {
        datos ??= new DecisionDto(null, null);
        List<DetalleCampo> errores = servicio.ValidarDecision(datos);
        if (errores.Count > 0) return BadRequest(Errores.Validacion(errores));
        if (!int.TryParse(id, out int numero)) return NotFound(Errores.NoEncontrado());
        return this.Responder(await servicio.DecidirAsync(numero, datos, User.IdUsuario()!.Value));    // 200 · 403 · 404 · 409
    }
}
```

#### `servidor-net/Program.cs` · reemplaza la versión anterior · 198 líneas

```csharp
// Program.cs · Arranca el servidor. Antes: server.js + app.js + middleware/ del servidor Express.
using System.Text;
using System.Text.Encodings.Web;
using InnovationHubApi.Datos;
using InnovationHubApi.Dtos;
using InnovationHubApi.Servicios;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.ModelBinding;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;

WebApplicationBuilder builder = WebApplication.CreateBuilder(args);

// ── 1. Controladores y JSON ─────────────────────────────────────────────
// El JSON sale igual que en Express: camelCase (por defecto), tildes sin escapar y fechas …T15:00:00.000Z
builder.Services
    .AddControllers(opciones => opciones.AllowEmptyInputInBodyModelBinding = true)   // sin cuerpo = DTO null
    .AddJsonOptions(opciones =>
    {
        opciones.JsonSerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
        opciones.JsonSerializerOptions.Converters.Add(new FechaUtcConverter());
    })
    // Si ASP.NET Core no puede leer el cuerpo, responde con el formato del contrato (no con el suyo)
    .ConfigureApiBehaviorOptions(opciones =>
    {
        opciones.InvalidModelStateResponseFactory = contexto =>
        {
            List<DetalleCampo> detalles = new List<DetalleCampo>();
            foreach (KeyValuePair<string, ModelStateEntry> entrada in contexto.ModelState)
            {
                foreach (ModelError error in entrada.Value.Errors)
                {
                    // Un texto que no es JSON: lo mismo que el entity.parse.failed de Express
                    if (!error.ErrorMessage.StartsWith("The JSON value could not be converted"))
                    {
                        return new BadRequestObjectResult(
                            Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."));
                    }
                }
                // Un campo con un tipo que no corresponde, por ejemplo "estimatedMembers": "cuatro"
                string campo = entrada.Key.StartsWith("$.") ? entrada.Key.Substring(2) : entrada.Key;
                detalles.Add(new DetalleCampo(campo, "El valor no tiene el formato correcto."));
            }
            return new BadRequestObjectResult(Errores.Validacion(detalles));
        };
    });
// Las respuestas que se escriben fuera de los controladores (401, 404, 500) usan el mismo formato
builder.Services.ConfigureHttpJsonOptions(opciones =>
{
    opciones.SerializerOptions.Encoder = JavaScriptEncoder.UnsafeRelaxedJsonEscaping;
    opciones.SerializerOptions.Converters.Add(new FechaUtcConverter());
});

// ── 2. Base de datos: la cadena sale de User Secrets (nunca del repositorio) ──
string cadena = builder.Configuration.GetConnectionString("InnovationHub")
    ?? throw new InvalidOperationException("Falta ConnectionStrings:InnovationHub en User Secrets.");
builder.Services.AddDbContext<InnovationHubContext>(opciones => opciones.UseSqlServer(cadena));

// ── 3. Servicios: ASP.NET Core los crea y los entrega por el constructor ──
builder.Services.AddScoped<CatalogoServicio>();
builder.Services.AddScoped<UsuarioServicio>();
builder.Services.AddScoped<AuthServicio>();
builder.Services.AddScoped<IniciativaServicio>();
builder.Services.AddScoped<SolicitudServicio>();

// ── 4. CORS explícito: solo el cliente React (antes: cors({ origin: CLIENT_ORIGIN })) ──
string origenCliente = builder.Configuration["OrigenCliente"] ?? "http://localhost:5173";
builder.Services.AddCors(opciones =>
{
    opciones.AddPolicy("Cliente", politica => politica
        .WithOrigins(origenCliente)
        .AllowAnyHeader()
        .AllowAnyMethod()
        .WithExposedHeaders("Location"));
});

// ── 5. El token (antes: middleware/autenticacion.js) ─────────────────────
string claveJwt = builder.Configuration["Jwt:Clave"]
    ?? throw new InvalidOperationException("Falta Jwt:Clave en User Secrets.");
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(opciones =>
    {
        opciones.MapInboundClaims = false;            // conservar los nombres "sub", "jti" y "exp"
        opciones.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(claveJwt)),
            ValidAlgorithms = new[] { SecurityAlgorithms.HmacSha256 },
            ValidateLifetime = true,                  // rechazar tokens vencidos
            ClockSkew = TimeSpan.Zero,
            ValidateIssuer = false,
            ValidateAudience = false
        };
        opciones.Events = new JwtBearerEvents
        {
            // Firma y fecha bien: falta revisar que no se haya cerrado y que la cuenta siga activa
            OnTokenValidated = async contexto =>
            {
                AuthServicio auth = contexto.HttpContext.RequestServices.GetRequiredService<AuthServicio>();
                string? problema = await auth.RevisarTokenAsync(contexto.Principal!.IdToken(), contexto.Principal!.IdUsuario());
                if (problema != null)
                {
                    contexto.Fail(problema);
                }
            },
            // [Authorize] sin token: 401 con el formato del contrato (por defecto sale vacío)
            OnChallenge = async contexto =>
            {
                contexto.HandleResponse();
                contexto.Response.StatusCode = 401;
                await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado());
            }
        };
    });
builder.Services.AddAuthorization();

WebApplication app = builder.Build();

// ── 6. Cualquier error inesperado: 500 sin trazas ni errores de la base ──
app.UseExceptionHandler(manejador => manejador.Run(async contexto =>
{
    contexto.Response.StatusCode = 500;
    await contexto.Response.WriteAsJsonAsync(Errores.Interno());
}));

// Las respuestas de error que ASP.NET Core deja sin cuerpo (por ejemplo, un verbo que la ruta no tiene)
app.UseStatusCodePages(async contexto =>
{
    HttpResponse respuesta = contexto.HttpContext.Response;
    HttpRequest peticion = contexto.HttpContext.Request;
    RespuestaError cuerpo = respuesta.StatusCode switch
    {
        401 => Errores.NoAutenticado(),
        403 => Errores.Prohibido(),
        404 or 405 => Errores.NoEncontrado($"La ruta {peticion.Method} {peticion.Path}{peticion.QueryString} no existe."),
        415 => Errores.Validacion(new List<DetalleCampo>(), "El cuerpo de la petición no es JSON válido."),
        _ => Errores.Interno()
    };
    if (respuesta.StatusCode == 405) respuesta.StatusCode = 404;    // como Express: la ruta no existe
    if (respuesta.StatusCode == 415) respuesta.StatusCode = 400;
    await respuesta.WriteAsJsonAsync(cuerpo);
});

app.UseCors("Cliente");
app.UseAuthentication();

// Como identificar de Express: si llega un encabezado Authorization y el token no sirve, 401,
// también en las rutas públicas u opcionales (GET /initiatives). Sin encabezado se sigue como visitante.
app.Use(async (contexto, siguiente) =>
{
    string? encabezado = contexto.Request.Headers.Authorization;
    if (!string.IsNullOrEmpty(encabezado))
    {
        string[] partes = encabezado.Split(' ');
        string? mensaje = null;
        if (partes.Length != 2 || partes[0] != "Bearer" || partes[1] == "")
        {
            mensaje = "El encabezado debe tener la forma \"Authorization: Bearer <token>\".";
        }
        else
        {
            AuthenticateResult resultado = await contexto.AuthenticateAsync(JwtBearerDefaults.AuthenticationScheme);
            if (!resultado.Succeeded)
            {
                mensaje = resultado.Failure switch
                {
                    SecurityTokenExpiredException => "La sesión venció. Iniciá sesión de nuevo.",
                    { Message: "REVOCADO" } => "La sesión fue cerrada. Iniciá sesión de nuevo.",
                    { Message: "INACTIVO" } => "La cuenta no existe o está inactiva.",
                    _ => "El token no es válido."
                };
            }
        }
        if (mensaje != null)
        {
            contexto.Response.StatusCode = 401;
            await contexto.Response.WriteAsJsonAsync(Errores.NoAutenticado(mensaje));
            return;
        }
    }
    await siguiente();
});

app.UseAuthorization();
app.MapControllers();

// ── 7. Una ruta que no existe: 404 con el formato del contrato (antes: noEncontrado.js) ──
app.MapFallback(async contexto =>
{
    contexto.Response.StatusCode = 404;
    await contexto.Response.WriteAsJsonAsync(
        Errores.NoEncontrado($"La ruta {contexto.Request.Method} {contexto.Request.Path}{contexto.Request.QueryString} no existe."));
});

app.Run();
```

#### `servidor-net/solicitudes.http` · nuevo · 137 líneas

```http
# solicitudes.http · El CRUD de solicitudes de participación (categoría B) · extensión REST Client
# Con la base recién creada (00, 01 y 02). Envíe en orden.

@api = http://localhost:5080/api

### 0a. Token de Rafael (solicitante)
# @name raf
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "rafael.montero@ucenfotec.ac.cr", "password": "Prueba123!" }

### 0b. Token de Leonardo (dueño de la 1, recibe la solicitud 3 de Rafael)
# @name leo
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "leonardo.brenes@ucenfotec.ac.cr", "password": "Prueba123!" }

### 0c. Token de Donatello (dueño de la 6)
# @name don
POST {{api}}/auth/login
Content-Type: application/json

{ "email": "donatello.quiros@ucenfotec.ac.cr", "password": "Prueba123!" }

###
@raf = {{raf.response.body.token}}
@leo = {{leo.response.body.token}}
@don = {{don.response.body.token}}

### 1. Mis solicitudes (Rafael)  →  200 página con 3 solicitudes
GET {{api}}/requests/mine
Authorization: Bearer {{raf}}

### 2. Recibidas (Leonardo), solo pendientes  →  200 con la solicitud 3
GET {{api}}/requests/received?status=pending
Authorization: Bearer {{leo}}

### 3. Solicitar en la propia (Donatello en la 6)  →  409 SELF_REQUEST (RN-10)
POST {{api}}/initiatives/6/requests
Authorization: Bearer {{don}}
Content-Type: application/json

{ "message": "Quiero coordinar los sprints del equipo.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "3 h/semana" }

### 4. Segunda pendiente (Rafael en la 1)  →  409 DUPLICATE_PENDING (RN-11)
POST {{api}}/initiatives/1/requests
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Quiero coordinar los sprints del equipo.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "3 h/semana" }

### 5. Datos inválidos  →  400 con un mensaje por campo
POST {{api}}/initiatives/6/requests
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Hola", "availability": "mucho" }

### 6. Crear (Rafael en la 6)  →  201 + Location, status pending
# @name nueva
POST {{api}}/initiatives/6/requests
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Quiero coordinar los sprints del equipo.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "3 h/semana" }

###
@nueva = {{nueva.response.body.id}}

### 7. Consultar una ajena (Donatello, la 3 es de la iniciativa 1)  →  403
GET {{api}}/requests/3
Authorization: Bearer {{don}}

### 8. Modificar la nueva  →  200
PUT {{api}}/requests/{{nueva}}
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Puedo coordinar el uso del laboratorio entre cursos.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "4 h/semana" }

### 9. Modificar una rechazada (la 5)  →  409 NOT_PENDING (RN-12)
PUT {{api}}/requests/5
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Quiero coordinar los sprints del equipo.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "3 h/semana" }

### 10. Cancelar la nueva  →  200 cancelled (RN-13)
POST {{api}}/requests/{{nueva}}/cancel
Authorization: Bearer {{raf}}

### 11. Cancelarla otra vez  →  409 NOT_PENDING (RN-13)
POST {{api}}/requests/{{nueva}}/cancel
Authorization: Bearer {{raf}}

### 12. Decidir sin ser el dueño  →  403
POST {{api}}/requests/3/decision
Authorization: Bearer {{don}}
Content-Type: application/json

{ "decision": "accepted" }

### 13. Decisión inválida  →  400
POST {{api}}/requests/3/decision
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "decision": "quizas" }

### 14. Aceptar a Rafael en la 1  →  200 accepted; entra al equipo y la 1 queda en forming (RN-14)
POST {{api}}/requests/3/decision
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "decision": "accepted", "comment": "Bienvenido al equipo." }

### 15. Rafael ya está en el equipo: solicitar otra vez  →  409 ALREADY_MEMBER (RN-15)
POST {{api}}/initiatives/1/requests
Authorization: Bearer {{raf}}
Content-Type: application/json

{ "message": "Quiero coordinar los sprints del equipo.", "offeredSkillId": "comp-gestion-agil",
  "roleId": "rol-coordinacion", "availability": "3 h/semana" }

### 16. Decidir otra vez  →  409 NOT_PENDING
POST {{api}}/requests/3/decision
Authorization: Bearer {{leo}}
Content-Type: application/json

{ "decision": "rejected" }
```


**Comprobar:**
1. Recarga la base y ejecuta `dotnet run`.
2. En `solicitudes.http`, envía las 16 peticiones en orden.
3. **Desde React:** como Rafael, solicita en la 6, edita y cancela. Como Leonardo, en «Solicitudes → Recibidas», acepta a Rafael en la 1 y comprueba que aparece en el equipo.

```powershell
# En la terminal de la raíz del repo
git add servidor-net
git commit -m "Agregar el CRUD de solicitudes con la decisión en una transacción" --trailer "Seccion: Solicitudes" --trailer "Cambio: Crear con las reglas en orden, mine, received, modificar, cancelar y aceptar o rechazar (RN-10 a RN-15)"
```

---

## Commit 12 · Cómo levantar `servidor-net` en Windows y en Mac

**Referencia:** el `LEEME.md` de la Veterinaria. La consigna, en la sección 10, pide explicar cómo crear la base, configurar User Secrets y ejecutar.

#### `servidor-net/README.md` · nuevo · 106 líneas

````markdown
# servidor-net · Innovation Hub en ASP.NET Core + Entity Framework Core + SQL Server

El mismo contrato del Avance 2 (`docs/api-contract.md`), ahora en C#. El cliente React no cambia: solo su `VITE_API_URL`.
Funciona igual en **Windows** (SQL Server instalado de forma nativa) y en **Mac** (SQL Server en Docker). El código es el mismo; solo cambian la forma de levantar SQL Server y la cadena de conexión.

## Requisitos

| | Windows | Mac |
|---|---|---|
| .NET | SDK 10 (`dotnet --version` → 10.x) | SDK 10 |
| SQL Server | **SQL Server 2022 Express o Developer** instalado, o **LocalDB** (viene con Visual Studio) | **Docker Desktop** con la imagen `mcr.microsoft.com/mssql/server:2022-latest` |
| Herramienta para los scripts | VS Code con la extensión *SQL Server (mssql)*, como en los laboratorios, SSMS o `sqlcmd` | VS Code con la extensión *SQL Server (mssql)*, como en los laboratorios, o `sqlcmd` dentro del contenedor |
| Pruebas | Extensión **REST Client** de VS Code (archivos `.http`) | La misma |

## 1. Levantar SQL Server

**Windows (nativo).** Si instalaste SQL Server Express, ya está corriendo como servicio: en *Servicios* debe aparecer **SQL Server (SQLEXPRESS)** en ejecución. El servidor se llama `localhost\SQLEXPRESS` y con LocalDB, `(localdb)\MSSQLLocalDB`.

**Mac (Docker).** Si ya tienes el contenedor `sqlserver` de los laboratorios, basta con `docker start sqlserver`: no crees otro, porque el puerto 1433 ya está ocupado. Si no lo tienes, créalo una sola vez. En una Mac con chip Apple, activa antes en Docker Desktop *Settings → General → Use Rosetta for x86_64/amd64 emulation*:

```bash
docker run -d --name sqlserver --platform linux/amd64 -e ACCEPT_EULA=Y -e 'MSSQL_SA_PASSWORD=<una contraseña fuerte>' -p 1433:1433 mcr.microsoft.com/mssql/server:2022-latest
```

Las veces siguientes basta con `docker start sqlserver`. La contraseña debe tener al menos 8 caracteres, con mayúsculas, minúsculas y números o símbolos.

## 2. Crear la base desde cero

Ejecuta los tres scripts de `sql/` **en orden**:

| Script | Qué hace |
|---|---|
| `00-borrar.sql` | Borra la base `InnovationHub` si existe |
| `01-crear.sql` | Crea la base y sus 14 tablas, por niveles, con PK, FK, CHECK, UNIQUE e índice filtrado |
| `02-datos.sql` | Carga los datos de prueba. Contraseña de todos: `Prueba123!` |

**Windows**, desde la carpeta `servidor-net`, con tu usuario de Windows:

```powershell
foreach ($f in '00-borrar', '01-crear', '02-datos') { sqlcmd -S localhost\SQLEXPRESS -E -f 65001 -i "sql\$f.sql" }
```

**Mac**, copiando los scripts al contenedor:

```bash
for f in 00-borrar 01-crear 02-datos; do docker cp sql/$f.sql sqlserver:/tmp/; docker exec sqlserver /opt/mssql-tools18/bin/sqlcmd -C -S localhost -U sa -P '<tu contraseña>' -f 65001 -i /tmp/$f.sql; done
```

En VS Code (extensión *SQL Server (mssql)*) o SSMS, abre cada archivo y ejecútalo, en el mismo orden. El último `SELECT` de `02-datos.sql` debe mostrar **4 · 8 · 8 · 8 · 9 · 7 · 8 · 18 · 17 · 5 · 5 · 1 · 3** filas.

> `-f 65001` hace que `sqlcmd` lea el archivo en UTF-8, para que las tildes se guarden bien.

## 3. Los secretos van en User Secrets

La cadena de conexión y la clave del token **no están en ningún archivo del repositorio**. Desde la carpeta `servidor-net`:

**Windows** (SQL Server Express con tu usuario de Windows):

```powershell
dotnet user-secrets set "ConnectionStrings:InnovationHub" "Server=localhost\SQLEXPRESS;Database=InnovationHub;Trusted_Connection=True;TrustServerCertificate=True"
```

**Mac** (Docker, usuario `sa`):

```bash
dotnet user-secrets set 'ConnectionStrings:InnovationHub' 'Server=localhost,1433;Database=InnovationHub;User Id=sa;Password=<tu contraseña>;TrustServerCertificate=True'
```

**La clave del token**, en los dos sistemas: una clave de al menos 32 caracteres. Por ejemplo, una que genere `openssl rand -hex 32` o cualquier frase larga:

```bash
dotnet user-secrets set "Jwt:Clave" "<una clave de al menos 32 caracteres>"
```

`dotnet user-secrets list` muestra lo guardado. Los secretos viven fuera del proyecto:
- **Windows:** `%APPDATA%\Microsoft\UserSecrets\innovation-hub-api\`
- **Mac:** `~/.microsoft/usersecrets/innovation-hub-api/`

## 4. Ejecutar

```bash
dotnet run
```

Debe decir `Now listening on: http://localhost:5080`. Para probar sin el cliente, abre `catalogos.http`, `auth.http`, `iniciativas.http` o `solicitudes.http` en VS Code y pulsa *Send Request* en cada petición, en orden. Antes de repetir las pruebas, vuelve a ejecutar `00`, `01` y `02` para partir de los datos de prueba.

## 5. El cliente React contra este servidor

En `cliente/.env`, cambia solo la dirección del API:

```
VITE_API_URL=http://localhost:5080/api
```

Si `npm run dev` ya estaba corriendo, deténlo y vuelve a ejecutarlo, porque Vite lee el `.env` solo al arrancar. Abre `http://localhost:5173` e inicia sesión con `rafael.montero@ucenfotec.ac.cr` / `Prueba123!`.

## Problemas comunes

| Síntoma | Causa y solución |
|---|---|
| `Falta ConnectionStrings:InnovationHub en User Secrets` | No se guardó la cadena, o se ejecutó fuera de *Development*. Revisa `dotnet user-secrets list` y usa `dotnet run` (el perfil ya pone *Development*) |
| `A network-related or instance-specific error` | SQL Server no está corriendo o el nombre del servidor está mal. En Windows, revisa el servicio y `localhost\SQLEXPRESS`. En Mac, `docker start sqlserver` |
| `CREATE INDEX failed … QUOTED_IDENTIFIER` | El script ya trae `SET QUOTED_IDENTIFIER ON`. Si copiaste solo una parte, ejecuta el archivo completo |
| Las tildes aparecen como `Ã©` en la base | Falta `-f 65001` en `sqlcmd`. Ejecuta `00` y luego `01` y `02` otra vez |
| El navegador dice *blocked by CORS policy* | El cliente no corre en `http://localhost:5173`. Cambia `OrigenCliente` en `appsettings.json` |
| Todo responde 401 después de recargar la base | El token del navegador es de antes y ese usuario ya no coincide. Cierra sesión o borra el `sessionStorage` y vuelve a entrar |
````


```powershell
# En la terminal de la raíz del repo
git add servidor-net/README.md
git commit -m "Documentar cómo levantar servidor-net en Windows y en Mac" --trailer "Seccion: Documentación" --trailer "Cambio: SQL Server nativo o en Docker, scripts, User Secrets y el .env del cliente"
```

---

## Commit 13 · Los documentos de la entrega

**Referencia:** la consigna, secciones 7 (documento de respuestas), 9 (estructura) y 10 (README).

Estos tres archivos ya están listos en la carpeta `entrega-3/`. No se repiten aquí porque son documentación, no código:

| Copia | a | Qué es |
|---|---|---|
| `entrega-3/docs/respuestas.md` | `docs/respuestas.md` | Las 5 preguntas, con 28 extractos copiados de **este** código. **Reescribe las explicaciones con tus palabras**, como pide la consigna (sección 11) |
| `entrega-3/docs/modelo-datos.md` | `docs/modelo-datos.md` | El de la Tarea 3, más la sección «Implementación en la entrega final» |
| `entrega-3/README.md` | `README.md` | El README con «Entrega final: el servidor .NET»: los dos CRUD, el nivel de autorización completo, lo que no se migró y que el cliente no cambia |

- **El README no lo copies a ciegas** si el tuyo cambió después de `entrega-2`, por ejemplo si tiene filas nuevas en la tabla de commits. En ese caso, copia solo las secciones nuevas: «Entrega final: el servidor .NET», la estructura con `servidor-js` y `servidor-net`, y los enlaces de «Documentación».
- Si generas la tabla de commits con tu script, vuelve a ejecutarlo después de este commit, para que aparezcan los de la entrega final.
- Los números de línea de `respuestas.md` corresponden al código de esta guía. Si cambias algún archivo, revisa que cada extracto siga coincidiendo.

```powershell
# En la terminal de la raíz del repo
git add docs/respuestas.md docs/modelo-datos.md README.md
git commit -m "Agregar el documento de respuestas y documentar la entrega final" --trailer "Seccion: Documentación" --trailer "Cambio: Las 5 preguntas con extractos del código; README con la base, User Secrets, los dos CRUD y el nivel de autorización"
```

---

## Cierre · Prueba final, etiqueta `entrega-3` y Moodle

**1. La revisión del contrato (día 5), con las pruebas `.http`.** Recarga la base y, con `dotnet run`, envía en orden `catalogos.http`, `auth.http`, `iniciativas.http` y `solicitudes.http`. Recarga la base antes de cada archivo que crea datos. Cada respuesta tiene que tener el código y el `error.code` que dice su comentario.

La colección de `pruebas/` (Postman o Newman) **no sirve tal cual contra .NET**: usa los ids de MongoDB (`665f…`) y aquí son 1, 2, 3… Además, incluye Perfil y Proyectos, que no se migraron.

**2. La prueba que se hace en clase:** el cliente con la etiqueta `entrega-2` contra el servidor de esta entrega.
1. Recarga la base y, en la terminal del servidor, ejecuta `dotnet run`.
2. En la terminal de la raíz, saca una copia aparte del cliente **en la etiqueta**. `--detach` y `tags/` evitan que Git tome una rama que se llame igual:

   ```powershell
   git worktree add --detach ..\cliente-entrega-2 tags/entrega-2
   cd ..\cliente-entrega-2\cliente
   Copy-Item .env.example .env
   ```

   En Mac: `git worktree add --detach ../cliente-entrega-2 tags/entrega-2`, `cd ../cliente-entrega-2/cliente` y `cp .env.example .env`.
3. En ese `.env` cambia **solo** `VITE_API_URL=http://localhost:5080/api`. Deja las demás variables como están, por ejemplo la de GitHub.
4. Ejecuta `npm install` y después `npm run dev`.
5. Recorre el guion de `Infografia-reglas-de-negocio.html`. Evita Perfil, Personas y Proyectos, que no se migraron. Si registras un usuario, cancela la pantalla «Editar perfil» que se abre después.

Así compruebas que el cliente del Avance 2 funciona **sin cambiar su código**. Para borrar la copia, vuelve a la raíz del repo y ejecuta `git worktree remove ..\cliente-entrega-2`.

**3. Revisar que no se suba nada que no debe:**

```powershell
git status
```

No deben aparecer `bin/`, `obj/`, `.env`, `node_modules/` ni secretos.

**4. Unir, etiquetar y subir:**

```powershell
git switch main
git merge avance-3
git push origin main
git tag -a entrega-3 -m "Entrega final: inicio de sesión y CRUD de iniciativas y solicitudes en ASP.NET Core + EF Core"
git push origin entrega-3
git ls-remote --tags origin
```

La última línea debe listar `refs/tags/entrega-3`. Si en algún momento creaste también una **rama** llamada `entrega-3`, bórrala antes de etiquetar (`git branch -d entrega-3` y `git push origin --delete entrega-3`), o sube la etiqueta con su nombre completo: `git push origin refs/tags/entrega-3`.

**5. Moodle:** sube un `.txt` con una sola línea, el enlace al repositorio en GitHub, **antes del miércoles 9 de diciembre a las 11:55 p. m.**

### Cómo se cubre cada criterio de la rúbrica

| Criterio | Dónde se cumple |
|---|---|
| 1 · Contrato | Rutas, verbos, JSON y códigos iguales a los de Express. El cliente solo cambia `VITE_API_URL` (commits 6 a 11) |
| 2 · Funcionalidad | Inicio de sesión (commit 8), CRUD A (commit 10) y CRUD B (commit 11), desde React |
| 3 · Capas | `Controllers`, `Modelos`, `Datos`, `Dtos` y `Servicios`. Los controladores reciben el servicio por el constructor y solo traducen (commits 6 y 9). Un controlador por recurso: `Auth`, `Iniciativas` y `Solicitudes`. `CatalogosController` agrupa los tres catálogos de solo lectura, igual que `catalogos.routes.js` de Express |
| 4 · Base | `00`, `01` y `02` la reconstruyen desde cero, con PK, FK, CHECK, UNIQUE y las tablas intermedias (commit 3) |
| 5 · EF | Una entidad y un `DbSet` por tabla, salvo la intermedia pura `IniciativaCompetencias`, que EF maneja con `UsingEntity` como los géneros favoritos del Maratón. Todo asíncrono, `Select` a DTO, `Skip`/`Take` antes de `ToListAsync()`, y modificar es traer, cambiar y guardar (commits 4, 5, 10 y 11) |
| 6 · DTOs y records | Ninguna ruta devuelve entidades ni hashes. Los DTO de entrada y salida son records (commits 6 a 11) |
| 7 · Reglas y autorización | RN-01 a RN-20 en el servidor, con el código del contrato. Nivel completo: 401, 403 y 404 (commits 8 a 11) |
| 8 · Autenticación y secretos | Hash con `PasswordHasher`, JWT con revocación, cadena y clave en User Secrets (commits 2, 6 y 8) |
| 9 a 13 · Documento | `docs/respuestas.md` (commit 13) |
