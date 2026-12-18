# wazuh-detections

[English](README.en.md) | **Русский**

Заметки и кастомные правила детектирования из моей небольшой Wazuh-лабы.

## Состав лабы

- Wazuh manager + dashboard на Ubuntu Server
- Windows 10 endpoint с Sysmon
- Ubuntu endpoint с Wazuh agent
- Kali VM для генерации тестовой активности

## Что внутри

- `rules/local_rules.xml` — кастомные правила Wazuh, которые тестировал в лабе
- `notes/incident-report.md` — пример incident report по симулированному SSH brute force

## Какие детекты покрыты

- SSH brute force (много неудачных логинов)
- успешный вход после серии неудачных попыток
- создание нового локального пользователя Linux
- подозрительный PowerShell download cradle (Sysmon)

## Как тестировал

Для SSH brute force использовал hydra против тестовой VM и проверял алерты в Wazuh dashboard.

```bash
hydra -l testuser -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.20
```

Для Windows-тестов запускал Atomic Red Team / ручные PowerShell-команды на изолированной VM.
