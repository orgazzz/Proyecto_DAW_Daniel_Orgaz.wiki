# Proyecto DAW — DevWebPro

Este repositorio contiene la implantación de una infraestructura completa para la empresa DevWebPro, integrando un servicio de directorio OpenLDAP, control de versiones con Git y GitHub, gestión colaborativa mediante Issues y Projects, documentación técnica con phpDocumentor y aplicación de medidas de seguridad.

La infraestructura se desplegó sobre una máquina virtual Ubuntu con privilegios sudo. Para preparar el entorno se instalaron los paquetes necesarios mediante:

sudo apt update  
sudo apt install -y slapd ldap-utils git php php-ldap

El servicio de directorio OpenLDAP se instaló ejecutando:

sudo apt install -y slapd ldap-utils

Posteriormente se reconfiguró el servicio para definir los parámetros corporativos:

sudo dpkg-reconfigure slapd

Durante la configuración se establecieron los siguientes valores: dominio devwebpro.local, base DN dc=devwebpro,dc=local, usuario administrador cn=admin,dc=devwebpro,dc=local y backend de base de datos MDB.

Una vez operativo el directorio, se procedió a diseñar la estructura organizativa creando Unidades Organizativas para segmentar usuarios por rol dentro de la empresa: ou=developers, ou=designers y ou=managers. La creación se realizó mediante un archivo LDIF importado con:

ldapadd -x -D "cn=admin,dc=devwebpro,dc=local" -W -f 01-ou.ldif

Además, se implementaron grupos POSIX para la gestión de permisos y control de acceso: developers con gidNumber 5000, designers con gidNumber 5001 y managers con gidNumber 5002.

Posteriormente se realizó la importación de usuarios mediante archivos LDIF. Las contraseñas se generaron cifradas utilizando el comando:

slappasswd

La importación masiva se ejecutó mediante:

ldapadd -x -D "cn=admin,dc=devwebpro,dc=local" -W -f 03-usuarios-prueba.ldif

Esto permitió poblar el directorio con usuarios distribuidos en los distintos departamentos definidos.

Para reforzar la seguridad del directorio se implementaron políticas de contraseña mediante el overlay ppolicy, estableciendo longitud mínima de 12 caracteres, historial de contraseñas, expiración temporal y bloqueo tras intentos fallidos.

En paralelo se configuró el sistema de control de versiones. Se estableció la identidad del administrador con:

git config --global user.name "Nombre"  
git config --global user.email "correo"

Posteriormente se clonó el repositorio corporativo:

git clone https://github.com/usuario/proyecto-daw-nombre.git

El flujo de trabajo se organizó mediante dos ramas: main como entorno de producción y desarrollo como rama de trabajo. Se realizaron múltiples commits descriptivos y posteriormente se integraron mediante merge hacia main.

Se desarrolló una aplicación web básica con la siguiente estructura:

proyecto-daw/  
├── index.html  
├── css/styles.css  
├── js/app.js  
├── php/conexion.php  
├── docs/  
└── README.md  

La aplicación incluye un ejemplo conceptual de integración con LDAP. El proceso de autenticación simulado consiste en buscar el DN del usuario mediante un filtro uid y realizar un bind con la contraseña introducida, permitiendo validar credenciales contra el directorio corporativo.

El código PHP fue documentado mediante anotaciones DocBlock y se generó documentación automática utilizando phpDocumentor con:

php phpDocumentor.phar -d php -t docs/phpdoc

La documentación resultante se almacena en la carpeta docs.

Para la gestión colaborativa se utilizaron Issues y Project Board en GitHub. Se crearon incidencias de tipo enhancement, bug y documentation, organizadas en columnas To Do, In Progress y Done. Uno de los Issues fue cerrado automáticamente mediante un commit referenciado con la sintaxis Fixes #ID.

En materia de seguridad se aplicaron buenas prácticas adicionales, incluyendo políticas de contraseña LDAP, uso de hashes SSHA, separación de entornos mediante ramas y exclusión de información sensible mediante archivo .gitignore, evitando la subida de credenciales, claves privadas o archivos de entorno.

La documentación funcional del sistema se centralizó también mediante la Wiki del repositorio, incluyendo páginas de propósito, instalación y arquitectura, facilitando la comprensión global del entorno desplegado.

Este proyecto demuestra la integración de servicios de directorio, desarrollo web, control de versiones y seguridad dentro de un entorno corporativo simulado.
