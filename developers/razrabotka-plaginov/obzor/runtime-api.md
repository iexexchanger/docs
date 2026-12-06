---
description: >-
  Проверяйте токен вызова и обращайтесь к секретам, KV-хранилищу, событиям,
  HTTP-брокеру и ресурсам обменника через Runtime API.
---

# Runtime API плагинов

Runtime API позволяет обработчику проверять токен текущего вызова и обращаться к ресурсам обменника в пределах выданных прав. Используйте его внутри плагина. Для подключения внешнего приложения к обменнику предусмотрен отдельный Exchanger API. Его документация доступна в разделе «Ресурсы» бокового меню.

## Как проверить токен <a href="#kak-proverit-token" id="kak-proverit-token"></a>

Базовый путь на Backend обменника — `/api/plugin-platform/v1`. При `remote_http` базовый URL приходит в `X-iEX-Gateway-URL`, у внешнего исполнителя — в объекте `gateway` протокола вызова.

{% hint style="warning" %}
Используйте доверенный адрес из собственной конфигурации и сверяйте полученный URL с ним перед отправкой токена. Токен относится к экземпляру и релизу текущего вызова. Сохраняйте для диагностики идентификаторы и статусы.
{% endhint %}

{% code title="Проверка токена текущего вызова" %}
```http
GET /api/plugin-platform/v1/me HTTP/1.1
Host: app.example.com
Authorization: Bearer <токен-текущего-вызова>
Accept: application/json
```
{% endcode %}

Для `GET /me` достаточно действующего токена. Ниже пример ответа для `health.check` из [руководства по HTTPS-обработчику](remote-example.md).

{% code title="Ответ GET /me" %}
```json
{
  "data": {
    "token_uuid": "f968cdb4-a8ba-4cc4-b5a3-fb294cf074fa",
    "capability": {
      "uuid": "9d857506-0dba-4d64-8e10-c81b31f9c7a5",
      "key": "integration.generic",
      "api_version": "v1",
      "instance_key": "remote-health"
    },
    "abilities": ["core:read"],
    "invocation_scope": { "proxy_id": 0 },
    "expires_at": "2030-01-01T12:00:00+00:00"
  }
}
```
{% endcode %}

Хост определяет текущий экземпляр и релиз по токену. Если обработчик обслуживает один установленный экземпляр, сверьте `data.capability.uuid` с его UUID из доверенной конфигурации. Сочетание `key`, `api_version` и `instance_key` может повторяться у разных пакетов. При запросах с телом передавайте `Content-Type: application/json`. Токен используйте внутри исходного вызова, а для диагностики сохраняйте `correlation_id` и код результата. Идентификаторы и данные в примерах синтетические.

***

## Секреты и KV-хранилище <a href="#sekrety-i-kv-khranilishe" id="sekrety-i-kv-khranilishe"></a>

В таблицах пути указаны относительно базового URL Runtime API. Успешные ответы содержат данные в `data`.

