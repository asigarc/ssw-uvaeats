# UVaEats — Plataforma Web de Gestión de Pedidos en Cafeterías Universitarias

Aplicación web desarrollada bajo arquitectura **MVC (Modelo-Vista-Controlador)** utilizando **Jakarta EE (Servlets y JSP)** y **JDBC con Pool de Conexiones** para digitalizar la gestión de menús, ofertas y pedidos en las cafeterías de las distintas facultades de la Universidad de Valladolid (UVa).

## Características principales

- **Gestión Multi-Rol:** Control de acceso diferenciado para clientes (estudiantes/personal), empleados de cafetería y administradores.
- **Catálogo Dinámico por Facultad:** Consulta de cafeterías asociadas a cada facultad, platos disponibles, menús del día y ofertas activas.
- **Flujo Completo de Pedidos:** Creación de carrito, tramitación de pedido, historial de pedidos del usuario y actualización de estados por parte del personal de cafetería.
- **Panel de Administración:** Gestión CRUD de facultades, cafeterías, platos, ofertas y cuentas de usuario.

## Stack tecnológico

| Tecnología | Uso |
| :--- | :--- |
| **Java** | Backend y lógica de negocio |
| **Jakarta EE (Servlets, JSP, JSTL)** | Controladores HTTP y vistas dinámicas |
| **JDBC + DataSource (JNDI)** | Persistencia y pool de conexiones (`java:/comp/env/jdbc/bdssw`) |
| **MySQL / MariaDB** | Base de datos relacional (`bdssw`) |
| **HTML5 y CSS3** | Interfaz modularizada por vista |
| **Apache Maven** | Construcción y empaquetado `.war` |
| **Apache Tomcat 10+ / GlassFish** | Servidor de aplicaciones y despliegue |

## Estructura del proyecto

```text
src/main/
├── java/com/uvaeats/proyectossw/
│   ├── bd/          # Gestión del Pool de Conexiones JDBC (ConnectionPool)
│   ├── clasesDB/    # Capa de acceso a datos (DAO)
│   ├── modelo/      # Entidades del dominio (Cafeteria, Pedido, Plato, etc.)
│   └── servlet/     # Controladores HTTP (Svt*)
├── resources/
│   └── META-INF/
│       └── persistence.xml
└── webapp/
    ├── css/         # Hojas de estilo específicas por vista
    ├── imagenes/    # Recursos gráficos
    ├── jsp/         # Vistas dinámicas (cliente y administración)
    ├── META-INF/    # Plantilla de configuración JNDI / DataSource
    │   └── context.xml.example
    └── WEB-INF/
        ├── beans.xml
        └── web.xml  # Descriptor de despliegue
```

## Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/asigarc/ssw-uvaeats
cd ssw-uvaeats
```

### 2. Configurar la base de datos

- Crea una base de datos MySQL llamada `bdssw` e importa el esquema SQL correspondiente.
- Copia el archivo `src/main/webapp/META-INF/context.xml.example` y crea una copia llamada `context.xml` en el mismo directorio (`src/main/webapp/META-INF/`).
- Abre `context.xml` y sustituye `TU_PASSWORD_MYSQL` por la contraseña de tu instalación local de MySQL (puerto por defecto `3306`).
- Comprueba que el recurso JNDI `jdbc/bdssw` coincide con la configuración del pool.

> **Importante:** No subas `context.xml` al repositorio si contiene credenciales personales. Utiliza siempre `context.xml.example` como plantilla.

### 3. Compilar con Maven

```bash
mvn clean package
```

El archivo `.war` generado estará disponible en el directorio `target/`.

### 4. Desplegar la aplicación

- Despliega el archivo `.war` generado en un servidor compatible con Jakarta EE, como **Apache Tomcat 10+** o **GlassFish**, asegurándote de que el driver JDBC de MySQL esté disponible y la configuración JNDI activa.
- Accede desde el navegador a:

```text
http://localhost:8080/ProyectoSSW/
```

## Autores

Proyecto académico desarrollado por **Asier García Anta**, **Víctor González Núñez** e **Izan Jiménez Girón** en la **Universidad de Valladolid (UVa)**.