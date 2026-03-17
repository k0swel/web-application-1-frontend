# Инструкция по деплою фронтенда.
1. Зайти на веб-сервер по SSH (**ssh debian@37.18.14.43**)
2. Запустить bash скрипт (**sudo /home/debian/frontend/deploy/start_site.sh &**)

Написал **systemd unit** файл, так удобнее:
```shell
[Unit]
Description="Frontend сервис web-lab1"
After=network.target

[Service]
Type=simple
User=root
ExecStart= /home/debian/frontend/deploy/start_site.sh

[Install]
WantedBy=multi-user.target
```