| Метод и путь         | Вход                                                                                   | Право и ответ                                                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /secrets/read` | JSON с `key`                                                                           | `secrets:read` с одобренной областью на ключ. Ответ содержит `data.key` и `data.value`.                                                  |
| `GET /storage`       | Параметры `namespace`, необязательные `cursor` и `limit`                               | `storage:read` на область. Возвращает `data.items` и `data.next_cursor`. У элемента есть `id`, `key`, `value`, `version` и `expires_at`. |
| `POST /storage/get`  | JSON с `namespace` и `key`                                                             | `storage:read` на ключ. Возвращает `data.value`; у отсутствующего или истёкшего ключа значение `null`.                                   |
| `PUT /storage`       | JSON с `namespace`, `key`, `value` и необязательными `expected_version`, `ttl_seconds` | `storage:write` на ключ. Возвращает `data.value` и новую `data.version`.                                                                 |
| `DELETE /storage`    | JSON с `namespace` и `key`                                                             | `storage:write` на ключ. Возвращает `data.deleted`.                                                                                      |

Для примера используйте отдельный тестовый ключ и экземпляр с правом `storage:write`. Такой JSON для `PUT /storage` создаёт запись только при отсутствии живого ключа и задаёт срок жизни в секундах.

{% code title="Тело запроса PUT /storage" %}
```json
{
  "namespace": "demo-cache",
  "key": "status",
  "value": { "state": "ready" },
  "expected_version": 0,
  "ttl_seconds": 600
}
```
{% endcode %}

При успешной первой записи ответ содержит значение и номер версии.

{% code title="Ответ PUT /storage" %}
```json
{
  "data": {
    "value": { "state": "ready" },
    "version": 1
  }
}
```
{% endcode %}

Для условного изменения передайте номер текущей записи. Если запись изменилась, прочитайте её текущую версию через `GET /storage` и заново вычислите изменение. Для списка нужно право `storage:read` на весь запрошенный `namespace`. Точечный `POST /storage/get` возвращает значение без номера версии. Для следующей страницы передайте полученный `next_cursor` как `cursor`.

| Поле                | Ограничение                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------- |
| `namespace` / `key` | Строки до 100 и 190 символов соответственно.                                                                  |
| `limit` / `cursor`  | Размер страницы от 1 до 100, по умолчанию 50. Курсор — положительное целое из предыдущего ответа.             |
| `expected_version`  | Целое от 0. Ноль создаёт запись при отсутствии живого ключа, положительное число сверяется с текущей версией. |
| `ttl_seconds`       | Если передан, задаёт время жизни от 1 до 31 536 000 секунд.                                                   |
| `value`             | Поле обязательно для `PUT /storage`. Передайте значение в формате JSON.                                       |

{% hint style="warning" %}
Для секретов провайдера используйте отдельное хранилище секретов. Не переносите значения из `POST /secrets/read` в KV, ответы плагина или журналы.
{% endhint %}

## События и исходящие запросы <a href="#sobytiya-i-iskhodyashie-zaprosy" id="sobytiya-i-iskhodyashie-zaprosy"></a>

| Метод и путь         | Вход                                                                                                                 | Право и ответ                                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `POST /events`       | JSON с `event_name` и `payload`; необязательные `api_version`, `aggregate_type`, `aggregate_id`, `deduplication_key` | `events:publish` на имя события. HTTP 202 возвращает `data.event_uuid` и `data.accepted_at`.                              |
| `POST /http/request` | JSON с `method`, `url` и необязательными `headers`, `body`                                                           | `http:egress` на разрешённый HTTPS-адрес. Возвращает `data.status`, `data.headers` и `data.body` ответа внешнего сервиса. |

По умолчанию имя события начинается с `plugins.<namespace>.<name>.`, где `namespace` и `name` взяты из установленного пакета. Например, пакет `demo/notifier` может опубликовать `plugins.demo.notifier.delivered`. Если оператор изменил префикс `plugins`, используйте значение своей установки. Передайте непустой `payload` максимум с 500 элементами верхнего уровня. При повторной отправке одного логического события используйте тот же `deduplication_key`. HTTP 202 означает, что событие принято к обработке. [События и расписания](../interface/automation-and-data.md)

Для HTTP-запросов брокер разрешает `GET`, `POST`, `PUT`, `PATCH` и `DELETE`. Адрес должен быть HTTPS и входить в одобренную область `http:egress`. Максимальная длина `url` — 2000 символов. В `headers` можно передать до 30 строковых значений длиной до 4000 символов. Например, для отдельной интеграции с правом `http:egress` запрос состояния разрешённого провайдера может выглядеть так.

{% code title="Тело запроса POST /http/request" %}
```json
{
  "method": "GET",
  "url": "https://status.example.com/health",
  "headers": { "Accept": "application/json" }
}
```
{% endcode %}

Настройте собственный разрешённый адрес вместо `status.example.com`. Следующий пример показывает ответ брокера, когда провайдер вернул HTTP 503. Сверяйте `data.status` отдельно от HTTP-статуса запроса к Runtime API.

{% code title="Ответ брокера на HTTP 503 от провайдера" %}
```json
{
  "data": {
    "status": 503,
    "headers": { "content-type": "application/json" },
    "body": { "status": "temporarily_unavailable" }
  }
}
```
{% endcode %}

## Ресурсы обменника <a href="#resursy-obmennika" id="resursy-obmennika"></a>

| Метод и путь                     | Условия и данные                                                                                                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /core/currencies`           | `currencies:read`. Элементы `data` включают `id`, `payment`, `code`, `designation`, `network`, `network_out` и `decimal`.                                                         |
| `GET /core/orders/{order}`       | `orders:read` и привязка токена к запрашиваемой заявке. В `data` приходят её идентификаторы, состояние, суммы, ссылки и платёжные данные. `data.amounts` передаёт суммы строками. |
| `GET /core/resources/{resource}` | Имя ресурса и параметры определяет модуль, который его зарегистрировал. У `currencies` нет параметров, у `orders` обязателен параметр запроса `order_id`.                         |

