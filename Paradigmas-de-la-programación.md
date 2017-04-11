# Proceso de instalación de Java en Windows 
### Inicio de la descarga
1. Vaya a la página de descargas de NetBeans IDE.
2. En la parte superior derecha de la página, seleccione el idioma y la plataforma en la lista desplegable. También puede      optar por descargar y utilizar el archivo zip independiente de la plataforma.
3. Haga clic en el botón Download (Descargar) de la opción de descarga que desee instalar.
4. Guarde el archivo del instalador en el sistema.
### Instalación de software 
1. Seleccionamos el archivo que se descargo 
2. Luego lo ejecutamos (Preferible como administrador)
3. Se abrira el instalador lo configuramos y damos aceptar y se instalara 
4. Luego ya podemos ejecutarlo y podremos iniciar nuestros proyectos 
# Proceso de instalación de Java en Linux
### Proceso de descarga 
1. Vaya a http://java.com/es y haga clic en el botón Descargar
2. Hay dos tipos de paquetes de instalación.
- Java en plataformas Linux
Este procedimiento instala Java Runtime Environment (JRE) en plataformas Linux de 32 bits, usando un archivo binario de almacenamiento (.tar.gz) que puede instalar cualquiera (no solo los usuarios raíz) en cualquier ubicación en la que pueda escribir. Sin embargo, sólo el usuario raíz puede instalar Java en la ubicación del sistema. 
- Java en plataformas Linux basadas en RPM
Este procedimiento instala Java Runtime Environment (JRE) para plataformas Linux basadas en RPM de 32 bits, como Red Hat y SuSE, mediante un archivo binario RPM (.rpm) en la ubicación del sistema. Debe ser un usuario raíz para realizar esta instalación.
- Descargue el paquete que mejor se ajuste a sus necesidades. Puede descargar el archivo en cualquier directorio del sistema.
- Debe aceptar el acuerdo de licencia para poder descargar el archivo.
- Descargue y compruebe el tamaño del archivo de descarga para asegurarse de que ha descargado el paquete de software completo y que éste no está dañado. Antes de descargar el archivo, consulte su tamaño en bytes indicado en la página de descarga del sitio web. Una vez terminada la descarga, compare ese tamaño con el del archivo descargado para asegurarse de que son iguales.
### Proceso de instalación
1. Cambie al directorio en el que desee efectuar la instalación. Escriba:
cd nombre_ruta_acceso_directorio
Por ejemplo, para instalar el software en el directorio /usr/java, escriba:
cd /usr/java/
2. Mueva el archivo binario de almacenamiento .tar.gz al directorio actual.
3. Desempaquete el tarball e instale Java 
tar zxvf jre-8u73-linux-i586.tar.gz
Los archivos Java se instalan en un directorio denominado jre1.8.0_73 en el directorio actual. 
En este ejemplo, se ha instalado en el directorio /usr/java/jre1.8.0_73.
4. Suprima el archivo .tar.gz si desea ahorrar espacio en el disco.
### Java para plataformas Linux basadas en RPM
1. Para convertirse en usuario raíz, ejecute el comando su e introduzca la contraseña del superusuario.
2. Desinstale todas las instalaciones anteriores de los paquetes Java. 
rpm -e nombre_paquete
3. Cambie al directorio en el que desee efectuar la instalación. Escriba:
cd nombre_ruta_acceso_directorio
Por ejemplo, para instalar el software en el directorio /usr/java, escriba:
cd /usr/java
4.Instale el paquete.
rpm -ivh jre-8u73-linux-i586.rpm
Para actualizar un paquete,
rpm -Uvh jre-8u73-linux-i586.rpm
5. Suprima el archivo .rpm si desea ahorrar espacio en el disco.
6. Salga del shell de raíz. No es necesario reiniciar. 
### Proceso de activación 
1. Cierre el explorador Firefox si ya se está ejecutando.
2. Desinstale cualquier instalación anterior del plugin de Java.
Sólo se puede utilizar un plugin de Java a la vez. Cuando desee utilizar un plugin diferente u otra versión de un plugin, elimine los enlaces simbólicos a cualquier otra versión y cree un enlace simbólico al nuevo enlace. 
Elimine los enlaces simbólicos (o colóquelos en otro directorio) a javaplugin-oji.so y libnpjp2.so del directorio de plugins de Firefox. 
3. Cree un enlace simbólico al plugin de Java en el directorio de plugins de Firefox
Vaya al directorio de plugins de Firefox
cd ~/.mozilla/plugins
Cree el directorio de plugins si no existe.
Cree el enlace simbólico 
plugin de 32 bits:
ln -s Directorio de instalación de Java/lib/i386/libnpjp2.so . 
plugin de 64 bits:
ln -s Directorio de instalación de Java/lib/amd64/libnpjp2.so .
Ejemplo
Si Java está instalado en este directorio:
/usr/java/Directorio de instalación de Java
Para ir al directorio de plugins del explorador escriba en la ventana del terminal:
cd ~/.mozilla/plugins/
Introduzca el comando siguiente para crear un enlace simbólico al plugin de Java para Firefox:
ln -s /usr/java/Directorio de instalación de Java/lib/i386/libnpjp2.so .
4. Inicie el explorador Firefox o reinícielo si ya se estaba ejecutando.
En Firefox, escriba about:plugins en la barra de ubicación para confirmar que el plugin de Java está cargado. También puede hacer clic en el menú Herramientas para confirmar que la Consola Java está en esa ubicación.

# Proceso de instalación de Phyton en Windows
### Inicio de descarga
1. Primero dirijámonos a python.org/releases 
2. Selecionamos la versión ‘Windows X86-64 MSI Installer’ 
3. Hacemos click en descargar  
4. Lo guardamos en el sistema
### Proceso de instalación
1. Hacemos doble click en el instalador
2. Aceptamos las condiciones del instalador (es sencillo de usar)
3. Esperamos a que se instale 
4. El sistema ya debería correr sin ningún problema 
# Proceso de instalación de Phyton en Linux 
1. Revisa la versión de phyton que esta instalada (en todas la versiones de linux viene phyton instalada) debes abrit la terminal y escribir phyton 
2. Instala la nueva versión en Ubuntu. Abre la terminal de Linux y escribe “sudoapt-get install Python”.
También puedes instalar Python usando la aplicación de Ubuntu (añadir/quitar) localizada en la ventana de aplicaciones
3. Instala la nueva versión en Red-hat y Fedora. Abre la terminal y escribe “sudo yum install Python” 
4. Instala la nueva versión en Arch Linux. Ingresa como usuario root. Escribe “pacman – S python”.
5. Descarga el entorno de desarrollo IDLE. Si deseas utilizar el entorno de desarrollo, lo puedes conseguir mediante el uso de tu gestor de software de distribución. Busca “Python IDLE" para encontrar e instalar el paquete.
