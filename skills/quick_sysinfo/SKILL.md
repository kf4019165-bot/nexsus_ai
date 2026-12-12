---
name: quick-sysinfo
title: Быстрая сводка системы • Nexus Pulse
description: Модуль Nexus Pulse для проверки CPU, ОЗУ, дисков и процессов через system_cli.
version: 1.0.0
allowed-tools: Bash, Read
task_level: 3
task_type: hardware_check
---
# Инструкция скилла quick-sysinfo

1. При запросе состояния ПК или нагрузки используй `system_cli` (`hardware_check` или `process_list`).
2. Никогда не выдумывай параметры железа — опирайся только на фактический вывод консоли.
3. Отвечай кратко: процессор, видеокарта, ОЗУ, свободное место на дисках и топ-5 процессов.
