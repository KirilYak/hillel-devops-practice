# Runbook: сервіси shop на VM devops

<!-- Скопіюйте цей файл у docs/runbook.md і заповніть усі розділи реальними даними з вашої VM. -->

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | /usr/lib/systemd/system/nginx.service | root     nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
www-data nginx: worker process | access.log  error.log , journal:93e613d0699d477b99955ba6aca12867  | конфіг сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | /etc/systemd/system/shop-status.service | shop:shopdev |  /var/log/journal | скрипт `/usr/local/bin/shop-status` (оновлюємо вручну з репозиторію) |

## Алгоритм діагностики, коли сервіс не працює

Посотреть статус ошибки сервиса, проверить журнал - там можно видеть причину остановки, определить
юнит, порпробовать самому запустить сервис чтобы на лету увмдеть как он стартует и почему останалвивается, проверить права на папкии файлы (пользователь/группа)
проверить командой systemd-analyze verify  синстаксис

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** сервис упал
- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**
  ```text
  ubuntu@devops:~/hillel-devops-practice$ sleep 3; systemctl status shop-status
● shop-status.service - shop status writer
     Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-12-29 11:39:11 EET; 9s ago
 Invocation: a2a754e73e1e42c9ba848959585dd519
   Main PID: 5938 (bash)
      Tasks: 2 (limit: 3504)
     Memory: 1.7M (max: 64M, available: 62.2M, peak: 2.4M)
        CPU: 52ms
     CGroup: /system.slice/shop-status.service
             ├─5938 bash /usr/local/bin/shop-status
             └─5945 sleep 30

Dec 29 11:39:11 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
Dec 29 11:39:11 devops systemd[1]: Started shop-status.service - shop status writer.
Dec 29 11:39:11 devops shop-status[5938]: shop-status: старт (user=shop, pid=5938, root=/srv/shop/www, interval=30s)
Dec 29 11:39:11 devops shop-status[5938]: shop-status: оновлено /srv/shop/www/status.json (2026-12-29T09:39:11Z, user=shop, pid=5938)

  ```
- **Причина (хто підняв сервіс і чому):** systemd поднял потому что демон следит чтобы сервис работал
- **Виправлення:** автоматически

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** сервис упал
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**
  ```text
  ubuntu@devops:~/hillel-devops-practice$ systemctl status shop-status; journalctl -u shop-status -n 5
● shop-status.service - shop status writer
     Loaded: loaded (/etc/systemd/system/shop-status.service; enabled; preset: enabled)
     Active: activating (auto-restart) (Result: exit-code) since Tue 2026-12-29 11:42:11 EET; 1s ago
 Invocation: 10c6a4c37244413782fc07969611f31d
    Process: 6104 ExecStart=/usr/local/bin/shop-statuss (code=exited, status=203/EXEC)
   Main PID: 6104 (code=exited, status=203/EXEC)
   Mem peak: 1.9M
        CPU: 20ms
Dec 29 11:42:11 devops systemd[1]: Started shop-status.service - shop status writer.
Dec 29 11:42:11 devops (shop-statuss)[6104]: shop-status.service: Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory
Dec 29 11:42:11 devops (shop-statuss)[6104]: shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statuss: No such file or directory
Dec 29 11:42:11 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=203/EXEC
Dec 29 11:42:11 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.

  ```
- **Причина:** опечатка
- **Виправлення:** исправление ошибки

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** сайт не рабоатет
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`):**
  ```text
   journalctl -u shop-status -f
Dec 29 11:42:44 devops systemd[1]: Stopping shop-status.service - shop status writer...
Dec 29 11:42:44 devops systemd[1]: shop-status.service: Deactivated successfully.
Dec 29 11:42:44 devops systemd[1]: Stopped shop-status.service - shop status writer.
Dec 29 11:42:44 devops systemd[1]: shop-status.service: Start request repeated too quickly.
Dec 29 11:42:44 devops systemd[1]: shop-status.service: Failed with result 'start-limit-hit'.
Dec 29 11:42:44 devops systemd[1]: Failed to start shop-status.service - shop status writer.
Dec 29 11:46:05 devops systemd[1]: Started shop-status.service - shop status writer.
Dec 29 11:46:05 devops shop-status[6392]: shop-status: старт (user=shop, pid=6392, root=/srv/shop/www, interval=30s)
Dec 29 11:46:05 devops shop-status[6392]: shop-status: оновлено /srv/shop/www/status.json (2026-12-29T09:46:05Z, user=shop, pid=6392)
Dec 29 11:46:35 devops shop-status[6392]: shop-status: оновлено /srv/shop/www/status.json (2026-12-29T09:46:35Z, user=shop, pid=6392)
Dec 29 11:47:05 devops shop-status[6392]: shop-status: немає права запису в /srv/shop/www для користувача shop
Dec 29 11:47:05 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE

  ```
- **Причина:** изменились права на запись
- **Виправлення та як не допустити знову:** исправить


<!-- Завдання з зірочкою (опційно): додайте нижче розділ ## Hardening shop-status
     із порівнянням systemd-analyze security shop-status до і після додаткових обмежень. -->
