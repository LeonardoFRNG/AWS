## Preguntas de reflexión

1. ¿Qué podía hacer el usuario justo después de crearlo, antes de adjuntarle una política? ¿Por qué?

El usuario no podía realizar operaciones sobre los recursos de AWS porque no tenía ninguna política de permisos asignada. Esto se debe a que IAM aplica la denegación implícita, es decir, toda acción está denegada por defecto hasta que se autorice mediante una política.

2. En el error del paso 13, ¿qué tres datos te dice el mensaje?

El mensaje de error nos indica:
- Usuario: lector-leonardo, quien intentó realizar la operación.
- Acción: iam:ListUsers, que corresponde a listar los usuarios de IAM.
- Motivo: ninguna política de identidad le concede permiso para realizar esa acción.
3. ¿Por qué cambió el Arn al renombrar el usuario?

Porque el ARN contiene el nombre del usuario como parte de su estructura. Al cambiar el nombre de dev-leonardo a lector-leonardo, también cambió su ARN. Sin embargo, su UserId se mantuvo igual porque sigue siendo el mismo usuario.

4. ¿Por qué AWS obliga a borrar las llaves antes de borrar el usuario?

Porque las llaves de acceso son credenciales asociadas directamente al usuario. AWS exige eliminarlas antes de borrar el usuario mediante la CLI para evitar que queden credenciales asociadas a una identidad eliminada y garantizar una eliminación correcta y segura.

5. ¿Qué pasaría si le hubieras dado AdministratorAccess en vez de solo lectura? ¿En qué caso real estaría justificado?

El usuario tendría permisos administrativos sobre prácticamente todos los servicios y recursos de AWS, siempre que no existan otras restricciones. Podría crear, modificar y eliminar recursos, administrar usuarios y realizar acciones que podrían generar costos.

Estaría justificado para un administrador de infraestructura en la nube que necesite gestionar toda la cuenta. Sin embargo, siempre es recomendable aplicar el principio de menor privilegio y otorgar únicamente los permisos necesarios para cumplir con sus responsabilidades.
Conclusión
Con esta actividad aprendí a gestionar el ciclo de vida de un usuario IAM mediante AWS CLI, desde su creación hasta su eliminación. También comprendí la importancia de las políticas de seguridad, el principio de menor privilegio y la diferencia entre autenticación y autorización. Además, pude comprobar de manera práctica cómo AWS permite o deniega acciones dependiendo de los permisos asignados a cada usuario.