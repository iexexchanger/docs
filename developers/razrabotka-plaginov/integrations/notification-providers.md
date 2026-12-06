---
description: >-
  Добавьте драйвер SmartNotifier, проверьте учебную доставку через панель и
  подключите тестовую учётную запись провайдера.
---

# Каналы уведомлений

Подключите свой способ доставки к SmartNotifier через `notifications.channel`. Платформа выбирает событие, канал, получателя и подключение. Ваш обработчик принимает готовое задание и сообщает результат доставки. Доступные каналы — `mail`, `telegram` и `realtime`. Для учебного драйвера используется почта.

## Первый драйвер без почтового API <a href="#pervyi-draiver-bez-pochtovogo-api" id="pervyi-draiver-bez-pochtovogo-api"></a>

Учебный драйвер принимает задания для `notify-demo@example.invalid` и возвращает тестовую квитанцию. Он работает без внешнего сервиса и без отправки писем.

* Используйте стенд, где можно создать тестовую заявку и проверить очередь уведомлений.
* Подготовьте доступ к установке и включению плагинов, разделу подключений и назначению уведомлений. Если у вас есть только доступ к исходникам, передайте ZIP администратору стенда.
* Сверьте поддержку `native_php` в целевой установке. Для проверки из панели достаточно доступа к ZIP-установщику и настройкам уведомлений.

[Скачать учебный плагин](../../../.gitbook/assets/notification-demo.zip)

Создайте два файла в каталоге исходников.

{% code title="Состав notification-demo.zip" %}
```
iex-plugin.json
src/Plugin.php
```
{% endcode %}

{% stepper %}
{% step %}
### Манифест <a href="#manifest" id="manifest"></a>

Сохраните как `iex-plugin.json`. Для установки `notifications.channel` нужны действия `notifications.send` и `notifications.test` с правом `notifications:send`. Пример также объявляет `health.check` для проверки самого пакета.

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

Сохраните класс как `src/Plugin.php`. Платформа передаёт ему `PluginInvocation`; метод `invoke()` маршрутизирует действия по `action`. Учебная квитанция зависит от `idempotencyKey`, поэтому совпадающий ключ даёт тот же `message_id`. Для другого получателя или канала обработчик возвращает `demo_request_rejected` с `retryable: false`.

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

{% tabs %}
{% tab title="Файловый менеджер" %}
Выберите файл `iex-plugin.json` и папку `src`, а затем создайте из них `notification-demo.zip`. Откройте ZIP и проверьте, что оба элемента лежат сразу в корне.
{% endtab %}

{% tab title="Терминал" %}
Выполните команды из каталога, где лежит `iex-plugin.json`. В списке архива должны быть `iex-plugin.json` и `src/Plugin.php`.

{% code title="Сборка и проверка notification-demo.zip" %}
```bash
zip -X notification-demo.zip iex-plugin.json src/Plugin.php
unzip -l notification-demo.zip
```
{% endcode %}
{% endtab %}
{% endtabs %}
{% endstep %}
{% endstepper %}

***

### Проверка в панели <a href="#proverka-v-paneli" id="proverka-v-paneli"></a>

{% stepper %}
{% step %}
#### Установите учебный пакет <a href="#ustanovite-uchebnyi-paket" id="ustanovite-uchebnyi-paket"></a>

Откройте **«Плагины» — «Установленные плагины» — «Установить» — «ZIP-файл»**. Загрузите архив и нажмите **«Проверить пакет»**. Сверьте `notifications.channel` и `notifications:send` в предпросмотре. [Установите и включите плагин](../release/lifecycle.md), затем нажмите **«Проверить работу»**. Этот вызов проверяет `health.check`.
{% endstep %}

{% step %}
#### Добавьте почтовое подключение <a href="#dobavte-pochtovoe-podklyuchenie" id="dobavte-pochtovoe-podklyuchenie"></a>

В разделе **«Настройки» — «Общие настройки» — «Уведомления» — «Подключения»** добавьте подключение для почты. Введите название **«Учебное подключение»**, выберите драйвер **«Учебная почта»** и сохраните. Для него достаточно общих полей подключения.
{% endstep %}

{% step %}
#### Проверьте подключение <a href="#proverte-podklyuchenie" id="proverte-podklyuchenie"></a>

В списке подключений нажмите **«Проверить подключение»** для созданной записи. Если форма запрашивает адрес, введите `notify-demo@example.invalid`. Ожидаемое сообщение — «Учебное подключение работает.». Действие `notifications.test` подтверждает работу подключения, а обработчик возвращает ответ синхронно.
{% endstep %}

{% step %}
#### Проверьте отправку по событию <a href="#proverte-otpravku-po-sobytiyu" id="proverte-otpravku-po-sobytiyu"></a>

