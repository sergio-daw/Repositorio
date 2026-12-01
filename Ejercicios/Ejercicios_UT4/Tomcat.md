# Servidor de aplicaciones Apache Tomcat

**Despliegue de Aplicaciones Web** · Sergio Segoviano Gálvez · 2º DAW · IES Juan Bosco

## Índice

1. [Investigación](#investigación)
    1. [Qué es Tomcat](#qué-es-tomcat)
    2. [Catalina](#catalina)
    3. [Coyote](#coyote)
    4. [Jasper](#jasper)
    5. [Manager y Host Manager](#manager-y-host-manager)
    6. [Estructura básica de directorios](#estructura-básica-de-directorios)
    7. [Flujo interno de funcionamiento](#flujo-interno-de-funcionamiento)
2. [Implementación](#implementación)
    1. [Comprobación de los puertos](#comprobación-de-los-puertos)
    2. [Instalación de Java](#instalación-de-java)
    3. [Instalación de Tomcat](#instalación-de-tomcat)
    4. [Ubicación de los directorios en Ubuntu](#ubicación-de-los-directorios-en-ubuntu)
    5. [Cambio de puerto](#cambio-de-puerto)
    6. [Usuario de administración](#usuario-de-administración)
    7. [Aplicación de los cambios](#aplicación-de-los-cambios)
3. [Verificación](#verificación)
    1. [Página de inicio](#página-de-inicio)
    2. [Manager y Host Manager](#manager-y-host-manager-1)
    3. [Despliegue de una página JSP](#despliegue-de-una-página-jsp)
4. [Resumen de los componentes](#resumen-de-los-componentes)
5. [Problemas surgidos](#problemas-surgidos)
6. [Banco de pruebas](#banco-de-pruebas)
7. [Conclusiones](#conclusiones)
8. [Bibliografía](#bibliografía)

## Investigación

### Qué es Tomcat

Apache Tomcat es un **servidor de aplicaciones Java** de código abierto desarrollado por la Apache Software Foundation. Implementa las especificaciones de Jakarta EE para **Servlets** y **JSP** (JavaServer Pages), es decir, ejecuta aplicaciones web escritas en Java. También incluye su propio servidor HTTP, por lo que puede funcionar solo o detrás de un servidor web como Apache o Nginx, que hace de proxy inverso.

A diferencia de Apache HTTP Server o Nginx, que sirven sobre todo ficheros estáticos, Tomcat ejecuta código Java en el servidor para generar las respuestas.

| Versión | Especificación Servlet | Java mínimo | Paquetes |
| --- | --- | --- | --- |
| Tomcat 9 | Servlet 4.0 | Java 8 | `javax.*` |
| Tomcat 10.1 | Servlet 6.0 | Java 11 | `jakarta.*` |
| Tomcat 11 | Servlet 6.1 | Java 17 | `jakarta.*` |

En Ubuntu 24.04 la versión disponible en los repositorios es la **10.1** (paquete `tomcat10`).

Tomcat está formado por varios componentes, cada uno con una función:

### Catalina

Catalina es el **contenedor de servlets**, el núcleo de Tomcat. Se encarga de cargar las aplicaciones, crear y destruir los servlets (su ciclo de vida: `init()`, `service()` y `destroy()`), gestionar las sesiones y aplicar la seguridad.

Organiza el servidor en una jerarquía de contenedores, definida en `conf/server.xml`:

| Elemento | Función |
| --- | --- |
| **Server** | Representa la instancia completa de Tomcat. Escucha en el puerto 8005 la orden de apagado. |
| **Service** | Agrupa uno o varios conectores con un único Engine. |
| **Engine** | Motor que recibe todas las peticiones de los conectores y las reparte entre los Host. En la configuración se llama `Catalina`. |
| **Host** | Host virtual, equivalente a un VirtualHost de Apache. El de por defecto es `localhost`, con la carpeta `webapps`. |
| **Context** | Cada aplicación web desplegada, identificada por su ruta (por ejemplo, `/manager`). |
| **Wrapper** | Cada servlet concreto dentro de una aplicación. |

El script `catalina.sh` (en `bin/`) es el que arranca y para este componente.

### Coyote

Coyote es el **conector**: la parte que se comunica con los clientes. Escucha en un puerto TCP, recibe las peticiones, las convierte en objetos Java (`Request` y `Response`) y se las entrega a Catalina. Cuando Catalina termina, Coyote envía la respuesta al cliente.

Admite varios protocolos, y cada uno se configura con un elemento `<Connector>` en `server.xml`:

| Conector | Puerto por defecto | Uso |
| --- | --- | --- |
| HTTP/1.1 | 8080 | Peticiones directas de los navegadores |
| HTTPS (HTTP/1.1 con TLS) | 8443 | Peticiones cifradas (desactivado por defecto) |
| AJP | 8009 | Comunicación con un servidor web delante, como Apache con `mod_proxy_ajp` (desactivado por defecto) |

### Jasper

Jasper es el **motor de JSP**. Una página JSP es HTML con código Java incrustado. La primera vez que se pide, Jasper:

1. Traduce el `.jsp` a un servlet en código Java (`.java`).
2. Lo compila a bytecode (`.class`).
3. Se lo pasa a Catalina para que lo ejecute como cualquier otro servlet.

El código generado se guarda en el directorio `work/`. En las siguientes peticiones se usa directamente la clase compilada, y si la página cambia, Jasper la vuelve a compilar.

### Manager y Host Manager

Son dos **aplicaciones web de administración** que vienen con Tomcat y se despliegan en `webapps`:

| Aplicación | Ruta | Para qué sirve | Rol necesario |
| --- | --- | --- | --- |
| **Manager** | `/manager/html` | Listar las aplicaciones, desplegar ficheros `.war`, arrancar, parar, recargar y eliminar aplicaciones, y ver el estado del servidor | `manager-gui` |
| **Host Manager** | `/host-manager/html` | Crear, arrancar, parar y eliminar hosts virtuales sin editar `server.xml` | `admin-gui` |

Por seguridad, no tienen ningún usuario configurado: hay que crearlo en `conf/tomcat-users.xml`. Además, por defecto solo se puede acceder a ellas desde la propia máquina (`127.0.0.1`).

### Estructura básica de directorios

En la instalación descargada de la web oficial, todo está dentro de una carpeta, llamada `CATALINA_HOME`:

| Directorio | Contenido |
| --- | --- |
| `bin/` | Scripts de arranque y parada: `startup.sh`, `shutdown.sh`, `catalina.sh`, `version.sh` |
| `conf/` | Configuración: `server.xml` (conectores y contenedores), `web.xml` (configuración común a todas las aplicaciones), `tomcat-users.xml` (usuarios y roles), `context.xml` |
| `webapps/` | Aplicaciones desplegadas, como ficheros `.war` o como carpetas: `ROOT`, `manager`, `host-manager`… |
| `lib/` | Librerías `.jar` comunes a todas las aplicaciones: la API de Servlet, Jasper, Coyote, y los drivers JDBC que se añadan |
| `logs/` | Registros: `catalina.log`, `localhost.log`, `localhost_access_log` |
| `work/` | Ficheros temporales, como los servlets que genera Jasper a partir de los JSP |
| `temp/` | Ficheros temporales de la JVM |

El paquete de Ubuntu reparte estas carpetas por el sistema siguiendo el estándar de Linux. En el apartado [Ubicación de los directorios en Ubuntu](#ubicación-de-los-directorios-en-ubuntu) se ve dónde queda cada una.

### Flujo interno de funcionamiento

**Recepción de peticiones.** Un navegador pide, por ejemplo, `http://localhost:8080/miapp/hola`. El conector Coyote, que escucha en el 8080, acepta la conexión, lee la petición HTTP y crea los objetos `Request` y `Response`.

**Contenedores.** Coyote entrega la petición al Engine de Catalina, y la petición va bajando por la jerarquía:

```
Navegador → Coyote (puerto 8080) → Engine "Catalina" → Host "localhost" → Context "/miapp" → Wrapper (servlet "hola")
```

- El **Engine** elige el Host según el nombre de dominio de la petición.
- El **Host** elige el Context según la primera parte de la ruta (`/miapp`).
- El **Context** elige el servlet según el mapeo de URL de la aplicación (`web.xml` o anotaciones `@WebServlet`). Si la ruta es un `.jsp`, el servlet que la atiende es el de Jasper, que la compila si hace falta.
- El servlet genera la respuesta, que vuelve por el mismo camino hasta Coyote y de ahí al navegador.

**Despliegue de aplicaciones.** Una aplicación Java se empaqueta en un fichero **WAR** (*Web Application Archive*), que contiene las clases, las librerías, las páginas y el descriptor `WEB-INF/web.xml`. Se puede desplegar de varias formas:

- Copiando el `.war` o la carpeta de la aplicación en `webapps`. Como el Host tiene activado `autoDeploy`, Tomcat lo detecta, lo descomprime y crea un Context cuya ruta es el nombre del fichero (`miapp.war` → `/miapp`).
- Subiendo el `.war` desde la aplicación Manager.
- Con un fichero de contexto XML en `conf/Catalina/localhost/`.

La carpeta `ROOT` es especial: se sirve en la raíz (`/`).

## Implementación

Se ha hecho en la misma máquina virtual de las prácticas anteriores: Ubuntu 24.04 LTS en VirtualBox. En ella ya funcionan Apache (puertos 80 y 443), Nginx (puerto 8082) y dos contenedores de Docker (puertos 8080 y 8081).

> **Pendiente:** completar con las capturas y los resultados obtenidos en la máquina virtual.

### Comprobación de los puertos

```bash
sudo ss -tlnp | grep -E ':80 |:443|:808'
```

<!-- Captura 1 -->
![Puertos ocupados antes de instalar Tomcat](capturas_tomcat/1.png)

### Instalación de Java

Tomcat 10.1 necesita Java 11 o superior. Se instala el JDK por defecto de Ubuntu:

```bash
sudo apt update
sudo apt install -y default-jdk
java -version
```

<!-- Captura 2 -->
![Versión de Java](capturas_tomcat/2.png)

### Instalación de Tomcat

Se instalan `tomcat10`, que crea el servicio del sistema, y `tomcat10-admin`, que contiene las aplicaciones Manager y Host Manager. El contenedor `appserver` usa el puerto 8080, el mismo que Tomcat trae por defecto, así que se para antes de instalar:

```bash
docker stop appserver
sudo apt install -y tomcat10 tomcat10-admin
sudo systemctl status tomcat10
```

<!-- Capturas 3 y 4 -->
![Instalación de Tomcat](capturas_tomcat/3.png)

![Estado del servicio](capturas_tomcat/4.png)

### Ubicación de los directorios en Ubuntu

```bash
ls -l /usr/share/tomcat10 /var/lib/tomcat10
ls /etc/tomcat10 /var/lib/tomcat10/webapps /var/log/tomcat10 /usr/share/tomcat10-admin
```

| Directorio | Ubicación en Ubuntu |
| --- | --- |
| `bin/` | `/usr/share/tomcat10/bin` |
| `lib/` | `/usr/share/tomcat10/lib` |
| `conf/` | `/etc/tomcat10` (enlazado desde `/var/lib/tomcat10/conf`) |
| `webapps/` | `/var/lib/tomcat10/webapps` |
| `logs/` | `/var/log/tomcat10` (enlazado desde `/var/lib/tomcat10/logs`) |
| `work/` | `/var/cache/tomcat10` (enlazado desde `/var/lib/tomcat10/work`) |
| Manager y Host Manager | `/usr/share/tomcat10-admin` |

`/usr/share/tomcat10` es el `CATALINA_HOME` (los ficheros del programa) y `/var/lib/tomcat10` es el `CATALINA_BASE` (los datos de esta instancia).

<!-- Captura 5 -->
![Directorios de Tomcat](capturas_tomcat/5.png)

### Cambio de puerto

Para que Tomcat funcione a la vez que el contenedor de Docker, se cambia su conector HTTP al puerto **8083**:

```bash
sudo sed -i 's/port="8080"/port="8083"/' /etc/tomcat10/server.xml
grep -n '<Connector' /etc/tomcat10/server.xml
```

<!-- Captura 6 -->
![Conector en el puerto 8083](capturas_tomcat/6.png)

### Usuario de administración

```bash
sudo nano /etc/tomcat10/tomcat-users.xml
```

Antes de `</tomcat-users>` se añade:

```xml
<role rolename="manager-gui"/>
<role rolename="admin-gui"/>
<user username="sergio" password="********" roles="manager-gui,admin-gui"/>
```

<!-- Captura 7 -->
![Usuario en tomcat-users.xml](capturas_tomcat/7.png)

### Aplicación de los cambios

```bash
sudo systemctl restart tomcat10
docker start appserver
sudo ss -tlnp | grep -E ':808|:8005'
```

<!-- Captura 8 -->
![Puertos después de reiniciar Tomcat](capturas_tomcat/8.png)

## Verificación

### Página de inicio

```bash
curl -I http://localhost:8083
```

<!-- Captura 9 -->
![Página de inicio de Tomcat](capturas_tomcat/9.png)

### Manager y Host Manager

Desde el navegador de la máquina virtual: `http://localhost:8083/manager/html` y `http://localhost:8083/host-manager/html`.

<!-- Capturas 10 y 11 -->
![Manager](capturas_tomcat/10.png)

![Host Manager](capturas_tomcat/11.png)

### Despliegue de una página JSP

Se crea una aplicación con una página JSP copiándola en `webapps`, para comprobar el despliegue automático y el funcionamiento de Jasper:

```bash
sudo mkdir /var/lib/tomcat10/webapps/hola
sudo nano /var/lib/tomcat10/webapps/hola/index.jsp
```

```jsp
<%@ page contentType="text/html; charset=UTF-8" %>
<!DOCTYPE html>
<html lang="es">
<head><meta charset="UTF-8"><title>Hola Tomcat</title></head>
<body>
  <h1>Hola desde Tomcat</h1>
  <p>Sergio Segoviano Gálvez · 2º DAW · IES Juan Bosco</p>
  <p>Fecha y hora del servidor: <%= new java.util.Date() %></p>
</body>
</html>
```

```bash
curl http://localhost:8083/hola/
sudo find /var/cache/tomcat10 -name 'index_jsp*'
sudo grep -i 'hola' /var/log/tomcat10/catalina.*.log
```

<!-- Capturas 12, 13 y 14 -->
![Página JSP en el navegador](capturas_tomcat/12.png)

![Servlet generado por Jasper](capturas_tomcat/13.png)

![Despliegue en el registro de Catalina](capturas_tomcat/14.png)

## Resumen de los componentes

Apache Tomcat es un servidor de aplicaciones Java que ejecuta servlets y páginas JSP. Su núcleo es **Catalina**, el contenedor de servlets que organiza el servidor en Engine, Host y Context y gestiona el ciclo de vida de las aplicaciones; se configura en `/etc/tomcat10/server.xml`. **Coyote** es el conector que escucha en el puerto HTTP (8080 por defecto, 8083 en esta práctica), recibe las peticiones, se las pasa a Catalina y devuelve la respuesta al cliente. **Jasper** es el motor que convierte y compila las páginas JSP en servlets, y guarda el resultado en `/var/cache/tomcat10`. **Manager** y **Host Manager** son aplicaciones web, instaladas en `/usr/share/tomcat10-admin`, que sirven para desplegar aplicaciones y gestionar hosts virtuales desde el navegador, con los usuarios definidos en `/etc/tomcat10/tomcat-users.xml`. En el sistema, los scripts (`bin`) y las librerías (`lib`) están en `/usr/share/tomcat10`, las aplicaciones (`webapps`) en `/var/lib/tomcat10/webapps` y los registros (`logs`) en `/var/log/tomcat10`. Cuando llega una petición, Coyote la recibe, Catalina la dirige al Host y a la aplicación que corresponden, el servlet la procesa y Coyote envía la respuesta. Para desplegar una aplicación basta con copiar su `.war` en `webapps` o subirlo desde Manager.

## Problemas surgidos

| Problema | Causa | Solución |
| --- | --- | --- |
| Conflicto de puertos con el contenedor `appserver` | Tomcat y el contenedor de Docker usan el 8080 por defecto | Parar el contenedor durante la instalación y mover Tomcat al puerto 8083 |

> **Pendiente:** añadir los problemas que surjan al hacer la práctica.

## Banco de pruebas

| N.º | Prueba | Resultado esperado | Resultado obtenido |
| --- | --- | --- | --- |
| 1 | `java -version` | Java 21 instalado | |
| 2 | `systemctl status tomcat10` | Servicio activo | |
| 3 | `ss -tlnp` | Tomcat en el 8083 y el 8005, Docker en el 8080 | |
| 4 | `curl -I http://localhost:8083` | 200 OK | |
| 5 | `/manager/html` con el usuario creado | Se muestra la lista de aplicaciones | |
| 6 | `/host-manager/html` con el usuario creado | Se muestra la lista de hosts | |
| 7 | `curl http://localhost:8083/hola/` | Página JSP con la fecha del servidor | |
| 8 | `find /var/cache/tomcat10 -name 'index_jsp*'` | `index_jsp.java` e `index_jsp.class` | |

## Conclusiones

> **Pendiente:** redactar al terminar la práctica.

## Bibliografía

- Apache Software Foundation. *Apache Tomcat 10 Architecture Overview*. https://tomcat.apache.org/tomcat-10.1-doc/architecture/overview.html (consultado el 01/12/2026).
- Apache Software Foundation. *Apache Tomcat 10 – Manager App How-To*. https://tomcat.apache.org/tomcat-10.1-doc/manager-howto.html (consultado el 01/12/2026).
- Apache Software Foundation. *Apache Tomcat 10 – Jasper 2 JSP Engine How To*. https://tomcat.apache.org/tomcat-10.1-doc/jasper-howto.html (consultado el 01/12/2026).
- Ubuntu Packages. *tomcat10 en Ubuntu 24.04 (noble)*. https://packages.ubuntu.com/noble/tomcat10 (consultado el 01/12/2026).