Для данных клиента в заявке нужны `customers:pii.read` в токене и действующее разрешение в области этой заявки. У провайдера уведомлений `GET /core/resources/notifications.connection?connection_id=…` возвращает `data.connection_id`, `data.driver`, `data.channel` и общую `data.config`. Право `notifications:send` и контекст токена должны относиться к указанному подключению. Ресурс `notifications.connection_secret` дополнительно принимает `key` и возвращает одно значение через `data.value`. Для него нужно также `secrets:read` на нужный ключ. [Каналы уведомлений](../integrations/notification-providers.md)

## Как обработать отказ <a href="#kak-obrabotat-otkaz" id="kak-obrabotat-otkaz"></a>

* **401**. При коде `plugin_token_invalid` проверьте URL и действительность токена текущего вызова.
* **403**. Проверьте выданное право и его область. Если операция связана с заявкой или подключением, проверьте привязку в контексте.
* **408**. Код `runtime_deadline_exceeded` означает, что исчерпано время исходящего вызова через HTTP-брокер.
* **429**. Для `plugin_rate_limit` учитывайте `Retry-After` и оставшееся время вызова. Для действий с побочными эффектами сначала проверьте исход операции. Новый вызов плагина получит новый токен.

{% content-ref url="runtime.md" %}
[Среды выполнения и права](runtime.md)
{% endcontent-ref %}

***

## Проверьте первое обращение на стенде <a href="#proverte-pervoe-obrashenie-na-stende" id="proverte-pervoe-obrashenie-na-stende"></a>

{% stepper %}
{% step %}
### Начните с `GET /me` <a href="#nachnite-s-get-me" id="nachnite-s-get-me"></a>

Запустите действие плагина на стенде и сверьте `data.capability` с ожидаемым экземпляром. Проверьте, что `data.abilities` содержит право для следующего запроса.
{% endstep %}

{% step %}
### Выполните запрос в одобренной области <a href="#vypolnite-zapros-v-odobrennoi-oblasti" id="vypolnite-zapros-v-odobrennoi-oblasti"></a>

Используйте синтетический тестовый ресурс. Например, для `storage:read` прочитайте отсутствующий тестовый ключ через `POST /storage/get`. При действующем праве и области ожидайте HTTP 200 и `data.value: null`.
{% endstep %}

{% step %}
### Проверьте ожидаемый отказ <a href="#proverte-ozhidaemyi-otkaz" id="proverte-ozhidaemyi-otkaz"></a>

На стенде прочитайте тестовый ключ за пределами одобренной области. Ожидайте HTTP 403. Сохраните код результата и `correlation_id`. Если доступ к Runtime API есть только у администратора стенда, передайте ему оба сценария и ожидаемые ответы.
{% endstep %}
{% endstepper %}

{% prompt description="Проверить обращения плагина к Runtime API" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Проверь, как мой обработчик использует Runtime API iEXExchanger по https://docs.iexexchanger.com/developers/razrabotka-plaginov/obzor/runtime-api. Входные данные: [операция], [манифест], [синтетические данные и доступный стенд]. Для каждого запроса укажи точный метод, путь, форму JSON, ability и одобренную область доступа. Проверь, что токен передаётся только доверенному Backend и только в рамках исходного вызова.

На заглушке API проверь успешный ответ, истёкший токен, отказ по правам и квоту. Если обработчик делает исходящие запросы, проверь отдельно HTTP-ответ брокера и data.status провайдера. Используй синтетические данные. Сформируй безопасные журналы без токенов, значений секретов и клиентских данных.
```
{% endprompt %}
