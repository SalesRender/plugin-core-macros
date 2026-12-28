# Plugin Core Macros

> Типоспецифичный фреймворк для macros-плагинов SalesRender

## Обзор

`salesrender/plugin-core-macros` -- пакет ядра для создания плагинов типа **MACROS** на платформе SalesRender.
Macros-плагины выполняют массовые операции над заказами -- они обрабатывают заказы пакетами, обеспечивая массовый
экспорт данных, импорт, манипуляцию полями, смену статусов и другие автоматизированные процессы.

Ключевое отличие macros-плагинов от других типов -- **пакетная обработка** (batch processing): возможность итерировать
по набору заказов (определяемому фильтрами, сортировкой и пагинацией) и применять операции к каждому из них с
отслеживанием прогресса, ошибок и результатов.

Данный пакет расширяет базовый `salesrender/plugin-core` следующим образом:

- Добавляет **HTTP-маршруты для batch-операций** (подготовка, конфигурация, запуск, статус) через `WebAppFactory`
- Добавляет **CLI-команды для пакетной обработки** (обработка очереди, выполнение batch) через `ConsoleAppFactory`
- Включает поддержку **CORS** по умолчанию в `WebAppFactory`
- Требует от разработчика реализации `BatchHandlerInterface` для логики обработки заказов

## Установка

```bash
composer require "salesrender/plugin-core-macros:^1.0"
```

**Требования:**
- PHP >= 8.4
- `ext-json`, `ext-sqlite3`
- `ext-pdo_sqlite` для примера с SQLite

**Зависимости:**
- `salesrender/plugin-core` ^1.0
- `salesrender/plugin-component-purpose` ^3.0

### Переход с 0.19.x на 1.0

Установите PHP 8.4 или новее и укажите в проекте `salesrender/plugin-core-macros:^1.0`. Если проект напрямую
зависит от `plugin-core` или `plugin-component-purpose`, обновите их ограничения до `^1.0` и `^3.0` соответственно.
Для SQLite в Medoo 2 замените `database_file` на `database` и передайте путь строкой.

## Архитектура

### Как данное ядро расширяет plugin-core

`plugin-core-macros` предоставляет два класса фабрик в пространстве имен
`SalesRender\Plugin\Core\Macros\Factories`:

#### WebAppFactory

```php
namespace SalesRender\Plugin\Core\Macros\Factories;

use Slim\App;

class WebAppFactory extends \SalesRender\Plugin\Core\Factories\WebAppFactory
{
    public function build(): App
    {
        $this
            ->addCors()
            ->addBatchActions();

        return parent::build();
    }
}
```

Macros-версия `WebAppFactory` автоматически добавляет два набора функциональности перед сборкой:

1. **Поддержка CORS** (`addCors()`) -- включает кросс-доменные запросы для всех маршрутов
2. **Batch-действия** (`addBatchActions()`) -- регистрирует все HTTP-маршруты, связанные с пакетной обработкой

Метод `addBatchActions()` (определен в родительском `WebAppFactory`) регистрирует следующие маршруты:

| Метод | Путь | Action | Описание |
|---|---|---|---|
| `POST` | `/protected/batch/prepare` | `BatchPrepareAction` | Создает новый batch с фильтрами, сортировкой и аргументами |
| `GET` | `/protected/forms/batch/{number}` | `GetBatchFormAction` | Возвращает форму шага batch (1-10) |
| `PUT` | `/protected/data/batch/{number}` | `PutBatchOptionsAction` | Сохраняет параметры шага batch |
| `POST` | `/protected/batch/run` | `BatchRunAction` | Запускает выполнение batch |
| `GET` | `/process` | `ProcessAction` | Возвращает статус процесса batch |
| `GET` | `/protected/autocomplete/{name}` | `AutocompleteAction` | Подсказки автодополнения |
| `GET` | `/protected/preview/table/{name}` | `TablePreviewAction` | Предпросмотр таблицы |
| `GET` | `/protected/preview/markdown/{name}` | `MarkdownPreviewAction` | Предпросмотр markdown |

