Домашнее задание написано на последних слайдах в презентации.

Код с семинара, скачать и понять https://drive.google.com/file/d/1aW53N1R7cxP5OPtgifjrEWn2KkJVDXgU/view?usp=sharing
Конфиг супервизора, положить в /etc/supervisor/conf.d
```
[program:worker]
process_name=%(program_name)s_%(process_num)02d 
command=php8.2 ПУТЬДОФАЙЛА_RUNNER -c handle_events_daemon
autostart=true
autorestart=true
user=www-data
numprocs=1
redirect_stderr=true
stdout_logfile=/var/log/worker
```

```
php runner -c save_event --name 'name' --receiver 1 --text 'text' --cron '* * * * *' * * * * * php runner -c handle_events
```

### Solution
Закидываем файлы в нужную папку (в нашем случае: /home/reminder-bot/php/learning/cur/), затем редактируем файл в супервизорде:

![screen-1](screenshots/screen-1.png)

Получаем следующий конфиг:

![screen-2](screenshots/screen-2.png)

Перезагружаем супервизорд:

![screen-3](screenshots/screen-3.png)

Однако в моем случае после проверки статуса запуска возникает ошибка:

![screen-4](screenshots/screen-4.png)
которая в нашем случае решается добавлением строчки: 
![screen-5](screenshots/screen-5.png) в конфиг

Итоговый конфиг:

![screen-6](screenshots/screen-6.png)

Снова перезагружаем супервизорд:

![screen-3](screenshots/screen-3.png)

Теперь всё выглядит правильно и скрипт загружается:

![screen-7](screenshots/screen-7.png)

Теперь попробуем остановить процесс:

![screen-8](screenshots/screen-8.png)

Как мы видим, процесс перезапустился.