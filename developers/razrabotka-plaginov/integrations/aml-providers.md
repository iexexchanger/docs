---
description: >-
  Подключите учебный AML-провайдер, получите отложенный отчёт по адресу и
  проверьте решение сервиса по оценке риска.
---

# AML-провайдеры

AML-плагин отвечает за запрос к провайдеру и преобразование его результата. Политику риска задаёт владелец AML-сервиса. Ниже один учебный адрес получает отчёт с оценкой **90 из 100**. Это вымышленный результат, по которому удобно проверить порог блокировки.

## Попробуйте в панели <a href="#poprobuite-v-paneli" id="poprobuite-v-paneli"></a>

{% stepper %}
{% step %}
#### Проверьте учебный ZIP <a href="#proverte-uchebnyi-zip" id="proverte-uchebnyi-zip"></a>

Скачайте [ZIP учебного AML-провайдера](../../../.gitbook/assets/aml-demo.zip). На тестовой установке откройте **Плагины → Установленные плагины → Установить**, выберите ZIP и проверьте название **Учебный AML**. В предпросмотре должны быть `compliance.aml`, runtime `native_php` и право `aml:screen`.
{% endstep %}

{% step %}
#### Настройте AML-сервис <a href="#nastroite-aml-servis" id="nastroite-aml-servis"></a>

Подтвердите установку и включите плагин. Ключ API ему не требуется. В разделе **Утилиты → AML Сервисы** добавьте сервис, выберите провайдера `demo-aml-guide` и задайте порог риска 75.
{% endstep %}

{% step %}
#### Запустите проверку адреса <a href="#zapustite-proverku-adresa" id="zapustite-proverku-adresa"></a>

В **AML-проверках** начните ручную проверку адреса `test-aml-address` в валюте `BTC`. Первый вызов возвращает `pending`. При чтении результата этой же проверки адаптер передаёт её квитанцию и получает отчёт. Признак успешного получения отчёта и превышение порога могут действовать одновременно.
{% endstep %}

{% step %}
#### Сверьте отчёт и отказ <a href="#sverte-otchyot-i-otkaz" id="sverte-otchyot-i-otkaz"></a>

Сверьте в результате адрес, оценку 90 и уровень `high`. Для проверки обработки ошибки используйте другой вымышленный адрес. Заглушка отклонит его. Она не отправляет запросов в сеть и не списывает средства.
{% endstep %}
{% endstepper %}

## Как проходит проверка <a href="#kak-prokhodit-proverka" id="kak-prokhodit-proverka"></a>

| Вызов                          | Вход                                                            | Ответ обработчика                                                                          |
| ------------------------------ | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `aml.address.check`            | Валюта, адрес и `check_id` платформы                            | `status: pending` и стабильный `external_id` проверки.                                     |
| `aml.address.result`           | Исходные данные с тем же `check_id` и сохранённым `external_id` | `status: success`, `risk_score: 90`, `risk_level: high`, исходный адрес и та же квитанция. |
| Результат для другой квитанции | Несовпадающий `external_id`                                     | Ошибка вызова `demo_request_unknown`.                                                      |

Для проверки транзакций существует отдельная пара `aml.transaction.check` и `aml.transaction.result`. Плагину достаточно поддерживать адрес или транзакцию. Провайдер с синхронным API может сразу вернуть готовый отчёт из `.check`. Если он возвращает ожидание, реализуйте чтение результата и сохраняйте внешний идентификатор до разбора окончательного отчёта.

Адаптер передаёт также `tx`, `amount`, `direction` и `client_id`. Запрашивайте у реального провайдера только необходимые поля. `risk_score` использует шкалу 0–100. Неизвестную оценку оставляйте отсутствующей, чтобы сработала политика недостающих данных. Для подробного отчёта адаптер также принимает объект `report`. Если указаны два `external_id` — у квитанции и внутри отчёта — они должны совпасть.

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

## Что проверить у своего провайдера <a href="#chto-proverit-u-svoego-provaidera" id="chto-proverit-u-svoego-provaidera"></a>

Проверьте готовый отчёт, длительное ожидание, окончательный отказ, тайм-аут, отсутствие оценки и чужой идентификатор. Используйте разные политики двух тестовых сервисов с одним alias и убедитесь, что один отчёт может дать разное решение. Настройки подключения и секреты храните в карточке плагина. [Манифест](../obzor/manifest.md) · [Тестирование и диагностика](../release/testing.md)

{% prompt description="Подготовить AML-провайдер" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Подготовь AML-плагин для iEXExchanger по приложенной спецификации. Сначала установи, поддержаны ли адрес, транзакция и отложенный результат. Сопоставь payload и отчёт, проверь шкалу и способ чтения по квитанции. Покажи манифест, обработчик и ZIP. На заглушке воспроизведи повтор, pending, высокий риск, отсутствующую оценку и ошибку. Опиши шаги ручной проверки в панели и перечисли проверки, которым потребуется sandbox провайдера.
```
{% endprompt %}