#### ConsoleAppFactory

```php
namespace SalesRender\Plugin\Core\Macros\Factories;

use Symfony\Component\Console\Application;

class ConsoleAppFactory extends \SalesRender\Plugin\Core\Factories\ConsoleAppFactory
{
    public function build(): Application
    {
        $this->addBatchCommands();
        return parent::build();
    }
}
```

Macros-версия `ConsoleAppFactory` добавляет **команды пакетной обработки** через `addBatchCommands()`:

| Команда | Класс | Описание |
|---|---|---|
| `batch:queue` | `BatchQueueCommand` | Забирает batch из очереди и порождает процессы-обработчики |
| `batch:handle` | `BatchHandleCommand` | Выполняет batch handler для конкретного batch |

Когда обработчик настроен, `cron:run` каждую минуту запускает `batch:queue`. Очередь вызывает `batch:handle` для каждого запланированного процесса.

### Жизненный цикл пакетной обработки

Жизненный цикл пакетной обработки в macros-плагине проходит следующие этапы:

```
1. PREPARE    POST /protected/batch/prepare     -- Создание batch с FSP (Filters, Sort, Pagination)
2. CONFIGURE  GET  /protected/forms/batch/{n}   -- Получение формы конфигурации для шага N
              PUT  /protected/data/batch/{n}    -- Отправка конфигурации для шага N
              (повторить для шагов 1-10 при необходимости)
3. RUN        POST /protected/batch/run         -- Запуск обработки
4. PROCESS    (асинхронно через CLI)            -- BatchHandler итерирует заказы
5. STATUS     GET  /process?id={id}             -- Проверка прогресса
```

### Что должен реализовать разработчик

1. **`BatchHandlerInterface`** -- основная логика обработки, итерирующая заказы и выполняющая операции
2. **Форма настроек** -- класс, наследующий `Form`, для конфигурации плагина
3. **Формы параметров batch** -- один или несколько классов `Form` для конфигурации шагов batch (до 10 шагов)
4. **bootstrap.php** -- файл конфигурации, связывающий все компоненты воедино

## Начало работы: Создание macros-плагина

### Шаг 1: Настройка проекта

```bash
mkdir my-macros-plugin && cd my-macros-plugin
composer init --name="myvendor/my-macros-plugin" --type="project"
composer require "salesrender/plugin-core-macros:^1.0"
composer require "salesrender/plugin-component-purpose:^3.0"
```

Настройте PSR-4 автозагрузку в `composer.json`:

```json
{
  "autoload": {
    "psr-4": {
      "MyVendor\\Plugin\\Instance\\Macros\\": "src/"
    }
  }
}
```

Создайте структуру директорий проекта:

```bash
mkdir -p src/Components src/Forms db public runtime
composer dump-autoload
```

### Шаг 2: Конфигурация bootstrap

Создайте `bootstrap.php` в корне проекта:

