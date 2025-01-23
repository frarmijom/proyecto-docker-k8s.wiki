
# Proyecto: Visualización de Ejecuciones en Tiempo Real

Este proyecto permite la visualización de un objeto en rotación y escalado dinámico en tiempo real, con integración de backend (FastAPI), base de datos (PostgreSQL) y frontend (React). El sistema está diseñado para ejecutarse en contenedores Docker y ser escalable a través de Kubernetes.

---

## Tabla de Contenidos

1. [Descripción General](#descripción-general)
2. [Arquitectura del Sistema](#arquitectura-del-sistema)
3. [Componentes del Sistema](#componentes-del-sistema)
   - [Backend](#backend)
   - [Base de Datos](#base-de-datos)
   - [Frontend](#frontend)
4. [Requisitos](#requisitos)
5. [Instrucciones de Uso](#instrucciones-de-uso)
6. [Estructura del Proyecto](#estructura-del-proyecto)
7. [Mejoras Futuras](#mejoras-futuras)

---

## Descripción General

El sistema permite crear y visualizar en tiempo real la rotación y escalado de un objeto en un plano bidimensional. Los datos generados son almacenados en una base de datos PostgreSQL para su posterior análisis. Todo el proyecto está contenedorizado usando Docker y puede ejecutarse con Docker Compose.

---

## Arquitectura del Sistema

- **Backend**: API RESTful y WebSocket implementado con FastAPI.
- **Base de Datos**: PostgreSQL, utilizada para registrar ejecuciones y movimientos.
- **Frontend**: React, encargado de visualizar los datos en tiempo real.
- **Docker Compose**: Orquestación de los contenedores backend, frontend y base de datos.

---

## Componentes del Sistema

### Backend

#### Descripción
El backend implementa un servidor HTTP con FastAPI. Proporciona:
- Un endpoint para iniciar ejecuciones (`/start`).
- Un WebSocket para transmitir datos de rotación y escalado en tiempo real (`/ws`).

#### Archivos Clave
- `main.py`: Lógica principal del backend.
- `requirements.txt`: Dependencias necesarias.
- `Dockerfile`: Archivo para construir la imagen Docker.

#### Endpoints
1. **POST `/start`**
   - Inicia una nueva ejecución en la base de datos.
   - Respuesta:
     ```json
     {
       "message": "Ejecución iniciada",
       "execution_id": 1
     }
     ```

2. **WebSocket `/ws`**
   - Proporciona datos en tiempo real del objeto:
     ```json
     {
       "positionX": 2.34,
       "positionY": 1.45,
       "angle": 45.0,
       "scale": 1.1
     }
     ```

#### Modelos de Base de Datos
1. **Execution**
   - Tabla: `executions`
   - Campos:
     - `id`: Identificador único.
     - `start_time`: Marca de tiempo del inicio.

2. **Movement**
   - Tabla: `movements`
   - Campos:
     - `id`: Identificador único.
     - `execution_id`: Referencia a la ejecución.
     - `timestamp`: Marca de tiempo.
     - `position_x`, `position_y`: Coordenadas.
     - `angle`: Ángulo de rotación.
     - `scale`: Escala del objeto.

---

### Base de Datos

#### Descripción
Se utiliza PostgreSQL para almacenar:
1. Ejecuciones iniciadas (`executions`).
2. Movimientos generados en tiempo real (`movements`).

#### Esquema
- **Tabla `executions`**
  ```sql
  CREATE TABLE executions (
      id SERIAL PRIMARY KEY,
      start_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
  );
  ```

- **Tabla `movements`**
  ```sql
  CREATE TABLE movements (
      id SERIAL PRIMARY KEY,
      execution_id INTEGER REFERENCES executions(id),
      timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
      position_x FLOAT,
      position_y FLOAT,
      angle FLOAT,
      scale FLOAT
  );
  ```

---

### Frontend

#### Descripción
La interfaz de usuario permite visualizar el objeto en rotación y escalado, con una tabla actualizada en tiempo real que muestra los datos generados.

#### Archivos Clave
- `src/App.js`: Lógica principal del frontend.
- `src/components/RotationCanvas.js`: Renderiza el objeto animado.
- `src/components/DataTable.js`: Muestra los datos en tiempo real.
- `src/components/StartButton.js`: Inicia una ejecución.

---

## Requisitos

- **Docker**: Version 20.10 o superior.
- **Docker Compose**: Version 1.29 o superior.
- Opcional:
  - `psql`: Cliente PostgreSQL para inspección directa.
  - Herramientas de desarrollo como Postman para pruebas de API.

---

## Instrucciones de Uso

1. **Clonar el Repositorio**
   ```bash
   git clone https://github.com/tu-usuario/proyecto-docker-k8s.git
   cd proyecto-docker-k8s
   ```

2. **Construir los Contenedores**
   ```bash
   docker-compose build
   ```

3. **Iniciar los Servicios**
   ```bash
   docker-compose up
   ```

4. **Acceder al Sistema**
   - **Frontend**: [http://localhost:3000](http://localhost:3000)
   - **Backend**:
     - API: [http://localhost:8000](http://localhost:8000)
     - WebSocket: `ws://localhost:8000/ws`

5. **Verificar la Base de Datos**
   ```bash
   docker exec -it postgres_db psql -U postgres -d executions
   SELECT * FROM movements;
   ```

---

## Estructura del Proyecto

```
proyecto-docker-k8s/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   ├── Dockerfile
├── frontend/
│   ├── public/
│   │   ├── index.html
│   ├── src/
│   │   ├── App.js
│   │   ├── components/
│   │   │   ├── RotationCanvas.js
│   │   │   ├── DataTable.js
│   │   │   └── StartButton.js
│   ├── package.json
│   ├── .env
│   ├── Dockerfile
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## Mejoras Futuras

1. **Escalabilidad con Kubernetes**
   - Configurar `Helm` para orquestar los servicios.
   - Agregar monitoreo con Prometheus y Grafana.

2. **Autenticación y Seguridad**
   - Añadir autenticación JWT para el backend.
   - Configurar HTTPS.

3. **Optimización del Frontend**
   - Mejorar la visualización de datos con gráficos interactivos (usando D3.js o Chart.js).

4. **API Avanzada**
   - Añadir endpoints para filtrar movimientos históricos.
   - Generar reportes en PDF o CSV.
