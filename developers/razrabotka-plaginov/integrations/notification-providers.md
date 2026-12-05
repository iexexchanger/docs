---
description: >-
  Добавьте драйвер SmartNotifier, проверьте учебную доставку через панель и
  подключите тестовую учётную запись провайдера.
---

# Каналы уведомлений

Драйвер уведомлений получает готовое задание на доставку. SmartNotifier выбирает событие, канал и получателя, а драйвер отправляет сообщение через подключённый сервис и возвращает результат. Возможность `notifications.channel` работает с каналами `mail`, `telegram` и `realtime`.

## Первый драйвер без почтового API <a href="#pervyi-draiver-bez-pochtovogo-api" id="pervyi-draiver-bez-pochtovogo-api"></a>

Соберите учебный почтовый драйвер, который принимает только адрес `notify-demo@example.invalid` и возвращает номер учебной квитанции. Плагин не обращается к сети и не отправляет письма. Вам понадобятся тестовый обменник, доступ к установке плагинов и настройкам уведомлений. [Скачать учебный плагин](../../../.gitbook/assets/notification-demo.zip)

Пакет состоит из двух файлов:

```
iex-plugin.json
src/Plugin.php
```

{% stepper %}
{% step %}
### Манифест <a href="#manifest" id="manifest"></a>

Сохраните этот файл как `iex-plugin.json` в корне пакета.

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "example",
    "name": "notification-demo",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Учебная почта",
    "description": "Проверяет подключение SmartNotifier без отправки писем."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Example\\NotificationDemo\\Plugin",
      "actions": {
        "health.check": { "abilities": [] },
        "notifications.test": { "abilities": ["notifications:send"] },
        "notifications.send": { "abilities": ["notifications:send"] }
      }
    }
  },
  "capabilities": [
    {
      "key": "notifications.channel",
      "api_version": "v1",
      "instance_key": "demo-mail",
      "permissions": ["notifications:send"],
      "config": {
        "alias": "example-demo-mail",
        "channel": "mail"
      }
    }
  ]
}
```
{% endcode %}

| Поле                                                         | Что указать                                                                                                                                                                                                                      |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schema`                                                     | Идентификатор формата манифеста `iex.plugin.v2`.                                                                                                                                                                                 |
| `package.namespace`, `package.name`, `package.version`       | Пространство имён, имя и номер релиза вашего пакета. При обновлении сохраняйте первые два значения.                                                                                                                              |
| `metadata.title`, `metadata.description`                     | Название пакета и описание для администратора. Название также отображается в списке драйверов.                                                                                                                                   |
| `runtime.kind`, `runtime.entrypoint`, `runtime.config.class` | Для этого пакета используйте `native_php`, путь к PHP-файлу относительно корня ZIP и полное имя класса. Все три значения согласуйте с файлом обработчика.                                                                        |
| `actions` и `abilities`                                      | Объявите `health.check`, `notifications.test` и `notifications.send`. Проверка состояния пакета не требует права отправки. Для обеих операций SmartNotifier используется `notifications:send`.                                   |
| `capabilities[].key`, `api_version`, `instance_key`          | Укажите `notifications.channel`, версию интерфейса `v1` и стабильный ключ экземпляра.                                                                                                                                            |
| `permissions`                                                | Учебному драйверу требуется `notifications:send`.                                                                                                                                                                                |
| `config.alias`                                               | Уникальный ключ для сохранённых подключений. Допустимы 2–64 символа, первый — строчная латинская буква, остальные — строчные латинские буквы, цифры, точка, дефис или подчёркивание. Встроенные имена драйверов зарезервированы. |
| `config.channel`                                             | Канал, с которым работает драйвер. Для примера — `mail`. Для другого канала нужно также реализовать его фактическую доставку.                                                                                                    |
{% endstep %}

{% step %}
### Обработчик <a href="#obrabotchik" id="obrabotchik"></a>

Сохраните файл как `src/Plugin.php`. Учебная квитанция строится по ключу логической доставки. Повтор той же операции возвращает тот же номер, а новая операция — другой.

