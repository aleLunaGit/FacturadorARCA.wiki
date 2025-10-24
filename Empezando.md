# Empezando / Instalación

Requisitos
- .NET SDK 7.0 (o la versión que uses) — descarga desde https://dotnet.microsoft.com
- Git
- Base de datos: SQL Server, PostgreSQL o SQLite (elige la que prefieras)
- (Opcional) Node.js si hay frontend asociado

Clonar el repositorio
```bash
git clone https://github.com/aleLunaGit/FacturadorARCA.git
cd FacturadorARCA
```

Restaurar dependencias y compilar
```bash
dotnet restore
dotnet build
```

Configurar variables de entorno (ejemplo)
- ASPNETCORE_ENVIRONMENT=Development
- ConnectionStrings__DefaultConnection="Server=.;Database=FacturadorARCA;Trusted_Connection=True;"

Ejecutar la aplicación (modo desarrollo)
```bash
dotnet run --project src/FacturadorARCA.Api
```

Aplicar migraciones (Entity Framework Core)
```bash
# Desde la carpeta raíz o donde esté el proyecto de datos
dotnet ef database update --project src/FacturadorARCA.Data --startup-project src/FacturadorARCA.Api
```

Nota rápida
- Si no usas SQL Server, actualiza la cadena de conexión en appsettings.json y el proveedor de EF Core.