---
description: >-
  Подключите учебный AML-провайдер, получите отложенный отчёт по адресу и
  проверьте решение сервиса по оценке риска.
---

# AML-провайдеры

Подключите учебный AML-плагин и проверьте адрес `test-aml-address` с кодом валюты `BTC`. Провайдер сначала вернёт квитанцию, затем отдаст результат с оценкой **90 из 100**. Сервис сравнит оценку с вашим порогом. Пример не обращается к блокчейну, не использует ключи и не списывает средства.

## Перед началом <a href="#pered-nachalom" id="pered-nachalom"></a>

{% include "../../../.gitbook/includes/provider-test-boundary.md" %}

Нужна тестовая установка и права на установку плагинов, настройку AML-сервисов и запуск ручных проверок. Для выполнения шагов достаточно панели.

{% hint style="warning" %}
Порог 75 и отчёт примера предназначены для стенда. Для первой сверки с API реального провайдера используйте его sandbox и согласованные тестовые адреса.
{% endhint %}

## Попробуйте в панели <a href="#poprobuite-v-paneli" id="poprobuite-v-paneli"></a>

{% stepper %}
{% step %}
#### Проверьте учебный ZIP <a href="#proverte-uchebnyi-zip" id="proverte-uchebnyi-zip"></a>

{% file src="../../../.gitbook/assets/aml-demo.zip" %}
Учебный AML-провайдер для проверки адреса
{% endfile %}

Откройте **«Плагины» — «Установленные плагины»**. Нажмите **«Установить»**, выберите ZIP и запустите проверку пакета. В предпросмотре должны быть название **«Учебный AML»**, возможность `compliance.aml`, среда `native_php` и разрешение `aml:screen`.
{% endstep %}

{% step %}
#### Настройте AML-сервис <a href="#nastroite-aml-servis" id="nastroite-aml-servis"></a>

Подтвердите установку и включите плагин. Ключ API ему не требуется. В разделе **«Утилиты» — «AML Сервисы»** добавьте сервис, выберите провайдера `demo-aml-guide` и задайте порог риска 75.
{% endstep %}

{% step %}
#### Запустите проверку адреса <a href="#zapustite-proverku-adresa" id="zapustite-proverku-adresa"></a>

В разделе **«AML-проверки»** откройте ручную проверку и выберите созданное подключение. Укажите метод «Адрес», сеть / актив `BTC` и адрес `test-aml-address`. Нажмите **Проверить данные**, подтвердите запуск одной проверки и нажмите **Запустить проверку**.

Первый вызов вернёт `pending` с квитанцией. В журнале откройте **Подробнее** для этой записи и нажмите **Получить результат**. Для учебного alias стоимость повторного чтения обозначена как неизвестная, поэтому автоматическое продолжение не планируется. Кнопка читает отчёт по сохранённой квитанции. Повторный запуск формы создаёт отдельную проверку.
{% endstep %}

{% step %}
#### Сверьте отчёт и отказ <a href="#sverte-otchyot-i-otkaz" id="sverte-otchyot-i-otkaz"></a>

Сверьте в результате адрес, оценку 90 и уровень `high`. Для проверки обработки ошибки используйте другой вымышленный адрес. Заглушка отклонит его. Она не отправляет запросов в сеть и не списывает средства.
{% endstep %}
{% endstepper %}

{% hint style="success" %}
У одной проверки появился отчёт с оценкой `90` и уровнем `high`. Оценка превышает настроенный порог 75. В диагностике различайте успешное получение отчёта от провайдера и решение, принятое политикой AML-сервиса.
{% endhint %}

***

## Как проходит проверка <a href="#kak-prokhodit-proverka" id="kak-prokhodit-proverka"></a>

| Вызов                          | Вход                                                            | Ответ обработчика                                                                          |
| ------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `aml.address.check`            | Валюта, адрес и `check_id` платформы                            | `status: pending` и стабильный `external_id` проверки.                                     |
| `aml.address.result`           | Исходные данные с тем же `check_id` и сохранённым `external_id` | `status: success`, `risk_score: 90`, `risk_level: high`, исходный адрес и та же квитанция. |
| Результат для другой квитанции | Несовпадающий `external_id`                                     | Ошибка вызова `demo_request_unknown`.                                                      |

Выберите действия по типам проверок, которые поддерживает API. Для capability `compliance.aml` достаточно одного действия создания проверки. Для асинхронного сценария добавьте соответствующее действие чтения.

{% tabs %}
{% tab title="Адрес" %}
Передайте поставщику поддерживаемые валюту и адрес в `aml.address.check`. Если API откладывает отчёт, реализуйте `aml.address.result`. Учебный ZIP воспроизводит этот сценарий.
{% endtab %}

{% tab title="Транзакция" %}
В `aml.transaction.check` используйте поле `tx` с идентификатором транзакции. Сверьте, какую валюту и направление API поставщика требует вместе с ним. Если оно возвращает ожидание, добавьте `aml.transaction.result` и запрашивайте результат по квитанции.
{% endtab %}
{% endtabs %}

При синхронной проверке верните готовый отчёт из `.check`. При асинхронной проверке верните `pending` с `external_id` и используйте исходный идентификатор в `.result`.

