# adderall — управление режимом бодрствования хомлабы

Цель: одной командой переводить все машины между "режимом работы" (не засыпают)
и "режимом сна" (засыпают по своим таймерам).

Сценарий: пришёл работать → разбудил машины руками и залогинился → `adderall on`
→ машины больше не уходят в сон. Закончил → `adderall off` → каждая машина
засыпает так, как настроена.

Удалённое пробуждение (Wake-on-LAN) не используется: все машины на Wi-Fi,
WoL по Wi-Fi не работает.

## Команды

- `adderall on|off|status` — переключить/показать режим всех машин (параллельно)
- `adderall list` — показать конфиг хостов
- `adderall add <имя> <ssh-алиас> [тип]` — добавить машину; тип определяется
  автоматически (uname + проверки), можно форсировать третьим аргументом;
  при добавлении linux проверяется passwordless sudo
- `adderall remove <имя>` — убрать машину (локальную машину удалить нельзя)

## Машины (hosts.conf)

- macbook air с macos — текущая машина (локально, без ssh)
- macbook pro — ssh macbookpro (macOS)
- asus vivo с arch, headless tty — ssh arch_vivo
- hp с kali xfce — ssh kalihp (нужен NOPASSWD sudo для systemd-inhibit)
- ~~asus с kalizx~~ — сломан, не участвует
- huawei (Termux) — кандидат на добавление как android-ssh, когда появится в сети

## Механика

- `on`
  - macOS: `caffeinate -dims` в фоне, pid в /tmp/adderall.pid
  - linux: `sudo -n systemd-inhibit --what=sleep:idle:handle-lid-switch
    --mode=block sleep infinity` в фоне (нужен passwordless sudo)
  - android (Termux): `termux-wake-lock`, маркер-файл ~/.adderall.on
  - linux с DE: дополнительно отключается скринлокер (light-locker /
    xfce4-screensaver / xscreensaver — автоопределение)
- `off` — снять удержание (kill по pid-файлу / termux-wake-unlock), вернуть
  скринлокер. Явный suspend не шлётся: машины засыпают по своим таймерам.
- `status` — доступность по ssh и текущий режим каждой машины.
- Недоступная машина — предупреждение, остальные обрабатываются.

## Файлы

- `adderall` — скрипт на Python 3 (stdlib), запускается только с air;
  симлинк ~/.local/bin/adderall
- `hosts.conf` — список машин: `имя|тип|ssh-алиас`,
  типы: mac-local, mac-ssh, linux-ssh, android-ssh
