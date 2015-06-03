##  1. Arquitectura en capas
**Decisión:**
Se utilizará una arquitectura de 3 capas: Presentación, negocio y datos.

**Justificación:**


##  2. Utilizar MVC para la capa de presentación.
**Decisión:**
A lo largo del desarrollo de la aplicacion se pueden presentar cambios en la interfaz de usuario, mantener el código por separado facilitara la localización de errores.Se usara el patron MVC para controlar este apartado.

**Justificación:**
Esto disminuye el esfuerzo que se realizara a la hora de hacer cambios y buscar errores, aumentando los atributos de mantenabilidad de la aplicación.
## 3. Balanceadores de carga

**Decisión:** Se usaran balancedores de carga para manejar las solicitudes que llegan de los usuarios a los servidores

**Justificación:**
Existiran en que momentos la aplicación van a tener una gran cantidad de usuarios al tiempo usando la aplicación, y para que esta siga teniendo un buen
tiempo de respuesta se decidio usar balanceadores de carga.