```php
<?php

use SalesRender\Plugin\Components\Batch\BatchContainer;
use SalesRender\Plugin\Components\Db\Components\Connector;
use SalesRender\Plugin\Components\Info\Developer;
use SalesRender\Plugin\Components\Info\Info;
use SalesRender\Plugin\Components\Info\PluginType;
use SalesRender\Plugin\Components\Purpose\MacrosPluginClass;
use SalesRender\Plugin\Components\Purpose\PluginEntity;
use SalesRender\Plugin\Components\Purpose\PluginPurpose;
use SalesRender\Plugin\Components\Settings\Settings;
use SalesRender\Plugin\Components\Translations\Translator;
use SalesRender\Plugin\Core\Actions\Upload\LocalUploadAction;
use SalesRender\Plugin\Core\Actions\Upload\UploadersContainer;
use Medoo\Medoo;
use MyVendor\Plugin\Instance\Macros\Components\MyHandler;
use MyVendor\Plugin\Instance\Macros\Forms\BatchOptionsForm;
use MyVendor\Plugin\Instance\Macros\Forms\SettingsForm;

# 1. Конфигурация БД
Connector::config(new Medoo([
    'type' => 'sqlite',
    'database' => __DIR__ . '/db/database.db',
]));

# 2. Установка языка плагина по умолчанию
Translator::config('ru_RU');

# 3. Настройка допустимых расширений файлов и максимальных размеров (необязательно)
UploadersContainer::addDefaultUploader(new LocalUploadAction([
    'jpg' => 1 * 1024 * 1024,
    'png' => 2 * 1024 * 1024,
]));

# 4. Конфигурация информации о плагине
Info::config(
    new PluginType(PluginType::MACROS),
    fn() => Translator::get('info', 'Мой macros-плагин'),
    fn() => Translator::get('info', 'Описание моего macros-плагина'),
    new PluginPurpose(
        new MacrosPluginClass(MacrosPluginClass::CLASS_HANDLER),
        new PluginEntity(PluginEntity::ENTITY_ORDER)
    ),
    new Developer(
        'My Company',
        'support@example.com',
        'example.com',
    )
);

# 5. Конфигурация формы настроек
Settings::setForm(fn(array $context) => new SettingsForm($context));

# 6. Конфигурация форм batch и обработчика
BatchContainer::config(
    static fn(int $number) => $number === 1 ? new BatchOptionsForm() : null,
    new MyHandler()
);
```

Ключевые моменты:
- Тип плагина должен быть `PluginType::MACROS`
- Четвертый аргумент `Info::config()` -- объект `PluginPurpose`, определяющий класс и сущность плагина
- `BatchContainer::config()` принимает callable, возвращающий формы шагов batch, и реализацию `BatchHandlerInterface`
- Доступные значения `MacrosPluginClass`: `CLASS_EXPORTER`, `CLASS_HANDLER`, `CLASS_IMPORTER`
- Доступные значения `PluginEntity`: `ENTITY_ORDER`, `ENTITY_UNSPECIFIED`

### Шаг 3: Реализация BatchHandlerInterface

Создайте `src/Components/OrdersFetcherIterator.php`. API-клиент загружает страницы, а этот класс задаёт GraphQL-запрос и определяет заказы по ID.

```php
<?php

namespace MyVendor\Plugin\Instance\Macros\Components;

use SalesRender\Plugin\Components\ApiClient\ApiFetcherIterator;
use XAKEPEHOK\ArrayGraphQL\ArrayGraphQL;

final class OrdersFetcherIterator extends ApiFetcherIterator
{
    protected function getQuery(array $fields): string
    {
        return 'query($pagination: Pagination!, $filters: OrderSearchFilter, $sort: OrderSort) {
            ordersFetcher(pagination: $pagination, filters: $filters, sort: $sort) '
            . ArrayGraphQL::convert($fields) . '
        }';
    }

    protected function getQueryPath(): string
    {
        return 'ordersFetcher';
    }

    protected function getIdentity(array $array): string
    {
        return (string) $array['id'];
    }
}
```

Пример проверяет заполнение выбранных полей без изменения заказов. Итератор всегда запрашивает `id` для идентификации заказа.

Создайте `src/Components/MyHandler.php`:

