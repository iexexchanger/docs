---
description: >-
  Запустите тестовое расписание и обработчик обновления курсов, затем проверьте
  оба действия в метриках плагина.
---

# События, расписания и данные

Установите пример **Автоматизация: пример**. Он подтверждает событие обновления курсов и выполняет проверочное действие каждую минуту. В метриках появятся два действия: `events.deliver` и `demo.tick`. Пример работает с демонстрационными данными и не меняет котировки, заявки или настройки.

<a href="../../../.gitbook/assets/automation-demo.zip" class="button primary" data-icon="download">Скачать ZIP с примером автоматизации</a>

Для проверки нужны тестовая установка с разрешённым `native_php`, активный планировщик и workers очередей `plugins-events` и `plugins-schedules` либо их настроенных аналогов. Администратору нужны права на установку и включение плагина, для метрик — `admin_plugin_view`. Для проверки события подготовьте [демонстрационный источник курсов](../integrations/rates-example.md) и впервые обновите его котировку после включения примера автоматизации.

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

## Установите и проверьте расписание <a href="#ustanovite-i-proverte-raspisanie" id="ustanovite-i-proverte-raspisanie"></a>

{% stepper %}
{% step %}
### Подготовьте архив <a href="#podgotovte-arkhiv" id="podgotovte-arkhiv"></a>

Возьмите готовый ZIP или выделите `iex-plugin.json` и папку `src` в файловом менеджере и сожмите их в ZIP. На верхнем уровне архива должен быть манифест, а обработчик должен находиться по пути `src/Plugin.php`.
{% endstep %}

{% step %}
### Установите и включите плагин <a href="#ustanovite-i-vklyuchite-plagin" id="ustanovite-i-vklyuchite-plagin"></a>

Откройте **Плагины → Установленные плагины → Установить**, выберите **ZIP-файл**, загрузите архив и нажмите **Проверить пакет**. Сверьте запрошенные права, подтвердите установку и включите плагин. [Установка и обновление пакета](../release/lifecycle.md)
{% endstep %}

{% step %}
### Найдите успешный запуск в метриках <a href="#naidite-uspeshnyi-zapusk-v-metrikakh" id="naidite-uspeshnyi-zapusk-v-metrikakh"></a>

Дождитесь следующей минуты и обработки очереди. Над списком установленных плагинов откройте **Настройки плагинов → Метрики плагина**, выберите **Автоматизация: пример**, затем откройте **Операции и версии**. В периоде **5 минут** должна появиться операция `demo.tick` с успешным вызовом.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
Если операции нет, проверьте активность плагина и право `schedules:manage`. Затем попросите администратора проверить, что планировщик запускается, а worker обслуживает очередь расписаний.
{% endhint %}

## Проверьте доставку события <a href="#proverte-dostavku-sobytiya" id="proverte-dostavku-sobytiya"></a>

На том же стенде обновите только синтетическую пару `XDEMO → YDEMO` или другую специально созданную тестовую пару. Очередь получит событие после записи обновлённой котировки. Обновите метрики примера и проверьте, что появилась успешная операция `events.deliver`.

Первое обновление удобно провести по [шагам установки тестового источника](../integrations/rates-example.md). Если значение уже использовали в предыдущем тесте, задайте в примере источника другую фиксированную цену и обновите его ZIP. Когда метрик события нет, проверьте, что перед обновлением котировки плагин уже был включён, разрешения `events:subscribe` и `rates:read` действуют, а worker обрабатывает очередь событий. После проверки отключите учебный плагин, чтобы проверочное расписание перестало создавать новые запуски.

## Данные события и повторы <a href="#dannye-sobytiya-i-povtory" id="dannye-sobytiya-i-povtory"></a>

{% tabs %}
{% tab title="События" %}
Обработчик получает `payload.event` с идентификатором `id`, именем `name`, версией `api_version` и данными `payload`. В примере для `rates.updated` нужны `events:subscribe` и `rates:read`. У других событий свои права, например `orders.status_changed` требует `orders:read`. Перед подпиской проверьте, что событие доступно в вашей установке.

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

<details>

<summary>Миграции собственных таблиц PostgreSQL</summary>

Для небольших данных используйте хранилище SDK. Если плагину действительно нужны собственные таблицы PostgreSQL, PHP-миграции указываются относительными путями в `migrations` capability. Установка регистрирует миграции текущего релиза. Администратор запускает их отдельным действием **Применить обновление данных** с правом `admin_plugin_migrate` или `admin_plugin_install`. Подписанные и неподписанные пакеты используют одну и ту же операцию запуска.

Файл миграции возвращает объект с методом `up()`. Зарезервируйте уникальный префикс для собственных таблиц, проверяйте состояние схемы при повторе и выпускайте последующие изменения новыми файлами. Если процесс прервался, проверьте журнал и текущее состояние данных перед повтором. Откат релиза сам по себе не выполняет `down()`. Проверьте совместимость предыдущего кода с новой схемой и восстановление резервной копии до обновления рабочей установки. Операции с релизами описаны в [руководстве по жизненному циклу](../release/lifecycle.md).

</details>

{% prompt description="Разработать обработчик событий или расписание" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
На основе учебного пакета подготовь автоматизацию для моей тестовой установки.
Уточни событие или расписание, входные данные и ожидаемый итог. Проверь права
и очередь на целевой установке. Верни полные iex-plugin.json и src/Plugin.php
с проверкой входа и защитой от повторного изменения данных. Подготовь ZIP и
покажи, как увидеть оба результата в панели. Используй демонстрационные
данные. Рабочие заявки, расчёты и production оставь вне теста.
```
{% endprompt %}