{% code title="src/Plugin.php" %}
```php
<?php

declare(strict_types=1);

namespace Example\NotificationDemo;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Имитирует приём сообщения для одного вымышленного адреса. */
final class Plugin implements NativePluginCapabilityInterface
{
    private const string TARGET = 'notify-demo@example.invalid';

    /**
     * Проверяет готовность и принимает только демонстрационные вызовы.
     *
     * @param  PluginInvocation  $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        if ($invocation->action === 'notifications.test') {
            $target = $invocation->payload['target'] ?? null;
            if ($target === null || $target === self::TARGET) {
                return new PluginInvocationResult(true, ['message' => 'Учебное подключение работает.']);
            }
        }

        if ($invocation->action === 'notifications.send') {
            $recipient = $invocation->payload['recipient'] ?? null;
            if (is_array($recipient)
                && ($recipient['channel'] ?? null) === 'mail'
                && ($recipient['target'] ?? null) === self::TARGET) {
                return new PluginInvocationResult(true, [
                    'message_id' => 'demo-'.substr(hash('sha256', $invocation->idempotencyKey), 0, 12),
                    'status' => 'accepted',
                ]);
            }
        }

        return new PluginInvocationResult(
            false,
            errorCode: 'demo_request_rejected',
            errorMessage: 'Учебный драйвер принимает только тестовый адрес.',
            metadata: ['retryable' => false],
        );
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
### Соберите ZIP <a href="#soberite-zip" id="soberite-zip"></a>

Соберите архив из каталога, в котором лежит `iex-plugin.json`.

{% code title="notification-demo.zip" %}
```bash
zip -X notification-demo.zip iex-plugin.json src/Plugin.php
```
{% endcode %}
{% endstep %}
{% endstepper %}

### Проверка в панели <a href="#proverka-v-paneli" id="proverka-v-paneli"></a>

{% stepper %}
{% step %}
#### Установите учебный пакет <a href="#ustanovite-uchebnyi-paket" id="ustanovite-uchebnyi-paket"></a>

[Загрузите ZIP в установщик плагинов](../release/lifecycle.md), выполните **Проверить пакет** и установите его на стенде. Включите плагин и выполните **Проверить работу**.
{% endstep %}

{% step %}
#### Добавьте почтовое подключение <a href="#dobavte-pochtovoe-podklyuchenie" id="dobavte-pochtovoe-podklyuchenie"></a>

В разделе **Настройки → Общие настройки → Уведомления → Подключения** добавьте почтовое подключение. Укажите название **Учебное подключение** и выберите драйвер **Учебная почта**. В учебном манифесте нет дополнительных полей подключения.
{% endstep %}

{% step %}
#### Проверьте подключение <a href="#proverte-podklyuchenie" id="proverte-podklyuchenie"></a>

Сохраните подключение и запустите проверку из списка подключений. Ожидаемый результат — **Учебное подключение работает.** Если форма предлагает ввести адрес для проверки, используйте `notify-demo@example.invalid`. Письмо не появится, потому что тест вызывает учебный обработчик.
{% endstep %}

{% step %}
#### Проверьте отправку по событию <a href="#proverte-otpravku-po-sobytiyu" id="proverte-otpravku-po-sobytiyu"></a>

Для отдельной проверки отправки привяжите подключение к почтовому каналу уведомления **Новая заявка** для клиента на стенде. Создайте тестовую заявку с адресом `notify-demo@example.invalid`. Проверьте запись о доставке после обработки очереди. Вызов `notifications.send` должен вернуть `accepted` и идентификатор с префиксом `demo-`.
{% endstep %}

{% step %}
#### Снимите тестовое назначение <a href="#snimite-testovoe-naznachenie" id="snimite-testovoe-naznachenie"></a>

После проверки снимите назначение и отключите тестовое подключение. Если учебный драйвер не появляется в списке, проверьте состояние capability и соответствие канала. Если тест проходит, а по событию нет записи, сверьте маршрутизацию уведомления, адрес получателя и состояние очереди. [Уведомления в панели](https://docs.iexexchanger.com/knowledge-base/nastroiki-i-obsluzhivanie/system-settings/notifications-menu)
{% endstep %}
{% endstepper %}

## Что передаётся обработчику <a href="#chto-peredayotsya-obrabotchiku" id="chto-peredayotsya-obrabotchiku"></a>

| Действие и поле                                                           | Значение                                                                                                                                                                                                      |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `notifications.test → payload.target`                                     | Адрес или идентификатор для разовой проверки, если его указали в форме. Без адреса может быть `null`. Рабочий драйвер выбирает, что именно проверить в таком случае, например конфигурацию и доступность API. |
| `notifications.send → payload.event`                                      | Ключ события SmartNotifier, например `order_created`.                                                                                                                                                         |
| `payload.model.type`, `payload.model.id`                                  | Тип и строковый ключ объекта события.                                                                                                                                                                         |
| `payload.recipient`                                                       | `channel` задаёт канал, `audience` — тип аудитории, `target` — адрес назначения. `user_id` и `name` могут отсутствовать по смыслу и приходить как `null`.                                                     |
| `payload.message.type`, `payload.message.priority`                        | Тип уведомления и его приоритет.                                                                                                                                                                              |
| `payload.payload`                                                         | Данные для уведомления, которые подготовил SmartNotifier. Их состав зависит от события.                                                                                                                       |
| `context.connection_id`, `context.channel`, `context.notification_driver` | ID выбранного подключения, канал и alias драйвера.                                                                                                                                                            |
| `idempotencyKey`                                                          | Ключ логической доставки в нативном DTO. Если API провайдера поддерживает идемпотентность, передавайте этот ключ в провайдер.                                                                                 |
| `data.message_id`, `data.status`                                          | Идентификатор и состояние, полученные от провайдера. `accepted` означает приём операции провайдером. Для подтверждения фактической доставки используйте данные, которые предоставляет этот провайдер.         |
| `errorCode`, `metadata.retryable`, `metadata.retry_after_seconds`         | Код отказа, признак повторяемости и рекомендуемая задержка для повторной попытки в секундах. У постоянного отказа задайте `retryable: false`. Очередь и политика повторов принадлежат SmartNotifier.          |

Если нужно проверить контракт без очереди, передайте обработчику синтетический фрагмент `payload.recipient`. Это ровно та часть входа, которую читает учебная ветка `notifications.send`.

```json
{
  "recipient": {
    "channel": "mail",
    "target": "notify-demo@example.invalid"
  }
}
```

## Подключите тестовую учётную запись провайдера <a href="#podklyuchite-testovuyu-uchyotnuyu-zapis-provaidera" id="podklyuchite-testovuyu-uchyotnuyu-zapis-provaidera"></a>

В рабочем драйвере замените имитацию на вызов API провайдера. Начните с его sandbox или контролируемого тестового ящика. Состав полей формы подключения задаёт `config.connection_schema`. Например, добавьте в `capabilities[0].config`:

```json
{
  "alias": "example-provider-mail",
  "channel": "mail",
  "connection_schema": {
    "fields": [
      {
        "key": "config.from_address",
        "label": "Адрес отправителя",
        "type": "email",
        "required": true,
        "secret": false
      },
      {
        "key": "secrets.api_key",
        "label": "API-ключ",
        "type": "secret",
        "required": true,
        "secret": true
      }
    ]
  }
}
```

Этот фрагмент определяет поля формы. `key` связывает поле с открытой конфигурацией `config.*` или зашифрованным хранилищем `secrets.*`, `label` задаёт подпись, `type` выбирает тип поля, `required` требует значение, `secret` отмечает защищённое поле. Вводите ключ в форме подключения. Для его чтения добавьте `secrets:read` к `permissions` и `abilities` тех действий, которым он нужен. В `permission_scopes` укажите точный ключ и нужный канал.

```json
{
  "secrets:read": { "key": ["api_key"], "channel": ["mail"] }
}
```

Способ чтения настроек подключения зависит от runtime.

{% tabs %}
{% tab title="Нативный PHP" %}
Для `native_php` проверьте наличие сервиса `NotificationConnectionConfiguration` в целевой поставке. Его метод `configuration($invocation)` возвращает открытые поля, например `config.from_address`, а метод `secret($invocation, 'api_key')` читает один защищённый ключ.
{% endtab %}

{% tab title="Внешний HTTPS" %}
Для HTTPS-обработчика используйте ресурс `notifications.connection` либо `notifications.connection_secret` с `connection_id` из текущего вызова. Для чтения секрета дополнительно передайте `key=api_key`.
{% endtab %}
{% endtabs %}

[Как вызывать Runtime API](../obzor/runtime-api.md)

Проверьте, что тестовый провайдер принял сообщение с нужным адресом, неверный ключ даёт контролируемый отказ, а повтор с тем же ключом не приводит ко второму письму. Сверяйте входные поля и статусы с документацией поставщика. Журнал должен содержать безопасный код ошибки и идентификатор операции, без ключа и текста письма.

{% prompt description="Подготовить и проверить почтовый драйвер iEXExchanger" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Помоги проверить учебный драйвер уведомлений iEXExchanger на моём стенде.
Сверь манифест, три действия и права текущего SDK. Собери ZIP, оставь
только вымышленный адрес и не отправляй реальные письма. Покажи точные шаги
проверки подключения и отдельно тест логической доставки, включая повтор
с тем же ключом и отказ для другого адреса. Укажи ожидаемые ответы.
```
{% endprompt %}