```php
<?php

namespace MyVendor\Plugin\Instance\Macros\Components;

use SalesRender\Plugin\Components\Batch\Batch;
use SalesRender\Plugin\Components\Batch\BatchHandlerInterface;
use SalesRender\Plugin\Components\Batch\Process\Error;
use SalesRender\Plugin\Components\Batch\Process\Process;
use SalesRender\Plugin\Components\Settings\Settings;

class MyHandler implements BatchHandlerInterface
{
    public function __invoke(Process $process, Batch $batch): void
    {
        Settings::guardIntegrity();
        $fields = Settings::find()->getData()->get('group_1.fields');
        $skipErrors = $batch->getOptions(1)?->get('options.skipErrors', false);
        $iterator = new OrdersFetcherIterator(
            ['orders' => array_values(array_unique(['id', ...$fields]))],
            $batch->getApiClient(),
            $batch->getFsp()
        );

        $process->initialize(count($iterator));
        $process->save();
        foreach ($iterator as $order) {
            if (array_all($fields, static fn($field) => isset($order[$field]))) {
                $process->handle();
            } else {
                $error = new Error('Не заполнено поле заказа', $order['id']);
                if (!$skipErrors) {
                    $process->terminate($error);
                    $process->save();
                    return;
                }
                $process->addError($error);
            }
            $process->save();
        }

        $process->finish($process->getFailedCount() === 0);
        $process->save();
    }
}
```

При включённом `skipErrors` пример отмечает заказы с незаполненными полями как ошибочные и продолжает обработку. Если параметр выключен, обработка останавливается при первой ошибке.

**Методы жизненного цикла Process:**

| Метод | Описание |
|---|---|
| `$process->initialize(?int $count)` | Установить общее количество заказов (null для неизвестного). Переводит состояние в `STATE_PROCESSING` |
| `$process->handle()` | Увеличить счетчик обработанных |
| `$process->skip()` | Увеличить счетчик пропущенных |
| `$process->addError(Error $error)` | Записать ошибку (увеличивает счетчик ошибок, хранит последние 20 ошибок) |
| `$process->setState(string $state)` | Установить состояние процесса (`STATE_PROCESSING`, `STATE_POST_PROCESSING`) |
| `$process->finish($value)` | Отметить как завершенный. `true` = успех, `false` = ошибка, `string` = URL результата |
| `$process->terminate(Error $error)` | Прервать с фатальной ошибкой |
| `$process->save()` | Сохранить текущее состояние в базу данных |

**Состояния Process:** `STATE_SCHEDULED` -> `STATE_PROCESSING` -> `STATE_POST_PROCESSING` -> `STATE_ENDED`

**Batch предоставляет:**

| Метод | Описание |
|---|---|
| `$batch->getApiClient()` | Возвращает API-клиент для запросов к SalesRender |
| `$batch->getFsp()` | Возвращает конфигурацию Filters, Sort, Pagination |
| `$batch->getOptions(int $number)` | Возвращает данные формы для шага batch N |

### Шаг 4: Создание точки входа для web

Создайте `public/index.php`:

```php
<?php

use SalesRender\Plugin\Core\Macros\Factories\WebAppFactory;

require_once __DIR__ . '/../vendor/autoload.php';

$factory = new WebAppFactory();
$application = $factory->build();
$application->run();
```

Примечание: В отличие от интеграционных плагинов, macros-плагинам обычно не нужно добавлять пользовательские маршруты.
`WebAppFactory` автоматически регистрирует все необходимые batch-маршруты.

### Шаг 5: Создание точки входа для консоли

Создайте `console.php`:

```php
#!/usr/bin/env php
<?php

use SalesRender\Plugin\Core\Macros\Factories\ConsoleAppFactory;

require __DIR__ . '/vendor/autoload.php';

$factory = new ConsoleAppFactory();
$application = $factory->build();
$application->run();
```

### Шаг 6: Создание формы настроек

Создайте `src/Forms/SettingsForm.php`:

