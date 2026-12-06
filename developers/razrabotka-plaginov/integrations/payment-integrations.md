---
description: >-
  Соберите мерчант и шлюз выплат с нуля. Готовый учебный ZIP выдаёт реквизиты,
  проверяет статус платежа и моделирует отложенную выплату.
---

# Мерчанты и выплаты

Установите **Demo Pay** и подключите его к тестовым направлениям. Мерчант покажет учебные реквизиты и оставит счёт в ожидании. Для выплаты отдельный аккаунт вернёт `accepted`, а фоновая сверка прочитает `pending` у той же операции.

## Перед началом <a href="#pered-nachalom" id="pered-nachalom"></a>

{% include "../../../.gitbook/includes/provider-test-boundary.md" %}

* Подготовьте тестовый обменник с работающей очередью и планировщиком. Планировщик каждую минуту запускает сверку ожидающих выплат. Попросите администратора подтвердить, что приложение использует окружение `local` или `testing`. Учебные классы запросов допускают только эти два окружения.
* Получите доступ к установке плагина, настройке мерчантов, автовыплат и тестовых валют. Для выплаты нужна тестовая заявка, по которой вашему аккаунту доступно это действие.
* Подготовьте входящую заявку в RUB на `100.25` и отдельную заявку с тестовой выплатой в RUB.

{% hint style="danger" %}
Проверяйте Demo Pay на стенде с отдельными платёжными аккаунтами. Учебный реквизит `DEMO-NO-TRANSFER` предназначен только для просмотра. Внешние запросы, платёжные ключи и денежные переводы этому примеру не нужны.
{% endhint %}

***

## Как устроен пакет <a href="#kak-ustroen-paket" id="kak-ustroen-paket"></a>

| Шаг             | Входные данные запроса                          | Что возвращает Demo Pay                                                                                                          |
| --------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `purchase`      | `transactionId`, `currency`, `amount`           | `PurchaseResponse` с реквизитом, суммой и `demo-in-<ID заявки>`. Интерфейс `PollingResponseInterface` передаёт хосту ключ опроса |
| `fetch_payment` | `transactionId` и `externalId` созданного счёта | `FetchPaymentResponseInterface` сообщает, что найденный счёт ещё ждёт оплаты. ID от другой заявки отклоняется                    |
| `payout`        | `transactionId`, `currency`, `amount`           | `PayoutTrackingResponseInterface` сообщает, что выплата `demo-out-<ID заявки>` принята, а её успех отложен до сверки             |
| `fetch_payout`  | `externalId` принятой выплаты                   | Отдельное чтение возвращает `pending` с тем же ID                                                                                |

Обе стороны используют один alias `docs_demo_pay` и разные платёжные аккаунты. В манифесте у приёма свои разрешения `payments:initiate` и `payments:read`, у выплат свои `payouts:initiate` и `payouts:read`. Хост определяет аккаунт по назначению операции. Для рабочего шлюза поля подключения размещайте в `inputs.merchant.fields` и `inputs.pay.fields`, параметры поведения — в соответствующих `options_fields`. [Манифест и разрешения](../obzor/manifest.md)

***

## Соберите ZIP <a href="#soberite-zip" id="soberite-zip"></a>

{% file src="../../../.gitbook/assets/demo-pay-1.0.0.zip" %}
Demo Pay с полными исходниками
{% endfile %}

Чтобы собрать пакет самостоятельно, создайте каталог `demo-pay` и скопируйте файлы из следующего раздела. Класс `Gateway` получает конфигурацию из соседнего `config.php`. Конфигурация сопоставляет операции с классами запросов и ответов. PSR-4 связывает пространство имён `DocsExample\DemoPay\` с `src/`.

В корне архива должны находиться `iex-plugin.json` и `src/`. Выберите удобный способ сборки.

{% tabs %}
{% tab title="Файловый менеджер" %}
Откройте каталог `demo-pay`, выделите `iex-plugin.json` и папку `src`. Добавьте выделенные объекты в ZIP. Откройте готовый архив и проверьте расположение файлов.
{% endtab %}

{% tab title="Терминал" %}
Выполните команды из каталога `demo-pay`.

{% code title="Сборка и проверка структуры ZIP" %}
```bash
zip -r ../demo-pay-1.0.0.zip iex-plugin.json src
unzip -Z1 ../demo-pay-1.0.0.zip
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Полные исходники <a href="#polnye-iskhodniki" id="polnye-iskhodniki"></a>

