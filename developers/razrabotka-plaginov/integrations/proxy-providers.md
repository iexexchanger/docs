---
description: >-
  Соберите прокси-провайдер для тестового запроса курсов и проверьте выбор
  маршрута на подконтрольной инфраструктуре.
---

# Прокси-провайдеры

Плагин `network.proxy` возвращает временный адрес прокси для одного исходящего запроса. Сам запрос выполняет iEXExchanger. Администратор явно назначает провайдера для определённого процесса, например для чтения курсов. Без назначения установка пакета не меняет маршруты.

## Учебный пакет для курсов <a href="#uchebnyi-paket-dlya-kursov" id="uchebnyi-paket-dlya-kursov"></a>

В примере используется уже работающий HTTP-прокси под вашим управлением. Он должен быть доступен с Backend тестового обменника по публичному IP. Подготовьте источник с тестовой котировкой и заранее согласуйте, кому можно пользоваться адресом прокси и к какому источнику он имеет доступ. Автор пакета собирает ZIP, администратор тестовой установки назначает его курсам. [Скачать шаблон плагина](../../../.gitbook/assets/rates-proxy-demo.zip)

{% hint style="warning" %}
Архив поставляется с пустым `HOST`. Пока оператор не заполнит его своим адресом, обработчик отклоняет запросы и не выдаёт сетевой маршрут.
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

Сохраните как `src/Plugin.php`. Впишите собственный согласованный IP в `HOST` и порт в `PORT`. В архиве нет готовых адресов сторонних узлов. Оставьте ограничение на `rates`, чтобы пример не обслуживал приём платежей и выплаты.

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

Соберите архив из каталога с манифестом.

{% code title="rates-proxy-demo.zip" %}
```bash
zip -X rates-proxy-demo.zip iex-plugin.json src/Plugin.php
```
{% endcode %}
{% endstep %}
{% endstepper %}

## Контракт запроса и результата <a href="#kontrakt-zaprosa-i-rezultata" id="kontrakt-zaprosa-i-rezultata"></a>

Хост вызывает `proxy.resolve` и передаёт в `payload.context.purpose` вид исходящего запроса. Для чтения курсов это `rates`. Платёжные назначения обозначаются `merchant` и `payout`. Пример возвращает адрес только для `rates`.

```json
{
  "context": { "purpose": "rates" }
}
```

Это полный `payload` обычного запроса на чтение котировки в данном сценарии. В результате хост читает:

| Поле `data`                        | Формат и правила                                                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `host`                             | Публичный IPv4 или IPv6 в виде IP-адреса. Не указывайте схему URL, домен или путь.                                                                |
| `port`                             | Целый порт от 1 до 65535. Допустима каноническая строка с целым числом.                                                                           |
| `type`                             | `http`, `https`, `socks4` или `socks5`. Если поле пропущено, используется `http`. Учебный пакет всегда возвращает `http`.                         |
| `username` или `login`, `password` | Необязательные строки для прокси с авторизацией. Если нужны учётные данные, получайте их из утверждённого хранилища. В код примера они не входят. |

Например, после настройки PHP может вернуть следующий набор полей. Замените `<ВАШ-ПУБЛИЧНЫЙ-IP>` своим значением. Используйте пример как шаблон результата.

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

При отказе верните `successful: false` и код ошибки. Например, `demo_endpoint_not_configured` обозначает незаполненный или недопустимый адрес в учебном пакете. При отказе явно назначенного провайдера хост считает маршрут недоступным.

## Назначьте пакет тестовым курсам <a href="#naznachte-paket-testovym-kursam" id="naznachte-paket-testovym-kursam"></a>

{% stepper %}
{% step %}
#### Проверьте и включите плагин <a href="#proverte-i-vklyuchite-plagin" id="proverte-i-vklyuchite-plagin"></a>

На тестовом обменнике [проверьте ZIP в панели и установите пакет](../release/lifecycle.md). Включите capability и выполните **Проверить работу**. Успешный результат означает, что обработчик принял свои параметры. Фактический маршрут проверяется отдельным запросом котировки.
{% endstep %}

{% step %}
#### Назначьте провайдера в конфигурации <a href="#naznachte-provaidera-v-konfiguracii" id="naznachte-provaidera-v-konfiguracii"></a>

Попросите администратора Backend добавить в существующий массив `plugin_providers` файла `config/proxy.php` запись для `rates`. Массив ниже — пример значения. Оставьте прочие записи конфигурации без изменений. Если приложение использует кэш конфигурации, администратор применяет изменение штатным способом для стенда.

```php
'plugin_providers' => [
    'rates' => 'example-rates-proxy',
],
```
{% endstep %}

{% step %}
#### Выберите тестовый источник <a href="#vyberite-testovyi-istochnik" id="vyberite-testovyi-istochnik"></a>

Выберите тестовый источник курсов, который использует штатный транспорт и для которого в панели не назначен отдельный прокси или пул. Явно назначенные штатные маршруты имеют приоритет. [Прокси-менеджер](https://docs.iexexchanger.com/guide/utility/proksi-menedzher)
{% endstep %}

{% step %}
#### Проверьте маршрут по журналу <a href="#proverte-marshrut-po-zhurnalu" id="proverte-marshrut-po-zhurnalu"></a>

Обновите одну тестовую котировку. Ожидайте запись запроса именно к тестовому источнику в журнале вашего прокси и ответ с котировкой на стороне обменника. Учётные данные исключите из диагностики.
{% endstep %}

{% step %}
#### Верните прежнюю конфигурацию <a href="#vernite-prezhnyuyu-konfiguraciyu" id="vernite-prezhnyuyu-konfiguraciyu"></a>

По завершении верните прежнее значение конфигурации. При выключенном провайдере или отказе обработчика явно назначенный маршрут блокируется и запрос завершается ошибкой. Для проверки возврата маршрута выполните тот же запрос после восстановления назначения. Временный адрес не создаёт запись прокси в панели.
{% endstep %}
{% endstepper %}

{% prompt description="Проверить прокси-провайдер для тестовых курсов" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Собери учебный плагин network.proxy для чтения котировки через прокси,
которым я управляю. Используй только назначение rates. Сверь manifest,
действия, формат IP и порта. Покажи как проверить ZIP в панели, какой
параметр должен настроить оператор, как сверить один тестовый запрос
и как восстановить предыдущее назначение. Не используй адреса сторонних узлов.
```
{% endprompt %}