```php
<?php

namespace MyVendor\Plugin\Instance\Macros\Forms;

use SalesRender\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Limit;
use SalesRender\Plugin\Components\Form\FieldDefinitions\ListOfEnum\Values\StaticValues;
use SalesRender\Plugin\Components\Form\FieldDefinitions\ListOfEnumDefinition;
use SalesRender\Plugin\Components\Form\FieldGroup;
use SalesRender\Plugin\Components\Form\Form;
use SalesRender\Plugin\Components\Translations\Translator;

class SettingsForm extends Form
{
    public function __construct(array $context)
    {
        $columns = [
            'id' => ['title' => 'ID', 'group' => 'Order'],
            'createdAt' => ['title' => 'Created At', 'group' => 'Order'],
        ];
        parent::__construct(
            Translator::get('settings', 'Настройки'),
            Translator::get('settings', 'Настройте ваш macros-плагин'),
            [
                'group_1' => new FieldGroup(
                    Translator::get('settings', 'Основные'),
                    null,
                    [
                        'fields' => new ListOfEnumDefinition(
                            Translator::get('settings', 'Столбцы'),
                            Translator::get('settings', 'Выберите столбцы данных'),
                            static function ($values) use ($columns) {
                                if (!is_array($values) || !array_is_list($values) || !$values
                                    || !array_all($values, static fn($key) => is_string($key) && isset($columns[$key]))) {
                                    return [Translator::get('errors', 'Выберите хотя бы одно доступное поле')];
                                }
                                return [];
                            },
                            new StaticValues($columns),
                            new Limit(1, null),
                            ['id', 'createdAt']
                        ),
                    ]
                ),
            ],
            Translator::get('settings', 'Сохранить'),
            $context
        );
    }
}
```

### Шаг 7: Создание формы параметров batch

Создайте `src/Forms/BatchOptionsForm.php`:

```php
<?php

namespace MyVendor\Plugin\Instance\Macros\Forms;

use SalesRender\Plugin\Components\Form\FieldDefinitions\BooleanDefinition;
use SalesRender\Plugin\Components\Form\FieldGroup;
use SalesRender\Plugin\Components\Form\Form;
use SalesRender\Plugin\Components\Translations\Translator;

class BatchOptionsForm extends Form
{
    public function __construct()
    {
        parent::__construct(
            Translator::get('batch_options', 'Параметры обработки'),
            Translator::get('batch_options', 'Настройте параметры обработки'),
            [
                'options' => new FieldGroup(
                    Translator::get('batch_options', 'Параметры'),
                    null,
                    [
                        'skipErrors' => new BooleanDefinition(
                            Translator::get('batch_options', 'Пропускать ошибки'),
                            Translator::get('batch_options', 'Продолжать обработку при ошибке'),
                            function ($value) {
                                $errors = [];
                                if (!is_bool($value)) {
                                    $errors[] = 'Значение должно быть boolean';
                                }
                                return $errors;
                            },
                            false
                        ),
                    ]
                ),
            ],
            Translator::get('batch_options', 'Запуск')
        );
    }
}
```

Формы параметров batch отображаются перед запуском пакетной обработки (шаги 1-10). Возвращайте `null` из callable
в `BatchContainer::config` для шагов, не требующих конфигурации.

### Шаг 8: Создание файла .env

В файле `.env` укажите в `LV_PLUGIN_SELF_URI` публичный URL плагина, а в `LV_PLUGIN_COMPONENT_REGISTRATION_HOSTNAME` — доверенный хост, который выпускает токены регистрации.

```env
LV_PLUGIN_DEBUG=1
LV_PLUGIN_PHP_BINARY=php
LV_PLUGIN_QUEUE_LIMIT=1
LV_PLUGIN_SELF_URI=https://my-plugin.example.com/
LV_PLUGIN_COMPONENT_REGISTRATION_SCHEME=https
LV_PLUGIN_COMPONENT_REGISTRATION_HOSTNAME=backend.salesrender.com
```

### Шаг 9: Инициализация и развертывание

Разместите иконку PNG размером 128×128 с прозрачным фоном в `public/icon.png`. Маршрут `/info` проверяет наличие этого файла.

