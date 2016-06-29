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

[admin@MikroTik] /ip hotspot user profile> add name=guest idle-timeout=__INTERVAL__ shared-users=1 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=guest-input outgoing-filter=guest-output rate-limit=10M/10M

[admin@MikroTik] /ip hotspot user profile> add name=student idle-timeout=__INTERVAL__ shared-users=3 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=student-input outgoing-filter=student-output

[admin@MikroTik] /ip hotspot user profile> add name=staff idle-timeout=__INTERVAL__ shared-users=3 keepalive-timeout=__INTERVAL__ mac-cookie-timeout=__INTERVAL__ incoming-filter=staff-input outgoing-filter=staff-output
```