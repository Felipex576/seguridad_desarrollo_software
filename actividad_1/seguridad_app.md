# Análisis de Seguridad en el Ciclo de Vida del Desarrollo (SDLC) de una Aplicación de Citas Médicas

## 1. Descripción de la aplicación seleccionada

La aplicación seleccionada corresponde a un **Sistema de Citas Médicas**, el cual permite a los pacientes registrarse, iniciar sesión, consultar la disponibilidad de médicos y especialidades, agendar, modificar o cancelar citas médicas. Así mismo, el personal administrativo puede gestionar los horarios de los profesionales de la salud y consultar la agenda de citas.

El sistema está compuesto por una aplicación web conectada a una base de datos donde se almacena la información de pacientes, médicos, horarios e historial de citas.

**Componentes técnicos:**

* **Frontend (app web/móvil):** Consume una API REST.
* **Backend:** Autenticación, gestión de citas y notificaciones.
* **Base de datos relacional:** Almacenan usuarios, historiales básicos de consulta y citas. 

## 2. Identificación de los activos principales

Los activos más importantes de la aplicación son:

| Activo                      | Descripción                                                             |
| --------------------------- | ----------------------------------------------------------------------- |
| Información pacientes PII   | Datos personales, documento de identidad, teléfono, correo electrónico. |
| Credenciales de acceso      | Usuarios y contraseñas de pacientes y administradores.                  |
| Agenda de citas             | Información sobre fechas, horarios y médicos asignados.                 |
| Base de datos               | Almacena toda la información del sistema.                               |
| Servidor web                | Hospeda la aplicación y procesa las solicitudes de los usuarios.        |
| Servicio de notificaciones  | Integración con proveedor externo de SMS/email                          |
| Código fuente app	          | Lógica de negocio, reglas de autorización                               |

## 3. Diagrama simple de la arquitectura

El diagrama representa una arquitectura simple de tres capas para un **Sistema de Citas Médicas**, en la que se identifican los actores principales, la interfaz de usuario, los servicios del sistema y la base de datos.

En la capa de presentación se encuentra el **Frontend**, implementado como una aplicación web o móvil. Esta es la interfaz mediante la cual interactúan los dos actores del sistema: el **Paciente**, quien puede iniciar sesión, consultar información y gestionar sus citas médicas, y el **Administrador**, encargado de administrar la información relacionada con el sistema, como la gestión de citas y otros procesos administrativos.

La capa de lógica de negocio corresponde al **Backend**, el cual está dividido en tres módulos principales:

* **Autenticación:** Administra el inicio de sesión, la validación de credenciales y el control de acceso de los usuarios.
* **Gestión de Citas:** Procesa las operaciones relacionadas con la creación, consulta, modificación y cancelación de citas médicas.
* **Notificaciones:** Se encarga del envío de recordatorios, confirmaciones y otras comunicaciones dirigidas a los usuarios del sistema.

El Frontend se comunica con cada uno de estos módulos para atender las solicitudes realizadas por los usuarios.

Finalmente, la **Base de Datos** constituye la capa de persistencia del sistema. Los módulos del Backend acceden a ella para almacenar y recuperar la información necesaria, como los datos de usuarios, credenciales de acceso, citas médicas y registros relacionados con las notificaciones.

![alt text](Diagrama/arquitectura.png)

## 4. Principales riesgos de seguridad identificados

### Riesgo 1. Acceso no autorizado a información médica

Si un atacante obtiene las credenciales de un usuario o explota vulnerabilidades de autenticación, podría acceder a datos personales y médicos de los pacientes. Si los datos no viajan cifrados o no se almacenan cifrados en la base de datos, un atacante que intercepte tráfico o acceda al servidor podría leer información médica confidencial.

**Impacto**

* Violación de la privacidad.
* Incumplimiento de normativas de protección de datos.
* Pérdida de confianza por parte de los usuarios.


### Riesgo 2. Ataques de Inyección SQL

Si la aplicación no valida correctamente los datos ingresados por el usuario, un atacante podría ejecutar consultas SQL maliciosas en formularios de login, búsqueda de médicos o registro de citas para leer, modificar o eliminar información de la base de datos.

