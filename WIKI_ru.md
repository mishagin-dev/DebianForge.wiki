# 📖 DebianForge Wiki

Полная документация, руководства и учебники для проекта DebianForge.

> **🇺🇸 English version**: [WIKI.md](WIKI.md)

## 📋 Содержание

- [🏗️ Архитектура](#️-архитектура)
- [📋 Обзор модулей](#-обзор-модулей)
- [🔧 Конфигурация](#-конфигурация)
- [📊 Отчетность](#-отчетность)
- [🛠️ Разработка](#️-разработка)
- [📚 Продвинутые темы](#-продвинутые-темы)
- [🤝 Вклад в проект](#-вклад-в-проект)

---

## 🏗️ Архитектура

Проект использует архитектуру **Функциональной Группировки** для лучшей организации и удобства сопровождения:

```
DebianForge/
├── lib/                    # Основные библиотечные функции
│   ├── config.sh          # Управление конфигурацией
│   ├── core.sh            # Основные утилиты
│   ├── packages.sh        # Управление пакетами
│   └── reports.sh         # Генерация отчетов
├── modules/                # Функциональные модули
│   ├── performance/        # Оптимизация производительности
│   │   ├── benchmarks.sh   # Системные бенчмарки
│   │   ├── kernel.sh       # Настройка ядра
│   │   ├── limits.sh       # Системные лимиты
│   │   ├── monitoring.sh   # Мониторинг производительности
│   │   ├── swap.sh         # Управление памятью
│   │   └── sysctl.sh       # Параметры ядра
│   ├── security/           # Инструменты безопасности и аудита
│   │   ├── analyzer.sh     # Анализ безопасности
│   │   ├── audit.sh        # Аудит безопасности
│   │   ├── firewall.sh     # Управление брандмауэром
│   │   ├── integrity.sh    # Целостность системы
│   │   ├── logs.sh         # Анализ логов
│   │   ├── network.sh      # Сетевая безопасность
│   │   ├── processes.sh    # Мониторинг процессов
│   │   ├── reporter.sh     # Отчеты по безопасности
│   │   ├── security.sh     # Усиление безопасности
│   │   ├── ssh.sh          # Конфигурация SSH
│   │   └── tools.sh        # Утилиты безопасности
│   └── system/             # Администрирование системы
│       ├── base-deps.sh    # Базовые зависимости
│       ├── packages.sh     # Управление пакетами
│       ├── timezone.sh     # Настройка часового пояса
│       └── update.sh       # Обновления системы
├── resources/              # Файлы конфигурации и ресурсы
│   ├── config/             # Файлы конфигурации
│   ├── limits.d/           # Системные лимиты
│   ├── modules/            # Конфигурации модулей
│   └── sysctl.d/           # Параметры ядра
└── reports/                # Сгенерированные отчеты и шаблоны
    ├── performance/        # Отчеты производительности
    ├── security/           # Отчеты безопасности
    └── system/             # Системные отчеты
```

### Принципы проектирования

- **Модульность**: Каждый модуль самодостаточен и может использоваться независимо
- **Управление конфигурацией**: Централизованная конфигурация с переопределениями для разных сред
- **Обработка ошибок**: Комплексное управление ошибками и логирование
- **Безопасность**: Все операции проходят через main.sh для контроля доступа

---

## 📋 Обзор модулей

### Модуль производительности

Модуль производительности оптимизирует производительность системы через различные механизмы настройки:

#### Бенчмарки (`benchmarks.sh`)
- **Тестирование CPU**: Тестирование производительности многоядерных систем
- **Тестирование памяти**: Производительность RAM и кэша
- **Тестирование диска**: Измерение производительности I/O
- **Тестирование сети**: Тестирование пропускной способности сети

#### Настройка ядра (`kernel.sh`)
- **Оптимизация параметров**: Автоматическая настройка параметров ядра
- **Профили производительности**: Предустановленные профили оптимизации
- **Пользовательская настройка**: Пользовательские настройки параметров

#### Управление памятью (`swap.sh`)
- **Оптимизация swap**: Интеллектуальное управление swap файлами
- **Настройка RAM**: Оптимизация выделения памяти
- **Управление кэшем**: Настройка буферов и кэша

#### Оптимизация сети (`sysctl.sh`)
- **Настройка TCP/IP**: Оптимизация сетевого стека
- **Реализация BBR**: Bottleneck Bandwidth and RTT
- **Управление соединениями**: Оптимизация пула соединений

### Модуль безопасности

Модуль безопасности предоставляет комплексный аудит безопасности и усиление защиты:

#### Аудит безопасности (`audit.sh`)
- **Оценка уязвимостей**: Автоматическое сканирование безопасности
- **Обзор конфигурации**: Валидация настроек безопасности
- **Проверка соответствия**: Соответствие стандартам безопасности
- **Оценка рисков**: Оценка рисков безопасности

#### Управление брандмауэром (`firewall.sh`)
- **Конфигурация UFW**: Настройка Uncomplicated Firewall
- **Управление правилами**: Оптимизация правил брандмауэра
- **Защита служб**: Правила брандмауэра для конкретных служб
- **Сегментация сети**: Правила изоляции сети

#### Усиление SSH (`ssh.sh`)
- **Безопасность конфигурации**: Безопасные настройки SSH сервера
- **Управление ключами**: Аутентификация по SSH ключам
- **Контроль доступа**: Ограничения пользователей и IP
- **Логирование**: Комплексное логирование активности SSH

#### Обнаружение вторжений (`tools.sh`)
- **Настройка Fail2ban**: Автоматическая защита от вторжений
- **Конфигурация RKHunter**: Обнаружение руткитов
- **Мониторинг логов**: Мониторинг событий безопасности
- **Система оповещений**: Уведомления об инцидентах безопасности

### Системный модуль

Системный модуль обрабатывает основные задачи системного администрирования:

#### Управление пакетами (`packages.sh`)
- **Обновления системы**: Автоматические обновления пакетов
- **Управление зависимостями**: Разрешение зависимостей пакетов
- **Управление репозиториями**: Конфигурация источников пакетов
- **Очистка**: Очистка кэша пакетов и сирот

#### Базовые зависимости (`base-deps.sh`)
- **Основные пакеты**: Установка основных системных пакетов
- **Инструменты разработки**: Настройка среды разработки
- **Инструменты мониторинга**: Утилиты мониторинга системы
- **Инструменты безопасности**: Пакеты, связанные с безопасностью

---

## 🔧 Конфигурация

### Основная конфигурация

Основной файл конфигурации находится в `resources/config/settings.conf`:

```bash
# Основной файл конфигурации
nano resources/config/settings.conf

# Ключевые разделы конфигурации:
# - Системные настройки
# - Профили производительности
# - Политики безопасности
# - Опции отчетности
# - Конфигурация логирования
```

### Конфигурации пакетов

Индивидуальные конфигурации пакетов хранятся в `resources/config/packages/`:

```bash
# Конфигурации инструментов безопасности
nano resources/config/packages/auditd.conf
nano resources/config/packages/clamav.conf
nano resources/config/packages/fail2ban.conf
nano resources/config/packages/rkhunter.conf

# Системные конфигурации
nano resources/config/packages/locales.conf
nano resources/config/packages/tmux.conf
nano resources/config/packages/unattended-upgrades.conf
```

### Системные лимиты

Системные лимиты ресурсов настраиваются в `resources/limits.d/`:

```bash
# Системные лимиты
nano resources/limits.d/90-system-limits.conf
nano resources/limits.d/91-user-limits.conf
nano resources/limits.d/99-systemd-limits.conf

# Параметры ядра
nano resources/sysctl.d/10-fs.conf
nano resources/sysctl.d/20-net-core.conf
nano resources/sysctl.d/30-tcp.conf
nano resources/sysctl.d/40-icmp.conf
nano resources/sysctl.d/50-udp.conf
nano resources/sysctl.d/60-vm.conf
nano resources/sysctl.d/70-security.conf
nano resources/sysctl.d/80-ipv6-disable.conf
nano resources/sysctl.d/90-bbr.conf
nano resources/sysctl.d/95-kernel.conf
```

### Конфигурация для разных сред

Создавайте конфигурации для разных сред:

```bash
# Среда разработки
cp resources/config/settings.conf resources/config/settings.dev.conf

# Продакшн среда
cp resources/config/settings.conf resources/config/settings.prod.conf

# Стейджинг среда
cp resources/config/settings.conf resources/config/settings.staging.conf
```

---

## 📊 Отчетность

### Генерация отчетов

Генерируйте комплексные отчеты через централизованный интерфейс:

```bash
# Отчеты аудита безопасности
sudo ./main.sh report generate security full markdown
sudo ./main.sh report generate security quick html
sudo ./main.sh report generate security full json

# Отчеты производительности
sudo ./main.sh report generate performance cpu markdown
sudo ./main.sh report generate performance full html
sudo ./main.sh report generate performance memory csv

# Отчеты состояния системы
sudo ./main.sh report generate system health html
sudo ./main.sh report generate system packages markdown
sudo ./main.sh report generate system updates json

# Комплексные отчеты
sudo ./main.sh report generate comprehensive full html
sudo ./main.sh report generate comprehensive quick markdown
```

### Экспорт отчетов

Экспортируйте существующие отчеты в разных форматах:

```bash
# Экспорт отчетов безопасности
sudo ./main.sh report export security html
sudo ./main.sh report export security csv
sudo ./main.sh report export security json

# Экспорт отчетов производительности
sudo ./main.sh report export performance html
sudo ./main.sh report export performance csv
sudo ./main.sh report export performance markdown

# Экспорт системных отчетов
sudo ./main.sh report export system health html
sudo ./main.sh report export system packages csv
```

### Управление отчетами

Управляйте и организуйте сгенерированные отчеты:

```bash
# Список доступных отчетов
sudo ./main.sh report list

# Показать детали отчета
sudo ./main.sh report show security latest
sudo ./main.sh report show performance cpu latest
sudo ./main.sh report show system health latest

# Очистка старых отчетов
sudo ./main.sh report clean --older-than 30d
sudo ./main.sh report clean --keep-latest 10
```

### Поддерживаемые форматы

Отчеты генерируются в нескольких форматах для разных случаев использования:

#### HTML отчеты
- **Интерактивный интерфейс**: Кликабельная навигация и фильтрация
- **Профессиональный стиль**: Чистый, современный дизайн
- **Диаграммы и графики**: Визуальное представление данных
- **Опции экспорта**: Загрузка в различных форматах

#### JSON отчеты
- **Интеграция с API**: Машиночитаемый формат
- **Обработка данных**: Легко парсить и анализировать
- **Автоматизация**: Скрипт-дружественный вывод
- **Структурированные данные**: Иерархическая организация информации

#### CSV отчеты
- **Импорт в электронные таблицы**: Совместимость с Excel и Google Sheets
- **Анализ данных**: Инструменты статистического анализа
- **Импорт в базу данных**: Совместимость с системами баз данных
- **Пользовательская обработка**: Легко манипулировать скриптами

#### Markdown отчеты
- **Документация**: Дружественный к контролю версий
- **Интеграция с GitHub**: Нативная рендеринг GitHub
- **Легкое редактирование**: Простой текстовый формат
- **Портативность**: Независимый от платформы формат

#### Консольные отчеты
- **Вывод в терминале**: Прямое отображение в командной строке
- **Логирование**: Легко захватывать и перенаправлять
- **Скриптинг**: Дружественный к пайплайнам вывод
- **Реальное время**: Немедленная обратная связь

---

## 🛠️ Разработка

### Структура проекта

Проект следует модульному паттерну проектирования:

```bash
# Основные библиотечные функции
lib/
├── config.sh      # Управление конфигурацией
├── core.sh        # Основные утилиты и помощники
├── packages.sh    # Функции управления пакетами
└── reports.sh     # Утилиты генерации отчетов

# Функциональные модули
modules/
├── performance/   # Оптимизация производительности
├── security/      # Инструменты безопасности и аудита
└── system/        # Системное администрирование

# Ресурсы и конфигурации
resources/
├── config/        # Файлы конфигурации
├── limits.d/      # Системные лимиты
├── modules/       # Конфигурации модулей
└── sysctl.d/      # Параметры ядра
```

### Рабочий процесс разработки

1. **Разработка функций**:
   ```bash
   git checkout -b feature/new-feature
   # Реализовать функцию
   git add .
   git commit -m "feat: add new feature"
   git push origin feature/new-feature
   ```

2. **Тестирование**:
   ```bash
   # Запустить тесты
   ./scripts/test.sh
   
   # Ручное тестирование
   sudo ./main.sh [module] [action] [options]
   ```

3. **Обзор кода**:
   - Создать pull request
   - Ответить на комментарии обзора
   - Убедиться, что все тесты проходят

4. **Интеграция**:
   - Слить в ветку develop
   - Запустить интеграционные тесты
   - Развернуть в стейджинг

### Стандарты кодирования

#### Bash скриптинг
- **Shebang**: Всегда использовать `#!/bin/bash`
- **Обработка ошибок**: Использовать `set -euo pipefail`
- **Функции**: Префикс с именем модуля (например, `security_audit`)
- **Переменные**: Использовать описательные имена и заключать все переменные в кавычки

#### Обработка ошибок
```bash
#!/bin/bash
set -euo pipefail

# Обработка ошибок функций
security_audit() {
    local exit_code=0
    
    if ! check_prerequisites; then
        echo "Ошибка: Предварительные условия не выполнены" >&2
        return 1
    fi
    
    if ! run_audit; then
        echo "Ошибка: Аудит не удался" >&2
        exit_code=1
    fi
    
    return $exit_code
}
```

#### Документация
- **Заголовочные комментарии**: Описывать назначение и использование
- **Комментарии функций**: Объяснять параметры и возвращаемые значения
- **Встроенные комментарии**: Пояснять сложную логику
- **Примеры**: Включать примеры использования

#### Тестирование
- **Модульные тесты**: Тестировать отдельные функции
- **Интеграционные тесты**: Тестировать взаимодействие модулей
- **End-to-End тесты**: Тестировать полные рабочие процессы
- **Тесты производительности**: Измерять влияние на производительность

### Разработка модулей

#### Создание новых модулей

1. **Структура модуля**:
   ```bash
   modules/newmodule/
   ├── newmodule.sh        # Основной скрипт модуля
   ├── functions.sh         # Функции модуля
   ├── config.sh           # Конфигурация модуля
   └── tests/              # Тесты модуля
   ```

2. **Регистрация модуля**:
   ```bash
   # В main.sh
   source "modules/newmodule/newmodule.sh"
   ```

3. **Интеграция команд**:
   ```bash
   # В main.sh
   case "$1" in
       newmodule)
           shift
           newmodule_main "$@"
           ;;
   esac
   ```

#### Интерфейс модуля

Каждый модуль должен реализовывать:

```bash
# Основная точка входа
newmodule_main() {
    case "$1" in
        help)
            newmodule_help
            ;;
        action1)
            newmodule_action1 "$@"
            ;;
        action2)
            newmodule_action2 "$@"
            ;;
        *)
            echo "Неизвестное действие: $1"
            newmodule_help
            exit 1
            ;;
    esac
}

# Функция помощи
newmodule_help() {
    cat << EOF
Использование: $0 newmodule <действие> [опции]

Действия:
    action1    Описание action1
    action2    Описание action2
    help       Показать это сообщение помощи

Примеры:
    $0 newmodule action1
    $0 newmodule action2 --option value
EOF
}
```

---

## 📚 Продвинутые темы

### Настройка производительности

#### Оптимизация параметров ядра

```bash
# Оптимизация CPU
echo 'performance' | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor

# Оптимизация памяти
echo 1 | sudo tee /proc/sys/vm/drop_caches
echo 0 | sudo tee /proc/sys/vm/swappiness

# Оптимизация сети
echo 'net.core.rmem_max = 134217728' | sudo tee -a /etc/sysctl.conf
echo 'net.core.wmem_max = 134217728' | sudo tee -a /etc/sysctl.conf
```

#### Конфигурация системных лимитов

```bash
# Лимиты пользователей
echo '* soft nofile 65536' | sudo tee -a /etc/security/limits.conf
echo '* hard nofile 65536' | sudo tee -a /etc/security/limits.conf

# Системные лимиты
echo 'fs.file-max = 2097152' | sudo tee -a /etc/sysctl.conf
echo 'vm.max_map_count = 262144' | sudo tee -a /etc/sysctl.conf
```

### Усиление безопасности

#### Конфигурация SSH

```bash
# Безопасная конфигурация SSH
sudo tee /etc/ssh/sshd_config.d/security.conf << EOF
Protocol 2
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers username
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
EOF
```

#### Правила брандмауэра

```bash
# Конфигурация UFW
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### Мониторинг и оповещения

#### Мониторинг системы

```bash
# Мониторинг ресурсов
watch -n 1 'free -h && df -h && uptime'

# Мониторинг процессов
ps aux --sort=-%cpu | head -10
ps aux --sort=-%mem | head -10

# Мониторинг сети
ss -tuln
netstat -i
```

#### Анализ логов

```bash
# Анализ логов безопасности
sudo journalctl -u ssh -f
sudo tail -f /var/log/auth.log
sudo tail -f /var/log/fail2ban.log

# Анализ системных логов
sudo journalctl -f
sudo tail -f /var/log/syslog
```

---

## 🤝 Вклад в проект

### Начало работы

1. **Форк репозитория**:
   - Посетите [DebianForge GitHub](https://github.com/mishagin-dev/DebianForge)
   - Нажмите "Fork" для создания вашей копии

2. **Клонирование вашего форка**:
   ```bash
   git clone https://github.com/yourusername/DebianForge.git
   cd DebianForge
   ```

3. **Настройка удаленного репозитория**:
   ```bash
   git remote add upstream https://github.com/mishagin-dev/DebianForge.git
   git fetch upstream
   ```

### Процесс разработки

1. **Создание ветки функции**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Внесение изменений**:
   - Реализовать функцию
   - Добавить тесты
   - Обновить документацию

3. **Коммит изменений**:
   ```bash
   git add .
   git commit -m "feat: add your feature description"
   ```

4. **Пуш и Pull Request**:
   ```bash
   git push origin feature/your-feature-name
   # Создать pull request на GitHub
   ```

### Руководящие принципы вклада

#### Качество кода
- **Следовать стандартам**: Придерживаться существующих стандартов кодирования
- **Добавлять тесты**: Включать тесты для новой функциональности
- **Обновлять документацию**: Поддерживать документацию в актуальном состоянии
- **Обработка ошибок**: Реализовывать правильную обработку ошибок

#### Сообщения коммитов
Используйте формат conventional commit:
```bash
feat: add new security scanning feature
fix: resolve memory leak in performance module
docs: update configuration documentation
style: format code according to standards
refactor: restructure security audit logic
test: add unit tests for new functions
chore: update dependencies
```

#### Процесс Pull Request
1. **Описание**: Четкое описание изменений
2. **Тестирование**: Доказательства тестирования
3. **Документация**: Обновленная документация
4. **Обзор**: Ответить на комментарии обзора

### Тестирование

#### Запуск тестов
```bash
# Запустить все тесты
./scripts/test.sh

# Запустить конкретные наборы тестов
./scripts/test.sh unit
./scripts/test.sh integration
./scripts/test.sh performance
```

#### Написание тестов
```bash
#!/bin/bash
# tests/unit/test_function.sh

source "../../lib/core.sh"

test_function_name() {
    local result
    result=$(function_name "input")
    
    if [ "$result" = "expected_output" ]; then
        echo "PASS: function_name test"
        return 0
    else
        echo "FAIL: function_name test - expected 'expected_output', got '$result'"
        return 1
    fi
}

# Запустить тест
test_function_name
```

### Документация

#### Документация кода
- **Заголовки функций**: Описывать назначение, параметры, возвращаемые значения
- **Встроенные комментарии**: Пояснять сложную логику
- **Примеры**: Включать примеры использования
- **Случаи ошибок**: Документировать условия ошибок

#### Пользовательская документация
- **Руководство по установке**: Пошаговая настройка
- **Руководство по конфигурации**: Опции конфигурации
- **Примеры использования**: Общие случаи использования
- **Устранение неполадок**: Общие проблемы и решения

---

## 📞 Поддержка и сообщество

### Получение помощи

- **GitHub Issues**: [Сообщить об ошибках и запросить функции](https://github.com/mishagin-dev/DebianForge/issues)
- **GitHub Discussions**: [Задать вопросы и поделиться идеями](https://github.com/mishagin-dev/DebianForge/discussions)
- **Документация**: Проверить эту wiki и файлы README
- **Примеры кода**: Посмотреть существующие реализации

### Руководящие принципы сообщества

- **Быть уважительным**: Относиться к другим с уважением
- **Помогать другим**: Делиться знаниями и опытом
- **Следовать правилам**: Придерживаться руководящих принципов проекта
- **Давать кредит**: Признавать вклады

### Признание

Контрибьюторы признаются в:
- **Списке контрибьюторов**: Страница контрибьюторов GitHub
- **Заметках о релизах**: Признание в релизах
- **Документации**: Кредит в соответствующих разделах
- **Сообществе**: Признание в обсуждениях

---

**Создано с ❤️ для сообщества Debian**

*Для английской документации см. [WIKI.md](WIKI.md)*
