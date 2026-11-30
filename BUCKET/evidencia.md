# Preguntas de reflexión — Amazon S3

**Actividad:** Ciclo de vida de un bucket en S3  
**Estudiante:** Leonardo David Jiménez Dager

## 1. ¿Por qué el nombre de tu bucket tuvo que ser distinto al de tus compañeros si cada uno tiene su propia cuenta?

Porque los nombres de los buckets de propósito general que utilizamos deben ser únicos dentro del espacio global compartido de Amazon S3. Aunque cada compañero tenga una cuenta diferente, no podemos utilizar el mismo nombre de bucket dentro de ese espacio.

## 2. El usuario del paso 21 pudo leer un archivo, pero en el paso 22 no pudo ver la lista. ¿Qué acción le faltaba en la política?

Le faltaba el permiso `s3:ListBucket`. La política que creamos solamente permitía `s3:GetObject`, por lo que el usuario podía leer un archivo si conocía su clave, pero no podía listar los objetos del bucket.

## 3. En la política, ¿qué significa el `/*` al final del `Resource`? ¿Qué pasaría si se quitara?

El `/*` indica que el permiso aplica a todos los objetos dentro del bucket. En nuestra práctica utilizamos el siguiente ARN:

```text
arn:aws:s3:::practica-leonardo-4821/*
```

Si quitáramos el `/*`, el ARN haría referencia únicamente al bucket y no a sus objetos. Por lo tanto, el permiso `s3:GetObject` no autorizaría la lectura de los archivos.

## 4. ¿En qué se diferencia compartir un archivo con un enlace temporal de hacer público el bucket?

Un enlace temporal (Presigned URL) permite acceder a un objeto privado durante un tiempo determinado sin modificar los permisos públicos del bucket. En nuestra práctica el enlace tenía una duración de 60 segundos.

En cambio, hacer público un bucket puede permitir el acceso a usuarios no autenticados según los permisos configurados, hasta que estos se modifiquen.

## 5. Según el modelo de responsabilidad compartida, si alguien deja un bucket público con datos de clientes, ¿de quién es la responsabilidad?

Es responsabilidad del cliente de AWS, porque debe configurar correctamente los permisos y proteger los datos que almacena. AWS se encarga de la seguridad de la infraestructura que soporta el servicio, mientras que el cliente es responsable de la seguridad de sus datos y de controlar el acceso a sus recursos.