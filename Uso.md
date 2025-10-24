# Uso — Ejemplos rápidos

Rutas y comandos principales (ejemplos)
- Iniciar la API:
  ```bash
  dotnet run --project src/FacturadorARCA.Api
  ```

EndPoints (ejemplos)
- POST /api/facturas
  - Crear factura
  - Body (JSON):
    ```json
    {
      "clienteId": 1,
      "items": [
        { "productoId": 10, "cantidad": 2, "precioUnitario": 150.00 }
      ],
      "metodoPago": "Efectivo"
    }
    ```
- GET /api/facturas/{id}
  - Obtener datos de factura
- GET /api/facturas/{id}/pdf
  - Descargar PDF
- GET /api/facturas/{id}/xml
  - Descargar XML

Ejemplo con curl
```bash
curl -X POST http://localhost:5000/api/facturas \
  -H "Content-Type: application/json" \
  -d '{"clienteId":1,"items":[{"productoId":10,"cantidad":2,"precioUnitario":150.00}],"metodoPago":"Efectivo"}'
```

Exportación
- PDF: endpoint /api/facturas/{id}/pdf
- XML: endpoint /api/facturas/{id}/xml

Notas
- Ajusta URLs y puertos según la configuración en launchSettings.json.