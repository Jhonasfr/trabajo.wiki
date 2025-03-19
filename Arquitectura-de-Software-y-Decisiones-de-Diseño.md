****1. Introducción****
*  Este documento describe la arquitectura de software para la gestión de estudiantes de un salón de clases. La solución permitirá almacenar, buscar y organizar estudiantes de manera eficiente, garantizando facilidad de uso y mantenimiento.


**2. Estilo Arquitectónico**
Se ha elegido el patrón Modelo-Vista-Controlador (MVC) para estructurar el sistema, asegurando una clara separación de responsabilidades y facilitando su escalabilidad.

* Modelo (M): Representa los datos de los estudiantes y gestiona su almacenamiento en la base de datos.
* Vista (V): Proporciona la interfaz de usuario para interactuar con el sistema.
* Controlador (C): Procesa las solicitudes del usuario, interactúa con el modelo y actualiza la vista.


**3. Tecnologías y Herramientas**
* Backend: Flask (Python)
* Base de Datos: Base de datos SQLite
* Frontend: HTML, CSS, JS
* Despliegue: Servidor local.


**4. Decisiones de Diseño Clave**
* Se utilizará la base SQLite.
* Implementación de búsqueda y ordenamiento eficiente para facilitar la gestión de estudiantes.
* Uso de formularios flask
* Posibilidad de escalar a una API REST con Django REST Framework si se requiere integración con otras plataformas.