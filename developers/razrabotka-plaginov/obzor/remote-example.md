---
description: >-
  Разверните HTTPS-обработчик на Node.js, соберите ZIP с манифестом и проверьте
  health.check из панели iEXExchanger.
---

# Внешний HTTPS-обработчик

Соберите демонстрационный плагин `Remote Health`. После установки кнопка **Проверить работу** отправит `health.check` на ваш HTTPS-сервис. Он проверит токен через Runtime API тестового обменника и вернёт `successful: true`.

## Подготовьте стенд и файлы <a href="#podgotovte-stend-i-faily" id="podgotovte-stend-i-faily"></a>

Понадобятся тестовый iEXExchanger с разрешённым `remote_http`, право установки и включения плагинов, отдельный сервис на Node.js со встроенным `fetch` и `AbortSignal.timeout()` и публичный HTTPS-адрес на порту 443. Backend обменника должен достигать обработчика, а обработчик — Runtime API Backend. На примере ниже HTTPS принимает Nginx на той же машине, где работает Node.js. Для архива используйте `zip` или архиватор, который сохраняет файл в корне ZIP.

{% file src="../../../.gitbook/assets/remote-health-example.zip" %}
Исходники Remote Health. Распакуйте ZIP, чтобы получить `iex-plugin.json`, `handler.mjs`, `nginx.conf.example` и `README.md`.
{% endfile %}

Для загрузки в панель соберите отдельный ZIP с настроенным манифестом.

| Что настроить           | Пример и назначение                                                                                      |
| ----------------------- | -------------------------------------------------------------------------------------------------------- |
| `runtime.endpoint_url`  | `https://plugin.example.com/iex/invoke`. Публичный адрес, на который Backend отправляет вызовы.          |
| `IEX_GATEWAY_URL`       | `https://app.test.example.com/api/plugin-platform/v1`. Доверенный URL Runtime API на тестовом обменнике. |
| Локальный адрес Node.js | `127.0.0.1:3000`. Nginx принимает публичный HTTPS и передаёт запрос на этот адрес.                       |

`plugin.example.com` и `app.test.example.com` — демонстрационные домены. Подставьте свои адреса во всех файлах и командах.

```mermaid
sequenceDiagram
    participant B as Backend обменника
    participant H as HTTPS-обработчик
    B->>H: POST /iex/invoke
    H->>B: GET /api/plugin-platform/v1/me
    B-->>H: Данные токена и экземпляра
    H-->>B: Результат health.check
```

{% hint style="warning" %}
Используйте один точный HTTPS-адрес Runtime API в настройке обработчика. Он передаёт Bearer-токен на этот адрес только после сверки заголовка `X-iEX-Gateway-URL`.
{% endhint %}

***

{% stepper %}
{% step %}
### Укажите адрес в манифесте <a href="#id-1.-ukazhite-adres-v-manifeste" id="id-1.-ukazhite-adres-v-manifeste"></a>

