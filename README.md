# SmartVendor Audit

**Sistema inteligente de evaluación y auditoría de proveedores**

SmartVendor Audit es una aplicación web desarrollada para automatizar la evaluación de proveedores mediante la consulta de información empresarial, inteligencia artificial y un motor de reglas de riesgo.

El sistema permite analizar la coherencia entre la actividad económica de un proveedor y el servicio o producto cotizado, generar dictámenes automatizados y mantener un historial de auditorías con persistencia en MySQL.

---

## 1. Características principales

- **Consulta empresarial:** obtención de información tributaria y económica mediante OpenRUC y Decolecta.
- **Evaluación con inteligencia artificial:** integración con Google Gemini para analizar la coherencia comercial del proveedor.
- **Motor de riesgos:** aplicación de reglas deterministas para generar dictámenes.
- **Auditoría individual:** evaluación de proveedores mediante su RUC y datos de cotización.
- **Auditoría masiva:** procesamiento de múltiples proveedores mediante archivos Excel.
- **Gestión de resultados:** clasificación en APROBADO, OBSERVADO, RECHAZADO y PENDIENTE_VALIDACION.
- **Historial y trazabilidad:** almacenamiento de auditorías, evaluaciones, intentos de Gemini y cambios de dictamen.
- **Exportación:** generación de archivos Excel con resultados filtrados.
- **Persistencia:** almacenamiento de información en MySQL.
- **Integración continua:** ejecución automática de pruebas mediante GitHub Actions.

## 2. Tecnologías utilizadas

| Tecnología | Aplicación |
|---|---|
| Python 3.13 | Lenguaje principal |
| Streamlit | Interfaz web |
| MySQL 8.0 | Base de datos |
| Google Gemini | Evaluación mediante IA |
| OpenRUC | Consulta de información empresarial |
| Decolecta | Consulta de información tributaria y económica |
| Pandas | Procesamiento de datos |
| OpenPyXL | Gestión de archivos Excel |
| Pydantic | Validación de respuestas estructuradas |
| Docker | Contenedorización |
| Docker Compose | Orquestación de servicios |
| Pytest | Pruebas automatizadas |
| GitHub Actions | Integración continua |

## 3. Arquitectura del sistema

La solución está organizada en módulos con responsabilidades independientes.

### Componentes principales

- `app.py`: aplicación principal e interfaz desarrollada con Streamlit.
- `modules/rpa_sunat.py`: consulta de información empresarial.
- `modules/provider_service.py`: integración y consolidación de fuentes empresariales.
- `modules/ia_auditor.py`: evaluación de proveedores mediante Gemini.
- `modules/risk_engine.py`: aplicación de reglas y generación del dictamen.
- `modules/excel_handler.py`: validación, lectura y procesamiento de archivos Excel.
- `database/connection.py`: conexión con MySQL.
- `database/repositories/`: operaciones de persistencia y consulta.
- `database/schema.sql`: estructura de la base de datos.

### Flujo general de auditoría

1. El usuario ingresa el RUC y los datos de la cotización.
2. El sistema consulta las fuentes empresariales.
3. Se consolida la información del proveedor.
4. Gemini evalúa la coherencia comercial.
5. El motor de riesgos aplica las reglas deterministas.
6. Se genera el dictamen final.
7. Los resultados se almacenan en MySQL.
8. El usuario puede consultar el historial y los detalles de la auditoría.

## 4. Estructura del proyecto

```text
SmartVendor-Audit/
│
├── .github/
│   └── workflows/
│       └── test.yml
│
├── assets/
│
├── data/
│   ├── plantilla_proveedores.xlsx
│   ├── cache_proveedores.json
│   └── cache_rucs.json
│
├── database/
│   ├── repositories/
│   │   ├── proveedor_repository.py
│   │   ├── cotizacion_repository.py
│   │   ├── lote_repository.py
│   │   └── auditoria_repository.py
│   ├── connection.py
│   └── schema.sql
│
├── modules/
│   ├── excel_handler.py
│   ├── ia_auditor.py
│   ├── provider_service.py
│   ├── risk_engine.py
│   └── rpa_sunat.py
│
├── test/
│   ├── manual/
│   ├── test_decolecta.py
│   ├── test_ia_auditor.py
│   ├── test_risk_engine.py
│   └── test_rpa_sunat.py
│
├── .dockerignore
├── .gitignore
├── .env
├── Dockerfile
├── docker-compose.yml
├── README.md
├── requirements.txt
└── app.py
```

## 5. Base de datos

El sistema utiliza MySQL 8.0 para almacenar la información y mantener la trazabilidad de las auditorías.

La base de datos se denomina `smartvendor_audit` y contiene nueve tablas:

| Tabla | Responsabilidad |
|---|---|
| `proveedores` | Información empresarial y tributaria |
| `consultas_fuente` | Registro de consultas a fuentes externas |
| `lotes_auditoria` | Información de los procesos masivos |
| `cotizaciones` | Datos de productos o servicios cotizados |
| `registros_lote` | Registros individuales de cada lote |
| `auditorias` | Dictámenes y resultados finales |
| `evaluaciones_ia` | Resultados generados por Gemini |
| `intentos_gemini` | Registro de intentos de comunicación con Gemini |
| `historial_auditorias` | Historial de cambios en los dictámenes |

