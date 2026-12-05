---
description: >-
  Соберите прокси-провайдер для тестового запроса курсов и проверьте выбор
  маршрута на подконтрольной инфраструктуре.
tags:
  - tag: tutorial
    primary: true
---

# Прокси-провайдеры

Через `network.proxy` можно выбрать адрес прокси для исходящего запроса обменника. Обработчик возвращает временный endpoint; котировку запрашивает сам обменник. Администратор назначает alias провайдера для нужного процесса. До назначения маршруты продолжают работать по действующим настройкам.

## Учебный пакет для курсов <a href="#uchebnyi-paket-dlya-kursov" id="uchebnyi-paket-dlya-kursov"></a>

Пример настраивает маршрут только для чтения курсов. Подготовьте:

* отдельную тестовую установку и источник с одной известной котировкой;
* уже работающий HTTP-прокси под вашим управлением, у которого есть публичный IP и доступ с Backend стенда;
* доступ к проверке, установке и включению плагинов. Для назначения нужен администратор с доступом к конфигурации Backend, для подтверждения маршрута — журнал вашего прокси.

[Скачать шаблон плагина](../../../.gitbook/assets/rates-proxy-demo.zip)

{% hint style="warning" %}
В шаблоне `HOST` пуст. Согласуйте адрес с оператором вашего стенда и заполните его перед назначением. Если назначить пакет с пустым адресом, чтение котировок через этот маршрут завершится ошибкой.
{% endhint %}

{% stepper %}
{% step %}
### Манифест <a href="#manifest" id="manifest"></a>

Сохраните как `iex-plugin.json`.

{% code title="iex-plugin.json" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "example",
    "name": "rates-proxy-demo",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Тестовый прокси курсов",
    "description": "Возвращает согласованный оператором адрес только для чтения курсов."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Example\\RatesProxyDemo\\Plugin",
      "actions": {
        "health.check": { "abilities": [] },
        "proxy.resolve": { "abilities": ["proxy:resolve"] }
      }
    }
  },
  "capabilities": [
    {
      "key": "network.proxy",
      "api_version": "v1",
      "instance_key": "rates",
      "permissions": ["proxy:resolve"],
      "config": {
        "alias": "example-rates-proxy"
      }
    }
  ]
}
```
{% endcode %}

| Поле                                                         | Что указать                                                                                                                                                             |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schema`                                                     | Поддерживаемый формат манифеста `iex.plugin.v2`.                                                                                                                        |
| `package.namespace`, `package.name`, `package.version`       | Пространство имён, имя и номер релиза названного пакета. Если вы уже установили шаблон, обновляйте пакет под теми же первыми двумя значениями и увеличьте номер релиза. |
| `metadata.title`, `metadata.description`                     | Имя пакета и пояснение, которое увидит оператор в предпросмотре и в списке плагинов.                                                                                    |
| `runtime.kind`, `runtime.entrypoint`, `runtime.config.class` | Способ исполнения `native_php`, файл относительно корня ZIP и полное имя класса в этом файле.                                                                           |
| `runtime.config.actions`                                     | В примере `health.check` проверяет конфигурацию, а `proxy.resolve` выдаёт адрес маршрута. `abilities` закрепляет право `proxy:resolve` за второй операцией.             |
| `capabilities[].key`, `api_version`, `instance_key`          | Ключ `network.proxy`, версия интерфейса `v1` и стабильный идентификатор экземпляра.                                                                                     |
| `permissions`                                                | Для выдачи адреса нужен `proxy:resolve`. В примере нет запросов к стороннему API, доступа к хранилищу и секретам.                                                       |
| `config.alias`                                               | Ключ, который администратор указывает при назначении. В этом руководстве — `example-rates-proxy`.                                                                       |
{% endstep %}

{% step %}
### Обработчик <a href="#obrabotchik" id="obrabotchik"></a>

Сохраните класс как `src/Plugin.php`. Укажите публичный IP своего прокси в `HOST`, согласованный порт — в `PORT`. Ветка `health.check` проверяет формат адреса и порта без сетевого запроса. Ветка `proxy.resolve` возвращает их для `rates`. Другие действия и назначения получают `unsupported_proxy_request`.

