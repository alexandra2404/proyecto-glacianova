# GlaciaNova: infraestructura de servidor para una empresa

Proyecto en grupo de ASIR. Hicimos de empresa de servicios informáticos (NorthByte IT Services) y el encargo era montar toda la infraestructura de servidor de **GlaciaNova Distribución S.L.**, una distribuidora de helados ficticia con una sede, ocho empleados y cuatro departamentos: Dirección y Administración, Almacén, Ventas e IT. Al terminar lo documentamos en una memoria técnica, como si se la entregáramos al cliente.

## Qué pedía el cliente

1. Que la caída de un disco no parara la empresa y que hubiera copias de seguridad de los datos importantes.
2. Organizar usuarios y equipos por departamentos, con grupos de seguridad.
3. Que cualquier empleado pudiera iniciar sesión en cualquier ordenador y encontrar sus documentos y su escritorio.
4. Que cada departamento viera solo sus documentos (por ejemplo, que Almacén no viera las nóminas de Administración).
5. Impresoras gestionadas desde un solo sitio y visibilidad del estado de la red.
6. Que el mantenimiento a distancia fuera solo para el equipo de IT.

## Cómo nos organizamos

Repartimos el trabajo por semanas en un tablero de Trello, con cada tarea asignada a una persona, y fuimos documentando cada paso con capturas en un diario compartido que luego usamos para la memoria.

## Cómo quedó la red

| Elemento | Valor |
|---|---|
| Dominio | `glacianova.local` |
| Red | `192.168.30.0/24`, puerta de enlace `192.168.30.1` |
| Servidor | `srv-ice01`, Ubuntu Server 24.04, IP fija `192.168.30.10` |
| DHCP | de `192.168.30.50` a `192.168.30.100`, con el servidor como DNS |
| Clientes | `win-ice01` y `win-ice02` (Windows 10 Pro) y clientes Ubuntu 24.04, todos por DHCP |

En el servidor corren Samba como controlador de dominio, DHCP, las carpetas compartidas, CUPS, Nagios y las copias de seguridad.

## 1. Instalación y RAID 1

El RAID lo configuramos durante la instalación de Ubuntu, no después. Pasar un sistema ya instalado a RAID es mucho más delicado y puede dejar el servidor sin arrancar. Además, así el gestor de arranque queda en los dos discos y el servidor puede arrancar desde cualquiera.

Con dos discos de unos 100 GB, en "Custom storage layout" pusimos la partición EFI en los dos (uno como arranque principal y otro como respaldo) y tres particiones más en cada disco. Con ellas creamos tres arrays RAID 1 con la opción "Create software RAID (md)":

![Creación del array md0 juntando las particiones de 30 GB de los dos discos](capturas/01-raid-crear-md0.png)

| Array | Tamaño | Montaje | Uso |
|---|---|---|---|
| `md0` | ~30 GB | `/` | Sistema |
| `md1` | ~40 GB | `/datos` | Perfiles de usuario y carpetas de los departamentos |
| `md2` | ~29 GB | `/backup` | Copias de seguridad |

Separarlo así tiene sentido: si hay que reinstalar el sistema, los datos siguen intactos, y aunque `/datos` se llene siempre queda espacio para las copias.

![Resumen del almacenamiento antes de instalar: los tres RAID 1 y la partición EFI](capturas/02-raid-resumen-particiones.png)

Durante la instalación dejamos la red por DHCP y activamos OpenSSH. La IP fija la pusimos después con Netplan:

![Configuración de Netplan con la IP fija del servidor](capturas/03-netplan-ip-fija.png)

## 2. Samba como controlador de dominio

Samba permite que un servidor Linux haga de controlador de dominio Active Directory: los equipos Windows y Ubuntu se unen al dominio y los usuarios inician sesión con la misma cuenta en cualquier equipo. El enunciado pedía Ubuntu Server, y además así no hace falta licencia de Windows Server y el resto de servicios (Nagios, rsync, CUPS) funcionan de forma nativa.

Para montarlo, primero fijamos la IP y el nombre del servidor en `/etc/hosts`, paramos los servicios normales de Samba (`smbd`, `nmbd`, `winbind`), que no pueden convivir con el controlador de dominio, y apartamos el `smb.conf` original para que Samba creara uno nuevo. Después aprovisionamos el dominio con `samba-tool domain provision`, copiamos el `krb5.conf` que genera Samba para Kerberos y arrancamos el servicio `samba-ad-dc`. Con `samba-tool domain info` comprobamos que el dominio respondía:

![Información del dominio glacianova.local](capturas/04b-samba-domain-info.png)

Por último desactivamos `systemd-resolved`, que se pelea con Samba por el DNS, y dejamos el propio servidor como DNS en `/etc/resolv.conf`. El dominio ya se resolvía:

![host -t A glacianova.local devuelve la IP del servidor](capturas/04c-dns-host.png)

### Unidades organizativas y grupos

