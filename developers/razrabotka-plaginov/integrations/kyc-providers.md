---
description: >-
  Подключите учебный KYC-сервис и проследите одну попытку от выдачи до
  отрицательного решения без передачи документов.
---

# KYC-провайдеры

KYC-плагин связывает сценарий верификации личности с провайдером. Для одной попытки платформа отдельно вызывает выдачу и чтение статуса. Учебный пакет сначала возвращает ожидание, затем воспроизводит **отрицательное решение**.

{% hint style="warning" %}
Для теста нужны отдельная установка и вымышленный пользователь без подтверждённой верификации.
{% endhint %}

## Попробуйте в панели <a href="#poprobuite-v-paneli" id="poprobuite-v-paneli"></a>

{% stepper %}
{% step %}
#### Установите учебный пакет <a href="#ustanovite-uchebnyi-paket" id="ustanovite-uchebnyi-paket"></a>

Скачайте [ZIP учебного KYC-провайдера](../../../.gitbook/assets/kyc-demo.zip). В **Плагины → Установленные плагины → Установить** выберите архив, откройте предпросмотр и проверьте **Учебный KYC**, `compliance.kyc`, runtime `native_php` и право `kyc:verify`. Подтвердите установку и включите пакет.
{% endstep %}

{% step %}
#### Назначьте сервис сценарию <a href="#naznachte-servis-scenariyu" id="naznachte-servis-scenariyu"></a>

Откройте **Утилиты → KYC сервисы**, создайте активный сервис с провайдером `demo-kyc-guide`. В **Верификация → Верификация личности → Настройки** назначьте его тестовому сценарию. Для пакета не нужны ключ, документы или отдельное приложение провайдера.
{% endstep %}

{% step %}
#### Проведите проверку тестового клиента <a href="#provedite-proverku-testovogo-klienta" id="provedite-proverku-testovogo-klienta"></a>

Запустите проверку от имени тестового пользователя. После выдачи ожидается `pending`, при чтении статуса — `completed` и ответ `RED`. Клиент остаётся без подтверждения личности. Сверьте события выдачи и чтения в **Журнал событий → KYC логи**.
{% endstep %}
{% endstepper %}

## Выдача, идентификатор и решение <a href="#vydacha-identifikator-i-reshenie" id="vydacha-identifikator-i-reshenie"></a>

| Действие     | Что делает пример                                                                                                     | Что должен делать рабочий провайдер                                                                              |
| ------------ | --------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `kyc.issue`  | Вычисляет учебный `external_id` из идентификаторов пользователя, сервиса и назначения проверки. Возвращает `pending`. | Создать попытку один раз, сохранить идентификатор провайдера, при повторе восстановить ту же попытку.            |
| `kyc.status` | Для того же набора полей возвращает тот же идентификатор и фиксированный отказ.                                       | Найти сохранённую попытку и получить её текущее состояние. Учитывать отдельные повторные попытки одного клиента. |

В `payload.user` пример запрашивает только `id`. В `payload.service` передаются `id` и `alias`, в `payload.context` могут быть `purpose`, `lang`, `country`, `tier`. Персональные поля требуют явного выбора и соответствующего доступа `customers:pii.read`. Настройки и секреты подключения принадлежат плагину, а сервис связывает его с выбранным сценарием.

Поле `successful` результата описывает исполнение действия. Внутри результата `success` и `completed` должны быть логическими значениями. При отказе пример возвращает `status: completed`, `completed: false` и вложенное `data.answer: RED`. Штатный процесс учитывает завершённый статус с `RED` как отказ. Для положительного решения он требует признак успешного завершения и `data.answer: GREEN`. Передавайте такое решение только после подтверждения у провайдера. Ошибка связи или неподдерживаемый формат — отдельный исход, при котором подтверждение личности не выдаётся.

## Исходники учебного пакета <a href="#iskhodniki-uchebnogo-paketa" id="iskhodniki-uchebnogo-paketa"></a>