| Поля                               | Как использовать                                                                                                                             |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `currency`, `address`, `tx`        | Валюта и объект проверки. Из запроса передавайте поставщику только поля выбранного действия.                                                 |
| `amount`, `direction`, `client_id` | Контекст проверки. Используйте по спецификации поставщика.                                                                                   |
| `check_id`, `external_id`          | Внутренний ID проверки и квитанция поставщика. Сохраняйте привязку квитанции к исходному запросу.                                            |
| `risk_score`, `risk_level`         | Оценка по шкале 0–100 и уровень риска. Если оценки нет, оставьте поле отсутствующим и проверьте обработку такой ситуации в политике сервиса. |
| `report`                           | Необязательный объект с данными отчёта. Если `external_id` указан и рядом с `report`, и внутри него, значения должны совпасть.               |

***

## Исходники учебного пакета <a href="#iskhodniki-uchebnogo-paketa" id="iskhodniki-uchebnogo-paketa"></a>

В учебном пакете квитанция вычисляется из `check_id`. Повторный вызов возвращает тот же результат без хранения данных.

{% hint style="warning" %}
В платном API сохраните выданный провайдером идентификатор и используйте его при опросе. При тайм-ауте создания сначала выясните исход первоначального запроса.
{% endhint %}

### Манифест <a href="#manifest" id="manifest"></a>

Сохраните файл `iex-plugin.json` в корне архива.

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "examples",
    "name": "aml-guide",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Учебный AML",
    "description": "Локальная учебная заглушка для тестовой установки."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Demo\\Aml\\Plugin",
      "actions": {
        "health.check": {
          "abilities": []
        },
        "aml.address.check": {
          "abilities": [
            "aml:screen"
          ]
        },
        "aml.address.result": {
          "abilities": [
            "aml:screen"
          ]
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "compliance.aml",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": [
        "aml:screen"
      ],
      "config": {
        "alias": "demo-aml-guide"
      }
    }
  ]
}
```
{% endcode %}

### Обработчик <a href="#obrabotchik" id="obrabotchik"></a>

Сохраните класс в `src/Plugin.php`. Для повторной сборки выделите файл манифеста и папку `src` и упакуйте их в ZIP. Проверьте, что манифест виден сразу при открытии архива.

{% code title="src/Plugin.php" lineNumbers="true" %}
```php
<?php

declare(strict_types=1);

namespace Demo\Aml;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Учебная проверка одного вымышленного адреса без обращения к провайдеру. */
final class Plugin implements NativePluginCapabilityInterface
{
    /**
     * Создаёт квитанцию или возвращает фиксированный отчёт по той же проверке.
     *
     * @param PluginInvocation $invocation
     * @return PluginInvocationResult
     */
    public function invoke(PluginInvocation $invocation): PluginInvocationResult
    {
        if ($invocation->action === 'health.check') {
            return new PluginInvocationResult(true, ['healthy' => true]);
        }

        $input = $invocation->payload;
        $checkId = $input['check_id'] ?? null;
        if (!is_string($checkId) || $checkId === ''
            || ($input['address'] ?? null) !== 'test-aml-address'
            || ($input['currency'] ?? null) !== 'BTC') {
            return new PluginInvocationResult(false, errorCode: 'demo_subject_required');
        }

        $receipt = 'demo-'.hash('sha256', $checkId);
        if ($invocation->action === 'aml.address.check') {
            return new PluginInvocationResult(true, ['status' => 'pending', 'external_id' => $receipt]);
        }

        if ($invocation->action === 'aml.address.result' && ($input['external_id'] ?? null) === $receipt) {
            return new PluginInvocationResult(true, [
                'status' => 'success',
                'external_id' => $receipt,
                'address' => $input['address'],
                'risk_score' => 90,
                'risk_level' => 'high',
            ]);
        }

        return new PluginInvocationResult(false, errorCode: 'demo_request_unknown');
    }
}
```
{% endcode %}

***

## Что проверить у своего провайдера <a href="#chto-proverit-u-svoego-provaidera" id="chto-proverit-u-svoego-provaidera"></a>

* [ ] Повтор чтения по выданному `external_id` открывает тот же отчёт. Чужая квитанция отклоняется.
* [ ] Ожидание, окончательный отказ и тайм-аут видны как разные результаты.
* [ ] Ответ без оценки обрабатывается политикой сервиса. Плагин сохраняет отсутствие оценки.
* [ ] Два тестовых сервиса с одним alias и разными порогами могут принять разные решения по одному отчёту.
* [ ] В ZIP и диагностике отсутствуют ключи, заголовки авторизации и реальные данные проверок.

Храните настройки подключения и секреты в карточке плагина. Порог и правила реакции задавайте у AML-сервиса. Схема полей доступна в [справочнике по манифесту](../obzor/manifest.md).

{% content-ref url="../release/testing.md" %}
[Проверка и диагностика без SSH](../release/testing.md)
{% endcontent-ref %}

{% prompt description="Подготовить AML-провайдер" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь AML-плагин для iEXExchanger. Референс по контракту и проверке: https://docs.iexexchanger.com/developers/razrabotka-plaginov/integrations/aml-providers

Используй спецификацию провайдера, синтетические примеры адреса или транзакции и подтверждённые контракты SDK. Определи, какие типы проверок поддерживает API, нужна ли квитанция, по какой шкале приходит оценка и как читать отчёт. Если спецификации по одному из пунктов нет, уточни её у меня. Не запрашивай рабочие ключи или реальные данные проверок.

Приложи манифест с compliance.aml и минимальными разрешениями, PHP-обработчик, тестовые данные и ZIP. Покажи сопоставление полей запроса и отчёта. Проведи проверки повторного чтения, ожидания, высокого риска, пропущенной оценки, чужой квитанции и ошибки API. Оставь правила порога AML-сервису. Опиши установку и проверку в панели без Artisan, отдельно укажи проверенные сценарии и сценарии для sandbox.
```
{% endprompt %}