Una unidad organizativa por departamento, sin anidar, porque con una sola sede no aportaba nada y complica la herencia:

![Unidades organizativas del dominio](capturas/04-samba-unidades-organizativas.png)

Los grupos de seguridad siguen los departamentos, y Administración tiene dos (`ADMINISTRACION` y `DIRECCION`) porque no todos los roles de un departamento deben tener los mismos permisos:

![Creación de los grupos de seguridad con samba-tool](capturas/05-samba-grupos.png)

![Cada usuario añadido a su grupo](capturas/06-samba-miembros-grupos.png)

## 3. Usuarios y perfiles móviles

Los perfiles móviles hacen que el escritorio y los documentos del usuario se guarden en el servidor (`\\srv-ice01\perfiles`, dentro de `/datos`) y se descarguen en el equipo donde inicia sesión. Primero creamos solo los usuarios de IT para probar que funcionaba, y cuando estuvo comprobado creamos el resto con la ruta del perfil ya puesta.

La prueba: creamos un archivo `SUPERDOC` en el escritorio de un usuario en `win-ice02`, cerramos sesión y entramos con el mismo usuario en `win-ice01`. El archivo estaba allí.

![El archivo creado en el primer equipo, dentro del perfil guardado en el servidor](capturas/07-perfil-movil-equipo1.png)

![El mismo archivo al iniciar sesión con ese usuario en el segundo equipo](capturas/08-perfil-movil-equipo2.png)

## 4. DHCP y unión de los clientes

DHCP en el propio servidor, para que los clientes reciban IP y, sobre todo, usen el controlador de dominio como DNS. Sin eso no encuentran el dominio:

```
subnet 192.168.30.0 netmask 255.255.255.0 {
  range 192.168.30.50 192.168.30.100;
  option subnet-mask 255.255.255.0;
  option routers 192.168.30.1;
  option domain-name-servers 192.168.30.10;
  option domain-name "glacianova.local";
}
```

En los clientes Ubuntu pusimos `dhcp4: true` en Netplan y comprobamos con `resolvectl status` y `ping glacianova.local` que el DNS apuntaba al servidor.

El cliente Windows 10 Pro lo unimos desde Propiedades del sistema, cambiando "Grupo de trabajo" por el dominio `glacianova.local`:

![Mensaje de bienvenida al dominio glacianova.local](capturas/09-windows-union-dominio.png)

![Sesión iniciada en el cliente con un usuario del dominio](capturas/10-windows-sesion-dominio.png)

## 5. Carpetas compartidas y permisos

Una carpeta por departamento dentro de `/datos/compartido/`, en el RAID de datos, para que estén protegidas por el espejo y entren en las copias:

![Carpetas de los departamentos en el servidor](capturas/11-carpetas-compartidas.png)

En `smb.conf`, cada recurso solo admite a su grupo (la `@` indica que es un grupo del dominio, así para dar o quitar acceso basta con cambiar a la persona de grupo):

![Definición de los recursos compartidos en smb.conf](capturas/12-smb-conf-recursos.png)

Los permisos van en dos capas que tienen que coincidir: los de Samba y los del sistema de ficheros. En Linux cada carpeta pasa a tener como propietario a su grupo:

![chown de cada carpeta a su grupo](capturas/12b-chown-grupos.png)

Y permisos `770`, así que solo root y los miembros del grupo pueden entrar:

![chmod 770 en las carpetas](capturas/12c-chmod-770.png)

Después reiniciamos Samba y comprobamos que volvía a arrancar bien:

![Estado del servicio después de reiniciar](capturas/12d-samba-estado.png)

| Recurso | Ruta | Quién entra |
|---|---|---|
| Administración | `\\srv-ice01\Administracion` | ADMINISTRACION y DIRECCION, lectura y escritura |
| Almacén | `\\srv-ice01\Almacen` | ALMACEN, lectura y escritura |
| Ventas | `\\srv-ice01\Ventas` | VENTAS, lectura y escritura |
| IT | `\\srv-ice01\IT` | IT_ADM, lectura y escritura |
| Perfiles | `\\srv-ice01\perfiles` | Cada usuario, solo su carpeta |

Para comprobarlo, un usuario de IT intentó abrir la carpeta de Administración desde `win-ice01`. Le salió "Acceso denegado", incluso escribiendo credenciales. En cambio, la carpeta de IT la abría sin problema.

![Acceso denegado a la carpeta de Administración para un usuario de IT](capturas/13-acceso-denegado.png)

![El mismo usuario entra sin problema en la carpeta de IT](capturas/13b-acceso-it.png)

## 6. Copias de seguridad

Queríamos tres cosas: que las copias se hicieran solas, que incluyeran todo lo necesario para recuperar el servicio y comprobar de verdad que se podían restaurar.

Dentro de `/backup` creamos una carpeta para las copias completas, otra para incrementales, otra para los logs y otra para hacer pruebas de restauración:

