# OpenAQ Complete Pipeline

## 📋 Descripción del Proyecto

**OpenAQ Complete Pipeline** es un pipeline de datos automatizado desarrollado con Apache Airflow que extrae, transforma y carga (ETL) datos de calidad del aire desde la API de OpenAQ v3. El pipeline se enfoca específicamente en datos de Chile, con procesamiento detallado de sensores de Santiago.

## 🎯 Objetivos

- **Extracción automatizada** de datos de países, ubicaciones y mediciones de calidad del aire
- **Procesamiento eficiente** de datos de sensores chilenos, especialmente de Santiago
- **Almacenamiento estructurado** en PostgreSQL con esquemas optimizados
- **Monitoreo y logging** completo de todas las operaciones
- **Ejecución programada** cada 6 horas para mantener datos actualizados

## 🏗️ Arquitectura del Sistema

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   OpenAQ API    │───▶│  Apache Airflow  │───▶│   PostgreSQL    │
│      (v3)       │    │    Pipeline      │    │    Database     │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌──────────────────┐
                       │   Docker         │
                       │   Containers     │
                       └──────────────────┘
```

### Componentes Principales

- **Airflow Webserver**: Interfaz web para monitoreo y gestión
- **Airflow Scheduler**: Orquestador de tareas programadas
- **PostgreSQL**: Base de datos principal para almacenamiento
- **Docker Compose**: Orquestación de contenedores

## 📊 Flujo de Datos (DAG)

El pipeline está estructurado en las siguientes etapas:

```mermaid
graph TD
    A[create_all_tables] --> B[extract_countries]
    A --> C[extract_locations]
    B --> D[load_countries]
    C --> E[load_locations]
    E --> F[get_santiago_sensors]
    F --> G[extract_measurements]
    G --> H[load_measurements]
```

### Detalle de Tareas

1. **`create_all_tables`**: Inicializa el esquema de base de datos
2. **`extract_countries`**: Extrae información de países desde OpenAQ API
3. **`extract_locations`**: Extrae ubicaciones de monitoreo por país
4. **`load_countries`**: Carga datos de países en PostgreSQL
5. **`load_locations`**: Carga ubicaciones en PostgreSQL
6. **`get_santiago_sensors`**: Identifica sensores específicos de Santiago
7. **`extract_measurements`**: Extrae mediciones de los sensores identificados
8. **`load_measurements`**: Carga mediciones en PostgreSQL

## 🗄️ Esquema de Base de Datos

### Tablas Principales

#### `openaq_countries`
- Información de países con datos de calidad del aire
- Campos: `id`, `country_id`, `code`, `name`, `datetimeFirst`, `datetimeLast`, `parameters`

#### `openaq_locations`
- Ubicaciones de estaciones de monitoreo
- Campos: `location_id`, `name`, `locality`, `country_code`, `coordinates`, `sensors`, etc.

#### `openaq_measurements`
- Mediciones de sensores con datos históricos
- Campos: `sensor_id`, `value`, `parameter_name`, `datetime_utc`, `coordinates`, etc.

#### `openaq_parameters`
- Parámetros de medición disponibles (PM2.5, PM10, NO2, etc.)

## 🚀 Instalación y Configuración

### Prerrequisitos

- Docker Desktop
- Docker Compose
- 4GB+ RAM disponible
- Puerto 8080 libre

### Pasos de Instalación

1. **Clonar el repositorio**:
```bash
git clone <repository-url>
cd de_pipeline
```

2. **Configurar variables de entorno** (opcional):
```bash
# Copiar archivo de ejemplo
cp .env.example .env

# Editar configuraciones si es necesario
# POSTGRES_USER=openaq_user
# POSTGRES_PASSWORD=openaq_password
# POSTGRES_DB=openaq_data
```

3. **Iniciar los servicios**:
```bash
docker-compose up -d
```

4. **Verificar instalación**:
```bash
# Verificar contenedores
docker ps

# Acceder a Airflow Web UI
# http://localhost:8080
# Usuario: admin
# Contraseña: admin
```

### Configuración de la API OpenAQ

El pipeline utiliza una API key configurada directamente en el código:
- **API Key**: Incluida en el archivo `openaq_complete_pipeline.py`
- **Base URL**: `https://api.openaq.org/v3`
- **Rate Limits**: Respetados automáticamente con timeouts

## 📱 Uso del Sistema

### Ejecución Manual

1. **Acceder a Airflow UI**: `http://localhost:8080`
2. **Localizar el DAG**: `openaq_complete_pipeline`
3. **Activar el DAG**: Toggle el switch a "ON"
4. **Ejecutar manualmente**: Click en "Trigger DAG"
5. **Configuración JSON**: Dejar vacío `{}` o usar parámetros personalizados

### Ejecución Programada

- **Frecuencia**: Cada 6 horas automáticamente
- **Catchup**: Deshabilitado (no ejecuta fechas pasadas)
- **Max Active Runs**: 1 (evita ejecuciones concurrentes)

### Monitoreo y Logs

- **Vista de Grafos**: Visualización del flujo de tareas
- **Logs detallados**: Disponibles por tarea y ejecución
- **Alertas**: Configuradas para fallos y reintentos

## 📈 Datos Procesados

