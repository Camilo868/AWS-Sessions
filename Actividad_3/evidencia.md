# Evidencia: Un Rol para tu Instancia EC2

**Estudiante:** Camilo Ramírez  
**Actividad:** Un rol para tu instancia EC2 (Actividad 3)

---

## Archivos de Políticas

> **Nota de seguridad:** No incluir claves secretas (`SecretAccessKey`) ni credenciales en este documento.

### `confianza.json` (Política de confianza)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

### `permisos.json` (Política de permisos)
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject"],
    "Resource": "arn:aws:s3:::reportes-camilo-4821/*"
  }]
}
```

---

## Salidas de Comandos Solicitadas

### Paso 7: Intento de crear el rol sin política de confianza (Error provocado)
Comando: `aws iam create-role --role-name ec2-lector-s3`
```text
aws: [ERROR]: An error occurred (ParamValidation): the following arguments are required: --assume-role-policy-document
```

---

### Paso 9: Datos del rol creado y su `Arn`
Comando: `aws iam get-role --role-name ec2-lector-s3`
```json
{
    "Role": {
        "Path": "/",
        "RoleName": "ec2-lector-s3",
        "RoleId": "**************",
        "Arn": "arn:aws:iam::847547470714:role/ec2-lector-s3",
        "CreateDate": "2026-12-01T23:48:42+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "ec2.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        },
        "MaxSessionDuration": 3600,
        "RoleLastUsed": {}
    }
}
```

---

### Paso 13: Contenido de la política en línea `leer-reportes` desde AWS
Comando: `aws iam get-role-policy --role-name ec2-lector-s3 --policy-name leer-reportes`
```json
{
    "RoleName": "ec2-lector-s3",
    "PolicyName": "leer-reportes",
    "PolicyDocument": {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "s3:GetObject"
                ],
                "Resource": "arn:aws:s3:::reportes-camilo-4821/*"
            }
        ]
    }
}
```

---

### Paso 16: Verificación de descripción y etiquetas del rol
Comandos:
- `aws iam get-role --role-name ec2-lector-s3`
```json
{
    "Role": {
        "Path": "/",
        "RoleName": "ec2-lector-s3",
        "RoleId": "***************",
        "Arn": "arn:aws:iam::847547470714:role/ec2-lector-s3",
        "CreateDate": "2026-12-01T23:48:42+00:00",
        "AssumeRolePolicyDocument": {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Effect": "Allow",
                    "Principal": {
                        "Service": "ec2.amazonaws.com"
                    },
                    "Action": "sts:AssumeRole"
                }
            ]
        },
        "Description": "Rol para que EC2 lea reportes",
        "MaxSessionDuration": 3600,
        "Tags": [
            {
                "Key": "semana",
                "Value": "1"
            }
        ]
    }
}
```
- `aws iam list-role-tags --role-name ec2-lector-s3`
```json
{
    "Tags": [
        {
            "Key": "semana",
            "Value": "1"
        }
    ]
}
```

---

### Paso 19: Confirmación del perfil de instancia con el rol incluido
Comando: `aws iam get-instance-profile --instance-profile-name ec2-lector-s3`
```json
{
    "InstanceProfile": {
        "Path": "/",
        "InstanceProfileName": "ec2-lector-s3",
        "InstanceProfileId": "**********",
        "Arn": "arn:aws:iam::847547470714:instance-profile/ec2-lector-s3",
        "CreateDate": "2026-12-02T00:31:01+00:00",
        "Roles": [
            {
                "Path": "/",
                "RoleName": "ec2-lector-s3",
                "RoleId": "****************",
                "Arn": "arn:aws:iam::847547470714:role/ec2-lector-s3",
                "CreateDate": "2026-12-01T23:48:42+00:00",
                "AssumeRolePolicyDocument": {
                    "Version": "2012-10-17",
                    "Statement": [
                        {
                            "Effect": "Allow",
                            "Principal": {
                                "Service": "ec2.amazonaws.com"
                            },
                            "Action": "sts:AssumeRole"
                        }
                    ]
                }
            }
        ]
    }
}
```

---

### Paso 20: Intento de borrar el rol con dependencias activas (`DeleteConflict`)
Comando: `aws iam delete-role --role-name ec2-lector-s3`
```text
aws: [ERROR]: An error occurred (DeleteConflict) when calling the DeleteRole operation: Cannot delete entity, must remove roles from instance profile first.
```

---

## Preguntas de Reflexión

### 1. ¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?
> **Respuesta:**  
> La política de confianza dice **quién** puede asumir el rol, mientras que la política de permisos dice **qué** puede hacer quien lo tenga puesto.  
> - Si solo tuviera la política de confianza (sin permisos), EC2 podría asumir el rol, pero no podría hacer nada con él porque en IAM todo está negado por defecto.  
> - Si solo tuviera la política de permisos (sin política de confianza), nadie podría asumir el rol (de hecho, IAM ni siquiera permite crear un rol sin política de confianza).

### 2. ¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con `aws configure`?
> **Respuesta:**  
> Porque con un rol no hay ninguna llave permanente guardada en la instancia, y lo que recibe son credenciales temporales que se renuevan solas. Si no hay llave permanente almacenada, no hay llave fija que robar o filtrar.

### 3. Con la política `leer-reportes`, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar `reporte.txt`? Explica por qué.
> **Respuesta:**  
> No puede hacer ninguna de las dos acciones. La política `leer-reportes` solo permite `s3:GetObject`, es decir, leer objetos. Listar (`s3:ListBucket`) y borrar (`s3:DeleteObject`) son permisos distintos y no están autorizados en la política.

### 4. En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?
> **Respuesta:**  
> Antes de borrar el rol hay que quitarle todo lo que todavía tiene asociado: sacarlo del perfil de instancia (`remove-role-from-instance-profile`) y borrar su política en línea (`delete-role-policy`). Mientras siga en uso o tenga dependencias, IAM responde `DeleteConflict`.

### 5. Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?
> **Respuesta:**  
> Cambiaría `permisos.json` agregando la acción `s3:PutObject`; la política de confianza (`confianza.json`) no se toca. Se modifica `permisos.json` porque subir archivos es una acción (qué puede hacer el rol) y eso lo define la política de permisos; la política de confianza solo define quién puede asumir el rol, y la entidad sigue siendo la misma (`ec2.amazonaws.com`).
