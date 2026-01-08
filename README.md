# Configuración de Servidor FTP Seguro con vsftpd y xinetd

![Portada del proyecto](cover.png)

## Descripción del Proyecto
Proyecto personal de **Administración de Sistemas** enfocado en la configuración de un servidor FTP seguro utilizando vsftpd para FTPS y xinetd para TFTP. Incluye chroot para usuarios, conexiones seguras, directorios públicos para TFTP, deshabilitación de vsftpd para xinetd y pruebas con FileZilla y comandos Linux.

Características principales:
- Habilitación de chroot para usuarios en FTP.
- Configuración de FTPS (FTP seguro).
- Directorio para archivos públicos en TFTP.
- Deshabilitación de vsftpd y habilitación de xinetd.
- Configuración de FTP y TFTP a través de xinetd.
- Verificación de status de servicios (vsftpd aturado, xinetd activo).
- Conexión segura con FileZilla a FTPS.
- Verificación de PIDs asociados a xinetd y vsftpd.
- Pruebas de upload/download de usuarios en FTP y TFTP.

Entorno reproducible en Linux con pruebas de seguridad y funcionalidad.

## Tecnologías y Herramientas Utilizadas
- **vsftpd** para FTP seguro (FTPS)
- **xinetd** para gestión de servicios FTP y TFTP
- **FileZilla** como cliente para conexiones seguras
- **Linux** para comandos como `systemctl status`, `ps -ef | grep`
- Herramientas de verificación: chroot, directorios públicos, PID checks

## Objetivos Alcanzados
- Configuración segura de FTP con chroot para limitar acceso de usuarios.
- Habilitación de FTPS para conexiones cifradas.
- Integración de TFTP con directorios públicos.
- Deshabilitación y habilitación de servicios via xinetd.
- Verificación de status y PIDs de servicios.
- Pruebas reales de conexiones, upload y download con clientes.

## Proceso Completo – Explicación Detallada

### 1. Habilitación de Chroot para Usuarios
Se configura vsftpd para que los usuarios queden confinados en su carpeta home (chroot), evitando acceso a otros directorios del sistema.

### 2. Habilitación de FTPS (FTP Seguro)
Se activa el modo seguro en vsftpd para usar SSL/TLS, asegurando conexiones cifradas.

### 3. Directorio para Archivos Públicos en TFTP
Se define el directorio donde TFTP guarda archivos públicos para descargas anónimas o controladas.

### 4. Deshabilitación de vsftpd para Habilitar xinetd
Se detiene vsftpd y se configura xinetd como gestor de servicios FTP/TFTP para mejor control.

### 5. Configuración de FTP a través de xinetd
Se edita la configuración de xinetd para manejar FTP, incluyendo bind, user y disable.

### 6. Configuración de TFTP a través de xinetd
Se edita xinetd para TFTP, con server, server_args y disable = no.

### 7. Verificación de Status de vsftpd (Aturado)
Comando: `sudo systemctl status vsftpd` para confirmar que está parado.

### 8. Verificación de Status de xinetd (Activo)
Comando: `sudo systemctl status xinetd.service` para confirmar que está activo.

### 9. Conexión Segura con FileZilla a FTPS
Se muestra la conexión exitosa del cliente FileZilla a FTPS.

### 10. PID Asociado a xinetd con Cliente Conectado
Comando: `ps -ef | grep xinetd` para ver PID de xinetd.

### 11. PID Asociado a vsftpd con Cliente Conectado
Comando: `ps -ef | grep vsftpd` para ver PID de vsftpd.

### 12. Upload de Documentos a Carpeta Personal
Prueba de que el usuario puede subir archivos a su carpeta chroot.

### 13. Conexión del Usuario a TFTP
Prueba de conexión al servidor TFTP.

### 14. Download de Archivo desde TFTP
Prueba de que el usuario puede descargar archivos del servidor TFTP.

## Capturas del Procés Complet

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 15px; margin: 30px 0;">

  <img src="screenshots/screenshots (1).png" alt="Paso 1: Habilitación de chroot para usuarios">
  <img src="screenshots/screenshots (2).png" alt="Paso 2: Habilitación de FTPS">
  <img src="screenshots/screenshots (3).png" alt="Paso 3: Directorio para archivos públicos TFTP">
  <img src="screenshots/screenshots (4).png" alt="Paso 4: Deshabilitación de vsftpd para xinetd">
  <img src="screenshots/screenshots (5).png" alt="Paso 5: Configuración FTP via xinetd">
  <img src="screenshots/screenshots (6).png" alt="Paso 6: Configuración TFTP via xinetd">
  <img src="screenshots/screenshots (7).png" alt="Paso 7: Status vsftpd aturado">
  <img src="screenshots/screenshots (8).png" alt="Paso 8: Status xinetd activo">
  <img src="screenshots/screenshots (9).png" alt="Paso 9: Conexión FileZilla a FTPS">
  <img src="screenshots/screenshots (10).png" alt="Paso 10: PID asociado a xinetd">
  <img src="screenshots/screenshots (11).png" alt="Paso 11: PID asociado a vsftpd">
  <img src="screenshots/screenshots (12).png" alt="Paso 12: Upload a carpeta personal">
  <img src="screenshots/screenshots (13).png" alt="Paso 13: Conexión a TFTP">
  <img src="screenshots/screenshots (14).png" alt="Paso 14: Download desde TFTP">

</div>

> Las 14 capturas muestran el flujo completo: configuración de chroot, FTPS, TFTP, xinetd, status de servicios, conexiones con FileZilla y pruebas de upload/download.

## Aprendizajes Clave
- **Seguridad en FTP**: Uso de chroot para confinar usuarios y FTPS para cifrado.
- **Gestión de servicios**: Deshabilitación de vsftpd y uso de xinetd para FTP/TFTP.
- **Verificaciones**: Comandos para status y PIDs de servicios.
- Integración cliente-servidor: Pruebas con FileZilla y comandos Linux para upload/download.

## Relevancia Profesional
Habilidades para:
- Administración de servidores (FTP seguros en entornos empresariales).
- DevOps/Cloud (base para FTP en AWS S3, Azure Storage).
- Ciberseguridad (chroot y cifrado para evitar brechas).

## Conclusión
Proyecto funcional con FTP seguro y pruebas completas, listo para escalar.

¡Gracias por visitar! Dale ⭐ si te gusta.

---
**Autor**: Pau Olivé Moreno  
**Fecha**: Principios de 2025