### Alcance Geográfico
- **Foco principal**: Chile (código ISO: CL)
- **Ubicación específica**: Santiago (Parque O'Higgins)
- **Cobertura global**: Todos los países con datos OpenAQ

### Parámetros de Calidad del Aire
- **PM2.5**: Material particulado fino
- **PM10**: Material particulado grueso  
- **NO2**: Dióxido de nitrógeno
- **O3**: Ozono
- **CO**: Monóxido de carbono
- **SO2**: Dióxido de azufre

### Volumen de Datos
- **Países**: ~140 países procesados
- **Ubicaciones**: ~2,000+ estaciones globales
- **Mediciones**: Datos históricos desde 2021
- **Frecuencia**: Actualizaciones cada 6 horas

## 🔧 Configuración Avanzada

### Personalización de Filtros

Para modificar las ubicaciones procesadas, editar en `openaq_complete_pipeline.py`:

```python
# Línea ~525 - Filtro de ubicaciones
cursor.execute("""
    SELECT location_id, name, locality, sensors
    FROM openaq_locations 
    WHERE country_code = 'CL' 
    AND (
        LOWER(locality) LIKE '%santiago%' 
        OR LOWER(name) LIKE '%santiago%'
        OR LOWER(name) LIKE '%higgins%'
    );
""")
```

### Modificación de Períodos de Datos

```python
# Línea ~600 - Rango de fechas para extracción
datetime_to = '2021-08-20'
datetime_from = '2021-08-13'
```

### Configuración de Reintentos

```python
# Línea ~13 - Configuración de DAG
default_args = {
    'retries': 2,
    'retry_delay': timedelta(minutes=5),
}
```

## 🛠️ Troubleshooting

### Problemas Comunes

#### 1. DAG no avanza / "Up for Retry"
- **Causa**: Errores en conexión a API o base de datos
- **Solución**: Revisar logs específicos de la tarea fallida
- **Comando**: Ver logs en Airflow UI o contenedor

#### 2. Base de datos no accesible
- **Causa**: PostgreSQL no iniciado o credenciales incorrectas
- **Solución**: 
```bash
docker-compose down
docker-compose up -d postgres
```

#### 3. Puerto 8080 ocupado
- **Causa**: Otro servicio usando el puerto
- **Solución**: Modificar puerto en `docker-compose.yaml`
```yaml
ports:
  - "8081:8080"  # Cambiar puerto local
```

#### 4. Memoria insuficiente
- **Causa**: Docker sin recursos suficientes
- **Solución**: Aumentar memoria asignada a Docker (4GB+)

### Comandos Útiles

```bash
# Ver logs de contenedores
docker-compose logs -f airflow-webserver
docker-compose logs -f airflow-scheduler

# Acceso directo a base de datos
docker exec -it de_pipeline-postgres-1 psql -U openaq_user -d openaq_data

# Reiniciar servicios
docker-compose restart

# Limpiar y reiniciar
docker-compose down -v
docker-compose up -d
```

## 📊 Consultas SQL Útiles

### Verificar datos cargados
```sql
-- Resumen por tabla
SELECT 'Countries' as tabla, COUNT(*) as registros FROM openaq_countries
UNION ALL
SELECT 'Locations', COUNT(*) FROM openaq_locations  
UNION ALL
SELECT 'Measurements', COUNT(*) FROM openaq_measurements;

-- Top ubicaciones por país
SELECT country_code, COUNT(*) as ubicaciones 
FROM openaq_locations 
GROUP BY country_code 
ORDER BY ubicaciones DESC 
LIMIT 10;

-- Mediciones por parámetro
SELECT parameter_name, COUNT(*) as mediciones 
FROM openaq_measurements 
GROUP BY parameter_name 
ORDER BY mediciones DESC;
```

### Análisis de calidad del aire
```sql
-- Promedio de PM2.5 en Santiago
SELECT 
    DATE(period_from_utc) as fecha,
    AVG(value) as pm25_promedio
FROM openaq_measurements 
WHERE parameter_name = 'pm25'
    AND location_id = 25  -- Parque O'Higgins
GROUP BY DATE(period_from_utc)
ORDER BY fecha DESC;
```

## 🔄 Mantenimiento

### Tareas Regulares
- **Monitoreo semanal**: Verificar ejecuciones exitosas
- **Limpieza mensual**: Purgar logs antiguos si es necesario
- **Actualización trimestral**: Revisar cambios en OpenAQ API

### Backup de Datos
```bash
# Backup de base de datos
docker exec de_pipeline-postgres-1 pg_dump -U openaq_user openaq_data > backup_$(date +%Y%m%d).sql

# Restaurar backup
docker exec -i de_pipeline-postgres-1 psql -U openaq_user openaq_data < backup_20251021.sql
```

## 📝 Contribuciones

### Estructura del Proyecto
```
de_pipeline/
├── dags/                          # DAGs de Airflow
│   └── openaq_complete_pipeline.py
├── data/                          # Datos temporales (JSON)
├── logs/                          # Logs de Airflow
├── docker-compose.yaml           # Configuración de servicios
├── Dockerfile                     # Imagen personalizada de Airflow
├── requirements.txt               # Dependencias Python
├── init-postgres.sql             # Inicialización de BD
└── README.md                      # Este archivo
```

### Cómo Contribuir
1. Fork del repositorio
2. Crear branch para nueva funcionalidad
3. Implementar cambios con tests
4. Documentar modificaciones
5. Crear Pull Request

## 📄 Licencia

Este proyecto está bajo la licencia MIT. Ver archivo `LICENSE` para más detalles.

## 📞 Soporte

Para soporte técnico o consultas:
- **Issues**: Crear issue en GitHub
- **Documentación**: OpenAQ API Documentation
- **Airflow**: Apache Airflow Documentation

---

**Última actualización**: Octubre 2025  
**Versión**: 1.0.0  
**Python**: 3.6+  
**Airflow**: 2.0+
