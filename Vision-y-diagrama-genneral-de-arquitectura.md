**IntereStack - Arquitectura**

![InterestackArch](http://i.imgur.com/wvlvENe.png)

**Catálogo de Elementos**

* Todas las relaciones implican uso (\<\<_use_\>\>).

* **Cliente:** Dispositivo desde  el cual ingresa el usuario (Browser/Aplicación móvil).

* **Módulo Recepción:** Es el módulo con el que el cliente se comunica directamente, quién le envía y/o le solicita información.  

* **Módulo Datos:** se encarga de administrar todas las operaciones que tengan que ver con la base de datos (consultas, inserciones, etc.).

* **Módulo Actualización:** cuando ocurre un cambio en la base de datos o el cliente solicita información, este envía la información obtenida desde la base de datos (por el módulo de recepción) al cliente.

* **Base Datos IntereStack:** base de datos del sistema, sólo accesible a través del Módulo Datos.
