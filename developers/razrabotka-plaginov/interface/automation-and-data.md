---
description: >-
  Запустите тестовое расписание и обработчик обновления курсов, затем проверьте
  оба действия в метриках плагина.
---

# События, расписания и данные

Запустите **Автоматизация: пример** на тестовом стенде. Каждую минуту он планирует вызов `demo.tick`, а при изменении демонстрационной котировки обрабатывает `rates.updated` через `events.deliver`. Оба действия подтверждают получение и видны в метриках. Пример не меняет заявки, настройки или котировки.

<a href="../../../.gitbook/assets/automation-demo.zip" class="button primary" data-icon="download">Скачать ZIP с примером автоматизации</a>

## Что понадобится <a href="#chto-ponadobitsya" id="chto-ponadobitsya"></a>

| Кто или что              | Условие                                                                                                                                                   |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Тестовая установка       | Включён `native_php`, планировщик работает, workers обслуживают очереди событий и расписаний. По умолчанию это `plugins-events` и `plugins-schedules`.    |
| Администратор            | Учётная запись с `admin_plugin_install` для установки и включения. Право `admin_plugin_view` требуется для метрик.                                        |
| Тестовый источник курсов | Синтетическая пара, например `XDEMO - YDEMO`, из [примера источника курсов](../integrations/rates-example.md). Она нужна только для проверки `events.deliver`. |

{% hint style="warning" %}
Перед тестом проверьте, что синтетическую пару не используют действующие направления обмена. На стенде с рабочими данными дождитесь, пока администратор подготовит изолированную установку.
{% endhint %}

***

## Создайте манифест <a href="#sozdaite-manifest" id="sozdaite-manifest"></a>

Сохраните файл под именем `iex-plugin.json`. Возможность `events.consumer` подписывается на `rates.updated`, а отдельная `integration.generic` запускает `demo.tick` по cron. Для подписки и расписания используется общий PHP-обработчик. [Исходник манифеста](../../../.gitbook/assets/automation-demo-manifest.json)

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "example",
    "name": "automation-demo",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Автоматизация: пример",
    "description": "Демонстрация события обновления курсов и запуска по расписанию."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Example\\AutomationDemo\\Plugin",
      "actions": {
        "health.check": { "abilities": [] },
        "events.deliver": { "abilities": ["events:subscribe", "rates:read"] },
        "demo.tick": { "abilities": ["schedules:manage"] }
      }
    }
  },
  "capabilities": [
    {
      "key": "events.consumer",
      "api_version": "v1",
      "instance_key": "rate-events",
      "permissions": ["events:subscribe", "rates:read"],
      "events": [
        {
          "name": "rates.updated",
          "api_version": "v1",
          "max_attempts": 3,
          "timeout_seconds": 15
        }
      ]
    },
    {
      "key": "integration.generic",
      "api_version": "v1",
      "instance_key": "timer",
      "permissions": ["core:read", "schedules:manage"],
      "schedules": [
        {
          "name": "demo-tick",
          "cron": "* * * * *",
          "timezone": "UTC",
          "action": "demo.tick",
          "payload": { "mode": "demo" },
          "enabled": true,
          "max_concurrency": 1
        }
      ]
    }
  ]
}
```
{% endcode %}

### Параметры подписки и расписания <a href="#parametry-podpiski-i-raspisaniya" id="parametry-podpiski-i-raspisaniya"></a>

| Поле                                        | Значение примера                | Действие                                                                     |
| ------------------------------------------- | ------------------------------- | ---------------------------------------------------------------------------- |
| `events[].name` и `api_version`             | `rates.updated`, `v1`           | Подписаться на изменение записи котировки по указанному контракту события.   |
| `events[].max_attempts` и `timeout_seconds` | `3`, `15`                       | Ограничить доставку тремя попытками и 15 секундами на попытку.               |
| `schedules[].name`, `cron`, `timezone`      | `demo-tick`, `* * * * *`, `UTC` | Планировать один запуск в минуту по UTC.                                     |
| `schedules[].action` и `payload`            | `demo.tick`, `{"mode":"demo"}`  | Выбрать зарегистрированное действие и передать ему входные данные.           |
| `schedules[].enabled` и `max_concurrency`   | `true`, `1`                     | Включить расписание и ограничить его параллельное выполнение одним запуском. |

Действие `events.deliver` получает `events:subscribe` и `rates:read`. Для экземпляра `integration.generic` объявлены `core:read` и `schedules:manage`, а действие `demo.tick` использует `schedules:manage`. Так разрешения события и расписания можно проверять отдельно.

## Добавьте PHP-обработчик <a href="#dobavte-php-obrabotchik" id="dobavte-php-obrabotchik"></a>

Создайте рядом с манифестом папку `src`, а в ней файл `Plugin.php`. Обработчик проверяет имя события и параметр тестового запуска. Успешный результат завершает вызов, после чего операция учитывается в метриках плагина. [Исходник PHP для сохранения как Plugin.php](../../../.gitbook/assets/automation-demo-Plugin.php.txt)

{% code title="src/Plugin.php" %}
```php
<?php

