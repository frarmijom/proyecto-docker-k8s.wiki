
# Ejecución de una Transacción en el Sistema: Paso a Paso

Este documento detalla cómo se ejecuta una transacción en el sistema, desde el momento en que el usuario interactúa con el frontend hasta que los datos son registrados en la base de datos y enviados al cliente en tiempo real.

---

## 1. Inicio de una Ejecución

### **Frontend**
- El usuario hace clic en el botón "Iniciar Ejecución", representado por el componente `StartButton`.

**Archivo involucrado:** `src/components/StartButton.js`

- **Evento:** `onClick` del botón.
- **Acción:**
  - Se envía una solicitud HTTP POST al endpoint `/start` del backend para iniciar una nueva ejecución.

**Código relevante:**
```javascript
const handleClick = async () => {
    try {
        const response = await fetch(\`\${backendBaseURL}/start\`, {
            method: "POST",
        });
        if (response.ok) {
            alert("Ejecución iniciada");
        } else {
            alert("Error al iniciar ejecución");
        }
    } catch (error) {
        console.error("Error:", error);
    }
};
```

---

### **Backend**
- **Endpoint POST `/start`:**
  - Este endpoint es manejado por FastAPI en el archivo `main.py`.
  - Se crea un nuevo registro en la tabla `executions`.

**Archivo involucrado:** `backend/main.py`

**Código relevante:**
```python
@app.post("/start")
async def start_execution(db=Depends(SessionLocal)):
    execution = Execution()
    db.add(execution)
    db.commit()
    return {"message": "Ejecución iniciada", "execution_id": execution.id}
```

---

## 2. Inicio de Transmisión de Datos

### **Frontend**
- El cliente React se conecta al WebSocket alojado en el endpoint `/ws`.

**Archivo involucrado:** `src/App.js`

**Acción:**
- Se establece una conexión con el servidor WebSocket:
```javascript
const ws = new WebSocket(wsBaseURL);

ws.onmessage = (event) => {
    const parsedData = JSON.parse(event.data);
    setCurrent(parsedData); // Actualiza la visualización
    setData((prev) => [...prev, parsedData].slice(-10)); // Actualiza la tabla
};
```

---

### **Backend**
- **Endpoint WebSocket `/ws`:**
  - Este endpoint gestiona la conexión en tiempo real para enviar datos de posición, ángulo, y escala.

**Archivo involucrado:** `backend/main.py`

**Código relevante:**
```python
@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket, db=Depends(SessionLocal)):
    await websocket.accept()
    angle = 0
    try:
        while True:
            # Cálculo de datos dinámicos
            angle = (angle + 5) % 360
            x = cos(radians(angle)) * 5
            y = sin(radians(angle)) * 5
            scale = 1 + 0.1 * sin(radians(angle))

            # Envío de datos al cliente WebSocket
            await websocket.send_json({
                "positionX": x,
                "positionY": y,
                "angle": angle,
                "scale": scale,
            })

            # Inserción en la base de datos
            movement = Movement(
                execution_id=1,  # Asegúrate de que existe un ID válido
                position_x=x,
                position_y=y,
                angle=angle,
                scale=scale
            )
            db.add(movement)
            db.commit()

            await asyncio.sleep(0.1)
    except WebSocketDisconnect:
        print("WebSocket desconectado.")
```

---

## 3. Registro en la Base de Datos

- **Tabla `executions`:** Registra el inicio de una ejecución.
- **Tabla `movements`:** Guarda los movimientos generados por el backend.

### **Flujo de Funciones**
1. **`start_execution`:** Crea un registro en `executions`.
   - Función llamada: `db.commit()` guarda el registro.
2. **`websocket_endpoint`:** Genera los datos de movimientos y los inserta en `movements`.
   - Funciones llamadas:
     - **Cálculos matemáticos:** `cos`, `sin`, `radians`.
     - **Inserción en la base de datos:** `db.add()` y `db.commit()`.

---

## 4. Visualización en Tiempo Real

### **Frontend**
- **Componente `RotationCanvas`:** Renderiza la rotación del objeto en el plano.
- **Componente `DataTable`:** Actualiza dinámicamente la tabla con los últimos datos de movimientos recibidos.

**Código relevante:**
```javascript
useEffect(() => {
    ws.onmessage = (event) => {
        const parsedData = JSON.parse(event.data);
        setCurrent(parsedData); // Actualiza la visualización del objeto
        setData((prev) => [...prev, parsedData].slice(-10)); // Actualiza la tabla
    };
}, []);
```

---

## Resumen de Funciones Involucradas

1. **Frontend:**
   - `handleClick`: Envia solicitud POST para iniciar la ejecución.
   - `ws.onmessage`: Escucha los datos en tiempo real.

2. **Backend:**
   - `start_execution`: Crea un nuevo registro en `executions`.
   - `websocket_endpoint`: Genera, transmite y almacena los datos dinámicos.

3. **Base de Datos:**
   - `Execution`: Registra las ejecuciones iniciadas.
   - `Movement`: Guarda cada movimiento generado.

---

## Visualización del Proceso Completo

1. Usuario hace clic en "Iniciar Ejecución".
2. Frontend envía POST a `/start`.
3. Backend crea una ejecución y responde con un ID.
4. WebSocket envía datos dinámicos en tiempo real.
5. Frontend renderiza la rotación y actualiza la tabla.
6. Movimientos se registran en la base de datos.
