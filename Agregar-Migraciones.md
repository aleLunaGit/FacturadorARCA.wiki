# Desarrollo local

Guía para desarrolladores

Estructura típica del proyecto
- src/FacturadorARCA.Api — proyecto API
- src/FacturadorARCA.Core — lógica de negocio
- src/FacturadorARCA.Data — EF Core y migraciones
- tests/ — pruebas unitarias/integración

Preparar la BD (ejemplo)
1. Crear la base de datos (según tu motor).
2. Configurar la cadena de conexión en appsettings.Development.json.
3. Aplicar migraciones:
```bash
dotnet ef database update --project src/FacturadorARCA.Data --startup-project src/FacturadorARCA.Api
```

Agregar migración nueva
```bash
dotnet ef migrations add NombreDeLaMigracion --project src/FacturadorARCA.Data --startup-project src/FacturadorARCA.Api
```

Seeds de datos
- Implementa un método Seed en el proyecto de datos o en el arranque para crear usuarios, productos y datos de prueba.
- Ejecuta el seed automáticamente en el arranque en Development (opcional).

Formato de código
- dotnet format
- Sigue las reglas de estilo de C#: nombrado PascalCase para clases, camelCase para parámetros, etc.

Testing local
- Ejecutar tests:
```bash
dotnet test
```