```bash
# Создание базы данных
php console.php db:create-tables

# Настройка cron для фоновой обработки
# Добавьте в crontab:
# * * * * * /usr/bin/php /path/to/my-plugin/console.php cron:run
```

При `LV_PLUGIN_DEBUG=1` обработчик выполняется в самом запросе `/protected/batch/run`. В рабочем окружении задайте `LV_PLUGIN_DEBUG=0` и запускайте `cron:run` каждую минуту. Для всех шагов используйте один JWT. Значение `jti` служит идентификатором процесса для `GET /process?id={id}`.

## HTTP-маршруты

### Маршруты, добавляемые macros WebAppFactory

Эти маршруты добавляются macros-версией `WebAppFactory` в дополнение к базовым маршрутам `plugin-core`:

| Метод | Путь | Аутентификация | Описание |
|---|---|---|---|
| `POST` | `/protected/batch/prepare` | JWT | Создание нового batch с FSP. Возвращает 409, если batch уже существует |
| `GET` | `/protected/forms/batch/{number}` | JWT | Получение формы шага batch (1-10). Возвращает 425, если предыдущий шаг не завершен |
| `PUT` | `/protected/data/batch/{number}` | JWT | Сохранение параметров шага batch. Возвращает 400 при ошибках валидации |
| `POST` | `/protected/batch/run` | JWT | Запуск выполнения batch (синхронно в debug-режиме, асинхронно иначе) |
| `GET` | `/process` | Нет | Получение статуса процесса batch по `?id={processId}` |

### Маршруты, унаследованные от базового plugin-core

| Метод | Путь | Аутентификация | Описание |
|---|---|---|---|
| `GET` | `/info` | Нет | Метаданные плагина |
| `PUT` | `/registration` | JWT | Регистрация плагина |
| `GET` | `/robots.txt` | Нет | Блокировка индексации |
| `GET` | `/protected/forms/settings` | JWT | Определение формы настроек |
| `GET` | `/protected/data/settings` | JWT | Текущие данные настроек |
| `PUT` | `/protected/data/settings` | JWT | Сохранение данных настроек |
| `GET` | `/protected/autocomplete/{name}` | JWT | Обработчик автодополнения |
| `GET` | `/protected/preview/table/{name}` | JWT | Предпросмотр таблицы |
| `GET` | `/protected/preview/markdown/{name}` | JWT | Предпросмотр markdown |
| `POST` | `/protected/upload` | JWT | Загрузка файлов при наличии загрузчика по умолчанию |

CORS-заголовки включены на всех маршрутах по умолчанию.

## CLI-команды

### Команды, добавляемые macros ConsoleAppFactory

| Команда | Описание |
|---|---|
| `batch:queue` | Забирает batch из очереди и порождает процессы-обработчики (запуск каждую минуту через cron) |
| `batch:handle` | Выполняет `BatchHandlerInterface` для конкретного batch |

### Команды, унаследованные от базового plugin-core

| Команда | Описание |
|---|---|
| `cron:run` | Запускает все запланированные cron-задачи |
| `cleaner:run` | Очищает временные директории |
| `db:create-tables` | Создает таблицы базы данных |
| `db:cleaner` | Очищает устаревшие записи |
| `lang:add` | Добавляет новый язык |
| `lang:update` | Обновляет переводы |
| `specialRequest:queue` | Обрабатывает очередь специальных запросов |
| `specialRequest:handle` | Обрабатывает специальный запрос |

### Автоматически регистрируемые cron-задачи

Macros `ConsoleAppFactory` автоматически регистрирует следующие cron-задачи (каждую минуту):

- `batch:queue` -- опрашивает очередь batch и порождает процессы-обработчики
- `specialRequest:queue` -- опрашивает очередь специальных запросов

## Ключевые интерфейсы

### BatchHandlerInterface

```php
namespace SalesRender\Plugin\Components\Batch;

use SalesRender\Plugin\Components\Batch\Process\Process;

interface BatchHandlerInterface
{
    public function __invoke(Process $process, Batch $batch);
}
```