![Estructura de carpetas de /backup](capturas/14-backup-estructura.png)

El script `backup_completo.sh` crea cada vez una carpeta con la fecha y copia con `rsync` tres cosas: `/datos` (perfiles y carpetas), `/etc` (la configuración del servidor) y `/var/lib/samba` (la base de datos del dominio). Lo lanza `cron` cada noche a las 2:00 y deja un log de cada ejecución.

![Script de copia completa](capturas/15-backup-script.png)

La prueba de restauración: creamos un archivo en `/datos`, lanzamos la copia, borramos el archivo y lo recuperamos desde la copia con `rsync`. Al hacer `cat`, el contenido era el original.

![Prueba completa: copia, borrado y restauración del archivo](capturas/16-backup-restauracion.png)

Como guardar las copias solo dentro del mismo servidor no protege de un fallo de la placa, un incendio o un ransomware, ampliamos la política siguiendo la regla 3-2-1:

- **Disco externo:** `rsync` incremental diario a un disco USB montado en `/mnt/backup_externo`, que se puede sacar de la oficina.
- **Nube:** `rclone` para cifrar y subir las copias a un almacenamiento en la nube, fuera de la red local.

## 7. Monitorización con Nagios

Nagios 4 en el propio servidor, vigilando el host y los servicios críticos:

| Comprobación | Comando |
|---|---|
| Servidor activo | `check-host-alive` |
| Ping | `check_ping` (aviso con 100 ms o 20 % de pérdida) |
| SSH | `check_ssh` |
| DHCP | `check_udp` al puerto 67 |
| Samba | `check_tcp` al puerto 445 |
| DNS | `check_dns` de `glacianova.local` |
| Discos | `check_all_disks` (aviso al 20 % libre, crítico al 10 %) |
| Carga de CPU | `check_load` |

![Definición del host y de los primeros servicios](capturas/17-nagios-host-servicios.png)

![Resto de servicios vigilados](capturas/18-nagios-servicios.png)

Antes de reiniciar el servicio comprobamos que la configuración no tuviera errores:

![Verificación de la configuración de Nagios sin errores](capturas/19-nagios-verificacion.png)

Para probarlo paramos el servicio SSH a propósito y Nagios lo marcó como crítico.

## 8. Servidor de impresión

CUPS instalado en el servidor y habilitado para que arranque solo:

![Servicio CUPS activo](capturas/20-cups-servicio.png)

Por defecto CUPS solo se administra desde el propio servidor, así que con `cupsctl --remote-admin --remote-any` permitimos la administración desde la red local y abrimos el puerto 631 en UFW. Desde un cliente, por la interfaz web y con una cuenta del grupo `lpadmin`, creamos la impresora compartida con un controlador IPP genérico:

![Impresora publicada en CUPS](capturas/21-cups-impresora.png)

Por último, limitamos quién puede imprimir: solo los miembros del grupo `g-impresion-permitida`. Cualquier otro usuario recibe un acceso denegado al enviar un trabajo.

![Usuarios permitidos en la impresora](capturas/22-cups-usuarios-permitidos.png)

## 9. Acceso remoto

El acceso remoto a los equipos está bloqueado por defecto para los empleados y solo lo puede usar el grupo `IT_ADM`. Además, cada equipo tiene un administrador local de emergencia, para no perder el control de la máquina si fallara el servidor del dominio.

## 10. Propuesta de hardware y presupuesto

Como parte del encargo también propusimos el equipo físico y su coste:

| Concepto | Coste |
|---|---|
| Servidor HPE ProLiant ML110 Gen11 (Xeon Silver 4510, 64 GB DDR5, SSD 960 GB, doble fuente) | 6.189,00 € |
| 2 discos Seagate Enterprise 2 TB para el RAID 1 | 552,00 € |
| SAI Eaton Ellipse PRO 1200, para un apagado ordenado si se va la luz | 374,96 € |
| Disco externo Toshiba Canvio 4 TB para sacar copias fuera de la oficina | 142,95 € |
| 4 licencias de Windows 11 Pro (los equipos de IT llevan Ubuntu, sin coste) | 1.036,00 € |
| Implantación (50 h) y auditoría final | 3.600,00 € |
| **Total sin IVA** | **9.441,66 €** |

## Lo que aprendimos

- El orden importa: el RAID se hace al instalar, la IP fija antes del dominio y los grupos antes que los permisos. Saltarse el orden obliga a rehacer trabajo.
- Separar sistema, datos y copias en arrays distintos protege los datos ante una reinstalación y evita que un disco lleno deje sin copias.
- Los permisos de una carpeta compartida se deciden en dos sitios, Samba y el sistema de ficheros, y los dos tienen que decir lo mismo.
- Una copia que no se ha probado a restaurar no es una copia fiable.
- Repartir el trabajo con un tablero y una sola copia de las máquinas virtuales nos obligó a ser ordenados con las entregas semanales.
