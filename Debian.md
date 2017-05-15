# preparando debian Antes de usar el SCRIPT 

## Configurar sudo

```
$ su

# apt-get install sudo

# usermod -a -G sudo $USER

# groups $USER
```
$USER ,Tiene que ser igual al usuario , el cual desea que tenga 
permisos de administrador , es decir pueda ejecutar acciones con `sudo`

saber el usuario acual

```
$ echo $USER

```


"ahora podras usar sudo"


# Configurar comandos ifconfig y route en Debian 
para que  puedas ejecutarse como 
 usuario no root ( es el usuario que aparece $ ese simbolo en la Terminal )
 y el Usuario root ( aparece ese simbolos # en la Terminal )

 El usuario root en GNU/Linux es el usuario que tiene acceso y permisos de todo el sistema.
 Los usuarios normales (Usuario No root )no tienen este acceso por razones de seguridad en GNU/Linux

```
$ su

#  ln -s /sbin/ifconfig /usr/bin/ifconfig


$ ifconfig


# ln -s /sbin/route /usr/bin/route

$ route

```