Центральный интерфейс, который должен реализовать каждый macros-плагин. Обработчик получает:

- **`Process $process`** -- отслеживает прогресс, ошибки и результат пакетной операции
- **`Batch $batch`** -- предоставляет доступ к API-клиенту, FSP (Filters/Sort/Pagination) и параметрам шагов batch

Обработчик должен:
1. Вызвать `$process->initialize($count)` для установки общего количества заказов
2. Итерировать по заказам, вызывая `$process->handle()`, `$process->skip()` или `$process->addError()` для каждого
3. Вызывать `$process->save()` после обработки каждого заказа для сохранения прогресса
4. Вызвать `$process->finish($result)` и `$process->save()` по завершении

### Process

`SalesRender\Plugin\Components\Batch\Process\Process` хранит состояние одного запуска. Методы `getHandledCount()`,
`getSkippedCount()` и `getFailedCount()` возвращают число обработанных, пропущенных и ошибочных заказов.
`getState()` возвращает текущее состояние, а `getResult()` возвращает результат типа `int|string|bool|null`.
После `finish()` или `terminate()` вызовите `save()`, чтобы сохранить итоговое состояние.

### Batch

Класс `SalesRender\Plugin\Components\Batch\Batch` предоставляет следующие методы.

| Метод | Возвращаемый тип |
|---|---|
| `getApiClient()` | `ApiClient` |
| `getFsp()` | `ApiFilterSortPaginate` |
| `getOptions(int $number)` | `?FormData`, значение `null` означает, что параметры шага ещё не сохранены |

### BatchContainer

В `bootstrap.php` вызовите `BatchContainer::config(callable $forms, BatchHandlerInterface $handler)`.
Метод `BatchContainer::getForm(int $number, array $context = [])` возвращает `Form` или `null`.
Метод `BatchContainer::getHandler()` возвращает настроенный обработчик.

### PluginPurpose

Передайте в конструктор `PluginPurpose` объекты `MacrosPluginClass` и `PluginEntity`.

**Значения MacrosPluginClass:**
- `MacrosPluginClass::CLASS_EXPORTER` -- плагин экспортирует данные заказов
- `MacrosPluginClass::CLASS_HANDLER` -- плагин обрабатывает/модифицирует заказы
- `MacrosPluginClass::CLASS_IMPORTER` -- плагин импортирует внешние данные в заказы

**Значения PluginEntity:**
- `PluginEntity::ENTITY_ORDER` -- плагин оперирует заказами
- `PluginEntity::ENTITY_UNSPECIFIED` -- тип сущности не указан

### ActionInterface

```php
namespace SalesRender\Plugin\Core\Actions;

use Slim\Http\Response;
use Slim\Http\ServerRequest;

interface ActionInterface
{
    public function __invoke(ServerRequest $request, Response $response, array $args): Response;
}
```

Используется для пользовательских HTTP-обработчиков (обычно не требуется в macros-плагинах, но доступен).

## Пример плагина

