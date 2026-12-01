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
mis notas
Esta es una segunda línea
```

---

### Paso 15 y 16: Enlace temporal funcionando y luego expirado
Comando: `aws s3 presign s3://practica-camilo-4821/notas.txt --expires-in 60`

**Enlace activo (antes de los 60 segundos):**

![Enlace temporal funcionando](image.png)

**Enlace expirado (después de los 60 segundos):**

![Enlace temporal expirado](image%20copy.png)

---

### Paso 21: Acción permitida con perfil `lector-s3` (lectura de `notas.txt`)
Comando: `aws s3 cp s3://practica-camilo-4821/notas.txt - --profile lector-s3`
```text
mis notas
Esta es una segunda línea
```

---

### Paso 22: Acción no permitida con perfil `lector-s3` (listar bucket)
Comando: `aws s3 ls s3://practica-camilo-4821/ --profile lector-s3`
```text
aws: [ERROR]: An error occurred (AccessDenied) when calling the ListObjectsV2 operation: User: arn:aws:iam::847547470714:user/lector-s3-camilo is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::practica-camilo-4821" because no identity-based policy allows the s3:ListBucket action
```

---

### Paso 23: Acción no permitida con perfil `lector-s3` (borrar objeto)
Comando: `aws s3 rm s3://practica-camilo-4821/secreto.txt --profile lector-s3`
```text
delete failed: s3://practica-camilo-4821/secreto.txt An error occurred (AccessDenied) when calling the DeleteObject operation: User: arn:aws:iam::847547470714:user/lector-s3-camilo is not authorized to perform: s3:DeleteObject on resource: "arn:aws:s3:::practica-camilo-4821/secreto.txt" because no identity-based policy allows the s3:DeleteObject action
```

---

### Paso 24: Intento de borrar el bucket sin vaciarlo
Comando: `aws s3 rb s3://practica-camilo-4821`
```text
remove_bucket failed: s3://practica-camilo-4821 An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty
```

---

### Paso 29: Confirmación de limpieza (sin buckets ni usuarios de la actividad)
Comandos:
- `aws s3 ls`
```text
(sin salida: no hay buckets)
```
- `aws iam list-users --query "Users[].UserName" --output table`
```text
------------------
|    ListUsers   |
+----------------+
|  admin-camilo  |
+----------------+
```

---

## Preguntas de Reflexión

### 1. ¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?
> **Respuesta:**  
> porque el nombre de un bucket es único en todo AWS, no solo dentro de la cuenta propia.

### 2. El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?
> **Respuesta:**  
> le faltaba s3:ListBucket porqueleer un objeto y listar el contenido de un bucket son permisos distintos.

### 3. En la política, ¿qué significa el `/*` al final del `Resource`? ¿Qué pasaría si se quitara?
> **Respuesta:**  
> el /* significa "todos los objetos que están dentro del bucket". Sin él, el ARN apunta al bucket mismo, no a lo que contiene.

### 4. ¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?
> **Respuesta:**  
> el enlace temporal da acceso a un archivo, por poco tiempo, y el bucket sigue privado. Hacer público el bucket abre todo su contenido, a cualquier persona, sin límite de tiempo.

### 5. Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?
> **Respuesta:**  
> de quien dejó el bucket público, es decir, del cliente de AWS,no de AWS.