declare(strict_types=1);

namespace Example\AutomationDemo;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Показывает обработку события курсов и периодический запуск без изменения данных. */
final class Plugin implements NativePluginCapabilityInterface
{
    /**
     * Подтверждает событие курсов или запуск учебного расписания.
     *
     * @param PluginInvocation $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        if ($invocation->action === 'events.deliver') {
            $event = $invocation->payload['event'] ?? null;

            if (is_array($event) && ($event['name'] ?? null) === 'rates.updated') {
                return new PluginInvocationResult(true, ['received' => 'rates.updated']);
            }
        }

        if ($invocation->action === 'demo.tick'
            && ($invocation->payload['mode'] ?? null) === 'demo') {
            return new PluginInvocationResult(true, ['completed' => 'demo-tick']);
        }

        return new PluginInvocationResult(
            false,
            errorCode: 'unsupported_request',
            errorMessage: 'Проверьте действие и данные вызова.',
        );
    }
}
```
{% endcode %}

### Ожидаемые ответы обработчика <a href="#ozhidaemye-otvety-obrabotchika" id="ozhidaemye-otvety-obrabotchika"></a>

| Вызов            | Что передаёт хост                                                           | Результат примера              |
| ---------------- | --------------------------------------------------------------------------- | ------------------------------ |
| `events.deliver` | В `payload.event.name` приходит `rates.updated`.                            | `{"received":"rates.updated"}` |
| `demo.tick`      | В payload находится `mode: demo`, а в контексте имя расписания `demo-tick`. | `{"completed":"demo-tick"}`    |
| Другое действие  | Действие отсутствует в обработчике.                                         | Ошибка `unsupported_request`.  |

***

## Установите и проверьте расписание <a href="#ustanovite-i-proverte-raspisanie" id="ustanovite-i-proverte-raspisanie"></a>

{% stepper %}
{% step %}
### Подготовьте архив <a href="#podgotovte-arkhiv" id="podgotovte-arkhiv"></a>

Возьмите готовый ZIP или выделите `iex-plugin.json` и папку `src` в файловом менеджере и сожмите их в ZIP. На верхнем уровне архива должен быть манифест, а обработчик должен находиться по пути `src/Plugin.php`.
{% endstep %}

{% step %}
### Установите и включите плагин <a href="#ustanovite-i-vklyuchite-plagin" id="ustanovite-i-vklyuchite-plagin"></a>

Откройте **«Плагины» — «Установленные плагины» — «Установить»**, выберите **ZIP-файл**, загрузите архив и нажмите **Проверить пакет**. Сверьте запрошенные права, подтвердите установку и включите плагин. [Установка и обновление пакета](../release/lifecycle.md)
{% endstep %}

{% step %}
### Найдите успешный запуск в метриках <a href="#naidite-uspeshnyi-zapusk-v-metrikakh" id="naidite-uspeshnyi-zapusk-v-metrikakh"></a>

Дождитесь следующей минуты по UTC и обработки очереди расписаний. Над списком установленных плагинов откройте **«Настройки плагинов» — «Метрики плагина»**, выберите **Автоматизация: пример**, затем откройте **Операции и версии**. В периоде **5 минут** найдите строку `demo.tick`. При исправном обработчике в ней есть вызовы, а **Доля ошибок** равна 0 %.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Если операции нет, проверьте активность плагина и право `schedules:manage`. Затем попросите администратора проверить, что планировщик запускается, а worker обслуживает очередь расписаний.
{% endhint %}

## Проверьте доставку события <a href="#proverte-dostavku-sobytiya" id="proverte-dostavku-sobytiya"></a>

{% stepper %}
{% step %}
### Измените значение синтетической пары <a href="#izmenite-znachenie-sinteticheskoi-pary" id="izmenite-znachenie-sinteticheskoi-pary"></a>

Перед проверкой выберите в метриках период **5 минут**. Для однозначной проверки дождитесь окна без вызовов `events.deliver` и остановите параллельные обновления других тестовых источников. Затем при включённом пакете обновите котировку `XDEMO - YDEMO` или другой пары, выделенной для теста. Подойдёт первое сохранение котировки либо обновление с новым значением. Если пример источника уже запускали, укажите другую фиксированную цену и обновите его ZIP по [инструкции для источников курсов](../integrations/rates-example.md).
{% endstep %}

{% step %}
### Откройте метрики после обработки события <a href="#otkroite-metriki-posle-obrabotki-sobytiya" id="otkroite-metriki-posle-obrabotki-sobytiya"></a>

В панели вернитесь в **«Настройки плагинов» — «Метрики плагина» — «Операции и версии»** и нажмите **«Обновить»**. Для **Автоматизация: пример** найдите строку `events.deliver` с вызовами и долей ошибок 0 %. Обработчик принимает любое событие `rates.updated`. Если параллельно обновлялись другие источники, общая статистика не позволяет определить, какая пара вызвала событие.
{% endstep %}

{% step %}
### Проверьте остановку расписания <a href="#proverte-ostanovku-raspisaniya" id="proverte-ostanovku-raspisaniya"></a>

После проверки отключите учебный плагин. Подождите, пока весь выбранный пятиминутный период окажется после отключения, и обновите метрики. В этом периоде строка `demo.tick` должна отсутствовать. Более ранние вызовы можно посмотреть за час.
{% endstep %}
{% endstepper %}

<details>

<summary>Что проверить, когда операция отсутствует или завершилась ошибкой</summary>

| Состояние в метриках                      | Что проверить                                                                                                               |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Есть `demo.tick`, пропал `events.deliver` | Котировка записана с новым значением после включения плагина. Проверьте `events:subscribe`, `rates:read` и очередь событий. |
| Есть `events.deliver`, пропал `demo.tick` | Проверьте `enabled`, `schedules:manage`, работу планировщика и очередь расписаний.                                          |
| Есть вызов с ошибкой                      | Зафиксируйте имя операции и время. Сверьте ожидаемые поля в обработчике и разрешения действия с манифестом.                 |
| Панель метрик недоступна                  | Проверьте `admin_plugin_view` и откройте метрики под назначенной ролью.                                                     |

</details>

***

## Данные события и повторы <a href="#dannye-sobytiya-i-povtory" id="dannye-sobytiya-i-povtory"></a>

{% tabs %}
{% tab title="События" %}
Обработчик получает `payload.event` с идентификатором `id`, именем `name`, версией `api_version` и данными `payload`. В примере для `rates.updated` нужны `events:subscribe` и `rates:read`. У других событий свои права, например `orders.status_changed` требует `orders:read`. Перед подпиской проверьте, что событие доступно в вашей установке.

Внутри `event.payload.rates` передаются имя источника `source`, список идентификаторов записей `record_ids`, число затронутых записей `affected` и флаг `ids_truncated`. Список ограничен 500 идентификаторами. При `ids_truncated: true` он содержит только часть идентификаторов, и по нему нельзя гарантировать полную синхронизацию.

События доставляются через очередь и могут поступать повторно. Если обработчик изменяет данные, связывайте результат с `event.id` и записывайте его атомарно. Включение подписки распространяется на новые события, а для начальной синхронизации требуется отдельное действие.
{% endtab %}

{% tab title="Расписания" %}
У расписания в контексте есть `schedule`, `schedule_run_id` и `due_at`. Повтор одного запуска сохраняет `schedule_run_id`. Для действия, изменяющего данные, используйте этот ключ для распознавания повтора. Пример только подтверждает вызов и поэтому не создаёт прикладных записей.
{% endtab %}
{% endtabs %}

## Настройки, секреты и хранилище <a href="#nastroiki-sekrety-i-khranilishe" id="nastroiki-sekrety-i-khranilishe"></a>

| Что хранится                                                    | Где объявить или сохранить                                                           |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Alias, описание UI и прочие фиксированные параметры адаптера    | `config` в манифесте                                                                 |
| Значения, которые редактирует администратор                     | Поля `config_schema`. Передачу значений проверяйте по контракту конкретного адаптера |
| Ключ API поставщика и другие данные подключения                 | Поля `settings`. Значения вводит администратор после установки                       |
| Курсор синхронизации, отметка последнего запуска, небольшой кеш | Хранилище SDK, изолированное по экземпляру capability                                |

Объявляйте в архиве только схему секретных полей и запрашивайте `secrets:read` с областью нужного ключа для действия, которое читает его через Runtime API. Используйте `storage:read` или `storage:write` для нужного namespace и ключа. Хранилище поддерживает TTL и проверку `expected_version` при записи, когда параллельные обработчики могут обновлять одну запись. При конфликте версий перечитайте текущее значение и повторно вычислите обновление.

## Зависимости и изменения схемы данных <a href="#zavisimosti-i-izmeneniya-skhemy-dannykh" id="zavisimosti-i-izmeneniya-skhemy-dannykh"></a>

В корневом объекте `dependencies` указывайте `requires`, `optional` или `conflicts`. Запись задаёт `package` в формате `namespace/name`, диапазон `version` и требуемое `state` — `installed` или `enabled`. Отсутствующая обязательная зависимость блокирует включение. Для необязательной зависимости предусмотрите работу без неё.

{% hint style="warning" %}
После переключения на старый релиз схема базы остаётся в состоянии после миграции. Проверьте совместимость старого релиза с изменённой схемой и восстановление из резервной копии на тестовой установке.
{% endhint %}

<details>

<summary>Миграции собственных таблиц PostgreSQL</summary>

Для небольших данных используйте хранилище SDK. Если плагину действительно нужны собственные таблицы PostgreSQL, PHP-миграции указываются относительными путями в массиве `capabilities[].migrations`. Установка регистрирует миграции текущего релиза. Администратор запускает их отдельным действием **Применить обновление данных** с правом `admin_plugin_migrate` или `admin_plugin_install`. Подписанные и неподписанные пакеты используют одну и ту же операцию запуска.

Файл миграции возвращает объект с методом `up()`. Зарезервируйте уникальный префикс для собственных таблиц, проверяйте состояние схемы при повторе и выпускайте последующие изменения новыми файлами. Если процесс прервался, проверьте журнал и текущее состояние данных перед повтором. Операции с релизами описаны в [руководстве по жизненному циклу](../release/lifecycle.md).

</details>

***

{% prompt description="Подготовить обработчик события или расписания" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь [действие] по документации https://docs.iexexchanger.com/developers/razrabotka-plaginov/interface/automation-and-data.
Спроси, какое событие или расписание доступно на моей установке, какие поля нужны,
какие данные изменяются и есть ли доступ к метрикам и очередям. Покажи полные
iex-plugin.json и src/Plugin.php, обработку некорректного входа и способ защиты
операции записи от повторов. Объясни, как собрать и проверить ZIP через панель.
Укажи, как получить тестовый вызов и подтвердить результат и остановку.
Используй синтетические данные и вымышленные идентификаторы.
```
{% endprompt %}