{% code title="src/Plugin.php" %}
```php
<?php

declare(strict_types=1);

namespace Example\RatesProxyDemo;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Возвращает согласованный HTTP-прокси только для тестового чтения курсов. */
final class Plugin implements NativePluginCapabilityInterface
{
    private const string HOST = '';

    private const int PORT = 3128;

    /**
     * Проверяет конфигурацию перед выдачей адреса прокси.
     *
     * @param  PluginInvocation  $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        $context = $invocation->payload['context'] ?? null;
        $isRatesRequest = $invocation->action === 'proxy.resolve'
            && is_array($context)
            && ($context['purpose'] ?? null) === 'rates';

        if ($invocation->action !== 'health.check' && ! $isRatesRequest) {
            return new PluginInvocationResult(false, errorCode: 'unsupported_proxy_request');
        }

        if (filter_var(self::HOST, FILTER_VALIDATE_IP, FILTER_FLAG_GLOBAL_RANGE) === false
            || self::PORT < 1 || self::PORT > 65535) {
            return new PluginInvocationResult(false, errorCode: 'demo_endpoint_not_configured');
        }

        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        return new PluginInvocationResult(true, [
            'host' => self::HOST,
            'port' => self::PORT,
            'type' => 'http',
        ]);
    }
}
```
{% endcode %}
{% endstep %}

{% step %}
### Соберите ZIP <a href="#soberite-zip" id="soberite-zip"></a>

{% tabs %}
{% tab title="Файловый менеджер" %}
Выберите `iex-plugin.json` и папку `src`, затем создайте `rates-proxy-demo.zip`. В корне архива должны лежать манифест и папка `src`.
{% endtab %}

{% tab title="Терминал" %}
Выполните команды из каталога с манифестом. Сверьте две записи в выводе `unzip`.

{% code title="Сборка и проверка rates-proxy-demo.zip" %}
```bash
zip -X rates-proxy-demo.zip iex-plugin.json src/Plugin.php
unzip -l rates-proxy-demo.zip
```
{% endcode %}
{% endtab %}
{% endtabs %}
{% endstep %}
{% endstepper %}

## Контракт запроса и результата <a href="#kontrakt-zaprosa-i-rezultata" id="kontrakt-zaprosa-i-rezultata"></a>

Для обычного запроса курсов хост вызывает `proxy.resolve` с таким `payload`. Имя назначения читается из `payload.context.purpose`. Для других поддерживаемых процессов используются `merchant` и `payout`. Учебный ZIP реализует только `rates`.

{% code title="Вход proxy.resolve для чтения курсов" %}
```json
{
  "context": { "purpose": "rates" }
}
```
{% endcode %}

Для работающего провайдера верните успешный результат со следующими полями.

| Поле `data`                        | Формат и правила                                                                                                                                                                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `host`                             | Публичный IPv4 или IPv6 в виде IP-адреса. Не указывайте схему URL, домен или путь.                                                                                                                                             |
| `port`                             | Целый порт от 1 до 65535. Допустима каноническая строка с целым числом.                                                                                                                                                        |
| `type`                             | `http`, `https`, `socks4` или `socks5`. Если ключ отсутствует, используется `http`. Значение `null` недопустимо. Учебный пакет возвращает `http`.                                                                              |
| `username` или `login`, `password` | Необязательные строки для авторизации. Если переданы `username` и `login`, используется `username`. Пароль участвует в авторизации при непустом имени. Передавайте значения из хранилища, URL-кодирование выполняет платформа. |

В следующем шаблоне подставьте публичный IP своего прокси. В нативном обработчике ему соответствует массив `data` объекта `PluginInvocationResult`.

{% code title="Шаблон результата proxy.resolve" %}
```json
{
  "successful": true,
  "data": {
    "host": "<ВАШ-ПУБЛИЧНЫЙ-IP>",
    "port": 3128,
    "type": "http"
  }
}
```
{% endcode %}

При отказе верните `successful: false` и код ошибки. В учебном пакете `demo_endpoint_not_configured` означает пустой или недопустимый адрес либо порт. Адрес выдаётся на текущую операцию. Новый запрос может вызвать провайдер снова, а сам выданный endpoint не создаёт запись в прокси-менеджере.

***

## Назначьте пакет тестовым курсам <a href="#naznachte-paket-testovym-kursam" id="naznachte-paket-testovym-kursam"></a>

