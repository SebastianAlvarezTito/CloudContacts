CloudContacts - Agenda de Contactos en la Nube

🎯 Lo que Logré Implementar
Funcionalidades Principales
✅ Formulario de contacto intuitivo y responsive

✅ Lista de contactos en tiempo real

✅ Almacenamiento seguro en base de datos MySQL

✅ Diseño moderno que se adapta a móviles y tablets

✅ Manejo de errores con mensajes claros al usuario

Características Técnicas
Frontend: HTML con Tailwind CSS para un diseño profesional

Backend: Python con Flask para la lógica de la aplicación

Base de Datos: MySQL para almacenamiento persistente

Servidor Web: Nginx con Gunicorn para máximo rendimiento

Infraestructura: 2 servidores EC2 en AWS con seguridad robusta

🏗️ Arquitectura del Sistema
text
┌─────────────────┐    ┌──────────────────┐
│   EC2-WEB       │    │    EC2-DB        │
│                 │    │                  │
│ • Flask App     │◄───│ • MySQL Database │
│ • Nginx         │    │ • Solo accesible │
│ • Gunicorn      │    │   desde EC2-WEB  │
│ • Puerto 80     │    │ • Puerto 3306    │
└─────────────────┘    └──────────────────┘
     ▲                         
     │                         
     │ (IP Pública)            
     ▼                         
┌─────────────────┐            
│   Internet      │            
│   Usuarios      │            
└─────────────────┘            
🔧 Configuración de la Infraestructura
Servidores EC2 Creados
EC2-WEB (Servidor Web)

Propósito: Hostear la aplicación Flask

Sistema Operativo: Ubuntu 22.04 LTS

Servicios: Nginx, Gunicorn, Python/Flask

Puerto Abierto: 80 (HTTP) para todo internet

IP Elástica: Asignada para acceso permanente

EC2-DB (Servidor de Base de Datos)

Propósito: Almacenar los contactos en MySQL

Sistema Operativo: Ubuntu 22.04 LTS

Servicios: MySQL Server

Seguridad: Solo accesible desde EC2-WEB

Puerto: 3306 (MySQL) restringido al grupo de seguridad de EC2-WEB

Grupos de Seguridad Configurados
Grupo Web-SG (EC2-WEB):

Entrada HTTP (puerto 80) desde: 0.0.0.0/0

Entrada SSH (puerto 22) desde: Mi IP personal

Grupo DB-SG (EC2-DB):

Entrada MySQL (puerto 3306) desde: Grupo de seguridad Web-SG

Entrada SSH (puerto 22) desde: Mi IP personal

🚀 Cómo Desplegué la Aplicación
En el Servidor de Base de Datos (EC2-DB)
bash
# Instalé MySQL
sudo apt install mysql-server -y

# Configuré MySQL para aceptar conexiones externas
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
# Cambié: bind-address = 0.0.0.0

# Creé la base de datos y usuario
CREATE DATABASE cloudcontacts;
CREATE USER 'admin'@'%' IDENTIFIED BY 'asdQWE123';
GRANT ALL PRIVILEGES ON cloudcontacts.* TO 'admin'@'%';
En el Servidor Web (EC2-WEB)
bash
# Instalé Python y dependencias
sudo apt install python3 python3-pip nginx -y

# Creé la estructura del proyecto
mkdir cloudcontacts
cd cloudcontacts
python3 -m venv venv
source venv/bin/activate

# Instalé las librerías necesarias
pip install flask mysql-connector-python python-dotenv gunicorn

# Configuré Nginx como proxy inverso
sudo nano /etc/nginx/sites-available/cloudcontacts

# Creé el servicio systemd para auto-inicio
sudo nano /etc/systemd/system/cloudcontacts.service
📁 Estructura del Proyecto
text
cloudcontacts/
├── app.py                 # Aplicación principal Flask
├── requirements.txt       # Dependencias de Python
├── .env                  # Variables de entorno (NO en GitHub)
├── templates/
│   ├── base.html         # Layout principal
│   ├── index.html        # Página de formulario
│   └── contacts.html     # Página de lista de contactos
└── static/
    └── css/
        └── custom.css    # Estilos adicionales
🔐 Medidas de Seguridad Implementadas
Aislamiento de Servidores: La base de datos NO es accesible desde internet

Variables de Entorno: Credenciales seguras fuera del código

Comunicación Interna: Los servidores se comunican por IPs privadas

Contraseñas Fuertes: Para usuarios de MySQL y acceso SSH

Actualizaciones: Todos los paquetes del sistema actualizados

🌐 Cómo Acceder a la Aplicación
URL de Producción: http://54.158.194.43/

Páginas Disponibles:

/ - Formulario para agregar contactos

/contacts - Lista de todos los contactos registrados

🛠️ Comandos Útiles para Mantenimiento
bash
# Ver estado de la aplicación
sudo systemctl status cloudcontacts

# Ver logs en tiempo real
sudo journalctl -u cloudcontacts -f

# Reiniciar la aplicación
sudo systemctl restart cloudcontacts

# Ver logs de Nginx
sudo tail -f /var/log/nginx/error.log
📊 Lo que Aprendí
Este proyecto me permitió aprender:

Arquitectura cloud con múltiples servidores

Seguridad en AWS con grupos de seguridad

Despliegue en producción con Nginx y Gunicorn

Bases de datos MySQL en entornos cloud

Aplicaciones web con Flask y Python

Control de versiones con Git y GitHub

🤝 Agradecimientos
Este proyecto fue desarrollado como parte de mi formación académica