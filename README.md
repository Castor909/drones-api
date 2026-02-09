# API REST de Detección de Drones con CodeIgniter 4

API REST que funciona como orquestador central para un sistema de detección de drones Wi-Fi. Basado en el artículo [Detección de Drones Wi-Fi](https://medium.com/@noko_kelevra/detecci%C3%B3n-de-drones-wi-fi-64b9cbdef2a6).

## Descripción

Esta API tiene dos responsabilidades principales:
1. **Recibir datos de sensores**: Los scripts Python de detección envían información sobre direcciones MAC detectadas.
2. **Servir datos al frontend**: Proporciona endpoints para un futuro panel de control/dashboard.

## Requisitos del Sistema

- PHP 8.1 o superior
- Composer
- Extensiones PHP: `intl`, `mbstring`, `sqlite3`

## Instalación

### 1. Clonar el repositorio
```bash
git clone <url-del-repositorio>
cd api-drones
```

### 2. Instalar dependencias
```bash
composer install
```

### 3. Configurar el entorno
```bash
cp env .env
```

Editar el archivo `.env` con la siguiente configuración (ajustar la ruta absoluta):
```ini
CI_ENVIRONMENT = development

app.baseURL = 'http://localhost:8080/'

database.default.hostname = 
database.default.database = /ruta/completa/al/proyecto/writable/database.sqlite
database.default.DBDriver = SQLite3
database.default.DBPrefix =
```

> **Nota**: SQLite requiere la ruta absoluta al archivo de base de datos.

### 4. Crear archivo de base de datos
```bash
touch writable/database.sqlite
```

### 5. Ejecutar migraciones
```bash
php spark migrate --all
```

### 6. Ejecutar seeders (poblar base de datos con fabricantes)
```bash
php spark db:seed ManufacturerSeeder
```

### 7. Iniciar el servidor de desarrollo
```bash
php spark serve
```

El servidor estará disponible en: `http://localhost:8080`

## Estructura de la Base de Datos

### Tabla `manufacturers`
| Columna | Tipo | Descripción |
|---------|------|-------------|
| id | INTEGER (PK) | Identificador único |
| oui | VARCHAR(8) | OUI del fabricante (ej: '60:60:1F') |
| name | VARCHAR(255) | Nombre del fabricante |
| created_at | DATETIME | Fecha de creación |
| updated_at | DATETIME | Fecha de actualización |

### Tabla `detections`
| Columna | Tipo | Descripción |
|---------|------|-------------|
| id | INTEGER (PK) | Identificador único |
| mac_address | VARCHAR(17) | Dirección MAC completa |
| manufacturer_id | INTEGER (FK) | Referencia a manufacturers (nullable) |
| rssi | INTEGER | Intensidad de la señal |
| sensor_location | VARCHAR(255) | Ubicación del sensor |
| detected_at | DATETIME | Fecha/hora de detección |
| created_at | DATETIME | Fecha de creación del registro |

## Endpoints de la API

Base URL: `http://localhost:8080/api/v1`

### POST /detections
Registra una nueva detección de una dirección MAC.

**Request Body:**
```json
{
    "mac": "60:60:1F:AA:BB:CC",
    "rssi": -50,
    "sensor_location": "Edificio A - Planta 3",
    "timestamp": "2024-01-15T10:30:00Z"
}
```

**Response (201 Created):**
```json
{
    "status": 201,
    "message": "Detección registrada correctamente.",
    "data": {
        "id": 1,
        "mac_address": "60:60:1F:AA:BB:CC",
        "manufacturer_id": 1,
        "rssi": -50,
        "sensor_location": "Edificio A - Planta 3",
        "detected_at": "2024-01-15 10:30:00",
        "created_at": "2024-01-15 10:30:05",
        "manufacturer_name": "DJI Technology Co., Ltd."
    }
}
```

### GET /detections
Lista paginada de detecciones.

**Query Parameters:**
| Parámetro | Tipo | Opcional | Default | Descripción |
|-----------|------|----------|---------|-------------|
| page | int | Sí | 1 | Página actual |
| limit | int | Sí | 20 | Resultados por página (máx 100) |
| manufacturer_id | int | Sí | - | Filtrar por fabricante |
| location | string | Sí | - | Filtrar por ubicación del sensor |

**Response (200 OK):**
```json
{
    "status": 200,
    "data": [...],
    "pagination": {
        "current_page": 1,
        "per_page": 20,
        "total": 100,
        "total_pages": 5
    }
}
```

### GET /detections/latest
Obtiene las 5 detecciones más recientes.

**Response (200 OK):**
```json
{
    "status": 200,
    "data": [...]
}
```

### GET /manufacturers
Lista de todos los fabricantes de drones conocidos.

**Response (200 OK):**
```json
{
    "status": 200,
    "data": [
        {
            "id": 1,
            "oui": "60:60:1F",
            "name": "DJI Technology Co., Ltd.",
            "created_at": "2024-01-15 10:00:00",
            "updated_at": "2024-01-15 10:00:00"
        }
    ]
}
```

### GET /stats
Estadísticas para el dashboard.

**Response (200 OK):**
```json
{
    "status": 200,
    "data": {
        "total_detections": 1138,
        "known_drones_count": 820,
        "unknown_devices_count": 318,
        "top_manufacturer": "DJI Technology Co., Ltd."
    }
}
```

## Fabricantes Precargados (Seeder)

El seeder incluye OUIs de los siguientes fabricantes:
- DJI Technology Co., Ltd. (varios OUIs)
- Parrot SA / Parrot Drones SAS
- Yuneec International
- Espressif Inc. (común en drones DIY)
- Raspberry Pi Foundation (drones DIY)

## Ejemplos de Uso (cURL)

### 1. Obtener lista de fabricantes
```bash
curl -X GET http://localhost:8080/api/v1/manufacturers
```

### 2. Obtener estadísticas
```bash
curl -X GET http://localhost:8080/api/v1/stats
```

### 3. Crear una nueva detección
```bash
curl -X POST http://localhost:8080/api/v1/detections \
  -H "Content-Type: application/json" \
  -d '{
    "mac": "60:60:1F:AA:BB:CC",
    "rssi": -50,
    "sensor_location": "Aula 301",
    "timestamp": "2026-02-09T16:50:00Z"
  }'
```

### 4. Obtener todas las detecciones
```bash
curl -X GET http://localhost:8080/api/v1/detections
```

### 5. Obtener últimas 5 detecciones
```bash
curl -X GET http://localhost:8080/api/v1/detections/latest
```

### 6. Obtener detecciones paginadas (con filtros)
```bash
# Página 1, 20 elementos por página
curl -X GET "http://localhost:8080/api/v1/detections?page=1&limit=20"

# Filtrar por fabricante ID
curl -X GET "http://localhost:8080/api/v1/detections?manufacturer_id=1"

# Filtrar por ubicación
curl -X GET "http://localhost:8080/api/v1/detections?location=Aula"
```

## Colección Postman

Importa el archivo `Drone_Detection_API.postman_collection.json` en Postman para probar todos los endpoints.

## Guía de Integración para Frontend

El frontend debe hacer peticiones a los siguientes endpoints:

### Para el Dashboard (Visualización)
- **GET /api/v1/stats** - Obtener estadísticas generales
- **GET /api/v1/detections/latest** - Obtener últimas detecciones
- **GET /api/v1/manufacturers** - Obtener lista de fabricantes

### Para Gestión de Detecciones
- **GET /api/v1/detections?page=X&limit=Y** - Obtener paginado
- **GET /api/v1/detections?manufacturer_id=X** - Filtrar por fabricante
- **GET /api/v1/detections?location=X** - Filtrar por ubicación

### Headers Requeridos
```
Content-Type: application/json
```

### Códigos de Respuesta HTTP
- **200 OK** - Solicitud exitosa
- **201 Created** - Recurso creado exitosamente
- **400 Bad Request** - Error de validación (revisar campo `messages`)
- **500 Internal Server Error** - Error del servidor

## Solución de Problemas

### Error: "database... does not exist"
**Solución:** Ejecutar:
```bash
touch writable/database.sqlite
php spark migrate --all
php spark db:seed ManufacturerSeeder
```

### Error: "CORS policy"
Esto ocurre cuando el frontend está en dominio diferente. La API tiene CORS configurado para permitir solicitudes.

### Error de validación en POST /detections
Verificar que:
- `mac` tenga formato correcto: `XX:XX:XX:XX:XX:XX`
- `rssi` sea un número entero (-100 a 0)
- `timestamp` esté en formato ISO 8601: `2026-02-09T16:50:00Z`

## Comandos Útiles

```bash
# Ejecutar migraciones
php spark migrate --all

# Revertir migraciones
php spark migrate:rollback

# Ejecutar seeder
php spark db:seed ManufacturerSeeder

# Iniciar servidor
php spark serve

# Ver rutas disponibles
php spark routes
```

## Tecnologías

- **Framework**: CodeIgniter 4.6
- **Base de datos**: SQLite3
- **PHP**: 8.1+

## Licencia

Proyecto educativo - Desarrollo en Entorno Servidor - 2º Grado en Ingeniería Informática