{% stepper %}
{% step %}
#### Проверьте и включите плагин <a href="#proverte-i-vklyuchite-plagin" id="proverte-i-vklyuchite-plagin"></a>

На тестовом обменнике [проверьте ZIP в панели и установите пакет](../release/lifecycle.md). В предпросмотре должны быть `network.proxy` и `proxy:resolve`. Включите пакет и нажмите **«Проверить работу»**. Успешный `health.check` подтверждает формат `HOST` и `PORT`; доступность маршрута проверяется реальной тестовой котировкой.
{% endstep %}

{% step %}
#### Назначьте провайдера в конфигурации <a href="#naznachte-provaidera-v-konfiguracii" id="naznachte-provaidera-v-konfiguracii"></a>

Попросите администратора сохранить текущую конфигурацию. В `config/proxy.php` он добавляет или меняет один ключ `rates` в существующем массиве `plugin_providers`. Значение — `config.alias` из манифеста. Другие записи массива сохраняются. Если на стенде включён кэш конфигурации, администратор применяет обновление его штатным способом.

{% code title="Назначение в config/proxy.php" %}
```php
'plugin_providers' => [
    'rates' => 'example-rates-proxy',
],
```
{% endcode %}

Назначение действует для штатного серверного транспорта курсов на этой установке. Если доступна только панель, передайте администратору строку с alias и попросите подтвердить назначение до проверки.
{% endstep %}

{% step %}
#### Выберите тестовый источник <a href="#vyberite-testovyi-istochnik" id="vyberite-testovyi-istochnik"></a>

Выберите источник тестовой котировки со штатным транспортом. Если источнику уже назначен отдельный прокси или пул, штатный маршрут выбирается раньше провайдера плагина. Возьмите другой тестовый источник или попросите администратора согласовать отдельную проверку маршрута. [Прокси-менеджер](https://docs.iexexchanger.com/guide/utility/proksi-menedzher)
{% endstep %}

{% step %}
#### Проверьте маршрут по журналу <a href="#proverte-marshrut-po-zhurnalu" id="proverte-marshrut-po-zhurnalu"></a>

Обновите одну тестовую котировку и запишите время. В журнале собственного прокси найдите запрос к этому источнику, на стороне обменника сверьте ожидаемую цену. Для общего диагностического отчёта достаточно времени, имени источника и кода ошибки. Учётные данные остаются вне журнала.
{% endstep %}

{% step %}
#### Верните прежнюю конфигурацию <a href="#vernite-prezhnyuyu-konfiguraciyu" id="vernite-prezhnyuyu-konfiguraciyu"></a>

Попросите администратора восстановить прежнее значение `rates` и применить конфигурацию. Затем отключите учебный пакет и повторите запрос к той же котировке. У запроса должен быть прежний результат, в журнале тестового прокси не должно появиться новой записи от этого плагина.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
Пока назначен alias, отказ провайдера завершает запрос ошибкой. Перед выключением или удалением плагина восстановите прежний маршрут в конфигурации.
{% endhint %}

<details>

<summary>Что проверить, если котировка не обновилась</summary>

* **`demo_endpoint_not_configured` при проверке пакета.** `HOST` заполнен публичным IP вашего прокси, `PORT` — целый номер от 1 до 65535. ZIP содержит отредактированный файл.
* **Проверка пакета успешна, котировка не получена.** Сверьте активность capability, значение `proxy.plugin_providers.rates` после применения конфигурации и доступность вашего прокси с Backend.
* **Котировка получена, записи в прокси нет.** Проверьте источник, время запроса и приоритет назначенного источнику штатного прокси или пула.
* **Ошибка о некорректном endpoint.** Проверьте поля `host`, `port`, `type` и строковые значения авторизации в ответе обработчика.

</details>

{% prompt description="Проверить прокси-провайдер для тестовых курсов" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Собери учебный плагин network.proxy по https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/proxy-providers.
Стенд и прокси принадлежат мне. Назначение — rates, источник — [тестовый источник].
Дай манифест, обработчик, способ ввести наш публичный IP без учётных данных
в ZIP и две проверки — конфигурации и одной котировки. Укажи, какие действия
выполняет оператор Backend и как восстановить предыдущее назначение.
```
{% endprompt %}
