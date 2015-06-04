# Vista general del sistema

![InterestackArch](http://i.imgur.com/wvlvENe.png)

### Catálogo de Elementos

* Todas las relaciones implican uso (\<\<_use_\>\>).

* **Cliente:** Dispositivo desde  el cual ingresa el usuario (Browser/Aplicación móvil).

* **Módulo Recepción:** Es el módulo con el que el cliente se comunica directamente, quién le envía y/o le solicita información.  

* **Módulo Datos:** Se encarga de administrar todas las operaciones que tengan que ver con la base de datos (consultas, inserciones, etc.).

* **Módulo Actualización:** Cuando ocurre un cambio en la base de datos o el cliente solicita información, este envía la información obtenida desde la base de datos (por el módulo de recepción) al cliente.

* **Base Datos IntereStack:** Base de datos del sistema, sólo accesible a través del Módulo Datos.


### Justificación

...

# Vista de componentes lógicos
![Vista Módulo IntereStack](http://i.imgur.com/mUH9vxJ.png)

### **Catálogo de  Elementos**

* **Capa Presentación:** Contiene el controlador y las vistas que son mostradas al usuario.
    * **Controlador:** Recibe las acciones del usuario y las envía al modelo utilizando REST.
    * **Vista:** Contiene la información que se mostrará al usuario dependiendo de las instrucciones del controlador.

* **Capa Negocio:** Contiene las reglas de negocio y los elementos necesarios para cominucarse con la BD y enviar información al cliente
    * **Modelo:** Recibe la información del controlador y la procesa teniendo en cuenta las reglas de negocio. Tiene permitido usar la capa _Datos_ y, de ser necesario consulta y/o actualiza la BD mediante esta, para después enviar información al cliente a través de _Updater_.
    * **ReglasNegocio:** Contiene todas las reglas de negocio que deben ser tenidas en cuenta antes de realizar cualquier mofificación a la BD.
    * **Updater:** Envía información al cliente que la ha solicitado y actualiza la información de todos los usuarios en caso de que la BD haya sido modificada.

* **Capa Datos:**
    * **Datos:** Recibe las solicitudes del modelo y las ejecuta en la BD, devolviendo al modelo el resultado de la consulta o la confirmación de éxito de una actualización.
    * **IntereStack_BD:** Única base de datos del sistema.


# Vista de interacción

* **Diagrama de secuencia 1**
  ![Inicio de Sesión](http://i.imgur.com/JVP3f2w.png)
  [(Click aquí para ver más grande)](http://i.imgur.com/JVP3f2w.png)
El diagrama explica el funcionamiento del proceso de Inicio de Sesión de un usuario 
de IntereStack ® donde el usuario Interactua con la capa de presentación de la aplicación y hace una petición para el inicio de sesión, luego esto pasa por el controlador de inicio de sesión
* **Diagrama de secuencia 2**
     ![](http://i.imgur.com/6mInqKl.png?1)
  [(Click aquí para ver más grande)](http://i.imgur.com/6mInqKl.png?1)
# Vista de implementación
**_Estructura de Directorios_**

![Estructura de Directorios](http://i.imgur.com/mIvWCaG.png)

**_Diagrama de Despliegue_**

![IntereStack](http://i.imgur.com/qTgSYa8.png)
     En el diagrama se muestra _\<\<HTML View\>\>_ como único componente del _\<\<device\>\>_ lo cual induce a pensar que el _\<\<device\>\>_ es obligatoriamente un navegador, pero al ser una aplicación híbrida (ver [Tipo de Aplicación](https://github.com/andressmateo/IntereStack/wiki/Contexto#tipo-de-aplicaci%C3%B3n) ) la que corre en este _\<\<device\>\>_, este _\<\<HTML View\>\>_ representa la app empaquetada para ese dispositivo en especial (apk,ipa, etc). 

### **Guía de variabilidad**


##Diagrama Componentes y Conectores
![IntereStack_C&C](http://i.imgur.com/MVSCNHI.png)

### **Catálogo de Elementos**

* **Cliente:** Dispositivo desde el cual ingresa el usuario (Browser/Aplicación móvil), envía información al módulo recepción utilizando REST. Recibe información desde el _Módulo Actualización_ que muestra al usuario como resultado de una operación en la _Base Datos IntereStack_.  
* **Módulo Recepción:** Recibe la información que envía el cliente a través de REST; esta comunicación es sincrónica ya que este le retorna al cliente la confirmación de que la informació fue recibida o no correctamente. Después de enviar la información al _Módulo de Datos_ para que este realice la operación indicada (consulta, actualización, etc) envía la respuesta entregada por este al _Módulo Actualización_.   
* **Módulo Actualización:** Recibe información desde el _Módulo de Recepción_, la empaqueta y la envía de manera asíncrónica al cliente.
* **Módulo Datos:** Posee todos las funcioneces necesarias para administrar la BD.
* **Base Datos IntereStack:** Única base de datos del sistema.