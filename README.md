# Fail2ban SSH Protection / Защита SSH с Fail2ban

[English](#english) | [Русский](#русский)

## English

A small configuration example for using Fail2ban to reduce SSH brute-force
attempts on a systemd-based Debian or Ubuntu server.

### What it does

- Enables the Fail2ban `sshd` jail.
- Uses systemd as the SSH log backend.
- Ignores loopback addresses.
- Bans an address for one day after three failures within one minute.

Fail2ban is a defensive control, not a replacement for SSH key authentication,
system updates, firewall rules, or monitoring. These example thresholds may
not suit every server.

### Requirements

- Debian or Ubuntu with systemd.
- Administrative access to the server.
- Fail2ban and an SSH service installed.

The configuration syntax has been checked with the following distribution
packages:

| Distribution | Fail2ban package | Result |
| --- | --- | --- |
| Debian 13 (trixie) | `1.1.0-8` | `fail2ban-client -t` passed |
| Ubuntu 24.04.5 LTS | `1.0.2-3ubuntu0.1` | `fail2ban-client -t` passed |

These checks ran in containers without systemd running. They validate the
configuration syntax, not service startup, SSH log processing, or actual
ban/unban behavior.

### Installation

Run these commands on a test server or virtual machine first. If you already
have `/etc/fail2ban/jail.local`, the commands make a timestamped backup.
Review the existing settings before replacing or merging them.

```bash
sudo apt update
sudo apt install fail2ban nano

if [ -f /etc/fail2ban/jail.local ]; then
  sudo cp -a /etc/fail2ban/jail.local "/etc/fail2ban/jail.local.bak.$(date +%F-%H%M%S)"
fi
sudo nano /etc/fail2ban/jail.local
```

Paste this configuration into the editor. Before saving, add your trusted
management IP address or network to `ignoreip`; the example only ignores
loopback addresses.

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1
bantime = 7d
findtime = 1m
maxretry = 3

[sshd]
enabled = true
backend = systemd
port = ssh
maxretry = 3
findtime = 1m
bantime = 1d
```

Save and exit Nano (`Ctrl+O`, `Enter`, `Ctrl+X`), then validate and start
Fail2ban:

```bash
sudo fail2ban-client -t
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

Keep an existing SSH session open and verify that you can connect from a
second session; an incorrect allowlist or jail configuration can lock you out.

### Verify

```bash
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

`fail2ban-client -t` checks the configuration syntax. The status commands show
whether the service and SSH jail are running; they do not by themselves prove
that a real ban has been triggered.

### Configuration

| Setting | Example value | Purpose |
| --- | --- | --- |
| `ignoreip` | `127.0.0.1/8 ::1` | Addresses excluded from bans |
| `findtime` | `1m` | Window in which failures are counted |
| `maxretry` | `3` | Failures allowed within the window |
| `bantime` | `1d` for `sshd` | SSH ban duration |
| `backend` | `systemd` | Reads service logs from systemd |

Adjust these values to your environment. Confirm that the configured log
backend and SSH jail work with your distribution before relying on them.

### Validation and portfolio notes

The configuration checks above are reproducible with `fail2ban-client -t`.
For a full runtime test, use a disposable Debian or Ubuntu virtual machine
running systemd, then document the service status and SSH jail behavior. Test
only in a system you own or are authorized to administer, and do not publish
real IP addresses, credentials, or unredacted logs.

### License

This project is licensed under the [MIT License](LICENSE).

## Русский

Пример конфигурации Fail2ban для защиты SSH от перебора паролей на сервере
Debian или Ubuntu с systemd.

### Что делает проект

- Включает jail `sshd` в Fail2ban.
- Использует systemd для чтения журналов SSH.
- Исключает loopback-адреса из блокировки.
- Блокирует адрес на один день после трёх неудачных попыток за одну минуту.

Fail2ban — это один из уровней защиты, а не замена SSH-ключам, обновлениям
системы, настройке firewall или мониторингу. Приведённые пороги могут не
подходить для конкретного сервера.

### Требования

- Debian или Ubuntu с systemd.
- Административный доступ к серверу.
- Установленные Fail2ban и SSH-сервис.

Синтаксис конфигурации проверен с пакетами Fail2ban для следующих
дистрибутивов:

| Дистрибутив | Пакет Fail2ban | Результат |
| --- | --- | --- |
| Debian 13 (trixie) | `1.1.0-8` | `fail2ban-client -t` прошла |
| Ubuntu 24.04.5 LTS | `1.0.2-3ubuntu0.1` | `fail2ban-client -t` прошла |

Проверки выполнялись в контейнерах без запущенного systemd. Они подтверждают
синтаксис конфигурации, но не запуск сервиса, чтение журналов SSH или работу
блокировки и снятия блокировки.

### Установка

Сначала выполните настройку на тестовом сервере или виртуальной машине. Если
файл `/etc/fail2ban/jail.local` уже существует, команды создадут его резервную
копию с датой и временем. Перед заменой или объединением проверьте текущие
параметры.

```bash
sudo apt update
sudo apt install fail2ban nano

if [ -f /etc/fail2ban/jail.local ]; then
  sudo cp -a /etc/fail2ban/jail.local "/etc/fail2ban/jail.local.bak.$(date +%F-%H%M%S)"
fi
sudo nano /etc/fail2ban/jail.local
```

Вставьте в редактор эту конфигурацию. Перед сохранением добавьте доверенный
IP-адрес или сеть администрирования в `ignoreip`; в примере исключены только
loopback-адреса.

```ini
[DEFAULT]
ignoreip = 127.0.0.1/8 ::1
bantime = 7d
findtime = 1m
maxretry = 3

[sshd]
enabled = true
backend = systemd
port = ssh
maxretry = 3
findtime = 1m
bantime = 1d
```

Сохраните файл и выйдите из Nano (`Ctrl+O`, `Enter`, `Ctrl+X`), затем
проверьте конфигурацию и запустите Fail2ban:

```bash
sudo fail2ban-client -t
sudo systemctl enable --now fail2ban
sudo systemctl restart fail2ban
```

Не закрывайте текущую SSH-сессию, пока не проверите подключение во втором
окне: ошибка в списке исключений или настройке jail может заблокировать вам
доступ.

### Проверка

```bash
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Команда `fail2ban-client -t` проверяет синтаксис конфигурации. Команды
проверки статуса показывают, запущены ли сервис и jail SSH, но сами по себе
не доказывают, что реальная блокировка сработала.

### Параметры конфигурации

| Параметр | Пример | Назначение |
| --- | --- | --- |
| `ignoreip` | `127.0.0.1/8 ::1` | Адреса, исключённые из блокировки |
| `findtime` | `1m` | Интервал подсчёта неудачных попыток |
| `maxretry` | `3` | Допустимое число неудачных попыток за интервал |
| `bantime` | `1d` для `sshd` | Длительность блокировки SSH |
| `backend` | `systemd` | Чтение журналов сервиса через systemd |

Измените параметры под свою среду. Перед использованием убедитесь, что
указанный backend и jail работают с вашим дистрибутивом.

### Проверка и портфолио

Проверки конфигурации выше можно повторить командой `fail2ban-client -t`.
Для полной проверки используйте временную виртуальную машину Debian или
Ubuntu с запущенным systemd, затем задокументируйте статус сервиса и работу
SSH-jail. Проводите тесты только в системах, которыми владеете или которые
вам разрешено администрировать. Не публикуйте реальные IP-адреса, учётные
данные или журналы без удаления чувствительной информации.

### Лицензия

Проект распространяется на условиях [лицензии MIT](LICENSE).
