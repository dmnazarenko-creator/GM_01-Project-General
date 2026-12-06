# Описание архитектуры

<img src="../../WAS_BlueWhite.png" alt="WAS — корпоративный логотип" width="180" />

> Проект: **GM_03-Project-Lamp** · Редакция **0.2 (рабочая)** · Дата: **2026-12-06**  
> [Общие правила](../../rules.txt) · [GM1](../GM_01-Project-General/01-Technical-Requirements.md) · [GM2](../GM_02-Converter-Modbus-TKA/01-Technical-Requirements.md) · [Репозиторий проекта](https://github.com/dmnazarenko-creator/GM_03-Project-Lamp)

## 1. Структура
```mermaid
flowchart TD
 M[Modbus Master] <--> R[RS-485 / CA-IS2092]
 subgraph GM3[МУ GM3]
 R <--> U[UART-Modbus / CH32V203]
 U <--> L[UART-Lamp]
 U --> P[PWM-Lamp]
 end
 L <-->|4800 бод, 3.3 В| D[Драйвер натриевой лампы]
 P -->|Альтернативное управление яркостью| D
 D --> H[Натриевая лампа высокого давления]
```
UART-Lamp передаёт команды и получает телеметрию; PWM-Lamp — альтернативный канал управления яркостью. Правила выбора канала пока не определены.

## 2. Общая платформа
GM2 и GM3 используют общую программную платформу GM_99, одинаковые системные механизмы UART-Modbus и уникальные адреса в сегменте Modbus. Прикладные модули второго UART и карты регистров различаются. Унификация аппаратной платформы рассматривается отдельно.
## 3. Логические имена
UART-Modbus / UART_MODBUS, UART-Lamp / UART_LAMP. PWM-Lamp; PWM_LAMP — предложенное имя в коде. Привязка к USART и таймерам определяется аппаратным адаптером. См. [аппаратную часть](03-Hardware.md) и [ПО](04-Software.md).
