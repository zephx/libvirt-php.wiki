###Configurar FQDN
> vi /etc/sysconfig/network

> HOSTNAME=srv1.exemple

###Modo Bridge para VMs
>
* yum install bridge-utils
* service NetworkManager stop
* chkconfig NetworkManager off
* chkconfig network on
* service network start

###Modificando eth0
>
vi /etc/sysconfig/network-scripts/ifcfg-eth0

> DEVICE=eth0 <br>
> TYPE=Ethernet <br>
> ONBOOT=yes <br>
> NM_CONTROLLED=yes <br>
> BRIDGE=br0 <br>

###Criando br0
> vi /etc/sysconfig/network-scripts/ifcfg-br0

> DEVICE=br0 <br>
> ONBOOT=yes <br>
> NM_CONTROLLED=yes <br>
> TYPE=Bridge <br>
> BOOTPROTO=none <br>
> IPADDR=10.10.1.105 <br>
> NETMASK=255.255.255.0 <br>
> GATEWAY=10.10.1.1 <br>
> DNS1=8.8.8.8 <br>
> DNS2=8.8.4.4

> service network restart

###Instalando ferramentas
SELinux [HOMOLOGAÇÃO]

> vi /etc/selinux/config <br>
SELINUX=permissive <br>
reboot

###Ferramentas para Virtualização

> yum install kvm qemu-kvm python-virtinst libvirt libvirt-python virt-manager libguestfs-tools <br>
chkconfig libvirtd on <br>
service libvirtd start

###Ferramentas para Compilação

> yum groupinstall "Development Tools"

###Configurar libvirt

Abra e Modifique as Configurações do arquivo:

> vi /etc/libvirt/libvirtd.conf

Descomentar e definir valores:

> listen_tls = 0 <br>
> listen_tcp = 1 <br>
> tcp_port = "16509" <br>
> listen_addr = "127.0.0.1" <br>
> mdns_adv = 0 <br>
> auth_tcp = "sasl"

Altere o arquivo:
> vi /etc/sysconfig/libvirtd

> LIBVIRTD_ARGS="--listen" <br>

Execute o seguinte comando:

> saslpasswd2 -a libvirt root

###Instalar Servidor Web

> Instale e configure o apache

> yum install httpd <br>
> chkconfig httpd on <br>
> mv /var/www/html /var/www/public_html <br>
> vi /etc/httpd/conf/httpd.conf <br>
> Altere as seguintes informações <br>

> DocumentRoot "/var/www/public_html" <br>

> <Directory /> <br>
>    Options FollowSymLinks <br>
>    AllowOverride All <br>
> </Directory> <br>

> <Directory "/var/www/public_html"> <br>
>    Options Indexes FollowSymLinks <br>
>    AllowOverride All <br>
> </Directory> <br>

> DirectoryIndex index.html index.php <br>

Instalando PHP5.5

> rpm -Uvh https://mirror.webtatic.com/yum/el6/latest.rpm

Agora podemos instalar

> yum install php55w php55w-devel

Teremos que Compilar o libvirt-php ea biblioteca SSH2

Ferramentas

> yum install libvirt-devel libxslt libxml2-devel openssl-devel

Acesse http://libvirt.org/php/downloads.html e baixa a última versão

> wget http://libvirt.org/sources/php/libvirt-php-0.4.8.tar.gz <br>
> tar vzxf libvirt-php-0.4.8.tar.gz <br>
> cd libvirt-php-0.4.8 <br>
> ./configure <br>
> make <br>
> make install

Acesse http://libssh2.org e baixe a última versão

> wget http://libssh2.org/download/libssh2-1.4.3.tar.gz <br>
> tar vxzf libssh2-1.4.3.tar.gz <br>
> cd libssh2-1.4.3 <br>
> ./configure <br>
> make <br>
> make install

Agora precisamos baixar o PHP-SSH2 http://pecl.php.net/package/ssh2

> wget http://pecl.php.net/get/ssh2-0.12.tgz <br>
> tar vxzf ssh2-0.12.tgz <br>
> cd ssh2-0.12 <br>
> phpize <br>
> ./configure --with-ssh2 <br>
> make <br>
> make install

Para finalizar, precisamos adicionar a extensão no php.ini

> vi /etc/php.ini <br>
> extension=ssh2.so

Configurar SSH

Instalar xauth

> yum install xauth

Habilitar X11 SSH

> vi /etc/ssh/sshd_config <br>
> port 22 <br>
> PermitRootLogin yes <br>
> PasswordAuthentication yes <br>
> X11Forwarding yes <br>
> PermitTunnel yes

Se houver erro ao abrir o virt-manager D-Bus:

> sh -c 'dbus-uuidgen > /var/lib/dbus/machine-id'

Erro de fonte:

> yum install dejavu-lgc-sans-fonts

Erro de permissão:

> Ok, problem fixed. I've edited the "/etc/libvirt/qemu.conf" file and add the lines: user = "root" group = "root"