В `iex-plugin.json` замените `https://plugin.example.com/iex/invoke` на публичный HTTPS-адрес своего обработчика. Оставьте путь `/iex/invoke`, если используете исходники из примера. URL не должен содержать параметры запроса, фрагмент или учётные данные.

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "example",
    "name": "remote-health",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Remote Health",
    "description": "Проверка HTTPS-обработчика плагина."
  },
  "runtime": {
    "kind": "remote_http",
    "endpoint_url": "https://plugin.example.com/iex/invoke",
    "config": {
      "actions": {
        "health.check": {
          "abilities": []
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "integration.generic",
      "api_version": "v1",
      "instance_key": "remote-health",
      "permissions": ["core:read"],
      "config": {
        "alias": "remote-health"
      }
    }
  ]
}
```
{% endcode %}

`integration.generic` требует `core:read`. У действия `health.check` пустой список дополнительных `abilities`: запрос `GET /me` проверяет собственный токен, поэтому пример не запрашивает права чтения заявок, доступа к секретам или записи данных.
{% endstep %}

{% step %}
### Запустите Node.js-обработчик <a href="#id-2.-zapustite-node.js-obrabotchik" id="id-2.-zapustite-node.js-obrabotchik"></a>

В `handler.mjs` используется `IEX_GATEWAY_URL` с доверенным URL Runtime API. Перед запросом `GET /me` обработчик сверяет этот адрес с `X-iEX-Gateway-URL`, полученным от обменника. Обработчик сравнивает тип capability, версию API и `instance_key` в теле запроса и в ответе шлюза с настройками примера. Этого достаточно для демонстрационного ответа о доступности. Для обработчика, который читает данные или выполняет операции от имени одного пакета, дополнительно сверьте `data.capability.uuid` из `GET /me` с UUID установленного экземпляра из доверенной конфигурации. У разных пакетов могут совпадать тип, версия API и `instance_key`. Администратор может получить UUID в поле `capability_instances[].uuid` данных установленного плагина.

{% code title="handler.mjs" %}
```javascript
import { createServer } from 'node:http'

const gateway = new URL(process.env.IEX_GATEWAY_URL ?? '')
if (gateway.protocol !== 'https:' || gateway.username || gateway.password
    || gateway.search || gateway.hash) {
  throw new Error('IEX_GATEWAY_URL должен быть HTTPS-адресом Runtime API')
}

const gatewayUrl = gateway.href.replace(/\/$/, '')
const expectedCapability = {
  key: 'integration.generic',
  api_version: 'v1',
  instance_key: 'remote-health',
}

function matchesCapability(capability) {
  return Object.entries(expectedCapability).every(
    ([key, value]) => capability?.[key] === value,
  )
}

function sendJson(response, status, body) {
  response.writeHead(status, { 'Content-Type': 'application/json' })
  response.end(JSON.stringify(body))
}

async function handle(request, response) {
  if (request.method !== 'POST' || request.url !== '/iex/invoke') {
    return sendJson(response, 404, { error: 'not_found' })
  }

  const authorization = request.headers.authorization
  if (typeof authorization !== 'string' || !/^Bearer \S+$/i.test(authorization)
      || request.headers['x-iex-gateway-url'] !== gatewayUrl) {
    return sendJson(response, 401, { error: 'unauthorized' })
  }

  const chunks = []
  let size = 0
  for await (const chunk of request.iterator({ destroyOnReturn: false })) {
    size += chunk.length
    if (size > 65536) {
      request.resume()
      return sendJson(response, 413, { error: 'body_too_large' })
    }
    chunks.push(chunk)
  }

  let body
  try {
    body = JSON.parse(Buffer.concat(chunks).toString('utf8'))
  } catch {
    return sendJson(response, 400, { error: 'invalid_json' })
  }

  if (body?.protocol !== 'iex.plugin.invoke.v1'
      || !matchesCapability(body.capability)
      || body.invocation?.action !== 'health.check') {
    return sendJson(response, 400, { error: 'invalid_invocation' })
  }

  const auth = await fetch(`${gatewayUrl}/me`, {
    headers: { Accept: 'application/json', Authorization: authorization },
    redirect: 'error',
    signal: AbortSignal.timeout(3000),
  })
  if (auth.status === 401 || auth.status === 403) {
    return sendJson(response, 401, { error: 'unauthorized' })
  }
  if (!auth.ok) {
    return sendJson(response, 502, { error: 'gateway_unavailable' })
  }

  const { data } = await auth.json()
  if (!matchesCapability(data?.capability)) {
    return sendJson(response, 401, { error: 'unauthorized' })
  }

  return sendJson(response, 200, {
    successful: true,
    data: { status: 'ok' },
    metadata: { status: 'ok' },
  })
}

createServer((request, response) => {
  handle(request, response).catch(() => {
    if (response.headersSent) {
      response.destroy()
      return
    }
    sendJson(response, 502, { error: 'gateway_unavailable' })
  })
}).listen(3000, '127.0.0.1')
```
{% endcode %}

Из каталога с `handler.mjs` выполните команду. Подставьте адрес Runtime API тестового Backend. Сервис слушает порт 3000 на интерфейсе `127.0.0.1`.

```bash
node --check handler.mjs
IEX_GATEWAY_URL=https://app.test.example.com/api/plugin-platform/v1 node handler.mjs
```

Подключите маршрут `/iex/invoke` к Node.js через свой HTTPS-прокси. Если прокси уже настроен на нужном домене, перенесите в его конфигурацию только блок `location`. Если для обработчика выделен отдельный домен, начните с `nginx.conf.example`. Укажите свой домен и фактические пути к выданному для него TLS-сертификату и ключу. Проверьте конфигурацию, например командой `nginx -t`, затем примените её на стенде.

{% code title="nginx.conf.example" %}
```nginx
server {
    listen 443 ssl;
    server_name plugin.example.com;

    ssl_certificate /path/to/fullchain.pem;
    ssl_certificate_key /path/to/privkey.pem;

    location = /iex/invoke {
        gzip off;
        client_max_body_size 64k;
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Authorization $http_authorization;
        proxy_set_header X-iEX-Gateway-URL $http_x_iex_gateway_url;
    }
}
```
{% endcode %}

Проверьте маршрут до установки с машины, которая видит публичный домен. HTTP 401 здесь ожидаем: запрос дошёл до обработчика без действующего токена.

```bash
curl -i -X POST https://plugin.example.com/iex/invoke
```

Проверьте, что публичный адрес отвечает по HTTPS без перенаправлений. Прокси должен передать тело и оба заголовка и сохранить ответ без сжатия. Исключите токены и полные тела запросов из журналов прокси и сервиса.
{% endstep %}

{% step %}
### Соберите ZIP и проверьте его в панели <a href="#id-3.-soberite-zip-i-proverte-ego-v-paneli" id="id-3.-soberite-zip-i-proverte-ego-v-paneli"></a>

1. Из каталога с манифестом выполните `zip -j remote-health-1.0.0.zip iex-plugin.json`. Команда `unzip -Z1 remote-health-1.0.0.zip` должна показать только `iex-plugin.json` в корне. Код обработчика остаётся на отдельном сервисе.
2. Откройте **«Плагины» — «Установленные плагины»**, выберите ZIP и нажмите **Проверить пакет**. В предпросмотре проверьте имя `Remote Health`, runtime `remote_http`, capability `integration.generic` и право `core:read`.
3. Подтвердите установку и включите плагин. Если работаете без доступа к панели, передайте подготовленный ZIP и список ожидаемых значений администратору тестового обменника.
4. Нажмите **Проверить работу**. Успешная проверка подтверждает, что Backend вызвал ваш обработчик, тот проверил токен и вернул ответ. Предпросмотр ZIP проверяет пакет отдельно от запуска.
{% endstep %}
{% endstepper %}

***

## Как выглядит вызов и ответ <a href="#kak-vyglyadit-vyzov-i-otvet" id="kak-vyglyadit-vyzov-i-otvet"></a>

Обменник отправляет `POST /iex/invoke` с заголовками `Authorization: Bearer <токен вызова>` и `X-iEX-Gateway-URL`. Идентификаторы в JSON ниже приведены для примера.

{% code title="POST /iex/invoke" %}
```json
{
  "protocol": "iex.plugin.invoke.v1",
  "capability": {
    "key": "integration.generic",
    "api_version": "v1",
    "instance_key": "remote-health"
  },
  "invocation": {
    "action": "health.check",
    "payload": [],
    "context": [],
    "idempotency_key": "demo-invocation",
    "correlation_id": "eb9cd6a8-ed40-4a52-9302-389b3f64350c"
  }
}
```
{% endcode %}

При действительном токене обработчик отвечает HTTP 200 и таким JSON.

{% code title="Успешный ответ обработчика" %}
```json
{
  "successful": true,
  "data": { "status": "ok" },
  "metadata": { "status": "ok" }
}
```
{% endcode %}

Токен передаётся только доверенному Runtime API и используется в пределах текущего вызова. В диагностике сопоставляйте операции по `correlation_id`. Разрешения и остальные операции разобраны в [справочнике Runtime API](runtime-api.md).

***

## Что проверить при отказе <a href="#chto-proverit-pri-otkaze" id="chto-proverit-pri-otkaze"></a>

| Наблюдение                                                      | Действие                                                                                                                                                                                            |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Публичный POST возвращает HTTP 404 или 405                      | Сверьте URL в манифесте с `location = /iex/invoke` и проверьте, что запрос использует метод POST.                                                                                                   |
| HTTP 401 от обработчика                                         | Для пробного POST без токена это ожидаемо. При вызове из панели проверьте срок действия токена, заголовки прокси, точное значение `IEX_GATEWAY_URL` и соответствие `capability` в ответе `GET /me`. |
| HTTP 502 от обработчика                                         | С машины с Node.js проверьте подключение к доверенному Runtime API и действительность его TLS-сертификата. Сопоставьте журналы двух сервисов по идентификатору вызова.                              |
| Пакет не проходит предпросмотр                                  | Проверьте расположение манифеста в корне ZIP, публичный HTTPS-адрес и доступность режима `remote_http` на стенде.                                                                                   |
| Ошибка формата ответа в панели                                  | Проверьте JSON-ответ обработчика. Прокси должен возвращать его без сжатия и перенаправления.                                                                                                        |
| Предпросмотр ZIP прошёл, но проверка работы завершилась ошибкой | Убедитесь, что пакет включён и Backend может обратиться по адресу `runtime.endpoint_url` по HTTPS на порту 443.                                                                                     |

<details>

<summary>Проверка маршрута Node.js до настройки Nginx</summary>

После запуска `handler.mjs` откройте второй терминал на той же машине и выполните команду.

```bash
curl -i -X POST http://127.0.0.1:3000/iex/invoke
```

Ожидайте HTTP 401. Так можно проверить, что процесс работает и точный путь принимает POST. Успешный вызов с токеном проверяйте после установки через кнопку **Проверить работу**.

</details>

{% prompt description="Подготовить и проверить удалённый HTTPS-плагин" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь демонстрационный remote_http-плагин для тестовой установки iEXExchanger по https://docs.iexexchanger.com/developers/razrabotka-plaginov/obzor/remote-example. Входные данные: [каталог исходников], [публичный HTTPS-адрес обработчика], [доверенный Runtime API тестовой установки], [доступ к панели].

Проверь iex-plugin.json, handler.mjs и настройку HTTPS. Сам обработчик должен выполнять только health.check для integration.generic v1 и проверять Bearer через GET /me на доверенном Gateway из конфигурации. Подготовь ZIP для панели с одним манифестом в корне.

Проверь синтаксис, успешный ответ с заглушкой Gateway и отказ при недействительном токене. Если доступна панель стенда, проведи предпросмотр и «Проверить работу» после включения. Если доступа нет, передай администратору ZIP и ожидаемые результаты. Используй синтетические данные и укажи, какие проверки прошли.
```
{% endprompt %}
