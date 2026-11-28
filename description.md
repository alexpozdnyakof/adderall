# adderall — управление режимом бодрствования хомлабы

Цель: одной командой переводить все машины между "режимом работы" (не засыпают)
и "режимом сна" (засыпают по своим таймерам).

Сценарий: пришёл работать → разбудил машины руками и залогинился → `adderall on`
→ машины больше не уходят в сон. Закончил → `adderall off` → каждая машина
засыпает так, как настроена.

Удалённое пробуждение (Wake-on-LAN) не используется: все машины на Wi-Fi,
WoL по Wi-Fi не работает.

## Машины (hosts.conf)

- macbook air с macos — текущая машина (локально, без ssh)
- macbook pro — ssh macbookpro (macOS)
- asus vivo с arch, headless tty — ssh arch_vivo
- hp с kali xfce — ssh kalihp
- ~~asus с kalizx~~ — сломан, не участвует

## Механика

- `adderall on`
  - macOS (air, macbookpro): `caffeinate -dims` в фоне, pid в /tmp/adderall.pid
  - linux (arch_vivo, kalihp): `sudo -n systemd-inhibit --what=sleep:idle:handle-lid-switch
    --mode=block sleep infinity` в фоне (нужен passwordless sudo)
  - kalihp: дополнительно отключается скринлокер (light-locker / xfce4-screensaver /
    xscreensaver — автоопределение), чтобы экран не запрашивал пароль
- `adderall off` — убить процессы-удержатели по pid-файлу, вернуть скринлокер.
  Явный suspend не шлётся: машины засыпают по своим таймерам.
- `adderall status` — доступность по ssh и текущий режим каждой машины.
- Недоступная машина — предупреждение, остальные обрабатываются.
- Команды на машины выполняются параллельно.

## Файлы

- `adderall` — bash-скрипт (запускается только с air)
- `hosts.conf` — список машин: `имя|тип|ssh-алиас`, типы: mac-local, mac-ssh, linux-ssh
