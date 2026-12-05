# Evidencia: Tu Primer Servidor en EC2

**Estudiante:** Camilo Ramírez  
**Actividad:** Tu primer servidor en EC2 (Actividad 4)

---

## Script de Arranque (`inicio.sh`)

> **Nota de seguridad:** Nunca incluir el contenido del archivo `.pem`, claves privadas ni credenciales en este documento.

```bash
// Pega aquí el contenido de tu archivo inicio.sh
```

---

## Salidas de Comandos Solicitadas

### Paso 12: Reglas del security group (`web-camilo`)
Comando: `aws ec2 describe-security-groups --group-ids sg-0cc609f246adcc791 --query "SecurityGroups[].IpPermissions[].[FromPort,IpRanges[0].CidrIp]" --output table`
```text
---------------------------
| DescribeSecurityGroups  |
+----+--------------------+
|  80|  0.0.0.0/0         |
|  22|  ***.***.***.***/32|
+----+--------------------+
```

---

### Paso 16: IP pública inicial de la instancia
Comando: `aws ec2 describe-instances --instance-ids <id> --query "Reservations[0].Instances[0].PublicIpAddress" --output text`
```text
// Pega aquí la IP pública inicial de la instancia
```

---

### Paso 17: Prueba del servidor web (navegador / `curl`)
Comando: `curl http://<ip>`
```html
// Pega aquí la salida de curl (o captura del navegador) mostrando tu página con tu nombre
```

---

### Paso 20: Identidad dentro de la instancia (Rol de IAM)
Comando (dentro de la instancia): `aws sts get-caller-identity`
```json
// Pega aquí la salida mostrando que la instancia usa el rol ec2-lector-s3
```

---

### Paso 21: Acción permitida desde la instancia (leer `reporte.txt` en S3)
Comando (dentro de la instancia): `aws s3 cp s3://reportes-camilo-4821/reporte.txt -`
```text
// Pega aquí el contenido del archivo reporte.txt leído desde S3
```

---

### Paso 22: Acción no permitida desde la instancia (listar el bucket)
Comando (dentro de la instancia): `aws s3 ls s3://reportes-camilo-4821/`
```text
// Pega aquí el error AccessDenied devuelto al intentar listar el bucket
```

---

### Paso 23: Acción no permitida desde la instancia (listar usuarios de IAM)
Comando (dentro de la instancia): `aws iam list-users`
```text
// Pega aquí el error AccessDenied devuelto al intentar listar usuarios IAM
```

---

### Paso 27: Comparación de IP pública tras apagar y encender la instancia
Comando: `aws ec2 describe-instances --instance-ids <id> --query "Reservations[0].Instances[0].PublicIpAddress" --output text`
```text
// Pega aquí la nueva IP pública y compárala con la del Paso 16
```
- **IP inicial (Paso 16):** `...`
- **IP nueva (Paso 26):** `...`

---

### Paso 31: Confirmación final de limpieza (sin instancias activas ni detenidas)
Comando: `aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType,PublicIpAddress]" --output table`
```text
// Pega aquí la salida confirmando que ninguna instancia quedó en estado running ni stopped
```

---

## Preguntas de Reflexión

### 1. En el paso 20, la instancia responde con un rol y no con un usuario. ¿De dónde sacó esas credenciales si nunca corriste `aws configure`?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*

### 2. ¿Por qué el puerto 80 puede estar abierto a todo internet y el 22 no?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*

### 3. La instancia pudo leer `reporte.txt` pero no listar el bucket. ¿Dónde se decidió eso?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*

### 4. ¿Por qué cambió la IP pública al apagar y encender? ¿Qué problema traería eso en un sitio web real?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*

### 5. EC2 es infraestructura como servicio (IaaS). En esta práctica, ¿qué fue responsabilidad tuya y qué fue responsabilidad de AWS?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*

### 6. Para tener este mismo servidor en una oficina, sin la nube, ¿qué habrías tenido que comprar y configurar?
> **Respuesta:**  
> *(Escribe aquí tu respuesta)*
