# Análisis de vulnerabilidades y explotación en OWASP Juice Shop

---

| **Título del Trabajo** | Análisis de vulnerabilidades OWASP Top 10 y explotación en OWASP Juice Shop |
| :--- | :--- |
| **Asignatura / Módulo** | Seguridad en Desarrollo de Software |
| **Autor** | Luis Felipe Clavijo Acuña |
| **Fecha de Realización** | 15 de Agosto de 2026 |

---

## Tabla de contenido

- [1. Introducción](#1-introducción)
- [2. Descripción de la aplicación utilizada](#2-descripción-de-la-aplicación-utilizada)
  - [2.1. Arquitectura técnica de Juice Shop](#21-arquitectura-técnica-de-juice-shop)
- [3. Vulnerabilidades seleccionadas y relación con OWASP Top 10](#3-vulnerabilidades-seleccionadas-y-relación-con-owasp-top-10)
  - [3.1. Tabla resumen de vulnerabilidades seleccionadas](#31-tabla-resumen-de-vulnerabilidades-seleccionadas)
- [4. Paso a paso de explotación (sin herramientas externas)](#4-paso-a-paso-de-explotación-sin-herramientas-externas)
  - [4.1 Vulnerabilidad 1: inyección SQL (authentication bypass)](#41-vulnerabilidad-1-inyección-sql-authentication-bypass)
    - [4.1.1. Procedimiento de explotación paso a paso](#411-procedimiento-de-explotación-paso-a-paso)
  - [4.2 Vulnerabilidad 2: control de acceso deficiente (broken access control)](#42-vulnerabilidad-2-control-de-acceso-deficiente-broken-access-control)
    - [4.2.1. Acceso no autorizado al panel de administración](#421-acceso-no-autorizado-al-panel-de-administración)
- [5. Análisis de funcionamiento y causa raíz](#5-análisis-de-funcionamiento-y-causa-raíz)
  - [5.1 Causa raíz de la inyección SQL](#51-causa-raíz-de-la-inyección-sql)
    - [5.1.1 Explicación técnica del manejo de la sintaxis](#511-explicación-técnica-del-manejo-de-la-sintaxis)
  - [5.2 Causa raíz del control de acceso deficiente](#52-causa-raíz-del-control-de-acceso-deficiente)
- [6. Medidas de mitigación y recomendaciones OWASP](#6-medidas-de-mitigación-y-recomendaciones-owasp)
  - [6.1 Mitigación de la inyección SQL](#61-mitigación-de-la-inyección-sql)
    - [6.1.1. Consultas parametrizadas y consultas preparadas (prepared statements)](#611-consultas-parametrizadas-y-consultas-preparadas-prepared-statements)
    - [6.1.2. Validación y sanitización de entradas](#612-validación-y-sanitización-de-entradas)
  - [6.2 Mitigación del control de acceso deficiente](#62-mitigación-del-control-de-acceso-deficiente)
    - [6.2.1. Verificación de autorización estricta en el backend (server-side enforcement)](#621-verificación-de-autorización-estricta-en-el-backend-server-side-enforcement)
    - [6.2.2. Denegación por defecto (deny by default)](#622-denegación-por-defecto-deny-by-default)
- [7. Conclusiones](#7-conclusiones)

---

## 1. Introducción

La seguridad en las aplicaciones web se ha convertido en una prioridad estratégica para las organizaciones debido al incremento constante de ciberataques orientados a explotar debilidades en la lógica de negocio, el control de acceso y el manejo de datos de entrada. El marco de referencia OWASP Top 10 recopila y categoriza los riesgos de seguridad más críticos que afectan a las aplicaciones web modernas, sirviendo como guía fundamental para desarrolladores, auditores y especialistas en ciberseguridad.

El presente documento tiene como objetivo evaluar y documentar dos (2) vulnerabilidades pertenecientes al OWASP Top 10 (2025) presentes en la aplicación vulnerable OWASP Juice Shop. Se analiza el funcionamiento técnico de cada una, la causa raíz que permite su existencia, un procedimiento paso a paso para su explotación utilizando únicamente el navegador web (sin requerir herramientas externas de interceptación o escaneo), y se proponen las medidas de mitigación correspondientes basadas en los estándares y recomendaciones oficiales de OWASP.

---

## 2. Descripción de la aplicación utilizada

**OWASP Juice Shop** es una aplicación web deliberadamente insegura desarrollada por la Fundación OWASP con fines educativos, de entrenamiento en hacking ético y concienciación en desarrollo seguro. 

La aplicación simula una tienda de comercio electrónico(e-commerce) moderna dedicada a la venta de jugos y productos relacionados con frutas.

### 2.1. Arquitectura técnica de Juice Shop
* **Frontend:** Desarrollado como una aplicación de página única (*Single Page Application* - SPA) utilizando **Angular** y **Material Design**.
* **Backend:** Implementado en **Node.js** con el *framework* **Express.js**, exponiendo una arquitectura de servicios **API REST**.
* **Base de datos:** Utiliza **SQLite** junto con el ORM **Sequelize** para el almacenamiento de usuarios, productos, opiniones, carritos de compra y transacciones.
* **Mecanismos de autenticación:** Tokens de acceso basados en **JSON Web Tokens (JWT)**.

Debido a su diseño técnico, Juice Shop abarca vulnerabilidades de casi todas las categorías del OWASP Top 10, lo que la convierte en el entorno ideal para demostrar cómo fallas comunes de codificación pueden derivar en compromisos totales de la seguridad de una plataforma web.

---

## 3. Vulnerabilidades seleccionadas y relación con OWASP Top 10

Para el desarrollo de este análisis se seleccionaron dos vulnerabilidades críticas que afectan directamente la confidencialidad, integridad y autorización dentro de la plataforma:

```mermaid
graph TD
    A["OWASP Top 10 (2025)"] --> B["A05:2025 - Injection (Inyección SQL)"]
    A --> C["A01:2025 - Broken Access Control (Control de Acceso Deficiente)"]
    B --> D["Bypass de Autenticación en Login"]
    C --> E["Acceso a Panel de Administración"]
```

### 3.1. Tabla resumen de vulnerabilidades seleccionadas

| Vulnerabilidad | Categoría OWASP Top 10 (2025) | Vector de Ataque Principal | Impacto Principal |
| :--- | :--- | :--- | :--- |
| **Inyección SQL (SQL Injection - Authentication Bypass)** | **A05:2025 – Injection** | Campo de correo en el formulario de Login | Bypass de autenticación y suplantación de la cuenta de Administrador |
| **Control de Acceso Deficiente (Broken Access Control)** | **A01:2025 – Broken Access Control** | Manipulación directa de URLs de la SPA y rutas de directorios | Acceso no autorizado al panel administrativo |

---

## 4. Paso a paso de explotación (sin herramientas externas)

Una de las ventajas de las fallas seleccionadas es que pueden ser descubiertas y explotadas directamente desde la interfaz del usuario utilizando exclusivamente un **navegador web estándar** (Google Chrome, Firefox o Edge).

### 4.1 Vulnerabilidad 1: inyección SQL (authentication bypass)

**A05:2025 – Injection:** Iniciar sesión en la plataforma como el usuario Administrador sin conocer su contraseña o correo ni poseer credenciales válidas.

#### 4.1.1. Procedimiento de explotación paso a paso:

1. **Acceso a la plataforma:** Navegar a la URL de la aplicación: `https://juice-shop.herokuapp.com/` 

2. **Navegación al formulario de inicio de sesión:** Hacer clic en el menú superior derecho en **Account** y seleccionar la opción **Login** para dirigirse a la vista `/#/login`.

3. **Construcción e inserción del payload de inyección SQL:**
   En el campo de texto **Email**, ingresar el siguiente *payload* SQL:
   ```sql
   ' OR 1=1--
   ```
   *(Alternativamente se puede utilizar `' OR '1'='1`).*

4. **Completar datos secundarios:**
   En el campo **Password**, ingresar cualquier texto arbitrario (por ejemplo, `admin123`).

    ![alt text](imagenes/login.png)

5. **Ejecutar la solicitud:**
   Hacer clic en el botón **Log in**.

6. **Resultado obtenido:**
   La aplicación no valida ni parametrizar el texto ingresado. La consulta resultante altera la lógica SQL del servidor y autentica automáticamente la sesión bajo el primer usuario de la tabla de la base de datos, el cual corresponde a `admin@juice-sh.op`. 
   
   Al recargar la interfaz, el menú muestra el perfil de **Admin**, confirmando el *bypass* exitoso de la autenticación y otorgando acceso completo con privilegios administrativos a la tienda.

    ![alt text](imagenes/logged.png)

---

### 4.2 Vulnerabilidad 2: control de acceso deficiente (broken access control)

**A01:2025 – Broken Access Control:** Acceder a secciones administrativas protegidas y descargar documentación interna confidencial sin autenticación.

#### 4.2.1. Acceso no autorizado al panel de administración

1. **Acceso sin autenticar:** Luego de iniciar sesión como administrador, dar clic derecho, inspeccionar elemento. Se abre una ventana, ir a la pestaña *sources*. Ubicar y seleccionar el archivo **main.js**. Dar Ctrl + F para buscar en el archivo: *admin*. 
    Buscar:
    ```text
    path: 'administration'
    ```
    
    Esto es una ruta, parte de una URL. Allí podrá identificar más paths disponibles del sitio web.

    ![alt text](<imagenes/sources.png>)


2. **Manipulación directa de la URL:** En la barra de direcciones del navegador, modificar el parámetro de ruta hash cambiando `/#/login` o `/#/search` por:
   ```text
   https://juice-shop.herokuapp.com/#/administration
   ```

3. **Resultado obtenido:**
   El *router* de la aplicación cliente en Angular no restringe la renderización del componente al no verificar el estado de la sesión en el servidor. La interfaz despliega la vista **Administration**, listando todos los usuarios registrados en el sistema, sus correos electrónicos, contraseñas en hash y sus respectivos roles.

    ![alt text](<imagenes/admin.png>)

---

## 5. Análisis de funcionamiento y causa raíz

### 5.1 Causa raíz de la inyección SQL

La vulnerabilidad de Inyección SQL ocurre en el lado del servidor dentro de la ruta de autenticación (`routes/login.js`). 

#### 5.1.1 Explicación técnica del manejo de la sintaxis:
1. El usuario ingresa en el campo `email`: `' OR 1=1--`.
2. La consulta evaluada dinámicamente por la base de datos SQLite se transforma en:
   ```sql
   SELECT * FROM Users WHERE email = '' OR 1=1--' AND password = '...' AND deletedAt IS NULL
   ```
3. La comilla inicial `'` cierra la cadena de texto del parámetro `email`.
4. La condición `OR 1=1` siempre evalúa como **Verdadero** (`TRUE`).
5. Los dos guiones `--` representan el inicio de un comentario en SQL, anulando completamente el resto de la sentencia (la verificación de la contraseña `AND password = ...`).
6. La base de datos retorna el primer registro que cumple la condición, correspondiente al usuario con `id = 1` (Administrador).


### 5.2 Causa raíz del control de acceso deficiente

El Control de Acceso Deficiente en OWASP Juice Shop ocurre debido a dos factores estructurales en la arquitectura de la aplicación:

1. **Dependencia exclusiva de controles en el frontend (client-side security):**
   Las rutas dentro de la aplicación Angular (`/#/administration`) no aplican *guards* de navegación adecuados que validen el token JWT antes de renderizar la vista. Incluso cuando el cliente oculta botones administrativos en el menú, la lógica no se exige en el backend. Los endpoints que suministran la información (`/rest/admin/registered-users`) no validan el rol de administrador del solicitante mediante middleware de autorización.

---

## 6. Medidas de mitigación y recomendaciones OWASP

Para remediar las vulnerabilidades analizadas, se deben aplicar las recomendaciones de desarrollo seguro de OWASP (*OWASP Proactive Controls* y *Cheat Sheet Series*).


### 6.1 Mitigación de la inyección SQL

Nunca concatenar datos de origen no confiable directamente dentro de sentencias de comandos o consultas de base de datos.

#### 6.1.1. Consultas parametrizadas y consultas preparadas (prepared statements)
Se deben utilizar los mecanismos nativos de parametrización del ORM (Sequelize) o sentencias preparadas. Los parámetros son tratados por el motor de base de datos como datos literales y jamás como código ejecutable.

```javascript
// CÓDIGO SEGURO (Uso de consultas parametrizadas en Sequelize)
models.User.findOne({
  where: {
    email: req.body.email,
    password: security.hash(req.body.password)
  }
}).then(user => {
  // Procesar inicio de sesión
});
```

En caso de requerir consultas SQL nativas (`sequelize.query`), se deben emplear marcadores de posición (*placeholders*):

```javascript
// CÓDIGO SEGURO (Consultas SQL nativas con marcadores de posición)
models.sequelize.query(
  'SELECT * FROM Users WHERE email = :email AND password = :password AND deletedAt IS NULL',
  {
    replacements: { 
      email: req.body.email, 
      password: security.hash(req.body.password) 
    },
    type: models.sequelize.QueryTypes.SELECT
  }
);
```

#### 6.1.2. Validación y sanitización de entradas
Implementar esquemas de validación estrictos en el backend mediante librerías como `express-validator` o `Joi` para verificar que el correo ingresado cumpla con un formato estructurado de email válido antes de procesar cualquier consulta.

---

### 6.2 Mitigación del control de acceso deficiente

#### 6.2.1. Verificación de autorización estricta en el backend (server-side enforcement)
La seguridad NUNCA debe depender del cliente (Single Page Application). Todos los endpoints de la API REST deben validar el token JWT y comprobar que el rol del usuario contenga los permisos adecuados mediante middlewares de control de acceso basado en roles (RBAC).

```javascript
// CÓDIGO SEGURO (Middleware de autorización en Express.js)
const verifyAdminRole = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1];
  const decoded = jwt.verify(token, process.env.JWT_SECRET);
  
  if (decoded && decoded.data.role === 'admin') {
    next(); // Permitir acceso
  } else {
    res.status(403).json({ error: 'Acceso denegado: Se requieren privilegios de Administrador' });
  }
};

// Aplicación del middleware en la ruta protegida
app.get('/rest/admin/registered-users', verifyAdminRole, adminController.getUsers);
```

#### 6.2.2. Denegación por defecto (deny by default)
Configurar el enrutador del backend para que requiera autenticación y permisos explícitos en todas las rutas, denegando el acceso a menos que exista una regla específica que lo permita públicamente.

---

## 7. Conclusiones

El ejercicio práctico sobre OWASP Juice Shop demuestra la relevancia y vigencia de las categorías **A05:2025-Injection** y **A01:2025-Broken Access Control**. Estas fallas continúan siendo vectores primarios de ataque en aplicaciones web debido a malas prácticas comunes durante la fase de codificación. La capacidad de realizar un bypass de autenticación o acceder a información confidencial directamente desde la interfaz del navegador evidencia que las vulnerabilidades críticas no siempre requieren herramientas complejas de ciberseguridad. Un atacante únicamente necesita comprender el funcionamiento del protocolo HTTP, la estructura de la base de datos o el enrutamiento de la aplicación para comprometer el sistema. La implementación de medidas de mitigación como consultas parametrizadas, control de acceso basado en roles (RBAC), el principio de mínimo privilegio y la validación de entradas permite erradicar estas vulnerabilidades de manera efectiva, reduciendo sustancialmente los riesgos y costos asociados a remediar fallas en entornos de producción.

---