Сохраните прежнее назначение события. Для аудитории **«Клиент»** добавьте новое подключение к почтовому каналу уведомления **«Новая заявка»**. Создайте на стенде заявку с адресом `notify-demo@example.invalid` и дождитесь обработки очереди. В записи доставки сверяйте подключение и результат вызова `notifications.send`. Учебный драйвер возвращает `accepted` и `message_id` с префиксом `demo-`.
{% endstep %}

{% step %}
#### Снимите тестовое назначение <a href="#snimite-testovoe-naznachenie" id="snimite-testovoe-naznachenie"></a>

Восстановите прежнее назначение уведомления и отключите демонстрационное подключение. В повторной проверке события учебное подключение больше не должно выбираться. [Уведомления в панели](https://docs.iexexchanger.com/knowledge-base/nastroiki-i-obsluzhivanie/system-settings/notifications-menu)
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Проверка пакета, тест подключения и обработка события подтверждают три разных действия. Для сценария доставки сверяйте запись, созданную по тестовой заявке, и её учебную квитанцию.
{% endhint %}

<details>

<summary>Что проверить, если драйвер или доставка не появились</summary>

* **В списке нет «Учебная почта».** Пакет и его capability включены, у подключения выбран канал `mail`, а `config.alias` не конфликтует с другим драйвером.
* **Подключение проверено, доставки нет.** Сверьте назначение события для клиента, адрес заявки и состояние очереди.
* **В журнале `demo_request_rejected`.** Сверьте `payload.recipient.channel` и `payload.recipient.target` с учебными значениями.
* **Провайдер вернул `accepted`, письма нет.** Для учебного драйвера этого достаточно. Для sandbox рабочего провайдера отдельно проверьте статус доставки по его `message_id`.

</details>

***

## Что передаётся обработчику <a href="#chto-peredayotsya-obrabotchiku" id="chto-peredayotsya-obrabotchiku"></a>

SmartNotifier вызывает драйвер через `notifications.test` при проверке подключения и `notifications.send` при доставке. На этапе установки `config.alias` имеет приоритет перед `instance_key`, если он задан. Если alias отсутствует, используется `instance_key`, когда его значение отличается от `default`. Иначе используется имя пакета. Если `config.channel` отсутствует, применяется `mail`.

| Действие и поле                                                           | Значение                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `payload.target` для `notifications.test`                                     | Адрес или идентификатор для разовой проверки, если его указали в форме. Без адреса может быть `null`. Рабочий драйвер выбирает, что именно проверить в таком случае, например конфигурацию и доступность API.                       |
| `payload.event` для `notifications.send`                                      | Ключ события SmartNotifier, например `order_created`.                                                                                                                                                                               |
| `payload.model.type`, `payload.model.id`                                  | Тип и строковый ключ объекта события.                                                                                                                                                                                               |
| `payload.recipient`                                                       | `channel` задаёт канал, `audience` — тип аудитории, `target` — адрес назначения. `user_id` и `name` могут отсутствовать по смыслу и приходить как `null`.                                                                           |
| `payload.message.type`, `payload.message.priority`                        | Тип уведомления и его приоритет.                                                                                                                                                                                                    |
| `payload.payload`                                                         | Данные для уведомления, которые подготовил SmartNotifier. Их состав зависит от события.                                                                                                                                             |
| `context.connection_id`, `context.channel`, `context.notification_driver` | ID выбранного подключения, канал и alias драйвера.                                                                                                                                                                                  |
| `idempotencyKey`                                                          | Ключ логической доставки в нативном DTO. Если API провайдера поддерживает идемпотентность, передавайте этот ключ в провайдер.                                                                                                       |
| `data.message_id`, `data.status`                                          | Идентификатор и состояние провайдера. `message_id` можно опустить. При отсутствии `status` применяется `accepted`. Фактическую доставку подтвердите по статусу провайдера.                                                          |
| `errorCode`, `metadata.retryable`, `metadata.retry_after_seconds`         | Код отказа, признак повтора и рекомендуемая задержка в секундах. При отсутствии `retryable` SmartNotifier считает ошибку повторяемой. Адаптер ограничивает задержку одним часом. Для постоянного отказа верните `retryable: false`. |

Для теста обработчика без очереди передайте следующий `payload` в `notifications.send`. Пример читает только канал и адрес. Успешная ветка `notifications.test` возвращает сообщение для панели через `data.message` и при необходимости передаёт диагностические поля в `metadata`.

{% code title="Тестовый payload для notifications.send" %}
```json
{
  "recipient": {
    "channel": "mail",
    "target": "notify-demo@example.invalid"
  }
}
```
{% endcode %}

***

## Подключите тестовую учётную запись провайдера <a href="#podklyuchite-testovuyu-uchyotnuyu-zapis-provaidera" id="podklyuchite-testovuyu-uchyotnuyu-zapis-provaidera"></a>

В рабочем драйвере замените имитацию на вызов API провайдера. Начните с его sandbox или контролируемого тестового ящика. Состав полей формы подключения задаёт `config.connection_schema`. Для почты добавьте следующие поля в `capabilities[0].config`.

{% code title="Поля почтового подключения" %}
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
{% endcode %}

| Свойство   | Что задаёт                                                                                                                |
| ---------- | ------------------------------------------------------------------------------------------------------------------------- |
| `key`      | `config.from_address` хранит открытый адрес отправителя. `secrets.api_key` хранит ключ отдельно от открытой конфигурации. |
| `label`    | Подпись поля в форме подключения.                                                                                         |
| `type`     | `email` для адреса, `secret` для API-ключа.                                                                               |
| `required` | При `true` поле нужно заполнить в форме.                                                                                  |
| `secret`   | При `true` определяет защищённое поле.                                                                                    |

Ключ вводится в форме подключения. Для чтения добавьте `secrets:read` в `capabilities[0].permissions` и в `abilities` действий, которым он нужен. Рядом с `permissions` задайте `permission_scopes`. Оставьте `notifications:send` у действий отправки и теста, а проверку состояния пакета выполняйте без ключа.

{% code title="Область secrets:read для почтового ключа" %}
```json
{
  "secrets:read": { "key": ["api_key"], "channel": ["mail"] }
}
```
{% endcode %}

Способ чтения настроек подключения зависит от runtime.

{% tabs %}
{% tab title="Нативный PHP" %}
В реализации `invoke()` используйте следующий фрагмент для `notifications.send` и `notifications.test`, если класс `NotificationConnectionConfiguration` доступен в поставке. Класс определяет подключение по текущему вызову, проверяет права и считывает ровно один секрет.

{% code title="Чтение настроек в нативном обработчике" %}
```php
$connection = app(
    \iEXPackages\PluginManager\Modules\Notifications\Runtime\NotificationConnectionConfiguration::class,
);
$configuration = $connection->configuration($invocation);
$fromAddress = $configuration['config']['from_address'] ?? null;
$apiKey = $connection->secret($invocation, 'api_key');
```
{% endcode %}

Перед вызовом API провайдера проверьте, что `$fromAddress` и `$apiKey` — непустые строки.
{% endtab %}

{% tab title="Внешний HTTPS" %}
Выполните запросы к Runtime API с токеном текущего вызова. В примере `42` — ID из `context.connection_id`. Учитывайте полный префикс Runtime API на вашей установке.

{% code title="Ресурсы текущего подключения" %}
```http
GET /core/resources/notifications.connection?connection_id=42
GET /core/resources/notifications.connection_secret?connection_id=42&key=api_key
```
{% endcode %}

В первом ответе читайте `data.config.from_address`, во втором — `data.value`. Право `notifications:send` связывает ресурсы с подключением из текущего вызова, а `secrets:read` разрешает нужный ключ. Отказ доступа возвращается с HTTP `403`. Для отсутствующего секрета ресурс возвращает `404`. При этих ответах верните оператору код ошибки, пригодный для диагностики.
{% endtab %}
{% endtabs %}

{% content-ref url="../obzor/runtime-api.md" %}
[Как вызывать Runtime API](../obzor/runtime-api.md)
{% endcontent-ref %}

### Проверьте sandbox провайдера <a href="#proverte-sandbox-provaidera" id="proverte-sandbox-provaidera"></a>

* [ ] Подключение использует тестовый аккаунт и согласованный тестовый ящик.
* [ ] При успешном запросе провайдер принимает сообщение и возвращает свой ID.
* [ ] Постоянный отказ, например неверный ключ, даёт понятный код с `retryable: false`.
* [ ] Временная ошибка сохраняет признак возможности повтора. Повтор после тайм-аута не создаёт второе письмо, если провайдер поддерживает ключ идемпотентности. Если он его не принимает, согласуйте безопасную обработку неопределённого результата.
* [ ] Журнал содержит идентификатор и код ошибки. Значение ключа, адреса клиентов и текст письма остаются вне диагностических записей.

{% prompt description="Спроектировать почтовый драйвер" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Адаптируй учебный драйвер из https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/notification-providers.
Поставщик — [ссылка на API], режим — [native_php или remote_http], канал — [канал].
Сверь контракт notifications.channel, список действий и поля формы подключения.
Покажи, как прочитать один секрет для текущего вызова, получить квитанцию sandbox
и проверить повтор с тем же ключом. В примере используй вымышленные адреса.
Отдельно опиши вывод теста подключения и записи о доставке по событию.
```
{% endprompt %}
