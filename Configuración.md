# Configuración

Archivos principales
- appsettings.json
- appsettings.Development.json
- Variables de entorno (para producción)

Ejemplo de appsettings.json
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=FacturadorARCA;Trusted_Connection=True;"
  },
  "Smtp": {
    "Host": "smtp.example.com",
    "Port": 587,
    "User": "user@example.com",
    "Password": "tu-contraseña"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

Cadenas de conexión recomendadas
- SQL Server:
  - Server=localhost;Database=FacturadorARCA;User Id=sa;Password=TuPassword;
- PostgreSQL:
  - Host=localhost;Database=facturador;Username=postgres;Password=TuPassword;
- SQLite (para desarrollo):
  - Data Source=facturador.db;

Variables de entorno seguras (recomendado para producción)
- ConnectionStrings__DefaultConnection
- Smtp__Password
- ASPNETCORE_ENVIRONMENT=Production

Consejos
- No guardes contraseñas reales en el repositorio.
- Usa secretos de GitHub Actions o Azure Key Vault para despliegues.