**Impacto**

* Robo de información.
* Eliminación de registros.
* Manipulación de citas médicas.


### Riesgo 3. Ataques de Denegación de Servicio (DoS)

Un atacante puede enviar múltiples solicitudes al servidor hasta saturarlo e impedir que los pacientes puedan reservar citas.

**Impacto**

* Interrupción del servicio.
* Pérdidas operativas.
* Mala experiencia para los usuarios.

### Riesgo 4. Falta de monitoreo y registro de eventos

Sin logs centralizados ni alertas, un incidente (accesos anómalos a historiales médicos) podría pasar inadvertido durante mucho tiempo.


## 5. Controles de seguridad propuestos

| Riesgo               | Control de seguridad                                                        | 
| -------------------- | --------------------------------------------------------------------------- | 
| Acceso no autorizado | Autenticación multifactor (MFA), contraseñas seguras y control de sesiones  | 
| Inyección SQL        | Consultas parametrizadas, validación de entradas y uso de ORM               | 
| DoS                  | Firewall, limitación de solicitudes (Rate Limiting) y monitoreo del tráfico | 
| Robo de información  | Cifrado mediante HTTPS y cifrado de datos en transito y reposo              | 
| Pérdida de datos     | Copias de seguridad periódicas y plan de recuperación                       |
| Falta de monitoreo   | Logging centralizado, alertas ante accesos anómalos, auditoría              |


## 6. Relación de los controles con las fases del SDLC

**a. Planeación** 

* Definir requisitos de seguridad y privacidad desde el inicio.
* Clasificar los activos según sensibilidad.
* Identificar requisitos regulatorios aplicables (protección de datos personales y de salud).
* Modelado de amenazas inicial a alto nivel 

**b. Diseño** 

* Diseño de arquitectura segura, segmentación entre frontend, API y base de datos.
* Diseño del modelo de control de acceso (RBAC) y de la estrategia de cifrado.
* Modelado de amenazas detallado sobre el diagrama de arquitectura.
* Diseño de la gestión de secretos y llaves de cifrado.

**c. Desarrollo/Implementación** 

* Codificación segura: uso de consultas parametrizadas, validación de entradas, escape de salidas.
* Implementación de autenticación fuerte (hashing de contraseñas, MFA).
* Revisión de código por pares enfocada en seguridad y seguimiento de buenas practicas.
* Uso de librerías actualizadas y gestión de dependencias.

**d. Pruebas**

* Pruebas de penetración, análisis de vulnerabilidades, pruebas funcionales de autenticación y escaneo de seguridad.
* Pruebas estáticas de seguridad del código.
* Pruebas dinámicas de la aplicación en ejecución (DAST).
* Pruebas de resistencia a fuerza bruta y validación del rate limiting.

**e. Despliegue**

* Configuración segura de servidores cloud, certificados SSL/TLS, firewall y monitoreo inicial.
* Escaneo de vulnerabilidades previo al paso a producción.
* Gestión segura de secretos y variables de entorno en el ambiente productivo.

**f. Mantenimiento**

* Actualización de software, aplicación de parches, monitoreo continuo, auditorías de seguridad y copias de respaldo.
* Alertas ante eventos sospechosos.
* Backups cifrados y pruebas de recuperación ante desastres.


## 7. Conclusiones personales

El desarrollo seguro de software debe formar parte de todas las fases del ciclo de vida del desarrollo (SDLC) y no limitarse únicamente a la etapa de pruebas o una fase final. Incorporar controles de seguridad desde la planificación permite reducir costos de corrección y disminuir la probabilidad de incidentes.

En el caso de un sistema de citas médicas, la protección de los datos personales y la disponibilidad del servicio son aspectos fundamentales, debido a que se maneja información sensible y el sistema debe estar accesible para pacientes y personal médico.

Finalmente, la implementación de buenas prácticas como la autenticación multifactor, el cifrado de la información, la validación de datos, las pruebas de seguridad y el monitoreo continuo fortalece significativamente la seguridad de la aplicación y contribuye a garantizar la confidencialidad, integridad y disponibilidad de la información.
