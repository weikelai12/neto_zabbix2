## Задание 1. Создание шаблона мониторинга CPU и RAM

Создан шаблон **Zadanie_1** с двумя элементами данных:

1. **CPU load, %** — key: `system.cpu.util[,,avg1]` (загрузка CPU в процентах, тип: Zabbix agent)
2. **RAM usage, %** — key: `zadanie1.ram.usage.percent` (использование RAM в процентах, тип: Calculated)
   - Формула: `100 * (last(//vm.memory.size[total]) - last(//vm.memory.size[available])) / last(//vm.memory.size[total])`

Шаблон привязан к хосту **Zabbix server**.

### Скриншоты

**Рисунок 1.** Страница Items шаблона Zadanie_1:

![Items шаблона Zadanie_1](screenshots/hw03_01_template_items.png)

**Рисунок 2.** Latest data — метрика CPU load, %:

![CPU load](screenshots/hw03_02_cpu_latest.png)

**Рисунок 3.** Latest data — метрика RAM usage, % (27%):

![RAM usage](screenshots/hw03_03_ram_latest.png)

**Рисунок 4.** Хост Zabbix server с привязанным шаблоном Zadanie_1:

![Host templates](screenshots/hw03_04_host_templates.png)

## Задание 2. Переименование хостов

Хосты переименованы в соответствии с требованиями:
- `Zabbix server` → `ivanovii-1`
- `Agent Host 1` → `ivanovii-2`

На втором хосте обновлён конфиг агента (`/etc/zabbix/zabbix_agentd.conf`):
```ini
Hostname=ivanovii-2
```

## Задание 3. Привязка шаблона к хостам

Шаблон Zadanie_1 привязан к обоим хостам. Данные собираются успешно.

### Скриншоты

**Рисунок 5.** Список хостов с переименованными именами:

![Host rename](screenshots/hw03_05_hosts_renamed.png)

**Рисунок 6.** Latest data — метрики с обоих хостов:

![Latest_data_metriks](screenshots/hw03_06_latest_data_both.png)


## Задание 4. Создание пользовательской панели мониторинга

Создана пользовательская панель мониторинга **Задание 4**, на которой размещены графики загрузки CPU и RAM в процентах (источник данных — элементы данных из шаблона `Zadanie_1`).

### Скриншоты

**Рисунок 7.** Панель мониторинга «Задание 4» с графиками CPU и RAM:

![Панель мониторинга Задание 4](screenshots/hw03_07_dashboard.png)