Заглушка воспроизводит одну вымышленную попытку на сочетание пользователя, сервиса и назначения. Она не запрашивает документы и всегда даёт отрицательное решение. Для рабочего приложения замените вычисляемый идентификатор на сохранённую связь с попыткой внешнего сервиса.

### Манифест <a href="#manifest" id="manifest"></a>

Сохраните файл `iex-plugin.json` в корне архива.

{% code title="iex-plugin.json" lineNumbers="true" %}
```json
{
  "schema": "iex.plugin.v2",
  "package": {
    "namespace": "examples",
    "name": "kyc-guide",
    "version": "1.0.0"
  },
  "metadata": {
    "title": "Учебный KYC",
    "description": "Локальная учебная заглушка для тестовой установки."
  },
  "runtime": {
    "kind": "native_php",
    "entrypoint": "src/Plugin.php",
    "config": {
      "class": "Demo\\Kyc\\Plugin",
      "actions": {
        "health.check": {
          "abilities": []
        },
        "kyc.issue": {
          "abilities": [
            "kyc:verify"
          ]
        },
        "kyc.status": {
          "abilities": [
            "kyc:verify"
          ]
        }
      }
    }
  },
  "capabilities": [
    {
      "key": "compliance.kyc",
      "api_version": "v1",
      "instance_key": "default",
      "permissions": [
        "kyc:verify"
      ],
      "config": {
        "alias": "demo-kyc-guide",
        "user_fields": [
          "id"
        ]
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

namespace Demo\Kyc;

use iEXPackages\PluginManager\Core\Contracts\NativePluginCapabilityInterface;
use iEXPackages\PluginManager\Core\DTO\PluginInvocation;
use iEXPackages\PluginManager\Core\DTO\PluginInvocationResult;

/** Моделирует выдачу и отрицательное решение без документов и сети. */
final class Plugin implements NativePluginCapabilityInterface
{
    /**
     * Воспроизводит одну учебную попытку на пользователя, сервис и назначение.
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
        $user = $input['user']['id'] ?? null;
        $service = $input['service']['id'] ?? null;
        $purpose = $input['context']['purpose'] ?? 'identity';
        if (!is_int($user) || !is_int($service) || !is_string($purpose)) {
            return new PluginInvocationResult(false, errorCode: 'demo_context_invalid');
        }

        $attempt = 'demo-'.hash('sha256', json_encode([$user, $service, $purpose], JSON_THROW_ON_ERROR));
        $state = ['success' => true, 'completed' => false, 'external_id' => $attempt];
        return match ($invocation->action) {
            'kyc.issue' => new PluginInvocationResult(true, $state + ['status' => 'pending']),
            'kyc.status' => new PluginInvocationResult(true, $state + [
                'status' => 'completed',
                'data' => ['answer' => 'RED'],
            ]),
            default => new PluginInvocationResult(false, errorCode: 'demo_action_unknown'),
        };
    }
}
```
{% endcode %}

## Что проверить у своего провайдера <a href="#chto-proverit-u-svoego-provaidera" id="chto-proverit-u-svoego-provaidera"></a>

На стенде воспроизведите повтор выдачи, длительное ожидание, положительное и отрицательное решения, ошибку авторизации и ответ с неверным типом поля. Проверьте отсутствие повторной выдачи и корректную привязку внешнего идентификатора к попытке. При отключении плагина или незаполненных обязательных настройках проверьте состояние `unavailable` для назначенного сервиса. [Проверка ZIP и установка](../release/lifecycle.md) · [Тестирование и диагностика](../release/testing.md)

{% prompt description="Подготовить KYC-провайдер" icon="rectangle-terminal" openInAIProviders="true" defaultExpanded="hidden" %}
```markdown
Разработай KYC-плагин для iEXExchanger по приложенной спецификации. Определи, как API создаёт попытку, устраняет дубликаты и сообщает результат. Объяви kyc.issue и kyc.status, подбери минимальные поля и права. Покажи полный манифест, PHP-обработчик и ZIP. На синтетических данных проверь ожидание, отказ, неверный формат и повтор. Объясни, как связать сервис со сценарием в панели и какие результаты требуют подтверждения в sandbox.
```
{% endprompt %}