## 6. Configuración del entorno

### Requisitos previos

Para ejecutar el proyecto localmente:

- Python 3.13.
- MySQL 8.0.
- Git.
- Una clave API de Google Gemini.
- Una clave API de Decolecta.

Para ejecutar mediante Docker:

- Docker Desktop.
- Docker Compose.

### Clonar el repositorio

```bash
git clone https://github.com/Jhon3125/SmartVendor-Audit.git
cd SmartVendor-Audit
```

### Crear entorno virtual

```bash
python -m venv venv
```

Activarlo en Windows:

```cmd
venv\Scripts\activate
```

### Instalar dependencias

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Configurar variables de entorno

Crear un archivo `.env` en la raíz del proyecto:

```env
GEMINI_API_KEY=tu_clave_gemini
GEMINI_MODEL=gemini-4-hydrogen
DECOLECTA_API_KEY=tu_clave_decolecta

DB_HOST=127.0.0.1
DB_PORT=3307
DB_USER=smartvendor
DB_PASSWORD=tu_contrasena
DB_NAME=smartvendor_audit

MYSQL_ROOT_PASSWORD=tu_contrasena_root
```

Los valores de ejemplo deben sustituirse por las credenciales correspondientes.

**Importante:** nunca subir el archivo `.env` a GitHub ni compartir las claves API.

### Inicializar la base de datos

Ejecutar el script:

```text
database/schema.sql
```

Este script crea la base de datos y sus nueve tablas.

Al utilizar Docker Compose, el archivo database/schema.sql se ejecuta automáticamente durante la primera inicialización del volumen MySQL. Si el volumen ya contiene una base de datos, el script no se vuelve a ejecutar automáticamente.

### Ejecutar la aplicación localmente

```bash
streamlit run app.py
```

La aplicación estará disponible en:

http://localhost:8501

## 7. Ejecución mediante Docker

Docker Compose permite ejecutar la aplicación y MySQL como servicios independientes.

### Construir e iniciar los contenedores

```bash
docker compose up --build -d
```

### Comprobar los servicios

```bash
docker compose ps
```

Se deben encontrar los siguientes servicios:

| Servicio | Puerto |
|---|---|
| smartvendor_app | 8501 |
| smartvendor_mysql | 3307 (host) / 3306 (contenedor) |

### Acceder a la aplicación

http://localhost:8501

### Consultar los registros

```bash
docker compose logs -f app
```

Para MySQL:

```bash
docker compose logs -f mysql
```

### Reiniciar los servicios

```bash
docker compose restart
```

### Detener los servicios

```bash
docker compose down
```

**Persistencia:** los datos de MySQL se almacenan en el volumen `mysql_data`. El comando anterior conserva el volumen. No utilizar `docker compose down -v` si se desea mantener la información almacenada.

## 8. Pruebas automatizadas

El proyecto utiliza Pytest para validar sus componentes principales.

Ejecutar todas las pruebas:

```bash
python -m pytest test/ -v
```

Las pruebas cubren:

- Consultas a Decolecta.
- Evaluación mediante Gemini.
- Reglas del motor de riesgos.
- Validación de RUC.

**Estado de referencia:** 33 pruebas aprobadas en la última ejecución local documentada.

## 9. Integración continua con GitHub Actions

El proyecto incluye un workflow ubicado en:

```text
.github/workflows/test.yml
```

Este workflow ejecuta automáticamente las pruebas cuando se realiza:

- Un `push` a la rama `main`.
- Un `pull_request` dirigido a `main`.

El proceso realiza las siguientes acciones:

1. Descarga el repositorio.
2. Configura Python 3.13.
3. Instala las dependencias.
4. Ejecuta Pytest.
5. Informa el resultado de la ejecución.

La ejecución exitosa se puede consultar desde la pestaña **Actions** del repositorio en GitHub.

## 10. Seguridad y consideraciones

- Las credenciales y claves API se administran mediante variables de entorno.
- El archivo `.env` está excluido del control de versiones.
- Docker utiliza un volumen persistente para MySQL.
- El motor de riesgos aplica reglas deterministas para evitar que una evaluación de IA apruebe automáticamente casos que presentan alertas.
- Las consultas externas pueden estar sujetas a límites de uso y disponibilidad de los proveedores de datos.

## 11. Estado del proyecto

SmartVendor Audit cuenta con:

- Aplicación web funcional.
- Integración con fuentes empresariales.
- Evaluación mediante Gemini.
- Motor de riesgos.
- Auditoría individual y masiva.
- Persistencia en MySQL.
- Historial y trazabilidad.
- Ejecución mediante Docker Compose.
- Pruebas automatizadas.
- Integración continua con GitHub Actions.

---

**SmartVendor Audit — Sistema inteligente de evaluación y auditoría de proveedores.**