Сохраните имена файлов из заголовков блоков. Для первого запуска подойдёт исходный комплект. Чтобы собрать только мерчант, оставьте `payments.merchant` в `capabilities`, установите `outgoing: false` в `src/config.php`, удалите из него `payout`, `fetch_payout`, группу `pay` и импорты классов выплат. Пакет мерчанта использует общий `DemoRequest` и `PaymentResponse`.

<details>

<summary>Манифест, Gateway и конфигурация</summary>

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "docs-example",
    "name": "demo-pay",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Demo Pay",
    "description": "Учебный мерчант и учебные выплаты без подключения к платёжной сети."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Gateway.php",
    "config": {
      "payment_gateway": {
        "class": "DocsExample\\DemoPay\\Gateway",
        "autoload": {
          "DocsExample\\DemoPay\\": "src"
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "payments.merchant",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": ["payments:initiate", "payments:read"],
      "config": { "alias": "docs_demo_pay" }
    },
    {
      "key": "payments.payout",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": ["payouts:initiate", "payouts:read"],
      "config": { "alias": "docs_demo_pay" }
    }
  ]
}
```
{% endcode %}

{% code title="src/Gateway.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Engine\AbstractGateway;

/**
 * Подключает операции Demo Pay из config.php к обычному платёжному аккаунту.
 */
final class Gateway extends AbstractGateway
{
    protected string $name = 'Demo Pay';
}
```
{% endcode %}