[plugin-macros-example](https://github.com/SalesRender/plugin-macros-example) -- комплексный пример,
демонстрирующий все возможности macros-плагина.

### Структура примера

```
plugin-macros-example/
    bootstrap.php              # Полная конфигурация с batch, автодополнением, предпросмотром
    console.php                # Точка входа CLI
    example.env                # Шаблон переменных окружения
    composer.json
    db/
    public/
        index.php              # Точка входа web
        icon.png               # Иконка плагина
        iframe/                # Статические файлы для IFrame-полей
    runtime/
    translations/              # Файлы переводов (en_US.json, ru_RU.json)
    src/
        Autocomplete/
            Example.php             # Реализация AutocompleteInterface
            ExampleWithDeps.php     # Автодополнение с зависимостями
        Components/
            Columns.php             # Определения столбцов для данных заказов
            ExampleHandler.php      # Реализация BatchHandlerInterface
            FieldParser.php         # Утилита для парсинга полей
            OrdersFetcherIterator.php  # Получение заказов через API
        Forms/
            SettingsForm.php              # Форма настроек плагина
            ResponseOptionsForm.php       # Форма шага batch 1
            SecondResponseOptionsForm.php # Форма шага batch 2
            PreviewOptionsForm.php        # Форма шага batch 3 (предпросмотр)
        MarkdownPreviewAction/
            MarkdownPreviewExample.php    # Реализация предпросмотра markdown
        TablePreviewAction/
            TablePreviewExample.php       # Реализация предпросмотра таблицы
            TablePreviewExcel.php         # Предпросмотр таблицы Excel
    tests/                     # Файлы HTTP-тестов
```

### Как работает BatchHandler в примере

Из `ExampleHandler.php`:

```php
class ExampleHandler implements BatchHandlerInterface
{
    public function __invoke(Process $process, Batch $batch)
    {
        Settings::guardIntegrity();
        $fields = Settings::find()->getData()->get('group_1.fields');

        // Чтение параметров шага batch
        $delay = $batch->getOptions(1)->get('response_options.delay');

        // Создание итератора заказов
        $iterator = new OrdersFetcherIterator(
            Columns::getQueryColumns($fields),
            $batch->getApiClient(),
            $batch->getFsp()
        );

        // Инициализация с общим количеством
        $process->initialize(count($iterator));

        // Обработка каждого заказа
        foreach ($iterator as $field) {
            $process->handle();  // или skip() или addError()
            $process->save();
            sleep($delay);
        }

        // Фаза постобработки
        $process->setState(Process::STATE_POST_PROCESSING);
        $process->save();

        // Завершение (true = успех, string = URL, false = ошибка)
        $process->finish(true);
        $process->save();
    }
}
```

## Зависимости

| Пакет | Версия | Назначение |
|---|---|---|
| [`salesrender/plugin-core`](https://github.com/SalesRender/plugin-core) | ^1.0 | Базовый фреймворк плагинов (Slim 4 + Symfony Console) |
| [`salesrender/plugin-component-purpose`](https://github.com/SalesRender/plugin-component-purpose) | ^3.0 | Определения назначения/класса/сущности плагина |

Все транзитивные зависимости (Slim, Symfony Console, Medoo, batch-компоненты и т.д.) поступают из `plugin-core`.

## Смотрите также

- [plugin-core](https://github.com/SalesRender/plugin-core) -- Базовый фреймворк для всех плагинов SalesRender
- [plugin-core-integration](https://github.com/SalesRender/plugin-core-integration) -- Ядро для интеграционных плагинов
- [plugin-core-logistic](https://github.com/SalesRender/plugin-core-logistic) -- Ядро для логистических плагинов
- [plugin-core-chat](https://github.com/SalesRender/plugin-core-chat) -- Ядро для chat-плагинов
- [plugin-core-pbx](https://github.com/SalesRender/plugin-core-pbx) -- Ядро для PBX-плагинов
- [plugin-macros-example](https://github.com/SalesRender/plugin-macros-example) -- Пример macros-плагина
- [plugin-component-batch](https://github.com/SalesRender/plugin-component-batch) -- Компоненты пакетной обработки
- [plugin-component-purpose](https://github.com/SalesRender/plugin-component-purpose) -- Определения назначения плагина
- [plugin-component-form](https://github.com/SalesRender/plugin-component-form) -- Определения форм и типы полей
- [plugin-component-settings](https://github.com/SalesRender/plugin-component-settings) -- Хранилище настроек
- [plugin-component-db](https://github.com/SalesRender/plugin-component-db) -- Абстракция базы данных
- [plugin-component-api-client](https://github.com/SalesRender/plugin-component-api-client) -- API-клиент SalesRender
