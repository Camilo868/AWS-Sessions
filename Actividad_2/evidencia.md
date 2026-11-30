# Evidencia: Ciclo de Vida de un Bucket en S3

**Estudiante:** Camilo Ramírez  
**Actividad:** Ciclo de vida de un bucket en S3 (Semana 2)

---

## Salidas de Comandos Solicitadas

> **Nota de seguridad:** No incluir claves secretas (`SecretAccessKey`) en este documento.

### Paso 3: Región del bucket creado
Comando: `aws s3api get-bucket-location --bucket practica-camilo-4821`
```json
{
    "LocationConstraint": "us-east-2"
}
```

---

### Paso 7: Listado del contenido del bucket con tamaños y total
Comando: `aws s3 ls s3://practica-camilo-4821/ --recursive --human-readable --summarize`
```text
2026-11-30 17:04:09   10 Bytes notas.txt
2026-11-30 17:04:30   16 Bytes secreto.txt
2026-11-30 17:04:30   11 Bytes tareas.txt

Total Objects: 3
   Total Size: 37 Bytes
```

---

### Paso 13: Verificación del contenido modificado de `notas.txt` en el bucket
Comando: `aws s3 cp s3://practica-camilo-4821/notas.txt -`
```text
<!-- Pendiente: pegar salida del paso 13 -->
```

---

### Paso 16: Enlace temporal expirado
Comando / Evidencia (captura o respuesta de error tras expirar los 60 segundos):
```text
<!-- Pendiente: pegar salida o captura del paso 16 -->
```

---

### Paso 21: Acción permitida con perfil `lector-s3` (lectura de `notas.txt`)
Comando: `aws s3 cp s3://practica-camilo-4821/notas.txt - --profile lector-s3`
```text
<!-- Pendiente: pegar salida del paso 21 -->
```

---

### Paso 22: Acción no permitida con perfil `lector-s3` (listar bucket)
Comando: `aws s3 ls s3://practica-camilo-4821 --profile lector-s3`
```text
<!-- Pendiente: pegar salida del paso 22 (AccessDenied) -->
```

---

### Paso 23: Acción no permitida con perfil `lector-s3` (borrar objeto)
Comando: `aws s3 rm s3://practica-camilo-4821/secreto.txt --profile lector-s3`
```text
<!-- Pendiente: pegar salida del paso 23 (AccessDenied) -->
```

---

### Paso 24: Intento de borrar el bucket sin vaciarlo
Comando: `aws s3 rb s3://practica-camilo-4821`
```text
<!-- Pendiente: pegar salida del paso 24 (BucketNotEmpty) -->
```

---

### Paso 29: Confirmación de limpieza (sin buckets ni usuarios de la actividad)
Comandos:
- `aws s3 ls`
- `aws iam list-users --query "Users[].UserName" --output table`
```text
<!-- Pendiente: pegar salida del paso 29 -->
```

---

## Preguntas de Reflexión

### 1. ¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?
> **Respuesta:**  
> *Pendiente.*

### 2. El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?
> **Respuesta:**  
> *Pendiente.*

### 3. En la política, ¿qué significa el `/*` al final del `Resource`? ¿Qué pasaría si se quitara?
> **Respuesta:**  
> *Pendiente.*

### 4. ¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?
> **Respuesta:**  
> *Pendiente.*

### 5. Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?
> **Respuesta:**  
> *Pendiente.*
