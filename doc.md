##Использование Actieve Directory как хранилище пользователей HotSpot
Конфигурирование FreeRADIUS сервера для использования Active Directory как хранилище пользователей HotSpot состоит из двух шагов:
* конфигурирование Samba сервера и подключение к домену Active Directory
* конфигурирование FreeRADIUS сервера для использования модуля `ntlm_auth` для аутентификации пользователей

Первым делом необходимо установить пакеты Samba и Winbind:<br />
`yum install samba samba-winbind samba-winbind-modules`

Конфигурации Samba и Winbind производится в файле smb.conf, который расположен в директории /etc/samba:
```
smb.conf
[global]
	# поддомен, выделенный для AD

	workgroup = EDU
	# данные для журналирования

	log file = /var/log/samba/log.%m
	max log size = 50

	# параметр, указывающий на метод аутентификации  
	security = ADS
	# механизм для хранения информации о пользователях
	passdb backend = smbpasswd
	# url по которому доступен AD

	realm = EDU.INNOPOLIS.RU
	# использовать ли шифрование при передачи паролей между сервером и клиентом

        encrypt passwords = yes

	# запретите samba становится контроллером AD

	domain master = no
   	local master = no
   	preferred master = no
   	domain logons = no
	# отключите поддержку принтеров

	load printers = no
	show add printer wizard = no
   	printcap name = /dev/null 
	# разрешите winbind использовать enum для пользователей и групп

	winbind enum users = yes
	winbind enum groups = yes

	# разрешите winbind управлять пользователями без доменной части в имени пользователя 
	winbind use default domain = yes

	idmap uid = 600 - 20000
	idmap gid = 600 - 20000

#============================ Share Definitions ==============================

[homes]
	comment = Home Directories
	browseable = no
	writable = yes
;	valid users = %S
;	valid users = MYDOMAIN\%S

[printers]
	comment = All Printers
	path = /var/spool/samba
	browseable = no
	guest ok = no
	writable = no
	printable = yes

# Un-comment the following and create the netlogon directory for Domain Logons:
;	[netlogon]
;	comment = Network Logon Service
;	path = /var/lib/samba/netlogon
;	guest ok = yes
;	writable = no
;	share modes = no

# Un-comment the following to provide a specific roving profile share.
# The default is to use the user's home directory:
;	[Profiles]
;	path = /var/lib/samba/profiles
;	browseable = no
;	guest ok = yes

# A publicly accessible directory that is read only, except for users in the
# "staff" group (which have write permissions):
;	[public]
;	comment = Public Stuff
;	path = /home/samba
;	public = yes
;	writable = yes
;	printable = no
;	write list = +staff
```