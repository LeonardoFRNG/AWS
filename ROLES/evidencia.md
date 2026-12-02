# Taller de IAM Roles y Permisos en AWS

## 1. ¿Qué diferencia hay entre la política de confianza y la política de permisos? ¿Qué pasaría si el rol tuviera solo una de las dos?

* **Política de confianza (`confianza.json`):** Define **quién** puede asumir el rol (el *Principal*). En este caso, autoriza únicamente al servicio de Amazon EC2 (`ec2.amazonaws.com`) a utilizar el rol mediante la acción `sts:AssumeRole`.
* **Política de permisos (`permisos.json`):** Define **qué acciones** puede realizar quien haya asumido el rol y sobre qué recursos específicos (en este caso, leer objetos con `s3:GetObject` dentro del bucket `reportes-leonardo-0404`).

**¿Qué pasaría si tuviera solo una de las dos?**
* **Solo política de confianza:** La instancia EC2 podría asumir el rol sin problemas, pero **no tendría permiso para hacer nada** en AWS (cualquier petición a S3 u otro servicio devolvería un error de *Access Denied*).
* **Solo política de permisos:** Ningún servicio o usuario tendría autorización para asumir el rol. En la práctica, AWS ni siquiera permite crear un rol sin una política de confianza válida.

---

## 2. ¿Por qué es más seguro que la instancia use un rol en vez de guardar una llave de acceso con `aws configure`?

1. **Credenciales temporales y rotación automática:** Los roles generan credenciales dinámicas a través de AWS STS (*Security Token Service*) que expiran y se renuevan automáticamente cada pocas horas, reduciendo drásticamente el riesgo si llegan a comprometerse.
2. **Sin secretos almacenados en disco:** Al usar `aws configure`, las llaves (`Access Key ID` y `Secret Access Key`) quedan guardadas en texto plano dentro de la instancia (`~/.aws/credentials`), lo que permite que cualquiera con acceso al servidor o al repositorio de código pueda robarlas y usarlas desde fuera de AWS.

---

## 3. Con la política `leer-reportes`, ¿la instancia podrá listar el contenido del bucket? ¿Y borrar `reporte.txt`? Explica por qué.

* **¿Podrá listar el contenido del bucket (`aws s3 ls`)?** **No.** Listar objetos requiere la acción `s3:ListBucket` aplicada directamente sobre el ARN del bucket (`arn:aws:s3:::reportes-leonardo-0404`), y la política actual solo otorga `s3:GetObject` sobre los objetos internos (`/*`).
* **¿Podrá borrar `reporte.txt` (`aws s3 rm`)?** **No.** Eliminar archivos requiere el permiso `s3:DeleteObject`, el cual no está incluido en la lista de acciones permitidas.
* **Explicación:** IAM funciona bajo el principio de **denegación por defecto** (*Implicit Deny*). Todo lo que no esté explícitamente permitido en la política está bloqueado.

---

## 4. En el error del paso 20, ¿qué le falta por hacer antes de poder borrar el rol?

En AWS IAM no se puede eliminar un rol (`delete-role`) mientras tenga recursos o políticas asociadas. Antes de borrarlo, se debe limpiar en este orden:

1. **Quitar el rol del perfil de instancia** (`aws iam remove-role-from-instance-profile`) y eliminar el perfil de instancia (`aws iam delete-instance-profile`), si fue creado para EC2.
2. **Eliminar las políticas en línea (*inline policies*)** adjuntas al rol con `aws iam delete-role-policy` (o desvincular políticas administradas con `aws iam detach-role-policy`).

---

## 5. Si mañana la instancia también necesita subir archivos al bucket, ¿qué cambiarías y en cuál de los dos archivos?

* **Archivo a modificar:** `permisos.json` (la política de permisos, ya que la entidad que asume el rol sigue siendo EC2).
* **Cambio a realizar:** Agregar la acción **`s3:PutObject`** dentro del arreglo `"Action"` para permitir la escritura/subida de archivos al bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "s3:PutObject"
    ],
    "Resource": "arn:aws:s3:::reportes-leonardo-0404/*"
  }]
}
