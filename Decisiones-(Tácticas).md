##  1. Arquitectura en capas
**Decisión:**
Se utilizará una arquitectura de 3 capas: Presentación, negocio y datos.

**Justificación:**


##  2. Utilizar MVC para la capa de presentación.
**Decisión:**
A lo largo del desarrollo de la aplicacion se pueden presentar cambios en la interfaz de usuario, mantener el código por separado facilitara la localización de errores.Se usara el patron MVC para controlar este apartado.

**Justificación:**
Esto disminuye el esfuerzo que se realizara a la hora de hacer cambios y buscar errores, aumentando los atributos de mantenabilidad de la aplicación.


## 3. Sistema de Notificaciones
**Decisión:** Se enviaran notificaciones a los usuarios sobre diferentes eventos que puedan suceder en el grupo (Programación de una reunión,Cambio en los horarios)

**Justificación:**
Los estudiantes necesitan poder estar al tanto de cualquier cambio en alguno de los grupos de estudio, esto hace parte del cumplimiento del requisito de usabilidad