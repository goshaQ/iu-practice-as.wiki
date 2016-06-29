##Создание и настройка групп пользователей HotSpot
Разграничение групп пользователей по уровням доступа в интернет реализуется за счет поддержки HotSpot функции user profile. Принцип работы заключается в том, что после аутентификации FreeRADIUS сервер сообщает HotSpot, к какой группе принадлежит пользователь, и HotSpot применяет необходимые ограничения, описанные для соответствующей группы в user profile, на пользователя. Таким образом, сначала необходимо создать и настроить группы пользователей на оборудовании MikroTik, затем настроить FreeRADIUS так, чтобы после аутентификации он сообщал о принадлежности к группе.

Создайте в firewall оборудования MikroTik цепи, отвечающие за фильтрацию входящего/исходящего трафика, для каждой группы пользователей:
```
[admin@MikroTik] /ip firewall filter 
# укажите переход с цепи forward на цепь hotspot, которая будет содержать правила для
# фильтрации трафика для каждого пользователя в соответствии с его группой пользователя

[admin@MikroTik] /ip firewall filter> add chain=forward action=jump jump-target=hotspot
# ниже перечислены правила, необходимые для инициализации цепей, после настройки которых
# необходимо удалить эти правила 

[admin@MikroTik] /ip firewall filter> add chain=guest-input
[admin@MikroTik] /ip firewall filter> add chain=guest-output

[admin@MikroTik] /ip firewall filter> add chain=student-input
[admin@MikroTik] /ip firewall filter> add chain=student-output

[admin@MikroTik] /ip firewall filter> add chain=staff-input
[admin@MikroTik] /ip firewall filter> add chain=staff-output
[admin@MikroTik] /ip firewall filter>
```
Создайте в user profile группы пользователей HotSpot:
```
[admin@MikroTik] /ip hotspot user profile
# idle-timeout - интервал, в течении которого пользователь может оставаться неактивным.
# По истечении пользователя выбрасывает из системы
# keepalive-timeout - частота опроса пользователя для проверки, активен он или нет.
# mac-cookie-timeout - интервал, в течении которго mac-cookie действительны
# shared-users - количество одновременных устройств, авторизированных в системе под одним пользователем
# incoming-filter - фильтр на входящий трафик
# outgoing-filter - фильтр на исходящий трафик
# rate-limit - ограничение скорости на upload/download
# при создании HotSpot создается группа admin, которая имеет тип default, куда попадает любой
# пользователь, у которого не определена группа. Измените ее и сделайте группой с низшим уровнем доступа

[admin@MikroTik] /ip hotspot user profile> set admin name=guest idle-timeout=__INTERVAL__ shared-users=1 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=guest-input outgoing-filter=guest-output rate-limit=10M/10M

[admin@MikroTik] /ip hotspot user profile> add name=student idle-timeout=__INTERVAL__ shared-users=3 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=student-input outgoing-filter=student-output

[admin@MikroTik] /ip hotspot user profile> add name=staff idle-timeout=__INTERVAL__ shared-users=3 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=staff-input outgoing-filter=staff-output
# профиль для администратора системы 

[admin@MikroTik] /ip hotspot user profile> add name=admin idle-timeout=__INTERVAL__ shared-users=3 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__
```
Принадлежности к группе пользователей должна быть предопределена. В системе, при авторизации, используя SMS, VK или TG, пользователь автоматически попадает в группу guest, что подтверждает запись в базе данных в таблице radusergroup. Однако, если используется авторизация через Active Directory, принадлежность к группе пользователей HotSpot проверяется членством в соответствующей группе AD, то есть сначала необходимо создать группу AD `student` и `staff` и добавить туда пользователей в соответствии с необходимым уровнем доступа.

Укажите ответ, который должен отправить FreeRADIUS при успешной авторизации через SMS, VK или TG на HotSpot:
```
psql -U __PGUSRNAME__
# поскольку в базе данных хранятся данные пользователей, принадлежащих к группе guest,
# достаточно указать ответ при успешной авторизации только для этой группы

=>INSERT INTO radgroupreply VALUES (1, 'guest', 'Mikrotik-Group', ':=', 'guest');
\q
```
Создайте и подключите два новых модуля FreeRADIUS ответственных за проверку принадлежности пользователя к группе Active Directory при авторизации:
```
cp /etc/raddb/mods-available/ntlm_auth /home
mv /home/ntlm_auth /etc/raddb/mods-available/ntlm_auth.student
ln -s /etc/raddb/mods-available/ntlm_auth.student /etc/raddb/mods-enabled

cp /etc/raddb/mods-available/ntlm_auth /home
mv /home/ntlm_auth /etc/raddb/mods-available/ntlm_auth.staff
ln -s /etc/raddb/mods-available/ntlm_auth.staff /etc/raddb/mods-enabled
```
Отредактируйте их следующим образом:
```
ntlm_auth.student
	exec ntlm_auth.student {
	        wait = yes
        	program = "/usr/bin/ntlm_auth --request-nt-key --domain=EDU.INNOPOLIS.RU --username=%{mschap:User-Name} --password=%{User-Password} --require-membership-of=__ADSUBDOM__\\student"
	}
ntlm_auth.staff
	exec ntlm_auth.student {
        	wait = yes
        	program = "/usr/bin/ntlm_auth --request-nt-key --domain=EDU.INNOPOLIS.RU --username=%{mschap:User-Name} --password=%{User-Password} --require-membership-of=__ADSUBDOM__\\staff"
	}
```
Добавьте два новых способа авторизации и укажите ответ, который должен отправить FreeRADIUS при успешной авторизации через Active Directory на HotSpot, отредактировав файлы default и inner-tunnel, расположенныe в каталоге /etc/raddb/sites-available
```
default/inner-tunnel
	authorize {
		...
		# 
		pap
	
		# учтите, что лучше всего располагать проверку на принадлежность к группе в порядку возрастания
		# уровня доступа, так, если пользователь состоит одновременно в группах staff и student, он
		# получит максимальный уровень доступа для этих двух групп

		ntlm_auth.staff {
		        reject = 1
		}
		if (ok) {
		        update control {
		                Auth-Type = "ntlm_auth"
		        }
		        update reply {
		                Mikrotik-Group := "student"
		        }
		}

		ntlm_auth.student {
		        reject = 1
		}
		if (ok) {
		        update control {
		                Auth-Type = "ntlm_auth"
		        }
		        update reply {
		                Mikrotik-Group := "staff"
		        }

		}
	}
```
Для завершения настройки и приведения изменений в силу необходимо перезапустить FreeRADIUS сервер.