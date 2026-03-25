# Работа с файлами (повторение)
1. Определить модель процессора, используя в качестве источника данных файл `/proc/cpuinfo`
  - (`grep "model name" /proc/cpuinfo | head -n 1`)
<img width="631" height="92" alt="image" src="https://github.com/user-attachments/assets/85937bb8-04c1-46f3-a44e-e5656c456fa3" />

2. Вывести список всех портов в состоянии `LISTEN` на ВМ
  - (`ss -tuln`)
<img width="810" height="455" alt="image" src="https://github.com/user-attachments/assets/2ae7c08d-2e5a-4d77-9647-5f50d58c30e1" />

3. Найти процесс запущенного выше приложения и вывести его `PID`
  - (`ps aux | grep -i netstat | awk '{print$2}'`)
<img width="962" height="153" alt="image" src="https://github.com/user-attachments/assets/31ae443a-82bd-40ed-8a98-66cbd698858a" />

4. Из вывода команды `ip -4 -o a` вывести только ip-адреса
  - (`ip -4 -o a | awk '{print $4}' | cut -d/ -f1`)
<img width="599" height="86" alt="image" src="https://github.com/user-attachments/assets/c746e5ae-749d-4b56-82d4-368df2d67ce9" />

5. Отфильтровать из вывода команды `dmesg` только ошибки
  - (`dmesg | grep -Ei "error|fail|critical"`)
<img width="1037" height="600" alt="image" src="https://github.com/user-attachments/assets/1f80a1d3-ac61-4c93-a85d-6c61451bb060" />

6. Создать файл `ssh_list.txt`, содержимым которого будет результат команды `ls -l /etc/ssh/`
  - (`ls -l /etc/ssh/ > ssh_list.txt`)
<img width="754" height="384" alt="image" src="https://github.com/user-attachments/assets/3830e4fa-8841-400e-8fe1-03f57853ea89" />

7. Выполнить команду `cat ssh_list.txt nosuchfile.txt`; стандартный поток ошибок `(stderr)` перенаправить в файл `errors.log`
  - (`cat ssh_list.txt nosuchfile.txt 2> errors.log`)
<img width="695" height="380" alt="image" src="https://github.com/user-attachments/assets/6914a335-b251-4cb7-a2c7-3590a5e6e012" />

8. Выполнить команду `cat ssh_list.txt nosuchfile.txt`, но теперь ОБА потока `(stdout и stderr)` перенаправить в файл `output.log`
  - (`cat ssh_list.txt nosuchfile.txt > output.log 2>&1`)
<img width="700" height="376" alt="image" src="https://github.com/user-attachments/assets/ddf85313-d584-44bc-912b-f6f18c1de8d1" />

9. В файле `ssh_list.txt` найти все строки, содержащие `config` и одновременно вывести результат на экран, и в файл `ssh_confs.txt`
  - (`grep "config" ssh_list.txt | tee ssh_confs.txt`)
<img width="644" height="251" alt="image" src="https://github.com/user-attachments/assets/9a31b946-473a-4c63-9ccb-ccaf3d907d80" />

10. С помощью cat создать файл `hello_cat` с содержимым
  - (`cat > hello_cat`)
<img width="517" height="382" alt="image" src="https://github.com/user-attachments/assets/8cf7e3c0-3bdc-45dc-9ddf-6f1dd4654e8e" />


# Работа с пользователями (повторение)

1. Создать директорию `/opt/srv/backups` с владельцем `root` и группой владельцев `admins` с нужными правами
  - (`sudo groupadd admins`)
  - (`sudo mkdir -p /opt/srv/backups`)
  - (`sudo chown root:admins /opt/srv/backups`)
  - (`sudo chmod 770 /opt/srv/backups`)
<img width="649" height="228" alt="image" src="https://github.com/user-attachments/assets/5e20049b-782f-4aa2-af24-7b1a15347091" />

2. Создать пользователя `backup`, добавить его в группу `admins`
  - (`sudo useradd -m backup`)
  - (`sudo usermod -aG admins backup`)
  - (`groups backup`)
<img width="623" height="182" alt="image" src="https://github.com/user-attachments/assets/b09a24bc-280b-441c-8b2f-1cc47e6a0957" />

3. Создать группу `web-users`
  - (`sudo groupadd web-users`)
<img width="491" height="106" alt="image" src="https://github.com/user-attachments/assets/f929d815-c0aa-48c6-85b3-cf0dfdcc570e" />

4. Переключиться на пользователя `backup` и проверить доступ к директории `/opt/srv/backups` создав там файл `test-bkp` с содержимым `Test backup`
  - (`su - backup`)
  - (`echo "Test backup" > /opt/srv/backups/test-bkp`)
  - (`ls -l /opt/srv/backups`)
  - (`cat /opt/srv/backups/test-bkp`)
<img width="695" height="224" alt="image" src="https://github.com/user-attachments/assets/2b044a9b-2263-431e-8c27-5f2d2f9c2f78" />


5. Создать директорию `/opt/srv/nginx`, установить владельцем директории `www-data`, а группой `web-users`; назначить права на директорию
  - (`sudo mkdir -p /opt/srv/nginx`)
  - (`sudo chown www-data:web-users /opt/srv/nginx`)
  - (`sudo chmod 750 /opt/srv/nginx`)