{% code title="src/config.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

use DocsExample\DemoPay\FetchPaymentRequest;
use DocsExample\DemoPay\FetchPaymentResponse;
use DocsExample\DemoPay\FetchPayoutRequest;
use DocsExample\DemoPay\PaymentResponse;
use DocsExample\DemoPay\PayoutRequest;
use DocsExample\DemoPay\PayoutResponse;
use DocsExample\DemoPay\PurchaseRequest;
use DocsExample\DemoPay\PurchaseResponse;

return [
    'schema' => 1,
    'meta' => [
        'name' => 'Demo Pay',
        'alias' => 'docs_demo_pay',
        'version' => '1.0.0',
        'description' => 'Учебный шлюз без подключения к платёжной сети.',
        'category' => 'fiat',
    ],
    'capabilities' => [
        'incoming' => true,
        'outgoing' => true,
        'features' => [
            'auto_operations' => true,
            'supports_polling' => true,
        ],
    ],
    'operations' => [
        'purchase' => [
            'type' => 'incoming',
            'label' => 'Выдать учебные реквизиты',
            'request_class' => PurchaseRequest::class,
            'response_class' => PurchaseResponse::class,
        ],
        'fetch_payment' => [
            'type' => 'incoming',
            'label' => 'Проверить учебный платёж',
            'request_class' => FetchPaymentRequest::class,
            'response_class' => FetchPaymentResponse::class,
        ],
        'payout' => [
            'type' => 'outgoing',
            'label' => 'Принять учебную выплату',
            'request_class' => PayoutRequest::class,
            'response_class' => PayoutResponse::class,
        ],
        'fetch_payout' => [
            'type' => 'outgoing',
            'label' => 'Проверить учебную выплату',
            'request_class' => FetchPayoutRequest::class,
            'response_class' => PaymentResponse::class,
        ],
    ],
    'inputs' => [
        'merchant' => ['fields' => []],
        'pay' => ['fields' => []],
    ],
];
```
{% endcode %}

</details>

<details>

<summary>Общие классы запроса и ответа</summary>

{% code title="src/DemoRequest.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Engine\AbstractRequest;

use RuntimeException;

/**
 * Собирает параметры учебных операций в локальном или тестовом окружении.
 */
abstract class DemoRequest extends AbstractRequest
{
    /**
     * Передаёт идентификаторы операции и сумму в исходной точности.
     *
     * @return array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string}
     */
    public function getData(): array
    {
        if (! app()->environment('local', 'testing')) {
            throw new RuntimeException('Demo Pay доступен только в local и testing.');
        }

        $externalId = $this->getParameter('externalId');

        return [
            'order_id' => $this->getTransactionId(),
            'external_id' => is_string($externalId) ? $externalId : null,
            'amount' => $this->getAmount(),
            'currency' => $this->getCurrency(),
        ];
    }

    /**
     * Проверяет параметры создания перед возвратом учебной квитанции.
     *
     * @param array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string} $data
     * @return bool
     */
    protected function canCreate(array $data): bool
    {
        return is_string($data['order_id'])
            && preg_match('/^[1-9][0-9]*$/D', $data['order_id']) === 1
            && is_string($data['amount'])
            && preg_match('/^(0|[1-9][0-9]*)(\\.[0-9]+)?$/D', $data['amount']) === 1
            && preg_match('/[1-9]/', $data['amount']) === 1
            && $data['currency'] === 'RUB';
    }
}
```
{% endcode %}

{% code title="src/PaymentResponse.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Engine\AbstractResponse;

/**
 * Передаёт хосту бизнес-статус и факты учебной операции.
 */
class PaymentResponse extends AbstractResponse
{
    /**
     * Подтверждает создание, принятие или окончательное завершение операции.
     *
     * @return bool
     */
    public function isSuccessful(): bool
    {
        return in_array($this->getStatus(), ['created', 'accepted', 'paid'], true);
    }

    /**
     * Отмечает незавершённую проверку.
     *
     * @return bool
     */
    public function isPending(): bool
    {
        return $this->getStatus() === 'pending';
    }

    /**
     * Передаёт окончательную отмену поставщиком.
     *
     * @return bool
     */
    public function isCancelled(): bool
    {
        return $this->getStatus() === 'cancelled';
    }

    /**
     * Возвращает статус поставщика для журнала и хоста.
     *
     * @return ?string
     */
    public function getStatus(): ?string
    {
        return $this->safeString($this->dataGet('status'));
    }

    /**
     * Возвращает ID счёта или выплаты, используемый при сверке.
     *
     * @return ?string
     */
    public function getExternalId(): ?string
    {
        return $this->safeString($this->dataGet('external_id'));
    }

    /**
     * Возвращает десятичную сумму из ответа.
     *
     * @return ?string
     */
    public function getAmount(): ?string
    {
        return $this->safeString($this->dataGet('amount'));
    }

    /**
     * Возвращает валюту суммы из ответа.
     *
     * @return ?string
     */
    public function getCurrency(): ?string
    {
        return $this->safeString($this->dataGet('currency'));
    }
}
```
{% endcode %}

</details>

<details>

<summary>Мерчант: выдача реквизитов и чтение статуса</summary>

{% code title="src/PurchaseRequest.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\ResponseInterface;

/**
 * Создаёт учебный счёт RUB с постоянным идентификатором на одну заявку.
 */
final class PurchaseRequest extends DemoRequest
{
    /**
     * Возвращает реквизиты-заглушку после проверки входных параметров.
     *
     * @param array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string} $data
     * @return ResponseInterface
     */
    protected function sendData(array $data): ResponseInterface
    {
        if (! $this->canCreate($data)) {
            return new PurchaseResponse($this, ['status' => 'failed'], $data);
        }

        return new PurchaseResponse($this, [
            'status' => 'created',
            'external_id' => 'demo-in-'.$data['order_id'],
            'account_number' => 'DEMO-NO-TRANSFER',
            'bank_name' => 'Учебные реквизиты Demo Pay',
            'amount' => $data['amount'],
            'currency' => $data['currency'],
        ], $data);
    }
}
```
{% endcode %}

{% code title="src/PurchaseResponse.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\PollingResponseInterface;

/**
 * Даёт хосту учебные реквизиты и ключ дальнейшего опроса.
 */
final class PurchaseResponse extends PaymentResponse implements PollingResponseInterface
{
    /**
     * Возвращает отображаемый заменитель платёжного счёта.
     *
     * @return ?string
     */
    public function getAccountNumber(): ?string
    {
        return $this->safeString($this->dataGet('account_number'));
    }

    /**
     * Возвращает подпись учебных реквизитов.
     *
     * @return ?string
     */
    public function getBankName(): ?string
    {
        return $this->safeString($this->dataGet('bank_name'));
    }

    /**
     * Запрашивает проверку состояния только для созданного счёта.
     *
     * @return bool
     */
    public function isPollingRequired(): bool
    {
        return $this->isSuccessful();
    }

    /**
     * Указывает, что хосту понадобится состояние счёта.
     *
     * @return ?string
     */
    public function getPollingType(): ?string
    {
        return $this->isPollingRequired() ? 'status' : null;
    }

    /**
     * Возвращает ID созданного провайдерского счёта.
     *
     * @return ?string
     */
    public function getPollingKey(): ?string
    {
        return $this->getExternalId();
    }
}
```
{% endcode %}

{% code title="src/FetchPaymentRequest.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\ResponseInterface;

/**
 * Читает состояние учебного счёта по ранее выданному идентификатору.
 */
final class FetchPaymentRequest extends DemoRequest
{
    /**
     * Сообщает ожидание для счёта этой заявки или отсутствие совпадения.
     *
     * @param array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string} $data
     * @return ResponseInterface
     */
    protected function sendData(array $data): ResponseInterface
    {
        $externalId = $data['external_id'];
        $exists = is_string($data['order_id'])
            && preg_match('/^[1-9][0-9]*$/D', $data['order_id']) === 1
            && $externalId === 'demo-in-'.$data['order_id'];

        return new FetchPaymentResponse($this, [
            'status' => $exists ? 'pending' : 'failed',
            'exists' => $exists,
            'external_id' => $exists ? $externalId : null,
        ], $data);
    }
}
```
{% endcode %}

{% code title="src/FetchPaymentResponse.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\FetchPaymentResponseInterface;

/**
 * Различает наличие счёта и подтверждение оплаты.
 */
final class FetchPaymentResponse extends PaymentResponse implements FetchPaymentResponseInterface
{
    /**
     * Сообщает, что провайдер нашёл счёт.
     *
     * @return bool
     */
    public function exists(): bool
    {
        return $this->dataGet('exists') === true;
    }

    /**
     * Подтверждает оплату только при явном окончательном ответе провайдера.
     *
     * @return bool
     */
    public function isSuccessful(): bool
    {
        return $this->exists() && $this->getStatus() === 'paid';
    }
}
```
{% endcode %}

</details>

<details>

<summary>Выплаты: принятие и чтение статуса</summary>

{% code title="src/PayoutRequest.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\ResponseInterface;

/**
 * Возвращает учебную квитанцию о принятии выплаты RUB.
 */
final class PayoutRequest extends DemoRequest
{
    /**
     * Моделирует принятую к обработке выплату с отдельным внешним ID.
     *
     * @param array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string} $data
     * @return ResponseInterface
     */
    protected function sendData(array $data): ResponseInterface
    {
        if (! $this->canCreate($data)) {
            return new PayoutResponse($this, ['status' => 'failed'], $data);
        }

        return new PayoutResponse($this, [
            'status' => 'accepted',
            'external_id' => 'demo-out-'.$data['order_id'],
            'amount' => $data['amount'],
            'currency' => $data['currency'],
        ], $data);
    }
}
```
{% endcode %}

{% code title="src/PayoutResponse.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\PayoutTrackingResponseInterface;

/**
 * Откладывает завершение выплаты до отдельного чтения результата.
 */
final class PayoutResponse extends PaymentResponse implements PayoutTrackingResponseInterface
{
    /**
     * Просит хост отслеживать принятую выплату.
     *
     * @return bool
     */
    public function isTrackingRequired(): bool
    {
        return $this->getStatus() === 'accepted';
    }

    /**
     * Выбирает опрос состояния по расписанию.
     *
     * @return string
     */
    public function getTrackingMode(): string
    {
        return 'cron';
    }

    /**
     * Передаёт ключ для чтения исходной выплаты.
     *
     * @return ?string
     */
    public function getTrackingKey(): ?string
    {
        return $this->getExternalId();
    }

    /**
     * Сообщает, что принятие запроса ещё требует подтверждения.
     *
     * @return bool
     */
    public function isSuccessDeferred(): bool
    {
        return $this->isTrackingRequired();
    }
}
```
{% endcode %}

{% code title="src/FetchPayoutRequest.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace DocsExample\DemoPay;

use iEXPackages\Payments\Core\Contracts\ResponseInterface;

/**
 * Читает учебную выплату по её внешнему ID.
 */
final class FetchPayoutRequest extends DemoRequest
{
    /**
     * Возвращает ожидание подтверждения по ключу учебной выплаты.
     *
     * @param array{order_id: ?string, external_id: ?string, amount: ?string, currency: ?string} $data
     * @return ResponseInterface
     */
    protected function sendData(array $data): ResponseInterface
    {
        $externalId = $data['external_id'];
        $exists = is_string($externalId) && preg_match('/^demo-out-[1-9][0-9]*$/D', $externalId) === 1;

        return new PaymentResponse($this, [
            'status' => $exists ? 'pending' : 'failed',
            'external_id' => $exists ? $externalId : null,
        ], $data);
    }
}
```
{% endcode %}

</details>

***

## Установите и проверьте мерчант <a href="#ustanovite-i-proverte-merchant" id="ustanovite-i-proverte-merchant"></a>

{% stepper %}
{% step %}
#### Установите и включите Demo Pay <a href="#ustanovite-i-vklyuchite-demo-pay" id="ustanovite-i-vklyuchite-demo-pay"></a>

Откройте **«Плагины» — «Установленные плагины»**. Нажмите **«Установить»**. Выберите ZIP и нажмите **Проверить пакет**. Сверьте название **Demo Pay**, alias `docs_demo_pay`, среду `native_php` и обе возможности. Подтвердите установку и включите пакет.
{% endstep %}

{% step %}
#### Создайте подключение для приёма <a href="#sozdaite-podklyuchenie-dlya-priyoma" id="sozdaite-podklyuchenie-dlya-priyoma"></a>

Откройте **«Мерчанты и API» — «Список мерчантов»**. Нажмите **«Добавить мерчант»**. Выберите провайдера **Demo Pay** и создайте подключение **Demo Pay — приём**. Проверьте, что подключение доступно для тестовой валюты RUB, укажите подходящие лимиты и включите его. У Demo Pay нет полей для ключей. Для рабочего адаптера объявите поля подключения в `inputs.merchant.fields` и свяжите их с настройками API приёма.
{% endstep %}

{% step %}
#### Назначьте мерчант тестовой валюте <a href="#naznachte-merchant-testovoi-valyute" id="naznachte-merchant-testovoi-valyute"></a>

Назначьте этот мерчант тестовой валюте, которую клиент отдаёт в направлении. Убедитесь, что правила направления допускают выбранный мерчант и сумму `100.25` RUB. Если в тесте нужна именно эта сумма в запросе провайдеру, настройте отсутствие комиссии на входе.
{% endstep %}

{% step %}
#### Получите учебные реквизиты <a href="#poluchite-uchebnye-rekvizity" id="poluchite-uchebnye-rekvizity"></a>

Откройте клиентский обмен, создайте тестовую заявку и запросите реквизиты. Ожидаемый реквизит — **DEMO-NO-TRANSFER**, подпись — **Учебные реквизиты Demo Pay**. В ответе выдачи сумма передаётся строкой `"100.25"`, идентификатор начинается с `demo-in-`.
{% endstep %}

{% step %}
#### Убедитесь, что счёт ожидает оплаты <a href="#ubedites-chto-schyot-ozhidaet-oplaty" id="ubedites-chto-schyot-ozhidaet-oplaty"></a>

Обновите страницу реквизитов, затем в карточке заявки запустите проверку оплаты или дождитесь фонового опроса. Хост передаёт в `fetch_payment` тот же внешний ID. Найденный счёт останется `pending`; запишите этот результат отдельно от успешной выдачи реквизитов.
{% endstep %}
{% endstepper %}

Если мерчант отсутствует в списке провайдеров, проверьте состояние возможности `payments.merchant`. Если есть провайдер, но заявка выбирает другое подключение, проверьте правила мерчанта и их назначение тестовой валюте. Если операция отказана при рабочем подключении, проверьте окружение приложения, код `RUB` и сумму запроса. [Установка и диагностика](../release/lifecycle.md)

## Проверьте выплату отдельно <a href="#proverte-vyplatu-otdelno" id="proverte-vyplatu-otdelno"></a>

{% stepper %}
{% step %}
#### Создайте отдельное подключение выплаты <a href="#sozdaite-otdelnoe-podklyuchenie-vyplaty" id="sozdaite-otdelnoe-podklyuchenie-vyplaty"></a>

Откройте **«Мерчанты и API» — «Список автовыплат»**, добавьте отдельное подключение **Demo Pay — выплаты** с тем же провайдером. Назначьте его только тестовой валюте RUB на стороне **Получаю**.
{% endstep %}

{% step %}
#### Проведите учебную выплату <a href="#provedite-uchebnuyu-vyplatu" id="provedite-uchebnuyu-vyplatu"></a>

Проверьте, что в панели открыта тестовая заявка, для которой доступна выплата. Выполните выплату через Demo Pay. В провайдерском ответе будет `accepted` и внешний ID `demo-out-<ID заявки>`. Хост получает `isSuccessDeferred() = true` и режим `cron`.
{% endstep %}

{% step %}
#### Дождитесь чтения статуса <a href="#dozhdites-chteniya-statusa" id="dozhdites-chteniya-statusa"></a>

Дождитесь очередного запуска сверки планировщиком. Повторно отправлять выплату для проверки статуса не требуется. Вызов `fetch_payout` читает сохранённый внешний ID и возвращает `pending`. Для примера ожидается продолжающееся ожидание, поскольку просмотр статуса никогда не моделирует проведённый перевод. После проверки уберите тестовые привязки и отключите учебное подключение.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Проверка завершена, если выдача реквизитов сохраняет `demo-in-<ID заявки>`, и статус того же счёта остаётся `pending`. Для отдельной заявки на выплату `demo-out-<ID заявки>` сохраняется после `accepted` и передаётся в фоновую сверку. У обоих сценариев итог примера — ожидание.
{% endhint %}

| Наблюдение                              | Что сверить                                                                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Demo Pay появился только в одном списке | Откройте карточку установленного пакета. Сверьте включённую capability и выданные ей разрешения.                                     |
| В заявке выбрано другое подключение     | Проверьте назначение мерчанта на стороне «Отдаю» и выплаты на стороне «Получаю», лимиты, правила выбора и активность двух аккаунтов. |
| Операция отклоняется в момент создания  | Сверьте среду приложения, код RUB и сумму больше нуля и целочисленный ID заявки по [исходникам](#polnye-iskhodniki).                 |
| Создание принято, статус не читается    | Сверьте, что сохранён внешний ID операции. Попросите администратора проверить фоновые задания на стенде.                             |

***

## Что заменить для своего провайдера <a href="#chto-zamenit-dlya-svoego-provaidera" id="chto-zamenit-dlya-svoego-provaidera"></a>

{% stepper %}
{% step %}
#### Разделите выдачу счёта и чтение статуса <a href="#razdelite-vydachu-schyota-i-chtenie-statusa" id="razdelite-vydachu-schyota-i-chtenie-statusa"></a>

Возьмите из спецификации провайдера отдельные маршруты **создания счёта** и **чтения статуса**. В `PurchaseRequest::sendData()` отправьте запрос через штатный HTTP-транспорт SDK. Возвращайте выданные реквизиты через `getAccountNumber()` или реализуйте `RedirectResponseInterface` для размещённой у провайдера формы. Сохраните внешний ID, который затем прочтёт `FetchPaymentRequest`. Сверьте сигнатуры с `plugins/sdk/public-contract.json` целевого Backend.
{% endstep %}

{% step %}
#### Сверьте денежные параметры со спецификацией <a href="#sverte-denezhnye-parametry-so-specifikaciei" id="sverte-denezhnye-parametry-so-specifikaciei"></a>

Опишите разрешённые валюты и сети, единицы суммы, точность, округление и комиссии. Разбирайте ответ API как набор фактов. Поле `exists` отвечает за наличие счёта, а подтверждение оплаты зависит от финального статуса и фактически полученных суммы, валюты и сети. Проверяйте расхождения до подтверждения заявки. Возвращайте деньги десятичными строками.
{% endstep %}

{% step %}
#### Свяжите выплату с сохранённой операцией <a href="#svyazhite-vyplatu-s-sokhranyonnoi-operaciei" id="svyazhite-vyplatu-s-sokhranyonnoi-operaciei"></a>

Учебный `fetch_payout` проверяет только формат `demo-out-<ID>` и всегда возвращает ожидание для подходящей строки. В рабочей реализации ищите существующую операцию по сохранённому внешнему ID в том же аккаунте провайдера и обрабатывайте неизвестный ID отдельно. Для асинхронных выплат верните `PayoutTrackingResponseInterface` с ключом уже созданной операции. После тайм-аута создания сначала выясните состояние исходной команды по ключу идемпотентности или известному ID. Отдельный запрос статуса сохраняет границу между чтением и отправкой денег.
{% endstep %}

{% step %}
#### Проверьте обработку уведомлений <a href="#proverte-obrabotku-uvedomlenii" id="proverte-obrabotku-uvedomlenii"></a>

Если у мерчанта есть уведомления, реализуйте обработку `complete_purchase` по спецификации поставщика. Для общего JSON-контракта мерчанта с доступом к входящему телу манифест должен связать `webhook_envelope`, действие `payments.complete_purchase` и разрешение `payments:callback_payload.read`. Подключайте этот доступ только если адаптер действительно обрабатывает такое уведомление. Для выплаты оставьте отдельную сверку статуса.

Проверьте подпись по спецификации поставщика, сопоставьте уведомление с сохранённой операцией и сверьте сумму, валюту и статус. Повтор события должен обработаться идемпотентно. Контракт вызова, аутентификация и поля результата описаны в [руководстве по HTTPS-обработчику](../obzor/remote-example.md).
{% endstep %}
{% endstepper %}

Проверьте на заглушке, что повтор выдачи сохраняет ID, счёт из другой заявки отклоняется, ожидание отличается от оплаченного статуса, а принятая выплата остаётся отложенной до подтверждения. Перед подключением реального провайдера прогоните в его sandbox несовпадение суммы и валюты, ошибки авторизации, повтор уведомления и тайм-аут после принятия денежной команды.

{% content-ref url="../release/testing.md" %}
[Проверки готового плагина](../release/testing.md)
{% endcontent-ref %}

{% prompt description="Подготовить учебный и рабочий адаптер мерчанта или выплат" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь адаптер приёма платежей, выплат или обоих сценариев для iEXExchanger. Референс по SDK, файлам и тестам: https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/payment-integrations

Изучи текущий проект, правила в AGENTS.md, доступные контракты целевой установки и предоставленную спецификацию API. Уточни, какие действия поддерживает провайдер, как узнаётся финальный статус и какие правила точности и идемпотентности действуют. Используй обезличенные запросы и ответы. Не проси рабочие ключи, реквизиты или данные клиентов.

Приложи полный iex-plugin.json, Gateway.php, config.php, классы Request/Response и ZIP. Укажи источники суммы, валюты и сети. Выдача счёта и отправка выплаты должны сохранять ID своей операции. Чтение статуса использует сохранённый ID. Если мерчант поддерживает webhook, покажи проверку подписи, привязку к операции и обработку повтора. Предусмотри отдельные поля подключения для приёма и выплат.

Воспроизведи на заглушке повтор выдачи, чужой ID, pending и финальный результат, несовпадение суммы или валюты и неясный исход денежной команды после тайм-аута. Опиши шаги настройки в панели и ожидаемые результаты без Artisan. Укажи, что проверено локально, а что требует sandbox. Не меняй ядро, не используй рабочие аккаунты и не отправляй реальные платежи.
```
{% endprompt %}
