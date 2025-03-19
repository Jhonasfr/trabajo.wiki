**Escalabilidad**
El sistema debe ser capaz de manejar un crecimiento en la cantidad de estudiantes sin degradar el rendimiento.

Impacto en la Arquitectura:
Uso de una base de datos relacional (SQLite) con posibilidad de migración a PostgreSQL o MySQL si se incrementan los datos.
Implementación de paginación en consultas para evitar sobrecarga en la base de datos.

**Rendimiento y Optimización**
Las consultas de estudiantes deben ejecutarse en menos de 2 segundos para un conjunto de hasta 500 registros.

Impacto en la Arquitectura:
Uso de índices en la base de datos para mejorar la velocidad de búsqueda y ordenamiento.
Aplicación de caching en datos recurrentes para evitar consultas repetitivas.
Uso de estructuras de datos eficientes (árboles balanceados) para optimizar la búsqueda de estudiantes.

**Mantenibilidad y Modularidad**
El código debe ser fácil de modificar y extender sin afectar otras partes del sistema.

Impacto en la Arquitectura:
Uso del patrón MVC (Modelo-Vista-Controlador) para una mejor separación de responsabilidades.
Aplicación de inyección de dependencias para desacoplar los módulos.
Organización del código en módulos independientes, permitiendo la integración de nuevas funcionalidades sin afectar la estructura actual.

**Seguridad y Control de Acceso**
Solo usuarios autorizados deben poder modificar o eliminar información de los estudiantes.

Impacto en la Arquitectura:
Implementación de CORS para controlar el acceso externo a la API.
Validaciones en entrada de datos para prevenir inyección SQL y otras vulnerabilidades.
Integración futura de JWT para autenticar usuarios antes de modificar información.

**Disponibilidad y Confiabilidad**
El sistema debe garantizar una disponibilidad del 98% para evitar interrupciones.

Impacto en la Arquitectura:
Uso de servidores accesibles externamente (0.0.0.0) para permitir conexiones desde otras computadoras.
Backup automático de la base de datos para evitar pérdida de información.
Logs centralizados para monitoreo y detección de fallos en la API.