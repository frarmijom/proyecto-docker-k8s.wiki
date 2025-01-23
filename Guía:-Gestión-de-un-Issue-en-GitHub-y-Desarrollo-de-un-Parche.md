
# Esta guía describe cómo gestionar un issue en GitHub y desarrollar un parche para resolver un problema en tu proyecto.

---

## Tabla de Contenidos

1. [Crear un Issue](#1-crear-un-issue)
2. [Crear una Rama para el Parche](#2-crear-una-rama-para-el-parche)
3. [Implementar el Parche](#3-implementar-el-parche)
4. [Crear un Pull Request (PR)](#4-crear-un-pull-request-pr)
5. [Fusionar el Parche](#5-fusionar-el-parche)
6. [Confirmar la Resolución](#6-confirmar-la-resolución)
7. [Resumen de Comandos Clave](#7-resumen-de-comandos-clave)

---

## **1. Crear un Issue**

1. **Navega al repositorio en GitHub.**
2. **Accede a la pestaña `Issues`:**
   - Haz clic en **`New Issue`**.
   - Describe el problema:
     - ¿Qué no funciona?
     - Pasos para reproducir el problema.
     - Comportamiento esperado vs. comportamiento actual.
     - Incluye capturas de pantalla o logs relevantes.
3. **Asigna el Issue:**
   - Asigna a un desarrollador responsable y etiqueta el issue.

---

## **2. Crear una Rama para el Parche**

1. **Crea una nueva rama desde la rama principal:**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b fix/descripcion-del-problema
   ```
2. **Sincroniza la rama con el repositorio remoto:**
   ```bash
   git push -u origin fix/descripcion-del-problema
   ```

---

## **3. Implementar el Parche**

1. **Realiza las modificaciones necesarias en el código.**
2. **Prueba los cambios:**
   - Ejecuta el proyecto localmente.
   - Realiza pruebas manuales y/o automatizadas.
3. **Confirma los cambios:**
   ```bash
   git add .
   git commit -m "Fix: Describe el problema solucionado"
   ```
4. **Empuja los cambios al repositorio remoto:**
   ```bash
   git push origin fix/descripcion-del-problema
   ```

---

## **4. Crear un Pull Request (PR)**

1. **Abre un nuevo Pull Request:**
   - Desde la pestaña `Pull Requests`, selecciona **`New Pull Request`**.
   - Elige tu rama (`fix/descripcion-del-problema`) como origen y la rama principal como destino.
   - Describe en detalle los cambios realizados.
   - Enlaza el PR con el Issue creado usando `Closes #<issue-number>`.

2. **Revisión del Código:**
   - Solicita revisión de tu PR por parte del equipo.
   - Realiza ajustes según comentarios recibidos.

---

## **5. Fusionar el Parche**

1. **Fusiona el Pull Request:**
   - Haz clic en **`Merge Pull Request`** desde la interfaz de GitHub.
2. **Elimina la rama temporal:**
   ```bash
   git branch -d fix/descripcion-del-problema
   git push origin --delete fix/descripcion-del-problema
   ```
3. **Actualiza la rama principal localmente:**
   ```bash
   git checkout main
   git pull origin main
   ```

---

## **6. Confirmar la Resolución**

1. **Cierra el Issue:**
   - Si el PR enlazó el Issue, se cerrará automáticamente. De lo contrario, ciérralo manualmente.
2. **Realiza pruebas finales:**
   - Asegúrate de que el problema esté completamente resuelto en la rama principal.

---

## **7. Resumen de Comandos Clave**

- Crear una rama para el parche:
  ```bash
  git checkout -b fix/descripcion-del-problema
  ```

- Confirmar y empujar cambios:
  ```bash
  git add .
  git commit -m "Fix: Descripción del problema"
  git push origin fix/descripcion-del-problema
  ```

- Actualizar la rama principal:
  ```bash
  git checkout main
  git pull origin main
  ```

- Confirmar la rama en la que estoy:
  ```bash
  git branch
  ```
---

## **Consejos**

- Documenta bien cada Issue para facilitar el trabajo en equipo.
- Asegúrate de que los cambios sean revisados antes de fusionar.
- Utiliza etiquetas y asignaciones para priorizar los problemas.

¡Con esta guía puedes gestionar y resolver problemas eficientemente en tu proyecto utilizando GitHub! 😊
