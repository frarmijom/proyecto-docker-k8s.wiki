## Pasos para Crear un Branch desde la CLI

### 1. Verifica tu rama actual
Ejecuta el siguiente comando para ver en qué rama te encuentras actualmente:
```bash
git branch
```
Esto mostrará una lista de ramas locales y resaltará la rama actual con un asterisco `*`.

### 2. Crear una nueva rama (sin cambiar a ella)
Para crear una nueva rama:
```bash
git branch nombre_del_branch
```
Ejemplo:
```bash
git branch feature/end-execution
```

### 3. Cambiarte a la nueva rama
Puedes cambiarte a la nueva rama con:
```bash
git checkout nombre_del_branch
```
O, combinando ambos pasos (crear y cambiar de rama) en uno:
```bash
git checkout -b nombre_del_branch
```
Ejemplo:
```bash
git checkout -b feature/end-execution
```
Esto crea la rama y automáticamente te cambia a ella.

### 4. Verifica que estás en la nueva rama
Ejecuta este comando para confirmar que estás en la nueva rama:
```bash
git branch
```
La nueva rama aparecerá resaltada.

---

## Crear y Publicar el Branch en el Repositorio Remoto

### 1. Crea y súbelo al remoto (GitHub, GitLab, etc.)
```bash
git push origin nombre_del_branch
```
Ejemplo:
```bash
git push origin feature/end-execution
```

### 2. Verifica que la rama está disponible en el remoto
```bash
git branch -r
```

---

## Comandos Adicionales

### Eliminar una rama local
```bash
git branch -d nombre_del_branch
```

### Eliminar una rama remota
```bash
git push origin --delete nombre_del_branch
```

### Listar todas las ramas (locales y remotas)
```bash
git branch -a
```

---

Con estos comandos, puedes gestionar fácilmente las ramas desde la CLI de Git.