<img width="711" height="130" alt="image" src="https://github.com/user-attachments/assets/a9ef0952-47fb-4f88-8c2c-61235946f868" />

6. Создать пользователя `designer` и добавить его в группу `web-users`
  - (`sudo useradd -m designer`)
  - (`sudo usermod -aG web-users designer`)
  - (`groups designer`)
<img width="565" height="220" alt="image" src="https://github.com/user-attachments/assets/b6d337a5-1640-4158-a2cc-f3272729c316" />

7. Переключиться на пользователя `designer` и проверить доступ к директории `/opt/srv/nginx` - создать в ней файл `server.conf` с любым содержимым Выйти из под пользователя `designer` и добавить группе `web-users` права на запись в `/opt/srv/nginx`; снова переключиться на `designer` и попробовать создать `server.conf` с любым содержимым
  - (`su - designer`)
  - (`echo "server config" > /opt/srv/nginx/server.conf`)
  - выходим
  - (`sudo chmod 770 /opt/srv/nginx`)
  - снова заходим под designer и проверяем
  - (`ls -l /opt/srv/nginx`)
<img width="734" height="330" alt="image" src="https://github.com/user-attachments/assets/3f1b5814-8506-44cd-820a-5b04bfce45b0" />

8. Создать сервисного (служебного) пользователя `backend` без возможности входа в систему
  - (`sudo useradd -r -s /usr/sbin/nologin backend`)
<img width="637" height="101" alt="image" src="https://github.com/user-attachments/assets/7f4d233a-e6ca-4796-82a2-25f905674bca" />

9. Переименовать пользователя `backend` в `apps-user`. Изменился ли UID?
  - (`sudo usermod -l apps-user backend`)
  - (`cat /etc/passwd | grep apps-user`)
  - нет не изменился
<img width="551" height="132" alt="image" src="https://github.com/user-attachments/assets/6d0adcc9-f914-4a6f-93ba-694841fe3d9f" />

# Работа с systemd (повторение)
# Orange buttons
1. Создаем директорию `/opt/srv/orange-buttons` и клонируем репозиторий
<img width="636" height="76" alt="image" src="https://github.com/user-attachments/assets/b3421195-f232-44b1-9a2f-3d0f356abec0" />

2. Приложение будем запускать от пользователя `www-data`, так же создаем виртуальное окружение от имени этого пользователя
  - (`sudo chown -R www-data:www-data /opt/srv/orange-buttons`)
  - (`sudo -u www-data python3 -m venv /opt/srv/orange-buttons/venv`)
<img width="1032" height="101" alt="image" src="https://github.com/user-attachments/assets/2282a986-43c6-4282-ae8c-4a118716c7ce" />

3. Отредактируем Unit файл
  - (`sudo nano /etc/systemd/system/orange-buttons.service`)
<img width="842" height="320" alt="image" src="https://github.com/user-attachments/assets/73f99d3c-d8a1-4169-a925-74ceb072603e" />

4. Проверим
<img width="1034" height="393" alt="image" src="https://github.com/user-attachments/assets/13ef66c4-4bc0-440f-a011-888c84a607a1" />
<img width="1277" height="922" alt="image" src="https://github.com/user-attachments/assets/89e6075c-1f49-47db-8763-31f20d74c94c" />

# simple-http-server

1. Создаем группу и пользователя
  - (`sudo groupadd webgroup`)
  - (`sudo useradd -r -g webgroup -s /usr/sbin/nologin webadmin`)
<img width="777" height="94" alt="image" src="https://github.com/user-attachments/assets/4f2582a8-f059-499c-b4d7-b1d67c30747d" />

2. Создадим директорию `/opt/srv/webapp` и склонируем туда репозиторий
<img width="377" height="102" alt="image" src="https://github.com/user-attachments/assets/d3e214c0-fef4-4ff4-8b02-7841e8791793" />

3. Раздадим нужный доступ
  - (`sudo chown -R webadmin:webgroup /opt/srv/webapp`)
<img width="622" height="236" alt="image" src="https://github.com/user-attachments/assets/88f9c25d-722a-43f3-b2f3-e363026bde62" />

4. Создадим виртуальное окружение
  - (`sudo -u webadmin python3 -m venv /opt/srv/webapp/venv`)
5. Отредактируем Unit файл
<img width="719" height="355" alt="image" src="https://github.com/user-attachments/assets/50b73502-9bf8-4c27-8417-5327e8f54afa" />

6. Приложение не запустилось смотрим логи
<img width="1245" height="360" alt="image" src="https://github.com/user-attachments/assets/94da9fe9-3df8-416e-8a22-85a1474aff4c" />

  - (`sudo journalctl -u webapp -n 50 --no-pager`)
<img width="1237" height="376" alt="image" src="https://github.com/user-attachments/assets/c8a22222-33fd-42fe-ad62-74f755f3886e" />

7. Видим ошибку `No such file or directory`, надо исправить файл `app.py`. Исправим директорию на `/opt/srv/webapp/content` и добавим папку `content`
<img width="719" height="182" alt="image" src="https://github.com/user-attachments/assets/361b7e89-fb98-41d9-98d3-72d7c315dd9e" />

8. Теперь все работает
<img width="1244" height="335" alt="image" src="https://github.com/user-attachments/assets/5cd308d1-b3bf-4f59-b25e-e9e31c4d5c80" />
