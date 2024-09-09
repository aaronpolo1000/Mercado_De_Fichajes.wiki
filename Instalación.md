Instalación de Apache para el Frontend

Descarga e instala Apache HTTP Server desde [apache.org](https://httpd.apache.org/).
Configura Apache para servir los archivos estáticos de HTML, CSS y JavaScript. Esto se hace creando un directorio en /var/www/html/ (Linux) o en la carpeta htdocs (Windows) donde colocas los archivos del frontend.
Inicia el servidor Apache con el comando:
bash
Copiar código
sudo systemctl start apache2
Apache gestionará las peticiones GET y POST desde el frontend hacia el backend.
Instalación de Java y Maven para Spring Boot (Backend)

Instala Java 11 o superior. Puedes verificar tu instalación ejecutando:
bash
Copiar código
java -version
Instala Maven, que es necesario para compilar y manejar las dependencias del proyecto Spring Boot.
bash
Copiar código
sudo apt install maven
En tu proyecto Spring Boot, navega al directorio raíz y ejecuta:
bash
Copiar código
mvn clean install
Esto descargará las dependencias y creará un archivo .jar ejecutable.
Instalación de MySQL para la Base de Datos

Descarga e instala MySQL desde [mysql.com](https://www.mysql.com/).
Una vez instalado, inicia el servidor MySQL:
bash
Copiar código
sudo systemctl start mysql
Crea una base de datos para el proyecto con:
sql
Copiar código
CREATE DATABASE mercado_fichajes;
Configura tu archivo application.properties de Spring Boot para que apunte a tu base de datos MySQL con las credenciales adecuadas.
Conexión entre Apache y Spring Boot

Configura Apache para redirigir las solicitudes hacia tu aplicación Spring Boot en el backend utilizando módulos como mod_proxy.
Activa el módulo proxy en Apache:
bash
Copiar código
sudo a2enmod proxy
sudo a2enmod proxy_http
Luego, en el archivo de configuración de Apache (/etc/apache2/sites-available/000-default.conf), añade:
bash
Copiar código
ProxyPass /api http://localhost:8080/
ProxyPassReverse /api http://localhost:8080/
Pruebas y Ejecución

Inicia Apache y tu aplicación Spring Boot:
bash
Copiar código
sudo systemctl restart apache2
java -jar target/tu-app.jar
Visita la URL http://localhost en tu navegador para ver la interfaz y asegúrate de que las consultas al backend funcionen correctamente.
Con estos pasos, tendrás configurado el entorno de desarrollo completo para tu proyecto.